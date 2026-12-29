---
layout: post
title:  "Land Classification from Space, and Why 95% Accuracy Meant Nothing"
subtitle: "Rice fields, forest, villages and clouds in a satellite image, sorted with Python and a random forest"
author: audhi
categories: [ article ]
tags: [ remote sensing, gis, machine learning, python ]
math: true
---
From space, a farming area in Java looks like a patchwork. Bright green squares are rice fields with young plants. Brown squares are fields that are not planted yet. There are dark green patches of forest, grey and red dots of villages, and very often, white clouds.

A human can tell these apart in a second. I wanted to see if a computer could do it too. This is called **land classification** (or land cover classification): you give every part of a satellite image a label, like "forest" or "rice field".

This post is about an exploration I did for a pilot project at work. Spoiler: my first model got **95.5% accuracy** and was completely useless. I think the reason is the most useful part of this post, so I'll show it with real numbers.

### The data

I had one high-resolution satellite image of a farming area. It is 2,099 × 2,075 pixels, so about 4.4 million pixels, and each pixel has three numbers, one for each color band.

The computer needs examples to learn from. So I drew **104 polygons** by hand in QGIS (with the Semi-Automatic Classification Plugin) and gave each one a label:

| Class | Indonesian name | Polygons |
|---|---|---|
| Unplanted rice field | sawah belum tertanam | 45 |
| Cloud | awan | 29 |
| Settlement | pemukiman | 12 |
| Planted rice field | sawah tertanam | 12 |
| Forest | hutan | 6 |

Then I split the polygons: 70% for training (73 polygons) and 30% for testing (31 polygons). I split by **polygon**, not by pixel. Two pixels next to each other are almost the same, so if one is in training and its neighbour is in testing, the test becomes too easy and the score lies.

### Two ways to look at an image

There are two common ways to do this.

**Pixel-based.** Every pixel is classified alone, using only its own three color values. This is simple, but it is noisy. One dark pixel in the middle of a rice field can be labelled as forest, and the map ends up looking like salt and pepper.

**Object-based** (people call it GEOBIA). First, you group neighbouring pixels that look similar into small areas called **segments**. Then you classify each segment as one object. This is closer to how we see: we see "a field", not 10,000 green dots.

I tried both. The pixel-based notebook never got to the end (more on that later), so most of this post is about the object-based version. I followed a very clear two-part tutorial from opensourceoptions.com.

### Step 1: cut the image into segments

I used an algorithm called **SLIC** (Achanta et al., 2012). It works a bit like placing seeds on a grid and growing each seed into a small area of pixels with similar colors. You tell it how many segments you want.

Here is the first mistake. I asked for 500,000 segments. Let's check what that means:

$$
\frac{4{,}355{,}425 \text{ pixels}}{482{,}602 \text{ segments}} \approx 9 \text{ pixels per segment}
$$

Nine pixels is a tiny 3 × 3 square. That is barely bigger than one pixel, so I lost most of the benefit of the object-based idea. I didn't notice this until later. Figure 1 shows the difference on a toy image I made for this post (I don't share the real image here).

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/land-segmentation-toy.png" alt="Three panels of a simulated farming landscape with rice field plots, a dark green forest, a village and a white cloud. The middle panel zooms into a corner and shows a dense mesh of tiny segments of about 10 pixels each. The right panel shows the same corner with much bigger segments of about 550 pixels that follow the field and forest edges." />
  <figcaption>Figure 1: A simulated image, segmented in two ways. With tiny segments (middle), each "object" is almost a single pixel. With bigger segments (right), they follow the real shapes: one field, one part of the forest.</figcaption>
</figure>

### Step 2: describe each segment with numbers

A model can't read a segment directly. It needs numbers. For each of the three bands, I calculated six statistics of the pixels inside the segment: minimum, maximum, mean, variance, skewness and kurtosis. Three bands times six statistics gives **18 numbers per segment**.

Here is a small example. Say a segment has five pixels, and their values in one band are:

$$
0.20, \quad 0.22, \quad 0.21, \quad 0.25, \quad 0.22
$$

- Minimum = 0.20 and maximum = 0.25
- Mean = $$\frac{0.20 + 0.22 + 0.21 + 0.25 + 0.22}{5} = \frac{1.10}{5} = 0.22$$
- Variance (how spread out the values are). The differences from the mean are −0.02, 0, −0.01, 0.03 and 0. Square them, add them up, and divide by 5 − 1 = 4:

$$
\frac{0.0004 + 0 + 0.0001 + 0.0009 + 0}{4} = \frac{0.0014}{4} = 0.00035
$$

A forest segment usually has a low mean (dark) and some variance (tree crowns and shadows). A cloud has a very high mean (bright). A rice field with young plants is smooth, so its variance is low. That's the idea: these numbers are a short "fingerprint" of each segment.

### Step 3: train a random forest

The model was a **random forest** (Breiman, 2001). It is a group of many decision trees. Each tree is trained on a slightly different random sample of the data, and each tree gives its own answer. The final answer is a vote.

For example, with 100 trees, one segment might get:

| Class | Votes |
|---|---|
| Cloud | 62 |
| Settlement | 25 |
| Unplanted rice field | 13 |

The forest says "cloud", with $$\frac{62}{100} = 62\%$$ of the votes. One tree can make silly mistakes, but the mistakes of many different trees tend to cancel out. That's why random forests are a popular first choice for this kind of work.

### The result: 95.5% accuracy

I tested the model on the test polygons and counted the pixels. Here is the result as a **confusion matrix**. Each row is the real class, and each column is what the model predicted:

| Real class | Predicted cloud | Predicted anything else |
|---|---|---|
| Cloud | 1,186,223 | 0 |
| Settlement | 48,568 | 0 |
| Unplanted rice field | 4,538 | 0 |
| Planted rice field | 1,693 | 0 |
| Forest | 1,235 | 0 |

Look at the right column. It is all zeros. **The model predicted "cloud" for every single pixel.**

And still, the accuracy looks great:

$$
\text{Accuracy} = \frac{\text{correct}}{\text{total}} = \frac{1{,}186{,}223}{1{,}242{,}257} \approx 95.5\%
$$

This happens because 95.5% of the test pixels really were cloud. A "model" that only says "cloud" gets the same score without looking at the image at all.

### A better number: Cohen's kappa

**Cohen's kappa** (Cohen, 1960) fixes this. It asks: how much better is the model than lucky guessing?

$$
\kappa = \frac{p_o - p_e}{1 - p_e}
$$

- $$p_o$$ is the accuracy we observed: 0.955.
- $$p_e$$ is the accuracy you would get by chance. For each class, multiply the share of real pixels by the share of predicted pixels, then add them up.

Here the model predicted cloud 100% of the time, and 95.5% of the real pixels are cloud. All other classes have 0% predicted, so they add nothing:

$$
p_e = 0.955 \times 1.00 + 0.039 \times 0 + \dots = 0.955
$$

$$
\kappa = \frac{0.955 - 0.955}{1 - 0.955} = 0
$$

A kappa of **0** means "no better than chance". A kappa of 1 means perfect agreement. So the honest summary of my first model is not "95.5%" but "0". I now look at kappa, and at the result for each class, before I look at accuracy.

### Why did it fail?

I see four reasons.

**1. Too much cloud.** This is the main one. Look at the training segments per class:

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/land-class-imbalance.png" alt="Horizontal bar chart of training segments per class: cloud 195,722 (94.6%), settlement 6,509 (3.1%), planted rice field 2,054 (1.0%), unplanted rice field 1,872 (0.9%), forest 718 (0.3%)." />
  <figcaption>Figure 2: Training segments per class. Almost 95% of the examples were cloud, so the easiest way for the model to be "right" was to always say cloud.</figcaption>
</figure>

The cloud polygons were big, so they produced many more segments than the small field and forest polygons. The model saw 195,722 cloud examples and only 718 forest examples. That's about 270 cloud examples for every forest example. This is called **class imbalance**.

**2. The segments were too small.** With 9 pixels each, the six statistics don't say much. The variance of 9 pixels is very noisy, and a 3 × 3 square doesn't show the shape or texture of a field.

**3. Only three bands.** With only the visible colors, a young rice field and a forest can look quite similar. Many land studies use the near-infrared band, because healthy plants reflect a lot of it.

**4. I copied tutorial code without checking it.** In the pixel-based notebook, I copied a line from a tutorial that used a different satellite. That line expects a special cloud-mask band in the third position. My image doesn't have one, so the line quietly removed my third color band. No error, no warning. It only showed up later, when the code was read line by line.

### What I would do next

If I continue this exploration, this is my list:

- **Balance the classes.** Take the same number of examples from each class, or use `class_weight="balanced"` in scikit-learn, so rare classes count more.
- **Mask clouds instead of learning them.** Clouds are not land. It is simpler to remove them first and classify only the clear parts.
- **Use bigger segments.** For example, 5,000 segments would give about 870 pixels per segment ($$4{,}355{,}425 / 5{,}000$$). I would try a few sizes and look at the result on the map.
- **Add a vegetation index if the image has a near-infrared band.** The most common one is NDVI:

$$
\text{NDVI} = \frac{\text{NIR} - \text{Red}}{\text{NIR} + \text{Red}}
$$

With some typical example values: a planted rice field with NIR = 0.45 and Red = 0.08 gives $$\frac{0.37}{0.53} \approx 0.70$$. A village with NIR = 0.25 and Red = 0.20 gives $$\frac{0.05}{0.45} \approx 0.11$$. One number already separates green plants from roofs very well.

- **Report kappa and per-class results**, not only accuracy.

### Final thoughts

This exploration didn't give me a good land map. It gave me something more useful: a clear picture of how a model can look perfect and know nothing. The 95.5% was real. It just answered the wrong question.

If you try land classification yourself, my advice is simple. Count your training examples per class before you train. Check how many pixels go into each segment. And when the accuracy looks too good, look at the confusion matrix. Mine was one column of numbers and a lot of zeros.

**References**

- opensourceoptions.com, [Python: Geographic Object-Based Image Analysis (GeOBIA), Part 1: Image Segmentation](https://opensourceoptions.com/blog/python-geographic-object-based-image-analysis-geobia/) and [Part 2: Image Classification](https://opensourceoptions.com/blog/python-geographic-object-based-image-analysis-geobia-part-2-image-classification/) (the tutorial I followed).
- Achanta, R., Shaji, A., Smith, K., Lucchi, A., Fua, P., & Süsstrunk, S. (2012). [SLIC superpixels compared to state-of-the-art superpixel methods](https://doi.org/10.1109/TPAMI.2012.120). *IEEE Transactions on Pattern Analysis and Machine Intelligence*, 34(11), 2274-2282.
- Breiman, L. (2001). [Random forests](https://doi.org/10.1023/A:1010933404324). *Machine Learning*, 45(1), 5-32.
- Cohen, J. (1960). [A coefficient of agreement for nominal scales](https://doi.org/10.1177/001316446002000104). *Educational and Psychological Measurement*, 20(1), 37-46.
- QGIS, [Semi-Automatic Classification Plugin](https://plugins.qgis.org/plugins/SemiAutomaticClassificationPlugin/).
- scikit-learn, [RandomForestClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html), and scikit-image, [segmentation module](https://scikit-image.org/docs/stable/api/skimage.segmentation.html).
