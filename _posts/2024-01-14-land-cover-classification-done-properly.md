---
layout: post
title:  "Land Cover Classification, Done Properly This Time"
subtitle: "Same satellite image, same polygons, seven fixes tested one by one. The biggest problem was hiding in the labels."
author: audhi
categories: [ article ]
tags: [ remote sensing, gis, machine learning, python ]
math: true
---
A few years ago I wrote about a [land classification model that got 95.5% accuracy and was useless]({{ site.baseurl }}{% post_url 2022-12-26-land-classification-exploration %}). It predicted "cloud" for every single pixel. Its Cohen's kappa was 0, so it was no better than guessing. At the end of that post I wrote a list of things I would do next.

This time I actually did them. I went back to the same satellite image and the same hand-drawn polygons, and I tested each fix one at a time on the same test set. That way I can see which fix really helped and which one only felt important.

The short version: kappa went from 0.28 to 0.80. But the most useful thing I found was not a better model. It was a problem in my training labels that I never checked the first time.

### The data, again

The image shows a farming area in Java, about 2,700 hectares. It is 2,099 × 2,075 pixels, and one pixel is 2.5 × 2.5 meters on the ground. The image is from a commercial satellite. Near the end of the post, I show it next to the final map.

There was one surprise before I even started. The old classification used a 3-band version of the image (blue, green, red). But the project folder also had a 4-band version with **near-infrared** (NIR). Healthy plants reflect a lot of near-infrared light, so this band is very useful for telling plants from roofs. I used the 4-band file this time.

The labels are the same 104 polygons I drew in QGIS, in five classes: cloud, settlement, unplanted rice field, planted rice field and forest.

### Step zero: look at the labels

Last time I went straight to training. This time I first added up the area of the polygons in each class. That simple sum already looked wrong:

| Class | Polygons | Total area |
|---|---|---|
| Cloud | 29 | 4,049 ha |
| Settlement | 12 | 825 ha |
| Unplanted rice | 45 | 11 ha |
| Planted rice | 12 | 13 ha |
| Forest | 6 | 4 ha |

The cloud polygons cover 4,049 hectares, but the whole image is only about 2,700 hectares. That's impossible unless the polygons overlap.

So I checked every pair of polygons. Many of them sat completely inside another one. I think I know why. The QGIS plugin I used grows a region from a seed pixel, and it saved a new polygon each time I grew the region a bit more. So the same area ended up in the file again and again.

The worst case was the big cloud in the south of the image. It was saved six times as cloud. Then it was saved a seventh time, 761 hectares, with the label **settlement**. That polygon has an NDVI of 0.008 and the same brightness as the cloud polygons. It is a cloud. My guess is that the class in the drop-down menu was still set to settlement.

There was one more strange pair: a small settlement polygon sitting completely inside an unplanted rice polygon, with exactly the same colours. I can't tell which label is right, so I removed both.

After cleaning, 93 polygons were left:

| Class | Before | After | Area before | Area after |
|---|---|---|---|---|
| Cloud | 29 | 23 | 4,049 ha | 1,126 ha |
| Settlement | 12 | 9 | 825 ha | 56 ha |
| Unplanted rice | 45 | 44 | 11 ha | 9 ha |
| Planted rice | 12 | 11 | 13 ha | 11 ha |
| Forest | 6 | 6 | 4 ha | 4 ha |

Look at settlement: 825 hectares became 56. More than 90% of my "settlement" area was cloud.

This also broke my old test. I had split the polygons randomly into 70% training and 30% testing. A copy could land in the test set while its twin was in the training set. Then the model was tested on pixels it had already seen.

### A fair test this time

I wanted one test that I could use for every step. Here is how it works.

- **Whole polygons stay together.** I use 5-fold cross-validation, grouped by polygon (`StratifiedGroupKFold` in scikit-learn). All pixels of one polygon are either in training or in testing, never in both.
- **The same test pixels for every step.** I take at most 300 random pixels from each polygon, so there are 24,760 test pixels in total. A huge cloud polygon then doesn't count more than a small rice plot.
- **Three repeats.** I run the whole thing with three different random fold splits and take the average. The kappa of one step moved by at most 0.03 between repeats.

With this test, the old setup gets a kappa of **0.28**, not 0. That's not because the old model was secretly good. The old test set was 95.5% cloud, so "always cloud" looked fine on accuracy and got 0 on kappa. Here every class has a fair share of the test pixels, and the old setup at least gets some planted rice and forest right.

### Seven steps, one at a time

Each step keeps everything from the step before and adds one change.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/land-cover-kappa-steps.png" alt="Horizontal bar chart of Cohen's kappa for seven steps: old setup 0.28, clean labels 0.32, balance classes 0.58, add near-infrared 0.61, add texture 0.69, add context 0.80, mask clouds first 0.80." />
  <figcaption>Figure 1: Cohen's kappa after each step, averaged over three repeats of 5-fold cross-validation. Every step is tested on the same 24,760 pixels.</figcaption>
</figure>

#### 1 → 2: clean labels (0.28 → 0.32)

This one surprised me. I removed a 761-hectare polygon with the wrong label, and kappa went up by only 0.04.

The reason is in the next step. Even with clean labels, the classes were still very unequal. There were about 1.8 million labelled cloud pixels and about 7,000 forest pixels, roughly 260 to 1. The model still learned that "cloud" is the safe answer. It called unplanted rice fields cloud most of the time, and the F1 score for unplanted rice stayed at 0.05.

Clean labels were still necessary. They just weren't enough alone.

#### 2 → 3: balance the classes (0.32 → 0.58)

This was the biggest jump. I did two things.

First, I took at most 300 pixels from each polygon for training. A cloud polygon with a million pixels now gives the same 300 pixels as a small rice field.

Second, I used `class_weight="balanced"` in the random forest. It gives each class a weight so that rare classes count more. The formula is:

$$
w_c = \frac{n}{k \times n_c}
$$

Here $$n$$ is the number of pixels, $$k$$ is the number of classes and $$n_c$$ is the number of pixels in class $$c$$. With my 24,760 sampled pixels and 5 classes:

- Forest has 1,664 pixels: $$w = \frac{24{,}760}{5 \times 1{,}664} \approx 2.98$$
- Cloud has 6,900 pixels: $$w = \frac{24{,}760}{5 \times 6{,}900} \approx 0.72$$

So one forest pixel counts about four times as much as one cloud pixel. With balancing, the F1 score for unplanted rice went from 0.05 to 0.70.

#### 3 → 4: add near-infrared (0.58 → 0.61)

I added the NIR band, the brightness, and two indices. The first index is NDVI:

$$
\text{NDVI} = \frac{\text{NIR} - \text{Red}}{\text{NIR} + \text{Red}}
$$

With typical values from my polygons:

- Forest: NIR = 0.19 and Red = 0.06, so $$\frac{0.13}{0.25} \approx 0.53$$
- Planted rice: NIR = 0.30 and Red = 0.15, so $$\frac{0.15}{0.45} \approx 0.33$$
- Cloud: NIR = 0.55 and Red = 0.54, so $$\frac{0.01}{1.09} \approx 0.01$$

The second is NDWI, which uses green instead of red, $$\frac{\text{Green} - \text{NIR}}{\text{Green} + \text{NIR}}$$. It is high for water, and unplanted rice fields are often flooded.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/land-cover-red-nir.png" alt="Scatter plot of red against near-infrared for labelled pixels. Forest and planted rice sit high above the NDVI 0.5 and 0.2 lines. Settlement is below them. Unplanted rice and cloud overlap along one long band from middle to top right." />
  <figcaption>Figure 2: Red against near-infrared for a sample of labelled pixels. The dashed lines show NDVI of 0.5 and 0.2. Plants are easy to separate. Cloud and unplanted rice sit on the same band.</figcaption>
</figure>

I expected a big jump here, and I got only 0.03. Figure 2 shows why. NIR separates plants from everything else very well: forest and planted rice are far from the rest. But my hardest problem was unplanted rice against cloud, and both have almost no plants, so their NDVI is low. On this chart they lie on the same band. NIR did help settlement, though: its F1 went from 0.47 to 0.59.

#### 4 → 5: add texture (0.61 → 0.69)

So far, every pixel was judged only by its own values. Now I added two numbers about its close neighbours, in a 5 × 5 window (12.5 × 12.5 meters): the spread of the NIR values and the mean NDVI.

A village is a mix of roofs, shadows, trees and small gardens next to each other, so its values change more from pixel to pixel. A rice field is one crop in one state, so it is smoother. Figure 3 shows two real windows from my labelled polygons. I picked the window with the median spread of its class, so they are typical cases, not extreme ones.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/land-cover-texture.png" alt="Two 5 by 5 grids of real NIR values. The village window goes from 0.15 on the left to 0.22 on the right, with a spread of 0.021. The bare rice field window stays between 0.31 and 0.36, with a spread of 0.012. Cells are coloured by their distance from the window mean." />
  <figcaption>Figure 3: Two real 5 × 5 windows of NIR values, one from a village and one from a bare rice field. The black square is the pixel being classified. The colour shows how far each value is from the mean of its window.</figcaption>
</figure>

The spread is the standard deviation of the 25 values:

$$\text{spread} = \sqrt{\frac{1}{25}\sum_{i=1}^{25} (x_i - \bar{x})^2}$$

In the village window the mean is 0.192. The values in the bottom-left corner are up to 0.04 below it, and the values on the right are up to 0.03 above it. Only 13 of the 25 values are within 0.02 of the mean, and the spread comes out at 0.021. In the rice field, 23 of the 25 values are within 0.02 of the mean (0.337), and the spread is 0.012. The village spread is almost twice as big. The model doesn't need a big difference: it learns where the line is. With texture, the F1 score for settlement went from 0.59 to 0.71.

#### 5 → 6: add context (0.69 → 0.80)

The last big problem was still cloud against bare rice fields. Both are bright. But think about how you tell them apart with your eyes. A cloud is a big white area. A bare rice field is a small bright square with green fields all around it.

So I added the same kind of numbers for bigger windows: 15 × 15 pixels (37.5 m) and 31 × 31 pixels (77.5 m).

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/land-cover-windows.png" alt="Drawn sketch of two scenes with 5 by 5, 15 by 15 and 31 by 31 windows around a centre pixel. Left: the pixel is inside a big cloud, and all three windows are mostly cloud. Right: the pixel is in a small bare rice field; the 15 by 15 window is about the field itself, and the 31 by 31 window is mostly green fields. Median brightness for cloud: 0.42, 0.41, 0.39. For bare rice field: 0.29, 0.25, 0.22." />
  <figcaption>Figure 4: A drawn sketch of the three window sizes around a cloud pixel and a bare rice field pixel. The numbers under each sketch are real medians from my labelled pixels.</figcaption>
</figure>

Figure 4 shows the idea. Inside a cloud, a bigger window is still mostly cloud, so its mean brightness hardly changes: the median goes from 0.42 for the pixel to 0.39 for the 31 × 31 window. A bare field is different. A 15 × 15 window is about the size of one field, and a 31 × 31 window takes in the green fields around it, so the median brightness drops from 0.29 to 0.22.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/land-cover-context.png" alt="Scatter plot with the brightness of a pixel on the x-axis and the mean brightness of the 77 by 77 meter area around it on the y-axis. Cloud and unplanted rice overlap on the x-axis between 0.25 and 0.45, but on the y-axis cloud sits mostly above 0.3 and unplanted rice mostly below." />
  <figcaption>Figure 5: The brightness of a pixel alone (x-axis) doesn't separate cloud from unplanted rice. The brightness of the area around it (y-axis) does, for most pixels.</figcaption>
</figure>

Look at a brightness of 0.35 on the x-axis in Figure 5. Both classes have many pixels there. But on the y-axis, the cloud pixels have bright surroundings (above 0.3) and the rice pixels have darker surroundings (mostly 0.2 to 0.3). With context, the F1 score for unplanted rice went from 0.78 to 0.87, and for cloud from 0.81 to 0.93.

There was a price, though. When I looked at the map, it had become blurry. A 77-meter window is bigger than most rice fields, so small fields melted into big blobs. The score went up, but the map got worse for what I actually care about.

#### 6 → 7: mask clouds first (0.80 → 0.80)

In the old post I wrote "mask clouds instead of learning them". So I split the job into two models:

1. A **cloud model** answers one question: cloud or not? It uses all the features, including the 77-meter window, because clouds are big.
2. A **land model** classifies only the pixels that are not cloud, into the four land classes. It uses windows of at most 15 × 15 pixels, so it keeps the small fields sharp.

The kappa stayed the same (0.802 before, 0.805 after). But the map looked much better. Villages became thin lines along the roads again, like in the image, and fields kept their shapes. Cloud got the best F1 of any class, 0.94.

The cloud model agrees with the idea from step 6. Its two most important features are the mean brightness and the mean NDVI of the 77-meter window, at about 21% of the importance each.

### A stricter test

Leaving out one polygon at a time can still be a bit easy. Rice fields next to each other look alike, so if a field's neighbour is in the training set, the test is not fully fair. Some people in remote sensing call this spatial autocorrelation.

So I repeated the test with a harder rule. I cut the image into 1 × 1 km blocks, and all polygons in the same block go into the same fold. The kappa didn't drop: 0.69 for step 5, 0.81 for step 6 and 0.82 for step 7. That made me trust the numbers more.

### What about the object-based version?

The old post was about the object-based approach: first cut the image into segments with SLIC, then classify each segment. Its segments were only 9 pixels, which was too small. So I tried again with segments of about 400 pixels, a 50 × 50 m patch, using the same features and the same test.

It got a kappa of only **0.56**, worse than the pixel model at step 3.

The reason was simple when I counted. A segment is used for training only if at least half of it lies inside one polygon. My rice polygons are tiny. The median unplanted rice polygon is about 1,730 m², so:

$$
\frac{1{,}730 \text{ m}^2}{2.5 \text{ m} \times 2.5 \text{ m}} \approx 277 \text{ pixels}
$$

That's smaller than one segment of 400 pixels. So most rice polygons could not hold even one full segment. In the end the model had 4,360 cloud segments to learn from, but only 30 unplanted rice segments and 13 forest segments.

Smaller segments did a bit better in a quick test, but they took more than half an hour to compute. The lesson for me: the segments must be smaller than the smallest thing you labelled. And if your labels are small, a pixel model with a few window features may simply be the better choice.

### Where the final model still makes mistakes

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/land-cover-confusion.png" alt="Confusion matrix in percent of each real class. Cloud 94% correct, settlement 83%, unplanted rice 85%, planted rice 75% with 12% called unplanted rice and 11% called forest, forest 81% with 17% called planted rice." />
  <figcaption>Figure 6: Confusion matrix of the final two-model setup. Each row is a real class and adds up to 100%.</figcaption>
</figure>

The diagonal is strong now. Compare that with the single column of numbers in the old post. Three mix-ups are left:

- **Planted rice and forest.** 17% of forest pixels are called planted rice, and 11% of planted rice is called forest. Both are green, and I have only 6 forest polygons, covering 4 hectares.
- **Settlement and unplanted rice.** 12% of settlement pixels are called unplanted rice. Bare soil and some roofs have similar colours.
- **Planted and unplanted rice.** 12% of planted rice is called unplanted. Young rice plants in water look like a mix of both.

Kappa from this matrix, step by step. The model was right on 85.9% of the test pixels, so $$p_o = 0.859$$. For the chance agreement, I multiply the share of real pixels by the share of predicted pixels for each class, and add them up:

$$
p_e = 0.279 \times 0.278 + 0.109 \times 0.130 + 0.419 \times 0.396 + 0.126 \times 0.128 + 0.067 \times 0.069 \approx 0.278
$$

$$
\kappa = \frac{0.859 - 0.278}{1 - 0.278} = \frac{0.581}{0.722} \approx 0.80
$$

Kappa is not perfect either. Some remote sensing researchers argue that it is a poor summary (Pontius and Millones, 2011). That's why I also look at the F1 score of each class. It combines **precision** (when the model says forest, how often is it right?) and **recall** (of all real forest pixels, how many did it find?). For forest, averaged over the three repeats, the model called 1,702 pixels forest and 1,344 of them were really forest. There were 1,664 real forest pixels:

$$
\text{precision} = \frac{1{,}344}{1{,}702} \approx 0.79, \quad \text{recall} = \frac{1{,}344}{1{,}664} \approx 0.81
$$

$$
F_1 = \frac{2 \times 0.79 \times 0.81}{0.79 + 0.81} \approx 0.80
$$

Here are the F1 scores of the old setup and the final one side by side:

| Class | Old setup | Final |
|---|---|---|
| Cloud | 0.55 | 0.94 |
| Settlement | 0.35 | 0.76 |
| Unplanted rice | 0.07 | 0.88 |
| Planted rice | 0.67 | 0.75 |
| Forest | 0.75 | 0.80 |

### The map

Finally, I trained the two models on all 93 polygons and classified every pixel of the image. Then I smoothed the result with a 5 × 5 majority filter: each pixel takes the most common class around it. This changed 2.8% of the pixels, mostly single odd pixels inside a field.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/land-cover-image-vs-map.png" alt="Side by side: the true colour satellite image on the left and the final land cover map on the right. Large white clouds in the centre and south match the grey cloud area of the map. The dark north-east is forest. The west is a patchwork of rice fields and villages. A dashed line marks a second image strip along the east edge, which looks purple in the image; on the map it holds large purple settlement patches and a yellow band of unplanted rice." />
  <figcaption>Figure 7: The satellite image in true colour (left) and the final land cover map after the 5 × 5 majority filter (right). The dashed line marks the border of a second image strip.</figcaption>
</figure>

Most of the map agrees with the image. The big white clouds in the centre and south are grey in the map. The forest is the dark block in the north-east. The west is a patchwork of small rice fields, and the villages, the bright dotted lines in the image, are the purple strips between them.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/land-cover-area.png" alt="Horizontal bar chart of area per class in the final map: cloud 1,545 hectares (57%), settlement 229 hectares (8%), unplanted rice 234 hectares (9%), planted rice 362 hectares (13%), forest 331 hectares (12%)." />
  <figcaption>Figure 8: Area of each class in the final map. More than half of the image is under cloud.</figcaption>
</figure>

57% of the image is cloud, so only about 1,155 hectares of land are visible. Of that land, 31% is planted rice, 29% forest, 20% unplanted rice and 20% settlement.

Next to the image, three problems are easy to see:

- **Cloud edges.** Thin haze at the edge of a cloud is bright but not white. The model often calls it settlement or unplanted rice, so many clouds have a thin coloured ring around them.
- **Cloud shadows.** I never drew a polygon for shadows, so the model doesn't know they exist. Dark shadow areas end up as forest or planted rice.
- **A second image strip.** The east edge of the image, about 290 hectares (11%), comes from a second strip that was joined to the main image. You can see the straight border in Figure 7. In the clear upper part of the strip, blue and red are much brighter than just across the border, so it looks purple. Only 7 of the 93 polygons touch it, so the model has seen very little of it. Inside the strip, the map has 16% settlement and 41% forest, against 8% and 9% in the rest of the image. Some of that settlement is real, because the villages there are easy to see, but the purple patches are much bigger than the villages. In the lower part of the strip, thin haze looks pink, and the model calls it unplanted rice. That is the yellow band along the east edge of the map.

So I wouldn't use the hectare numbers for any real decision yet. They are a good first draft.

### What I would do next

- **Fix the second strip before classifying.** Match its colours to the main image, or classify it on its own with its own polygons.
- **Draw more polygons where the model is weak.** More forest, and a new class for cloud shadow. Six forest polygons is not enough.
- **Use a second image from a clearer day.** With 57% cloud, half of the area is simply not visible. Two dates would also show which fields were planted between them.
- **Check a sample in the field.** My labels come from looking at the same image the model sees. A small field check would tell me how good the labels really are.

### Final thoughts

When I wrote the old post, I blamed class imbalance, small segments and missing bands. Those were all real problems, and fixing them moved kappa from 0.28 to 0.80. But I never looked at my own labels. One polygon with the wrong class had turned most of my "settlement" area into cloud, and copies of the same polygons leaked between training and testing.

If I had to pick one habit from this, it's this: before you train anything, add up your labels. Count the polygons, add up the areas, and check them against the size of the image. It took me two minutes this time. On the first try, it would have caught the biggest problem before I trained anything.

**References**

- My earlier post: [Land Classification from Space, and Why 95% Accuracy Meant Nothing]({{ site.baseurl }}{% post_url 2022-12-26-land-classification-exploration %}).
- Achanta, R., Shaji, A., Smith, K., Lucchi, A., Fua, P., & Süsstrunk, S. (2012). [SLIC superpixels compared to state-of-the-art superpixel methods](https://doi.org/10.1109/TPAMI.2012.120). *IEEE Transactions on Pattern Analysis and Machine Intelligence*, 34(11), 2274-2282.
- Breiman, L. (2001). [Random forests](https://doi.org/10.1023/A:1010933404324). *Machine Learning*, 45(1), 5-32.
- Cohen, J. (1960). [A coefficient of agreement for nominal scales](https://doi.org/10.1177/001316446002000104). *Educational and Psychological Measurement*, 20(1), 37-46.
- McFeeters, S. K. (1996). [The use of the Normalized Difference Water Index (NDWI) in the delineation of open water features](https://doi.org/10.1080/01431169608948714). *International Journal of Remote Sensing*, 17(7), 1425-1432.
- Olofsson, P., Foody, G. M., Herold, M., Stehman, S. V., Woodcock, C. E., & Wulder, M. A. (2014). [Good practices for estimating area and assessing accuracy of land change](https://doi.org/10.1016/j.rse.2014.02.015). *Remote Sensing of Environment*, 148, 42-57.
- Pontius, R. G., & Millones, M. (2011). [Death to Kappa: birth of quantity disagreement and allocation disagreement for accuracy assessment](https://doi.org/10.1080/01431161.2011.552923). *International Journal of Remote Sensing*, 32(15), 4407-4429.
- Roberts, D. R., et al. (2017). [Cross-validation strategies for data with temporal, spatial, hierarchical, or phylogenetic structure](https://doi.org/10.1111/ecog.02881). *Ecography*, 40(8), 913-929.
- Tucker, C. J. (1979). [Red and photographic infrared linear combinations for monitoring vegetation](https://doi.org/10.1016/0034-4257%2879%2990013-0). *Remote Sensing of Environment*, 8(2), 127-150.
- scikit-learn, [StratifiedGroupKFold](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.StratifiedGroupKFold.html) and [RandomForestClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html); scikit-image, [SLIC](https://scikit-image.org/docs/stable/api/skimage.segmentation.html#skimage.segmentation.slic).
