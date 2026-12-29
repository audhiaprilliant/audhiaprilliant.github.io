---
layout: post
title:  "Can a Model Tell a Thirsty Tobacco Plant from a Healthy One?"
subtitle: "Transfer learning with EfficientNet-B0, 190 photos, and four bugs that hid in plain sight"
author: audhi
categories: [ article ]
tags: [ deep learning, computer vision, python, machine learning ]
math: true
---
The idea sounded simple. Someone in the field takes a photo of a tobacco plant with a phone. A model looks at the photo and says what is wrong with the plant: is it dry, is it eaten by pests, or is it fine?

This is called **image classification**. You give the model a picture, and it gives you back one label from a fixed list. I tried to build one for a project at work. The final model was not good enough to use, but I learned a lot from it, mostly from my mistakes. This post is about both.

### The photos

We didn't take the photos ourselves. We used **TobSet**, a free dataset from a research group in Pakistan (Alam et al., 2022). It has about 7,000 photos of tobacco plants, taken from above in real fields, at 640 × 480 pixels.

TobSet was made for a different job (helping robots find weeds), so the photos had no labels about plant health. We had to add them by hand. We looked at 1,000 photos and gave each one a category:

| Category | Photos |
|---|---|
| Drought (*kekeringan*) | 471 |
| Pest or disease (*hama* / OPT) | 304 |
| Normal | 195 |
| Flood (*kebanjiran*) | 19 |
| Lack of nutrients (*kurang unsur hara*) | 11 |

You can already see a problem. Flood and nutrient problems had almost no examples. A model can't learn what flood damage looks like from 19 photos.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/tobacco-samples.jpg" alt="A grid of nine photos of young tobacco plants seen from above, three per row. Top row, labelled drought: plants with pale or yellow leaves on dry, cracked soil. Middle row, labelled normal: plants with fresh green leaves. Bottom row, labelled pest or disease: plants with holes, yellow patches or damaged leaves, often with weeds around them." />
  <figcaption>Figure 1: Examples of the three categories we kept. The soil is cracked in many photos from all three groups, which makes the job harder. Photos from TobSet (Alam et al., 2022).</figcaption>
</figure>

### Many photos were almost the same

Then we found a bigger problem. The photos were taken while walking along the rows of plants, so many photos in a row show the same plant from almost the same spot.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/tobacco-near-duplicates.jpg" alt="Three photos side by side, labelled photo 10, photo 11 and photo 12. All three show the same tobacco plant on cracked soil from almost the same angle. They are nearly impossible to tell apart." />
  <figcaption>Figure 2: Three photos in a row from the dataset. For a model, this is one example, not three. Photos from TobSet (Alam et al., 2022).</figcaption>
</figure>

Why does this matter? If photo 10 is in the training set and photo 11 is in the test set, the model doesn't need to learn anything. It only needs to remember. The test score then looks great, but it means nothing.

After we removed photos that were almost the same, only **199 different photos** were left. We dropped the nutrient group (only a handful of photos were left) and kept three categories: **drought (63), normal (57) and pest or disease (70)**. That's 190 photos in total. It's very small for deep learning.

We also saw that the categories were not clean. In 29 of the 199 photos (15%), the plant had two problems at the same time, most often drought *and* pests. But the model must pick one label. That's a hard rule for a messy world.

### How a computer "sees" a photo

For a computer, a photo is just a big table of numbers. Each pixel has three numbers, for red, green and blue, from 0 to 255. Before the model sees a photo, we make it smaller, to 224 × 224 pixels. So one photo becomes:

$$
224 \times 224 \times 3 = 150{,}528 \text{ numbers}
$$

The model has to turn these 150,528 numbers into one answer: drought, normal, or pest.

### Transfer learning: don't start from zero

Training a model to see from zero needs millions of photos. We had 190. So I used **transfer learning**: take a model that already learned to see from a huge dataset, and only teach it the last step.

I used **EfficientNet-B0** (Tan & Le, 2019). It was trained on ImageNet, a dataset of over a million photos of dogs, cars, food, plants and many other things. It already knows how to find edges, colors, textures and leaf shapes. I "froze" all of that knowledge and added a small new part at the end, called the **head**, to learn our three categories.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/tobacco-transfer-learning.png" alt="Diagram with four boxes connected by arrows. A photo of 224 by 224 by 3 goes into EfficientNet-B0, which was learned on ImageNet and is frozen, with 4,049,571 numbers that are not trained. Its output goes into a new head, a pooling and dense layer with 6,403 numbers that are trained. The head gives 3 scores through a softmax." />
  <figcaption>Figure 3: Transfer learning. The big pretrained part stays the same. Only the small head at the end learns from our photos.</figcaption>
</figure>

```python
from tensorflow.keras import layers, Model
from tensorflow.keras.applications.efficientnet import EfficientNetB0

base = EfficientNetB0(weights="imagenet", include_top=False, input_shape=(224, 224, 3))
for layer in base.layers:
    layer.trainable = False          # keep what it learned on ImageNet

x = layers.GlobalAveragePooling2D()(base.output)   # 1,280 numbers per photo
x = layers.BatchNormalization()(x)
x = layers.Dropout(0.2)(x)
out = layers.Dense(3, activation="softmax")(x)      # drought, normal, pest
model = Model(base.input, out)
```

How much is the model actually learning? The last layer connects 1,280 inputs to 3 outputs, plus one extra number (a bias) for each output:

$$
1{,}280 \times 3 + 3 = 3{,}843
$$

The batch normalization layer learns two numbers for each of the 1,280 inputs:

$$
1{,}280 \times 2 = 2{,}560
$$

So the model learns $$3{,}843 + 2{,}560 = 6{,}403$$ numbers. The whole model has 4,058,534 numbers, so we train only

$$
\frac{6{,}403}{4{,}058{,}534} \approx 0.16\%
$$

of it. That's why transfer learning can work with small data.

### From scores to an answer: softmax

The last layer gives three raw scores, one per category. **Softmax** turns them into probabilities that add up to 1:

$$
p_i = \frac{e^{z_i}}{e^{z_1} + e^{z_2} + e^{z_3}}
$$

Say the scores for one photo are drought = 2.0, normal = 0.5, pest = −1.0:

$$
e^{2.0} = 7.389 \qquad e^{0.5} = 1.649 \qquad e^{-1.0} = 0.368 \qquad \text{sum} = 9.406
$$

$$
p_{\text{drought}} = \frac{7.389}{9.406} = 0.786 \qquad p_{\text{normal}} = \frac{1.649}{9.406} = 0.175 \qquad p_{\text{pest}} = \frac{0.368}{9.406} = 0.039
$$

So the model says "drought, 79% sure".

### How the model learns: the loss

During training, the model compares its answer with the true label. The usual measure is **cross-entropy loss**: take the probability given to the *correct* category and compute $$-\ln(p)$$.

If the photo really is drought:

$$
-\ln(0.786) = 0.241
$$

A small loss. If the photo was actually normal:

$$
-\ln(0.175) = 1.743
$$

A much bigger loss. The model changes its 6,403 numbers a little bit after every batch of photos, to make this loss smaller.

### Small imbalance, small weights

The three groups were not the same size, so I also computed **class weights**. The idea: mistakes on a small group should count a bit more. The "balanced" formula is

$$
w_c = \frac{\text{total photos}}{\text{number of classes} \times \text{photos in class } c}
$$

$$
w_{\text{drought}} = \frac{190}{3 \times 63} = 1.005 \qquad w_{\text{normal}} = \frac{190}{3 \times 57} = 1.111 \qquad w_{\text{pest}} = \frac{190}{3 \times 70} = 0.905
$$

With 190 photos the weights are all close to 1, so they don't change much here. With the original 1,000 photos (471 drought and 11 nutrient), they would matter a lot more.

### The plan: six models

I wanted to compare three **optimizers** (Adam, SGD and RMSprop, three ways of updating the numbers) with two **learning rates** (0.01 and 0.001, how big each update step is). That makes six models, each trained for 60 epochs (one epoch = the model sees every training photo once).

The training accuracy looked great. After 60 epochs, every run was between 96% and 99%. But the accuracy on the validation photos, the ones that are supposed to show how the model does on new data, was between **39% and 66%**. A huge gap.

My first thought was **overfitting**: the model remembers the training photos instead of learning general rules. That was part of it. But when I read the notebook again line by line, I found four bugs.

### Four bugs

**1. Training photos were gray, validation photos were in color.** The training data loader had `color_mode = 'grayscale'` and the validation loader had `color_mode = 'rgb'`. So the model learned on black-and-white photos and was then tested on color photos. For drought, color is the most important clue (yellow versus green leaves), and the model never saw it during training. Keras didn't stop with an error. The one gray channel was simply stretched over the three color channels.

**2. Validation only ran once.** I set `validation_steps = 10`. But the validation loader only had

$$
\left\lceil \frac{131}{32} \right\rceil = \lceil 4.09 \rceil = 5 \text{ batches}
$$

After the first epoch it ran out of data. TensorFlow printed a warning, and then it skipped validation for the other 59 epochs. My "save the best model" setting depends on the validation score, so every "best model" I saved was really the **model after epoch 1**.

**3. The six models were one model.** I wrote `modela1 = model`, `modela2 = model`, and so on. In Python, this doesn't make a copy. All six names point to the same model. So each "new" run started where the last run stopped. You can see it in the log: the second run starts with 95% training accuracy in its first epoch. Also, all six `compile()` calls ran before any training, so every run actually used the last optimizer I set (RMSprop with 0.001). My comparison of six settings was really one long training run.

**4. The test set was the validation set, and both were inside the training set.** The test folder was the same folder as the validation folder. And the training folder had all 190 photos, so every validation photo was also a training photo. Normally this would make the scores look *too good*. Here, bug 1 hid it, because the validation photos were in color.

### A cleaner test

To see how much the bugs mattered, I ran a simpler and cleaner test. I used the same frozen EfficientNet-B0, and I used **5-fold cross-validation**: split the 190 photos into 5 parts, train on 4 parts, test on the 1 part the model has never seen, and repeat so every part is tested once. Then I tried three color setups.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/tobacco-accuracy.png" alt="Horizontal bar chart of accuracy on unseen images. Always guessing the biggest class: 37 percent. Train in gray and test in color: 48 percent. Gray for both: 51 percent. Color for both: 58 percent." />
  <figcaption>Figure 4: Accuracy on photos the model did not see, with 5-fold cross-validation on the 190 photos (average of 5 random splits).</figcaption>
</figure>

The first bar is the baseline. If the model always says "pest", the biggest group, it is right $$70 / 190 = 37\%$$ of the time. Any real model must beat that.

The gray-then-color setup from my notebook reached 48%. Using color for both training and testing reached **58%**. That's better, but still wrong more than 4 times out of 10. And for the leakage bug: when I tested on photos that were also in the training set, the accuracy was 100%. That number looks amazing and means nothing.

So fixing the bugs helped, but it didn't save the project. The real limit was the data: 190 photos, cracked soil in every group, and plants with two problems that had to wear one label.

### What I learned

1. **Look at your data before you train.** The near-duplicates and the two-problem plants were both visible just by scrolling through the photos.
2. **Read the warnings.** "Your input ran out of data" was printed in my log. I didn't read it, and it broke my model selection.
3. **Use the same preprocessing everywhere.** Training, validation, testing and real use must see the photos in the same way: same size, same colors.
4. **`b = a` is not a copy.** To train a new model, build it again (or use `tf.keras.models.clone_model`).
5. **Always compare with a simple baseline.** 58% sounds OK until you know that guessing gives 37%.
6. **Transfer learning is not magic.** It lowers the number of photos you need, but 190 photos of messy field conditions are still not enough.

### Final thoughts

If I did this again, I would spend most of the time on the data, not the model: more photos of different plants, clear rules for labelling, and maybe allowing more than one label per photo (this is called **multi-label classification**). A colleague had already labelled 100 new photos for a final check, and even there, 8 photos got two labels like "drought and disease". The data was telling us that one label per photo was the wrong question.

This classifier didn't work well. But now I know exactly why, and the next one will start from the photos, not from the code.

**References**

- Alam, M. S., Alam, M., Tufail, M., Khan, M. U., Güneş, A., Salah, B., Nasir, F. E., Saleem, W., & Khan, M. T. (2022). [TobSet: A new tobacco crop and weeds image dataset and its utilization for vision-based spraying by agricultural robots](https://doi.org/10.3390/app12031308). *Applied Sciences*, 12(3), 1308.
- Tan, M., & Le, Q. V. (2019). [EfficientNet: Rethinking model scaling for convolutional neural networks](https://arxiv.org/abs/1905.11946). *ICML 2019*.
- Keras, [Transfer learning and fine-tuning](https://keras.io/guides/transfer_learning/).
- Keras, [EfficientNet B0 to B7](https://keras.io/api/applications/efficientnet/).
- scikit-learn, [compute_class_weight](https://scikit-learn.org/stable/modules/generated/sklearn.utils.class_weight.compute_class_weight.html).
