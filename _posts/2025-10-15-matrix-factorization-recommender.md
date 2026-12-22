---
layout: post
title:  "Matrix Factorization for Recommender Systems, Explained Simply"
subtitle: "How Netflix-style apps guess what you will like, with a tiny example you can follow by hand"
author: audhi
categories: [ article ]
tags: [ machine learning, python, recommender system ]
math: true
---
You finish a movie, and the app already shows you five more. Sometimes the guesses are strangely good. How does it know?

There are many ways to build a recommender system. One of the most famous is **matrix factorization**. It became popular during the Netflix Prize (2006 to 2009), a competition where Netflix offered one million dollars to anyone who could make its recommendations 10% better. Matrix factorization was a big part of the winning solution.

The name sounds heavy, but the idea is simple. In this post I use a tiny example with four friends and five movies. You can follow every number with a calculator.

### The problem: a table with holes

Andi, Budi, Citra and Dewi rate movies from 1 to 5. Nobody has watched everything, so some cells are empty.

| | John Wick | Mad Max | Top Gun | The Notebook | La La Land |
|---|---|---|---|---|---|
| **Andi** | 5 | 5 | ? | 1 | 2 |
| **Budi** | 4 | ? | 5 | 1 | ? |
| **Citra** | 1 | 2 | 1 | 5 | ? |
| **Dewi** | ? | 2 | 1 | 4 | 5 |

The job of a recommender system is to fill in the question marks. If we can guess that Andi would give Top Gun a 5, we should recommend it to him.

You can probably guess some answers already. Andi and Budi like action movies. Citra and Dewi like romance. So Andi will probably like Top Gun, and Budi will probably not enjoy La La Land very much.

Your brain just did something clever: it found a hidden pattern ("action people" and "romance people") and used it to fill the holes. Matrix factorization does the same thing, but with numbers.

In a real app the table is huge and mostly empty. The Netflix Prize data had about 100 million ratings, but that was still only around 1% of all the possible user and movie pairs.

### The idea: describe everyone with a few numbers

Imagine that every movie can be described by two hidden numbers:

- **f1**: how much action it has
- **f2**: how much romance it has

And every person can be described by two numbers too:

- **f1**: how much they like action
- **f2**: how much they like romance

These hidden numbers are called **latent factors** ("latent" just means hidden). To guess a rating, we multiply the matching numbers and add them up. In math this is called a **dot product**:

$$
\hat{r}_{ui} = p_u \cdot q_i = p_{u1}\,q_{i1} + p_{u2}\,q_{i2}
$$

Here $$p_u$$ is the taste of user $$u$$, $$q_i$$ is the features of movie $$i$$, and $$\hat{r}_{ui}$$ (read "r hat") is the predicted rating.

The nice part is that **we don't choose these numbers ourselves**. We don't tell the computer "John Wick is an action movie". The computer learns the numbers from the ratings. After training on our small table, this is what it found:

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/mf-matrix-split.png" alt="The 4 by 5 ratings table with five missing cells marked in orange, shown as approximately equal to a 4 by 2 table of user tastes times a 2 by 5 table of movie features. User tastes: Andi 2.22 and 0.73, Budi 1.98 and 0.66, Citra -0.07 and 2.06, Dewi 0.02 and 1.87. Movie features: John Wick 1.83 and 0.55, Mad Max 1.71 and 1.00, Top Gun 2.04 and 0.54, The Notebook -0.21 and 2.10, La La Land 0.09 and 2.42." />
  <figcaption>Figure 1: The big ratings table is split ("factorized") into two small tables: one row of tastes per user and one column of features per movie. The orange cells are the ratings we want to predict.</figcaption>
</figure>

This is where the name comes from. In school, you factorize 12 into 3 × 4. Here we factorize a 4 × 5 table into a 4 × 2 table times a 2 × 5 table.

Look at the numbers. Andi and Budi have a big f1 and a small f2. Citra and Dewi are the opposite. The action movies have a big f1, and the romance movies have a big f2. The computer found "action" and "romance" without knowing those words.

### Filling the holes

Now we can predict every question mark with one small calculation.

**Andi and Top Gun:**

$$
\hat{r} = 2.22 \times 2.04 + 0.73 \times 0.54 = 4.53 + 0.39 = 4.92
$$

**Citra and La La Land:**

$$
\hat{r} = (-0.07) \times 0.09 + 2.06 \times 2.42 = -0.01 + 4.99 = 4.98
$$

**Dewi and John Wick:**

$$
\hat{r} = 0.02 \times 1.83 + 1.87 \times 0.55 = 0.04 + 1.03 = 1.07
$$

Here is the full table with the predictions in bold (the numbers can differ a little in the last digit, because the tables above are rounded):

| | John Wick | Mad Max | Top Gun | The Notebook | La La Land |
|---|---|---|---|---|---|
| **Andi** | 5 | 5 | **4.9** | 1 | 2 |
| **Budi** | 4 | **4.0** | 5 | 1 | **1.8** |
| **Citra** | 1 | 2 | 1 | 5 | **5.0** |
| **Dewi** | **1.1** | 2 | 1 | 4 | 5 |

So we recommend Top Gun to Andi, Mad Max to Budi and La La Land to Citra. We don't push John Wick to Dewi. That matches our gut feeling, which is a good sign.

You can also draw the two numbers as a map. People sit close to the movies they would like.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/mf-taste-map.png" alt="Scatter plot of the two learned factors. Andi, Budi, John Wick, Top Gun and Mad Max sit together at the bottom right, with high factor 1. Citra, Dewi, The Notebook and La La Land sit together at the top left, with high factor 2." />
  <figcaption>Figure 2: The learned numbers as a "taste map". Users (circles) end up near the movies they like (squares).</figcaption>
</figure>

### How does the computer learn the numbers?

At the start, the computer has no idea. It fills both small tables with random numbers. Then it repeats one simple loop many times:

1. Take one rating we know, for example Andi gave John Wick a 5.
2. Make a prediction with the current numbers.
3. Check the error: actual minus predicted.
4. Move the numbers a little bit in the direction that makes the error smaller.

The rules for step 4 are:

$$
e = r - p \cdot q
$$

$$
p_{\text{new}} = p + \alpha \, (e \times q)
\qquad
q_{\text{new}} = q + \alpha \, (e \times p)
$$

The Greek letter $$\alpha$$ (alpha) is the **learning rate**. It controls how big each step is. This method is called **stochastic gradient descent**.

Let's do one step by hand with simple numbers. Say Andi's numbers are $$p = [1.0,\ 0.5]$$, John Wick's numbers are $$q = [1.2,\ 0.4]$$, and $$\alpha = 0.05$$.

**Predict.** $$1.0 \times 1.2 + 0.5 \times 0.4 = 1.2 + 0.2 = 1.4$$. That is far from the real rating of 5.

**Error.** $$e = 5 - 1.4 = 3.6$$

**Update Andi:**

$$
p_{\text{new}} = [1.0 + 0.05 \times 3.6 \times 1.2,\ \ 0.5 + 0.05 \times 3.6 \times 0.4] = [1.216,\ 0.572]
$$

**Update John Wick** (using Andi's old numbers):

$$
q_{\text{new}} = [1.2 + 0.05 \times 3.6 \times 1.0,\ \ 0.4 + 0.05 \times 3.6 \times 0.5] = [1.38,\ 0.49]
$$

**Predict again:** $$1.216 \times 1.38 + 0.572 \times 0.49 = 1.678 + 0.280 = 1.96$$

The prediction moved from 1.4 to 1.96, a bit closer to 5. One step doesn't fix everything, but after thousands of small steps over all the known ratings, the numbers settle into something useful.

### One extra trick: don't memorize

There is one problem. With enough freedom, the computer can match the known ratings perfectly but give silly answers for the empty cells. When I trained it without the trick below, it predicted that Andi would rate Top Gun **6.2**, on a 1 to 5 scale. This is called **overfitting**: the model memorizes the data instead of learning the pattern.

The fix is to add a small penalty when the numbers get too big. This is called **regularization**, and the full thing the computer tries to make small looks like this:

$$
\text{Loss} = \sum_{\text{known ratings}} (r_{ui} - p_u \cdot q_i)^2 \; + \; \lambda \left( \lVert p_u \rVert^2 + \lVert q_i \rVert^2 \right)
$$

The first part is the squared error. For example, the final model predicts 4.47 for Andi and John Wick, so that rating adds $$(5 - 4.47)^2 = 0.53^2 \approx 0.28$$ to the loss. The second part is the penalty. The Greek letter $$\lambda$$ (lambda) controls how strong it is. With $$\lambda = 0.2$$, the strange 6.2 became a sensible 4.9.

### The code

Here is the whole thing in Python with only NumPy. It is about 20 lines:

```python
import numpy as np

R = np.array([            # 0 means "no rating yet"
    [5, 5, 0, 1, 2],      # Andi
    [4, 0, 5, 1, 0],      # Budi
    [1, 2, 1, 5, 0],      # Citra
    [0, 2, 1, 4, 5],      # Dewi
], dtype=float)

k, lr, lam = 2, 0.02, 0.2                 # factors, learning rate, penalty
rng = np.random.default_rng(42)
P = rng.uniform(0.5, 1.5, (4, k))         # user tastes
Q = rng.uniform(0.5, 1.5, (5, k))         # movie features

known = [(u, i) for u in range(4) for i in range(5) if R[u, i] > 0]
for epoch in range(3000):
    for u, i in known:
        err = R[u, i] - P[u] @ Q[i]
        pu = P[u].copy()
        P[u] += lr * (err * Q[i] - lam * P[u])
        Q[i] += lr * (err * pu - lam * Q[i])

print(np.round(P @ Q.T, 1))
```

The last line multiplies the two small tables back together and fills every cell:

```
[[4.5 4.5 4.9 1.1 2. ]
 [4.  4.  4.4 1.  1.8]
 [1.  1.9 1.  4.3 5. ]
 [1.1 1.9 1.1 3.9 4.5]]
```

Notice that the known ratings are not copied exactly. Andi's 5 for John Wick becomes 4.5. That is normal and even healthy. The model learns the general pattern, not every single number.

If you want to use this for real work, you don't need to write it yourself. Libraries like `surprise` (the SVD algorithm) or `implicit` in Python, and ALS in Spark, do the same thing much faster on millions of ratings.

### Good to know before you use it

- **Choosing k.** I used 2 factors because the example has two clear tastes. Real systems often use 20 to 200. Too few and the model is too simple. Too many and it starts to memorize.
- **The factors don't always have names.** In my toy example, f1 and f2 look like "action" and "romance". With real data, a factor can be a mix of many things, like "old movies with a dark mood". It still works, but you can't always explain it.
- **The cold start problem.** A brand new user with zero ratings has no numbers yet, so the model can't say anything about them. Apps usually ask you to pick a few favorites at the start, or show popular items first.
- **Ratings are not the only signal.** Most apps have more clicks, views and purchases than star ratings. There are versions of matrix factorization made for this kind of data too (see Hu, Koren and Volinsky in the references).

### Final thoughts

What I like about matrix factorization is that it turns a vague idea ("people like you also liked...") into a small, clear calculation. Every user and every item becomes a short list of numbers. A prediction is just multiply and add. And learning is just "make a guess, check the error, move a little", repeated many times.

If you want to try it, copy the code above and add yourself as a fifth row with your own ratings. Then see what the model recommends for you.

**References**

- Koren, Y., Bell, R., & Volinsky, C. (2009). [Matrix factorization techniques for recommender systems](https://doi.org/10.1109/MC.2009.263). *Computer*, 42(8), 30-37.
- Hu, Y., Koren, Y., & Volinsky, C. (2008). Collaborative filtering for implicit feedback datasets. *Proceedings of the 2008 IEEE International Conference on Data Mining*, 263-272.
- Funk, S. (2006). [Netflix update: Try this at home](https://sifter.org/~simon/journal/20061211.html) (the blog post that made this method popular during the Netflix Prize).
- Wikipedia, [Netflix Prize](https://en.wikipedia.org/wiki/Netflix_Prize).
- Wikipedia, [Matrix factorization (recommender systems)](https://en.wikipedia.org/wiki/Matrix_factorization_(recommender_systems)).
