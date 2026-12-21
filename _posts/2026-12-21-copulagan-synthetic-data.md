---
layout: post
title:  "Synthetic Data for Credit Scoring with CopulaGAN"
subtitle: "How to make it, how to check it, and what our checks found"
author: audhi
categories: [ article ]
tags: [ synthetic data, machine learning, python ]
math: true
---
A bank cannot lend money to a person it knows nothing about. That sounds obvious, but it is the reason why millions of people in Indonesia cannot get a loan from a bank or a licensed fintech.

In 2024, my team entered the Bank Indonesia Hackathon with a proposal about this exact problem. In our proposal, we used a figure of 97.74 million people without a banking record (the "unbanked"). When a bank has no data about someone, it cannot estimate the risk, so it says no. Many of these people then borrow from illegal online lenders. The same proposal counted 102 licensed online lenders, against 4,482 illegal ones and 8,991 complaints about them.

Our idea was to start where the data already exists: cooperatives (*koperasi*) and rural banks (BPR). They hold years of small loans and savings. But that data is personal, and the law, rightly, makes it hard to share. So we asked: what if we share a **synthetic copy** of the data instead?

This post explains how to make such a copy with **CopulaGAN**, using the code from one of my notebooks. I will also show how I checked the result. The checks gave me an answer that I did not expect, and I think it is the most useful part.

### Why credit scoring needs data

A credit score is a number that answers one question: how likely is it that this person will not pay back? Lenders turn that chance into money with a simple formula:

$$
\text{EL} = \text{PD} \times \text{LGD} \times \text{EAD}
$$

EL is the expected loss. PD is the *probability of default*, LGD is the *loss given default* (the share of the loan you cannot get back), and EAD is the *exposure at default* (how much is still owed).

Here is an example with made-up numbers. A person asks for a loan of Rp 10,000,000. The model says PD is 5%, and the lender expects to lose 60% of the money if the person defaults:

$$
\text{EL} = 0.05 \times 0.60 \times 10{,}000{,}000 = 300{,}000
$$

The lender must price this Rp 300,000 into the loan, or say no. If the model says PD is 1% when the real number is 10%, the lender loses money. If the model says 30% when the real number is 3%, the lender rejects a good customer. That is why the quality of the score matters, and why a score needs data.

### Where synthetic data helps

Synthetic data is artificial data that copies the patterns of the real data, without being a copy of any real person. For credit scoring, there are four main uses:

- **Sharing.** Institutions can exchange data without sharing real customers. In Indonesia, the Personal Data Protection Law (UU No. 27 Tahun 2022) makes this a real need.
- **Development and testing.** Data scientists can build and test a pipeline before they get access to the real data. In our case, the cooperative data was still under an agreement (MoU), so we used a public dataset in the meantime.
- **Small samples.** When you only have a few hundred loans, a model can be unstable.
- **Rare events.** Defaults are usually a small part of the data, and models learn little about them.

But there is one thing that synthetic data **cannot** do: it cannot create information that was not in the original data. Here is a formula that shows why. The uncertainty of a default rate estimated from $$n$$ loans is about:

$$
\text{SE} = \sqrt{\frac{p\,(1-p)}{n}}
$$

With a default rate of $$p = 0.30$$ and $$n = 700$$ real loans, SE is 0.017, so about 1.7 percentage points. If you generate $$n = 10{,}000$$ synthetic rows, the formula gives 0.005. It looks much better, but it is an illusion. The synthetic rows all come from a generator that learned from the same 700 loans. The real uncertainty did not go away. Keep this in mind, because it comes back at the end.

### The data we used

For the prototype, we used the German Credit dataset from the UCI Machine Learning Repository. It has 1,000 loans, each with 20 attributes and a label: good or bad. I kept 15 of the 20 attributes after feature selection. In my notebooks, they are named `att0` to `att19`. The ones that matter for this post are:

| Column | Meaning |
|---|---|
| `att1` | Duration of the loan, in months |
| `att4` | Credit amount, in Deutsche Mark (DM) |
| `att7` | Installment rate, as a percentage of income |
| `att12` | Age of the borrower |
| `att0` | Status of the checking account (A11 = below 0 DM, A12 = 0 to 200 DM, A13 = 200 DM or more, A14 = no account) |
| `label` | 1 = bad loan, 0 = good loan (30% bad) |

An important decision: I used only **700 loans** to train the generator. The other **300** are a hold-out set (we called it the OOT set, short for *out-of-time*, a common name in credit scoring), and the generator never saw them. Later we will use them as a fair test. If you let the generator see your test data, every result after that is meaningless.

Here are the first rows of the real training data and of the synthetic data that came out of the notebook (six columns):

| Real | `att1` | `att4` | `att7` | `att12` | `att0` | `label` |
|---|---|---|---|---|---|---|
| 0 | 6 | 1,169 | 4 | 67 | A11 | 0 |
| 1 | 12 | 2,096 | 2 | 49 | A14 | 0 |
| 2 | 42 | 7,882 | 2 | 45 | A11 | 0 |
| 3 | 24 | 2,835 | 3 | 53 | A14 | 0 |

| Synthetic | `att1` | `att4` | `att7` | `att12` | `att0` | `label` |
|---|---|---|---|---|---|---|
| 0 | 10 | 1,116 | 4 | 29 | A14 | 0 |
| 1 | 24 | 2,782 | 3 | 58 | A14 | 0 |
| 2 | 11 | 2,191 | 4 | 26 | A11 | 0 |
| 3 | 20 | 14,836 | 4 | 41 | A14 | 0 |

They look the same kind of data. Nobody can say which row belongs to a real person, because none of them does.

### How CopulaGAN works

CopulaGAN has two ideas inside: a *copula* and a *GAN*.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/synth-pipeline.png" alt="Pipeline of CopulaGAN: real table, column shapes, normal scores, GAN training, back-transform, synthetic table" />
  <figcaption>Figure 1: The CopulaGAN pipeline. The orange box is the GAN. The blue boxes are the copula part.</figcaption>
</figure>

**Idea 1: make every column a normal curve.** Real columns have strange shapes. Credit amount has a long tail to the right, and duration jumps at 12, 24 and 36 months. Neural networks learn more easily when the inputs look like a normal curve. So for each column, we learn its distribution $$F$$, and then convert each value $$x$$ to a "normal score" $$z$$:

$$
z = \Phi^{-1}\big(F(x)\big)
$$

Here $$F(x)$$ says "what share of the data is below $$x$$", a number between 0 and 1. $$\Phi^{-1}$$ is the inverse of the standard normal curve. Together they turn the data into something that looks like a bell curve. The reverse trip is $$x = F^{-1}(\Phi(z))$$. This is the "copula" trick: it separates the *shape* of each column from the *relationships* between columns.

To see it, we can do a small experiment with duration and credit amount, without any GAN. We transform both columns to normal scores, measure how they move together, create new normal scores with the same relationship, and convert them back:

```python
import numpy as np
from scipy.stats import norm, rankdata

def to_normal_scores(x):
    u = rankdata(x) / (len(x) + 1)     # empirical CDF, kept inside (0, 1)
    return norm.ppf(u)                 # inverse normal CDF

z = np.column_stack([to_normal_scores(duration), to_normal_scores(amount)])
rho = np.corrcoef(z.T)[0, 1]

rng = np.random.default_rng(7)
z_new = rng.multivariate_normal([0, 0], [[1, rho], [rho, 1]], size=700)
u_new = norm.cdf(z_new)

new_duration = np.quantile(duration, u_new[:, 0], method="nearest")
new_amount   = np.quantile(amount,   u_new[:, 1], method="nearest")
```

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/synth-copula-demo.png" alt="Three scatter plots: real duration versus amount, their normal scores, and new rows generated from the normal scores" />
  <figcaption>Figure 2: Real data (left), the same data as normal scores (middle), and 700 new rows made from the middle picture (right). The correlation of duration and amount is 0.67 in the real data, and 0.59 in the new rows.</figcaption>
</figure>

The new rows keep the long tail of the amounts, the typical durations and most of the relationship. This is what a *Gaussian copula* synthesizer does, and it is also the first half of CopulaGAN.

**Idea 2: let two networks compete.** A GAN has a *generator* G, which makes fake rows from random noise $$z$$, and a *discriminator* D, which tries to tell real rows from fake ones. G wants to fool D, and D wants to catch G. In its simplest form, the game is:

$$
\min_G \max_D \; \mathbb{E}_{x \sim \text{real}}\big[\log D(x)\big] + \mathbb{E}_{z}\big[\log\big(1 - D(G(z))\big)\big]
$$

Over many rounds, G gets better at making rows that D cannot separate from real ones. CopulaGAN runs this game on the normal scores from Idea 1. The GAN inside is **CTGAN**, which is built for tables that mix numbers and categories. CTGAN uses a variation of this loss (the Wasserstein loss), which is why the loss values in Figure 4 can go below zero.

### Step by step in Python

I used the SDV library (version 1.x). Install it with `pip install sdv`, and prepare a pandas data frame `df` with the 700 real rows.

**1. Describe the table.** SDV needs *metadata*: which columns are numbers and which are categories. It can detect them, but I forced the four numeric columns to be numeric, because small whole numbers like "installment rate" can look like categories.

```python
from sdv.metadata import SingleTableMetadata

metadata = SingleTableMetadata()
metadata.detect_from_dataframe(data=df)
metadata.update_columns(
    column_names=["att1", "att4", "att7", "att12"],
    sdtype="numerical",
)
metadata.validate()
```

**2. Create the synthesizer.** These are the settings of my best run (more about how I found them below):

```python
from sdv.single_table import CopulaGANSynthesizer

synthesizer = CopulaGANSynthesizer(
    metadata,
    embedding_dim=128,            # size of the random noise vector
    generator_dim=(128, 128),     # two hidden layers in the generator
    discriminator_dim=(256, 256), # two hidden layers in the discriminator
    generator_lr=5e-5,
    discriminator_lr=2e-4,
    generator_decay=1e-5,         # weight decay (L2) keeps the weights small
    discriminator_decay=1e-5,
    batch_size=500,
    epochs=300,
    pac=10,                       # discriminator looks at 10 rows at a time
    log_frequency=True,           # helps rare categories
    enforce_min_max_values=True,  # no values outside the real range
    enforce_rounding=True,        # whole numbers stay whole numbers
    numerical_distributions={
        "att1": "gaussian_kde",   # the F(x) of each numeric column
        "att4": "truncnorm",
        "att7": "gaussian_kde",
        "att12": "truncnorm",
    },
    default_distribution="gaussian_kde",
)
```

The `numerical_distributions` setting is the copula part. It tells SDV which curve to use as $$F$$ for each column: a smooth estimate of the data (`gaussian_kde`) or a normal curve cut at the minimum and maximum (`truncnorm`).

**3. Train and sample.**

```python
synthesizer.fit(data=df)
synthetic_data = synthesizer.sample(num_rows=10000, batch_size=100)
```

That gave me 10,000 synthetic rows from 700 real ones. Training can use a GPU (`cuda=True`), but this table is small.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/synth-loss-curve.png" alt="Generator and discriminator loss over 300 epochs for the best tuning run" />
  <figcaption>Figure 3: Generator and discriminator loss for the best run. The two lines move against each other, and they come close to zero at the end.</figcaption>
</figure>

A word of warning about the loss curve: the loss of a GAN is not a quality score. A GAN can have a nice-looking curve and bad data. To judge the output, we have to look at the data itself.

### Tuning: 108 runs

There is no single "right" setting, so I tried a grid:

| Setting | Values tried |
|---|---|
| `generator_dim` | (128, 128), (256, 256), (512, 512) |
| `discriminator_dim` | (128, 128), (256, 256) |
| `embedding_dim` | 64, 128 |
| `generator_decay` | 1e-6, 1e-5, 1e-4 |
| `discriminator_decay` | 1e-6, 1e-5, 1e-4 |

That is $$3 \times 2 \times 2 \times 3 \times 3 = 108$$ combinations. For each one, I trained a model, generated 10,000 rows, and scored them with SDV's built-in reports. The score of a run is the average of seven metrics. They are all between 0 and 1, and they have a simple meaning:

- **BoundaryAdherence:** the share of synthetic numbers that stay inside the real minimum and maximum.
- **CategoryAdherence:** the share of synthetic categories that exist in the real data.
- **TableStructure:** do the columns and their types match?
- **KSComplement:** compares the shape of a numeric column. It is $$1 - \max_x \lvert F_{\text{real}}(x) - F_{\text{syn}}(x) \rvert$$, so 1 means identical curves.
- **TVComplement:** the same idea for categories, $$1 - \tfrac{1}{2}\sum_c \lvert p_{\text{real}}(c) - p_{\text{syn}}(c) \rvert$$.
- **CorrelationSimilarity:** compares the correlation of two numeric columns, $$1 - \lvert \rho_{\text{real}} - \rho_{\text{syn}} \rvert / 2$$.
- **ContingencySimilarity:** the same as TVComplement, but for a pair of categorical columns.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/synth-tuning.png" alt="Left: histogram of the average quality score of 108 runs, between 92.8 and 96.0 percent. Right: the synthetic correlation of duration and amount in every run, all near zero, compared with 0.67 in the real data" />
  <figcaption>Figure 4: Left: all 108 runs scored between 92.8% and 96.0%. Right: in every one of them, the correlation between duration and amount is close to zero. In the real data, it is 0.67.</figcaption>
</figure>

The best run reached 96.0%, with an embedding of 128, a generator of (128, 128) and a discriminator of (256, 256). Those are the settings above. When I trained it again for the final data, SDV's reports gave:

- Data validity: **100%**, and data structure: **100%**
- Column shapes: **95.07%**
- Column pair trends: **89.64%**
- Overall quality: **92.36%**

That looks like a success. Let me show a few pictures.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/synth-distributions.png" alt="Histograms of duration, credit amount, installment rate and age for real data and CopulaGAN data, which look very similar" />
  <figcaption>Figure 5: Real (grey) and CopulaGAN (orange) for the four numeric columns. The shapes are close.</figcaption>
</figure>

Each column, on its own, looks right. The long tail of the amounts is there, and so are the age range and the jumps in duration. If I had stopped here, I would have said that the job was done.

### But is it useful for credit scoring?

A credit model does not care about single columns. It cares about **relationships**: do people with longer loans borrow more? Do people with an empty checking account default more often? So I looked at the relationships.

**The relationship between duration and amount.** In the real data, longer loans are bigger loans: the correlation is 0.67. I also checked the synthetic data from the other three generators that I had made in the project.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/synth-correlation.png" alt="Bar chart of the correlation between duration and credit amount: real 0.67, Gaussian Copula 0.65, TVAE 0.71, CTGAN 0.01, CopulaGAN 0.05" />
  <figcaption>Figure 6: The correlation between duration and credit amount. The two GAN-based generators lost it.</figcaption>
</figure>

CopulaGAN gave 0.05. CTGAN gave 0.01. The plain Gaussian Copula, a much simpler model, kept it at 0.65, and TVAE gave 0.71. Why did the quality score not warn me? Look at the formula: the similarity for this pair is $$1 - \lvert 0.666 - 0.049 \rvert / 2 = 0.69$$. That is not a very good number, but it is only one of 120 column pairs, and all the others are averaged with it. In my 108 runs, the score of a run and the score of this pair were almost unrelated (correlation 0.06).

**The relationship with the label.** This one matters most. In the real data, the risk is very different depending on the checking account:

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/synth-default-rate.png" alt="Grouped bar chart of the share of bad loans by checking account status for real data and four synthetic datasets" />
  <figcaption>Figure 7: Share of bad loans by checking account status. In the real data, it goes from 49% down to 13%. In the CopulaGAN data, it is about 29% in every group.</figcaption>
</figure>

In the real data, 49% of the people with a negative balance have a bad loan, and only 13% of those without an account do. In the CopulaGAN data, the rate is about 29% for everybody. The generator copied the overall bad rate (28% against 30%), but it did not learn *who* is risky. The Gaussian Copula and CTGAN data have the same problem. TVAE does learn the pattern, and it even exaggerates it: 59% in the first group, 0% in the last one, and one category (200 DM or more) is missing completely.

**The final test.** The best way to judge synthetic data for a purpose is to use it for that purpose. This is sometimes called *train on synthetic, test on real*. I trained a model on each synthetic dataset, and measured how well it ranks the 300 real hold-out loans, with the AUC. An AUC of 100% is a perfect ranking, and 50% is a coin flip. I used one-hot encoding, a logistic regression and a gradient boosting model, both with default settings. As a reference, I trained the same models on the 700 real loans.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/synth-tstr-auc.png" alt="Bar chart of AUC on real hold-out loans for models trained on real data, TVAE, Gaussian Copula, CopulaGAN and CTGAN" />
  <figcaption>Figure 8: AUC on 300 real hold-out loans, for models trained on different data. With 300 loans, the uncertainty is about ±3 points.</figcaption>
</figure>

| Trained on | Logistic regression | Gradient boosting |
|---|---|---|
| Real data (700 rows) | 78.0% | 77.6% |
| TVAE | 81.4% | 80.5% |
| Gaussian Copula | 69.7% | 67.6% |
| CopulaGAN | 44.4% | 48.5% |
| CTGAN | 43.3% | 43.0% |

A model trained on the CopulaGAN data is a coin flip on real loans. It scored 92% on the quality report, and it has learned nothing that helps to find bad loans. (The numbers a little below 50% are just noise.) Only TVAE matched the real-data model.

In our hackathon proposal, we reported that models trained on synthetic data reach an AUC of about 78% to 80% on real out-of-time data. When I repeated the test for each saved synthetic dataset, I could only reproduce that range with the TVAE data. This is a good reminder to write down *which* dataset every number comes from.

### Why did CopulaGAN fail here?

I have not proven the reason, but I have one strong suspect: **the GAN had very little training.** In CTGAN, one epoch is one pass of $$\lfloor n / \text{batch size} \rfloor$$ steps. With 700 rows and a batch size of 500, that is $$\lfloor 700 / 500 \rfloor = 1$$ step per epoch. So 300 epochs are only 300 updates of the generator. That is very little for a GAN, and the loss curve in Figure 3 is still moving at the end.

Some ideas to test, in the order that I would try them:

1. Use a small batch size, such as 50, and train for more epochs, so that the generator gets thousands of updates.
2. Use *train on synthetic, test on real* as the score for the tuning, not the average of SDV metrics.
3. Compare with the simple models first. In this project, the Gaussian Copula and TVAE had less to learn, and they did better with 700 rows.
4. Check privacy too. Synthetic does not automatically mean anonymous. If a generator copies real rows, the "fake" data can leak the real data, so check the distance between each synthetic row and its closest real row.

### What I take from this

- **Synthetic data is a good idea for credit scoring, if you test it for the job.** The lack of data is a real problem for the unbanked and underbanked, and sharing synthetic data is safer than sharing customers.
- **A high quality score does not mean useful data.** Averages hide the one relationship that you care about. Always check the label.
- **More rows are not more information.** The 10,000 rows come from 700 loans. The synthetic set can be smoother, but it is not richer.
- **Keep a real hold-out set that the generator never sees.** Without it, I could not have found this problem.
- **Simple models are strong baselines.** Start with a Gaussian Copula. If a complex GAN cannot beat it, use the simple one.

If you want to try the same thing, take any small tabular dataset, hold out 30% of it, and run the three steps above. Then do the final test. It takes an hour, and it will tell you more than the quality report.

**References**
- Xu, L., Skoularidou, M., Cuesta-Infante, A., & Veeramachaneni, K. (2019). Modeling Tabular Data using Conditional GAN. *NeurIPS*.
- Patki, N., Wedge, R., & Veeramachaneni, K. (2016). The Synthetic Data Vault. *IEEE DSAA*, 399-410.
- Hofmann, H. (1994). Statlog (German Credit Data). [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/144/statlog+german+credit+data).
- [SDV documentation](https://docs.sdv.dev/) for CopulaGANSynthesizer and the evaluation reports.
