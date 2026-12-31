---
layout: post
title:  "Can a Model Tell a Thirsty Tobacco Plant from a Healthy One?"
subtitle: "1,288 photos, 260 plants, and why the way you split your data matters more than the model"
author: audhi
categories: [ article ]
tags: [ deep learning, computer vision, python, machine learning ]
math: true
---
The idea sounded simple. Someone in the field takes a photo of a tobacco plant with a phone. A model looks at the photo and says what is wrong with the plant: is it dry, is it eaten by pests, or is it fine?

This is called **image classification**. You give the model a picture, and it gives you back one label from a fixed list. I tried to build one for a project at work, and the first version failed. So I went back to the photos and did it again, more carefully this time.

The new model is better, but it is still not ready for a real field. What I learned about testing a model was worth more to me than the model itself.

### What went wrong the first time

I took EfficientNet-B0, a model that already knows how to look at photos, and trained a small new part on 190 tobacco photos. The training accuracy was above 96%. On the validation photos it was somewhere between 39% and 66%, depending on the run.

When I read my code again line by line, I found four mistakes:

1. **Gray and color were mixed.** The training photos were loaded in gray, the validation photos in color. Yellow leaves are an important sign of drought, and the model never saw yellow.
2. **Validation ran only once.** I asked for 10 batches, but the data had only 5. TensorFlow printed a warning and skipped validation after the first epoch. My "best model" was always the model from epoch 1.
3. **My six models were one model.** I wrote `modela1 = model`, `modela2 = model` and so on. In Python that doesn't make a copy, so every new run continued from the last one.
4. **The validation photos were also in the training folder.** The model was tested on photos it had already studied.

These are easy to fix. But number 4 made me ask a bigger question: how different are these photos from each other, really?

### The photos

We used **TobSet**, a free dataset from a research group in Pakistan (Alam et al., 2022). It has about 7,000 photos of tobacco plants, taken from above in real fields. TobSet was made to help robots find weeds, so it says nothing about plant health. We had to add those labels by hand.

We labelled photos in three rounds. The first round was photos 1 to 1,000. The second was 199 photos picked from the whole dataset. In the third, a colleague labelled 100 more. Some photos were in two rounds, so in total we have **1,288 different photos** with a label.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/tobacco-samples.jpg" alt="A grid of nine photos of young tobacco plants seen from above, three per row. Top row, labelled drought: plants with pale or yellow leaves on dry soil. Middle row, labelled normal: plants with fresh green leaves. Bottom row, labelled pest or disease: plants with holes, yellow patches or damaged leaves, often with weeds around them." />
  <figcaption>Figure 1: Examples of the three categories. The soil is dry and cracked in all three groups, so the soil alone doesn't give the answer. Photos from TobSet (Alam et al., 2022).</figcaption>
</figure>

We also had labels for flood and lack of nutrients, but only a few plants had them. A model can't learn what flood damage looks like from a few plants, so I kept three categories: **drought**, **normal**, and **pest or disease**.

### 1,000 photos, 84 plants

Look at the photo numbers in this picture:

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/tobacco-same-plant.jpg" alt="Two rows of four photos. The top row shows one plant with yellow leaf edges in photos 301, 376, 474 and 561. The bottom row shows another plant, with yellow and damaged leaves in tall grass, in photos 131, 148, 162 and 177. The plant is the same in each row, only the angle and distance change a little." />
  <figcaption>Figure 2: Each row is one plant. The top plant is in photo 301 and comes back in photo 561. Photos from TobSet (Alam et al., 2022).</figcaption>
</figure>

The same plant comes back again and again, sometimes hundreds of photos later. So I wanted to know how many different plants we really had.

I used an old computer vision method called **SIFT**. It finds small points in a photo that are easy to recognise, like a crack in the soil or the tip of a leaf. If at least 12 points in two photos match, and all of them fit the same move, turn and zoom, then the two photos show the same plant. I checked the groups by eye too, and they looked right.

The answer: our 1,288 photos show only **260 plants**. In the first round it was even worse. Those 1,000 photos show **84 plants**, and one of them was photographed 60 times.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/tobacco-photos-per-plant.png" alt="Bar chart of the number of photos for each of the 84 plants, from most to fewest. The first plant has 60 photos. The ten biggest plants, in orange, have 432 of the 1,000 photos together. The last 15 plants have one photo each." />
  <figcaption>Figure 3: Photos per plant in the first 1,000 photos.</figcaption>
</figure>

I thought I had a dataset of 1,000 examples. I had 84.

### Split by plant, not by photo

To test a model, you hide some data during training and use it later as an exam. Most tutorials split the photos at random. Here, that's a problem. If photo 301 is in the training set and photo 474 is in the test set, the model has already seen the answer. It only needs to remember the plant.

The fix is to split by **plant**. All photos of one plant go to the same side.

I trained the same model on the same photos and changed only the split:

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/tobacco-split.png" alt="Horizontal bar chart of accuracy in cross-validation. Split random photos: 86 percent. Split whole plants: 72 percent. Split whole plants, each plant counts once: 64 percent." />
  <figcaption>Figure 4: One model, one set of photos, three ways to measure it.</figcaption>
</figure>

With a random split I could write "86% accuracy" in a report and everybody would be happy. With whole plants it drops to 72%. And 72% is still too kind, because a plant with 60 photos counts 60 times. When every plant counts once, the score is **64%**.

That last number is the one I trust. It answers the question we care about: what happens when the model meets a plant it has never seen?

In scikit-learn, the change is one line:

```python
from sklearn.model_selection import StratifiedGroupKFold

cv = StratifiedGroupKFold(n_splits=5, shuffle=True, random_state=0)
for train, test in cv.split(X, y, groups=plant_id):   # a plant is never on both sides
    ...
```

### The plan

Before training anything, I wrote down some rules:

- **Lock the exam away.** All plants that my colleague labelled are the final test. I use them once, at the very end.
- **Compare models only on the other plants**, with 5-fold cross-validation: train on four parts, test on the fifth, and repeat until every part was tested. I did this with 5 different random splits and took the average.
- **One plant, one vote.** If a plant has many photos, I average the answers.
- **One problem per plant.** Plants with drought *and* pests stay out of the training. I look at them separately.

After this I had 192 plants to work with: 60 drought, 67 normal and 65 pest or disease.

### The model

192 plants are far too few to teach a model to see. So I used **transfer learning**: take a model that already learned from millions of photos, keep it as it is, and train only one small layer on top.

I tried two of these models. One is EfficientNet-B0 again (Tan & Le, 2019). The other is **DINOv2** (Oquab et al., 2023), a newer model from Meta that learned from 142 million images without any labels.

I also changed what the model looks at. In many photos the plant is small and most of the picture is soil and grass. TobSet comes with a box around each plant, so I cut out the plant and gave the model a closer look.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/tobacco-transfer-learning.png" alt="Diagram with four boxes connected by arrows. A plant crop of 448 by 448 by 3 goes into DINOv2, which is frozen, with 22,056,576 numbers that are not trained. Its output goes into a new softmax layer with 2,307 numbers that are trained. The last box is the answer, three chances." />
  <figcaption>Figure 5: The big model stays frozen. Only the small layer at the end learns from our plants.</figcaption>
</figure>

DINOv2 turns each photo into 768 numbers. The new layer connects them to three categories, plus one extra number for each category:

$$
768 \times 3 + 3 = 2{,}307
$$

So we train 2,307 numbers and leave the other 22 million alone. This takes seconds, not hours.

The layer gives three scores, and **softmax** turns them into chances that add up to 1:

$$
p_i = \frac{e^{z_i}}{e^{z_1} + e^{z_2} + e^{z_3}}
$$

Say the scores for a photo are drought = 2.0, normal = 0.5 and pest = −1.0:

$$
e^{2.0} = 7.389 \qquad e^{0.5} = 1.649 \qquad e^{-1.0} = 0.368 \qquad \text{sum} = 9.406
$$

$$
p_{\text{drought}} = \frac{7.389}{9.406} = 0.786 \qquad p_{\text{normal}} = \frac{1.649}{9.406} = 0.175 \qquad p_{\text{pest}} = \frac{0.368}{9.406} = 0.039
$$

The model says "drought, 79% sure".

### The results

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/tobacco-accuracy.png" alt="Horizontal bar chart of accuracy on plants the model did not see. Always guess the biggest class: 35 percent. Colors only: 41 percent. EfficientNet-B0 on the whole photo: 55 percent. DINOv2 on the whole photo: 60 percent. DINOv2 on the plant crop: 64 percent. DINOv2 on crop plus whole photo: 63 percent." />
  <figcaption>Figure 6: Accuracy on plants the model did not see. Average of 5 rounds of 5-fold cross-validation on 192 plants.</figcaption>
</figure>

If you always say "normal", the biggest group, you are right $$67 / 192 = 35\%$$ of the time. Every model has to beat that.

I expected color to do most of the work, because dry leaves turn yellow. But a model that sees only the colors of the plant gets 41%, not much better than guessing. Pests and disease can make leaves yellow too.

DINOv2 was better than EfficientNet, and the crop helped a little more. Between the crop (64%) and the crop plus the whole photo (63%) there is no real difference, because the score moves by about 2 points when I change the random split.

### Where it makes mistakes

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/tobacco-confusion.png" alt="Three by three table of our label against the model's answer. Drought plants: 67 percent called drought, 13 percent normal, 20 percent pest. Normal plants: 18 percent drought, 64 percent normal, 18 percent pest. Pest or disease plants: 18 percent drought, 21 percent normal, 61 percent pest." />
  <figcaption>Figure 7: Each row is one of our labels, and shows what the model said about those plants.</figcaption>
</figure>

No category is easy, and none is hopeless. The mistake that worries me most is in the bottom row: 21% of the plants with pests or disease were called normal. A farmer would walk past those plants.

Then I looked at the plants where the model was very sure and still wrong:

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/tobacco-mistakes.jpg" alt="Six photos with our label and the model's answer. Two tiny plants on bare soil: label drought, model pest. A large green plant: label pest, model normal. A yellow plant with a badly eaten plant in the middle: label drought, model pest. A green plant with a few spots: label pest, model normal. A small plant: label normal, model pest. A green plant with one yellow leaf: label normal, model drought." />
  <figcaption>Figure 8: Six mistakes where the model was very sure. Photos from TobSet (Alam et al., 2022).</figcaption>
</figure>

I'm not sure the model is the one who is wrong in all of these. The top right plant is labelled drought, but the leaves in the middle are clearly eaten. The bottom right plant is labelled normal, and one of its leaves is turning yellow. I would have a hard time with some of these too.

People don't always agree either. My colleague and I both gave one of the three labels to 13 of the same plants, and we agreed on 11.

### Does it know when it's not sure?

The model gives a chance with every answer, so we can let it stay silent when it's unsure and send those plants to a person.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/tobacco-confidence.png" alt="Line chart. When the model answers only the 25 percent of plants it is most sure about, 77 percent are correct. At 50 percent of plants, 73 percent are correct. When it answers all plants, 64 percent are correct. A dashed line at 35 percent shows always guessing the biggest class." />
  <figcaption>Figure 9: Accuracy when the model answers only the plants it is most sure about.</figcaption>
</figure>

It helps, but not a lot. If the model answers only the half it is most sure about, it is right 73% of the time. Even in the surest quarter, about one answer in four is wrong.

### The final exam

At this point I stopped changing things. I trained the best model on all 192 plants and opened the locked box: 38 plants, labelled by another person, never used before.

It got **21 out of 38 right, or 55%**.

That's lower than 64%, and I was a bit disappointed. But 38 plants is a small exam. The 95% interval goes from 39% to 71%, so 64% fits inside it. So does 42%, which is what you get here by always saying "pest". With an exam this small, I can't promise much more than "probably better than guessing".

I could change some settings and try again until the number looks nicer. But then it's not an exam anymore.

One result made me happier. There were 16 plants with drought *and* pests, and the model never saw them in training. For 14 of them it named one of the two real problems. It called only 2 of them normal.

### What I learned

1. **Count your real examples.** Not files, not rows, but the things you want to learn about. For me that was plants.
2. **Split and score by that same thing.** Doing this by plant changed my score by 22 points. Changing the model from EfficientNet to DINOv2 changed it by 5.
3. **Start with simple baselines.** "Always say normal" and "only look at colors" took a few minutes, and they told me what 64% is worth.
4. **Use the final test once.** It hurts a little, but then you can believe the number.
5. **Read the warnings.** The first version told me that validation was not running. I didn't look.

### What I would do next

I wouldn't start with a bigger model. I would start with a walk in the field.

More photos of the same 260 plants won't help much. One photo each of 1,000 different plants would. I would also ask two people to label every plant, and let a plant have more than one problem (this is called **multi-label classification**), because that's how real plants are.

So, can a model tell a thirsty tobacco plant from a healthy one? Sometimes. It does it better than guessing, and not well enough to trust alone. The first time, I couldn't even have told you that much.

**References**

- Alam, M. S., Alam, M., Tufail, M., Khan, M. U., Güneş, A., Salah, B., Nasir, F. E., Saleem, W., & Khan, M. T. (2022). [TobSet: A new tobacco crop and weeds image dataset and its utilization for vision-based spraying by agricultural robots](https://doi.org/10.3390/app12031308). *Applied Sciences*, 12(3), 1308.
- Lowe, D. G. (2004). [Distinctive image features from scale-invariant keypoints](https://doi.org/10.1023/B:VISI.0000029664.99615.94). *International Journal of Computer Vision*, 60, 91–110.
- Oquab, M., et al. (2023). [DINOv2: Learning robust visual features without supervision](https://arxiv.org/abs/2304.07193). *arXiv:2304.07193*.
- Tan, M., & Le, Q. V. (2019). [EfficientNet: Rethinking model scaling for convolutional neural networks](https://arxiv.org/abs/1905.11946). *ICML 2019*.
- scikit-learn, [StratifiedGroupKFold](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.StratifiedGroupKFold.html).
