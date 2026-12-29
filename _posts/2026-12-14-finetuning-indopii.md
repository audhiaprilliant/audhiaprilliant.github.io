---
layout: post
title:  "Fine-Tuning IndoPII for New Types of Personal Data"
subtitle: "How I fine-tuned IndoPII to find medical record numbers, birth years and ages, without breaking what it already knew"
author: audhi
categories: [ article ]
tags: [ machine learning, data privacy, python, indonesia ]
math: true
---
Look at this sentence:

> saya Budi lahir di jakarta tahun 1998, usia 28 tahun

It doesn't have a phone number, an ID card number or an email address. But if you know the name, the city, the birth year and the age, you can often find the person. Under Indonesia's personal data protection law (I wrote about it [here]({{ site.baseurl }}{% post_url 2026-07-09-indonesia-pdp-law %})), this is personal data, and it should be protected.

For a project at work, I needed a tool that finds this kind of data in Indonesian text, so it can be hidden before the text is shared or used to train other systems. I started with **IndoPII**, a free, open-source detector made for Indonesian. It works well. But it missed a few things that were important for our documents.

This post is about how I fine-tuned it. I keep it simple, show real examples, and do the one formula by hand.

### What IndoPII is

IndoPII is published on Hugging Face by AIbnuHibban under the Apache-2.0 license. It finds 21 types of personal data, like names, addresses, NIK, phone numbers, bank accounts and religion. It mixes two parts:

- **Rules** for things with a fixed format, like NIK or NPWP. The rules check the structure, not only the pattern.
- **A small AI model** for things that depend on context, like names and addresses.

There are two sizes. I used **IndoPII Base**, the more accurate one. It runs on a normal CPU and needs no internet connection, which is important when the text is private.

Here is what the original model did with three test sentences (all names and numbers are made up):

```
saya [NAME] lahir di jakarta tahun 1998, usia 28 tahun
Pasien [NAME] (34 th), No. RM RM-00123456, kontrol tgl 12 Januari 2027.
Lampiran: SlipGaji_RinaWulandari_20261223.pdf
```

It found the names in normal sentences. But it left the birth place, the birth year, the age and the medical record number (*nomor rekam medis*, "No. RM") in the text. It also missed the name inside the file name.

So the goal was clear: teach it three new labels, **NO_REKAM_MEDIS**, **BIRTH_YEAR** and **AGE**, and help it with lower-case city names like "jakarta".

### Two problems before I could even start

**Problem 1: there was nothing to train.** IndoPII Base is published only as a compressed model file for fast use on CPU (INT8 ONNX). You can run it, but you can't train it. So my first step was to rebuild a trainable copy from that file. The copy gives the same answer as the original on 99.6% of the word pieces it reads, which was close enough.

**Problem 2: there was no original training data.** This is the bigger problem. When you train a model on new examples only, it often forgets the old skills. This is called **catastrophic forgetting**. I saw it in my very first try: the new labels worked, but the model got worse at the 21 old labels.

The fix for problem 2 is the main idea of this post.

### The main idea: a teacher and a student

I used two copies of the model:

- The **teacher** is the original model. It is frozen and never changes.
- The **student** is the copy that I train.

During training, the student learns from two sources at the same time. For the **new labels**, it learns from my labelled examples. For the **21 old labels**, it learns to copy the teacher's answers. This is called **knowledge distillation** (Hinton et al., 2015). The teacher keeps reminding the student what it already knew.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/indopii-finetune-diagram.png" alt="Diagram of the training setup. Fake training data gives hard labels for the new labels, and the frozen original model gives soft labels for the 21 old labels. Both go into the student model, which is fine-tuned. Its predictions go into the loss, CE plus 2 times KD, which updates the student. After training, the student is tested on IndoPII-Bench by the gates, which decide accept or reject." />
  <figcaption>Figure 1: The training setup. The student learns new labels from fake data and old labels from the frozen original model. Only a model that passes all the tests is accepted.</figcaption>
</figure>

#### The formula, with a small calculation

The model reads text word by word (more exactly, in small word pieces called tokens). For each token it gives a score to every possible tag. Training tries to make one number, the **loss**, as small as possible. In my setup the loss has two main parts:

$$
\text{Loss} = \text{CE} + 2 \times \text{KD}
$$

**CE (cross-entropy)** is for the new labels. If the correct tag gets probability $$p$$, then $$\text{CE} = -\ln p$$. Say the student gives the token "1998" a 60% chance of being BIRTH_YEAR:

$$
\text{CE} = -\ln 0.6 \approx 0.51
$$

If the student were 100% sure, CE would be 0. The less sure it is, the bigger CE gets.

**KD (distillation)** is for the old labels. It measures how different the student's answer is from the teacher's. First, both scores are turned into probabilities with a "temperature" $$T$$. I used $$T = 2$$, which makes the probabilities softer, so the student also learns the teacher's second and third choices:

$$
p_i = \frac{e^{z_i / T}}{\sum_j e^{z_j / T}}
$$

Let's take one token and three tags: O (not personal data), NAME, and ADDRESS. The scores ($$z$$) are:

| | O | NAME | ADDRESS |
|---|---|---|---|
| Teacher score | 0.5 | 3.0 | 1.0 |
| Student score | 1.0 | 2.0 | 1.5 |

For the teacher, divide by 2 to get 0.25, 1.5 and 0.5. Then $$e^{0.25} = 1.284$$, $$e^{1.5} = 4.482$$ and $$e^{0.5} = 1.649$$. The total is 7.415, so the teacher's probabilities are:

$$
\frac{1.284}{7.415} = 0.173, \quad \frac{4.482}{7.415} = 0.604, \quad \frac{1.649}{7.415} = 0.222
$$

The same steps give the student 0.254, 0.419 and 0.326. The teacher is quite sure it is a NAME. The student is not.

KD compares the two lists like this:

$$
\text{KD} = T^2 \sum_i p_i^{\text{teacher}} \ln \frac{p_i^{\text{teacher}}}{p_i^{\text{student}}}
$$

$$
= 4 \times \left( 0.173 \ln \tfrac{0.173}{0.254} + 0.604 \ln \tfrac{0.604}{0.419} + 0.222 \ln \tfrac{0.222}{0.326} \right)
= 4 \times (-0.066 + 0.221 - 0.085) = 4 \times 0.070 \approx 0.28
$$

If the student copied the teacher perfectly, KD would be 0. So for this example:

$$
\text{Loss} = 0.51 + 2 \times 0.28 \approx 1.07
$$

Training changes the student's numbers a little, again and again, to push this loss down. The "2" means copying the teacher counts twice as much as learning from my labels. That ratio is what protects the old skills.

### The training data: all fake

I didn't use any real personal data, because that would be a privacy problem by itself. Instead, I wrote **sentence templates** with slots, and a script filled the slots with fictitious values:

```
Pasien {NAME} ({AGE} th), {KW:NO_REKAM_MEDIS} {NO_REKAM_MEDIS}, kontrol tgl {DATE}.
```

One template can become thousands of different rows, for example "Pasien Dewi Lestari (41 th), No. RM 12-34-56, kontrol tgl 3 Maret 2026." Because the script puts the values in, it also knows exactly where each label is. So the labels are free and always correct.

Three kinds of templates were important:

1. **New**: sentences with the new labels, in many styles: chat messages, forms, letters, log lines, CSV, JSON, SQL.
2. **Replay**: sentences with the old labels, so they keep being practised.
3. **Negative**: things that *look like* personal data but are not. Invoice numbers, order numbers, "lulus tahun 2015" (a graduation year, not a birth year), age ranges like "usia 18 sampai 25 tahun".

Every fifth template was kept aside and never used for training. Testing on those shows if the model learned the idea, or only memorized my sentences.

### Strict tests before accepting a model

It is easy to get excited when the new labels work. So I made rules, called **gates**, and a model is accepted only if it passes all of them. The tests use **IndoPII-Bench**, a public benchmark from the same author. I never trained on it.

Two numbers matter most:

- **F1** combines precision (how many found items are correct) and recall (how many real items were found). For example, if the model finds 10 items, 9 are correct, and the text really has 12, then precision is 9/10 = 0.90 and recall is 9/12 = 0.75:

$$
F_1 = \frac{2 \times 0.90 \times 0.75}{0.90 + 0.75} = \frac{1.35}{1.65} \approx 0.82
$$

- **Leak** is the share of personal data that is not fully covered. If a text has 200 personal data values and 8 are not fully hidden, the leak is 8/200 = 4%. For privacy, this is the number I care about most, because it is what really gets out.

| Gate (compared with the original model) | Limit |
|---|---|
| Overall F1 on the test set | can drop at most 0.5 points |
| Leak on the test set | can rise at most 0.5 points |
| Each old label (with enough test examples) | can drop at most 2 points |
| Real sentences (news, reviews) and a name puzzle test | at most 1 point worse |
| Each new label F1 | at least 0.85 |

### It took many tries

The final model was not my first try. Here are the main problems, in order:

| Try | What happened | Verdict |
|---|---|---|
| Train 3 epochs on labels only | New label great, but the old labels dropped 1.8 points (forgetting) | Rejected |
| Add distillation, 1 epoch | The medical record label fired on employee IDs, amounts and passport numbers | Rejected |
| Add many negative examples | The negatives were too strong and taught the model to ignore some bank accounts and NIK numbers | Rejected |
| Negatives only say "not the new label", the teacher decides the rest | First model with NO_REKAM_MEDIS | **Accepted** |
| Add BIRTH_YEAR and AGE, use the last model as teacher | It copied the last model's small mistakes, and leak went up | Rejected |
| Always use the original as teacher, 638 templates instead of 184 | All gates passed | **Accepted (v3)** |

The biggest jump came from writing **more kinds of templates**. Making more rows from the same templates helped very little.

### The result

Here are the original model and my version (v3) on the public test sets:

| | Original | v3 |
|---|---|---|
| Test F1 (21 old labels) | 0.929 | **0.938** |
| Test leak (lower is better) | 4.25% | **3.94%** |
| Real sentences F1 | 0.820 | 0.819 |
| Name puzzle test (pairs correct) | 0.800 | **0.820** |
| New label F1: NO_REKAM_MEDIS | - | 0.986 |
| New label F1: BIRTH_YEAR | - | 0.982 |
| New label F1: AGE | - | 0.948 |

The model learned three new things and got slightly *better* at the old ones. That surprised me at first. I think the replay templates and the extra practice on lower-case city names helped.

The same sentences as before, now with v3:

```
saya [NAME] lahir di [BIRTH_PLACE] tahun [BIRTH_YEAR], usia [AGE] tahun
Pasien [NAME] ([AGE] th), No. RM [NO_REKAM_MEDIS], kontrol tgl 12 Januari 2027.
Sertifikat diberikan kepada [NAME], lulus tahun 2015 dari SMA Negeri 3 Bandung.
Invoice INV-2026-00981 sudah dibayar, total Rp 1.250.000.
```

I like the last two lines the most. "Tahun 2015" stays, because it is a graduation year. The invoice number stays, because it is not personal data. That is the negative templates doing their job.

### File names: sometimes the answer is not training

One problem was left: names hidden in file names, like `SlipGaji_RinaWulandari_20261223.pdf`. I tried to teach this to the model in five more rounds. Every time, the model learned the file names but became worse at telling names from normal words in sentences. All five were rejected.

So I stopped training and wrote a small pre-processing step instead. Before the model reads a file name, the text is split into words: `SlipGaji_RinaWulandari_20261223.pdf` becomes roughly `Slip Gaji Rina Wulandari 20261223 pdf`. The model finds the name easily in this form, and the result is mapped back to the original characters:

```
Lampiran: SlipGaji_[NAME]_20261223.pdf
```

On 1,600 test file names and URLs, this raised F1 from 0.52 to 0.84, and cut the leak from 50.5% to 10.7%, with no change to the model at all.

### What I learned

1. **Let the teacher protect the old skills.** Training only on new, repetitive, fake text causes forgetting.
2. **Always use the original model as the teacher.** Using the last fine-tuned model passes its mistakes down, like a photocopy of a photocopy.
3. **For every positive example, add look-alikes.** Without them, the model learns "every ID number is my new label".
4. **More kinds of templates beat more rows.** Chat, forms, letters, JSON, CSV, tables. Variety is what teaches.
5. **Set the gates before you train, and trust them.** Several of my "great" models looked good on the new labels and were quietly worse somewhere else.
6. **Not every problem needs training.** A simple rule or pre-processing step can be safer and faster.

### Final thoughts

Fine-tuning sounds like "give the model more data and press train". In practice, most of my time went into two questions: *what should the data look like?* and *how do I know nothing broke?* The teacher-student setup answered the second one, and the gates made sure I didn't fool myself.

Everything ran on a laptop with a 4 GB GPU, and every name and number in the training data was fake. If you work with Indonesian text and personal data, IndoPII is a good place to start, and it can be extended to your own data types in this way.

**References**

- AIbnuHibban, [IndoPII Base](https://huggingface.co/AIbnuHibban/indopii-base) and [IndoPII Mini](https://huggingface.co/AIbnuHibban/indopii-mini), Hugging Face (Apache-2.0).
- AIbnuHibban, [IndoPII-Bench](https://huggingface.co/datasets/AIbnuHibban/indopii-bench), Hugging Face (the test sets and the definitions of strict F1 and leak).
- Hinton, G., Vinyals, O., & Dean, J. (2015). [Distilling the knowledge in a neural network](https://arxiv.org/abs/1503.02531). arXiv:1503.02531.
- Undang-Undang Nomor 27 Tahun 2022 tentang Pelindungan Data Pribadi (UU PDP).
