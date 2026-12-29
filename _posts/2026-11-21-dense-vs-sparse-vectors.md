---
layout: post
title:  "Dense vs Sparse Vectors: Two Ways to Turn Text into Numbers"
subtitle: "What each one looks like, how the score is calculated by hand, and why search works best with both"
author: audhi
categories: [ article ]
tags: [ vector database, qdrant, nlp, python ]
math: true
---
In my [post about Qdrant]({{ site.baseurl }}{% post_url 2026-08-12-vector-database-qdrant %}), I used two kinds of vectors for search: a **dense** vector and a **sparse** vector. I said one is good at meaning and the other is good at exact words. But I didn't show what they look like inside.

This post does that. Same short text, two vectors, and every score calculated by hand.

### First, what is a vector?

A vector is just a list of numbers. The difference between dense and sparse is how many of those numbers are zero.

- A **dense** vector is short, and almost every number is filled in: `[0.2, -0.5, 0.1, 0.7]`
- A **sparse** vector is very long, and almost every number is zero: `[0, 0, 3, 0, 0, 0, 1, 0, 0, 0, ...]`

An easy way to picture the difference:

- A dense vector is like a **point on a map**. The map has 384 directions instead of two, but the idea is the same: texts with a similar meaning end up close to each other, even when they share no words.
- A sparse vector is like a **checklist of words**. There is one box for every word in the dictionary. A text ticks the boxes of the words it contains, and leaves all the other boxes empty.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/dense-vs-sparse-intuition.png" alt="Two panels. Left panel, dense, a map of meaning: four health sentences, I feel unwell, I am sick, I have a fever and My head hurts, sit close together on the left. Three payment sentences, The payment was late, The invoice was paid late and The bank transfer failed, sit together on the right. The canteen opens at 7 sits far away at the bottom. Right panel, sparse, a checklist of words: a grid with 10 word columns, from i to payment, and three rows. I feel unwell ticks i, feel, un and ##well. I am sick ticks i, am and sick. The payment was late ticks the, was, late and payment. The first two rows only share the box for i." />
  <figcaption>Figure 1: Left: real dense vectors from all-MiniLM-L6-v2, squeezed from 384 numbers to 2 so we can draw them. "I feel unwell" and "I am sick" are neighbors. Right: the same sentences as a checklist. "unwell" and "sick" tick different boxes, so for a sparse vector these two sentences have almost nothing in common.</figcaption>
</figure>

The two pictures disagree about "I feel unwell" and "I am sick". On the map, they are neighbors. On the checklist, they only share the box for "i". Keep this in mind, because it explains everything later in this post.

Figure 2 shows the real vectors for one text, with all their positions.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/dense-vs-sparse-vectors.png" alt="Two strips. Top strip, labelled dense: 384 positions, every position has a color, blue for negative numbers and orange for positive numbers. Bottom strip, labelled sparse: 30,522 positions, almost all empty grey, with only 10 thin orange lines, most of them between positions 1,000 and 4,000 and two near 16,000." />
  <figcaption>Figure 2: The same text, "INV-2024-000193 paid late", as a dense vector (top) and a sparse vector (bottom). The dense one uses all 384 positions. The sparse one uses 10 out of 30,522.</figcaption>
</figure>

### The example

I'll use one question and two short notes:

- **Question:** *"INV-2024-000193 paid late"*
- **Note 193:** *"Invoice INV-2024-000193 was paid late because the approval was stuck with a manager."*
- **Note 187:** *"Invoice INV-2024-000187 was paid late because the bank transfer failed."*

The question is about invoice 193, so a good search should return note 193 first.

### The dense vector

A dense vector comes from an **embedding model**, a neural network trained on millions of sentence pairs. I used `all-MiniLM-L6-v2`. It turns any text into exactly 384 numbers. These are the first four:

```text
question  [-0.107, 0.017, 0.012, -0.005, ... 380 more]
note 193  [-0.088, 0.017, 0.042,  0.014, ... 380 more]
```

You can't read these numbers. Position 1 doesn't mean "invoice" and position 2 doesn't mean "late". The meaning is spread over all 384 numbers together.

The model also makes every vector exactly **length 1**. The length of a vector is the square root of the sum of its squares. For the small example `[0.2, -0.5, 0.1, 0.7]`:

$$
\text{length} = \sqrt{0.2^2 + (-0.5)^2 + 0.1^2 + 0.7^2} = \sqrt{0.04 + 0.25 + 0.01 + 0.49} = \sqrt{0.79} = 0.889
$$

To make the length 1, divide every number by 0.889:

$$
[0.2,\ -0.5,\ 0.1,\ 0.7] \div 0.889 = [0.225,\ -0.563,\ 0.113,\ 0.788]
$$

Check: $$0.225^2 + 0.563^2 + 0.113^2 + 0.788^2 = 0.051 + 0.317 + 0.013 + 0.621 = 1.00$$.

When both vectors have length 1, the similarity score (called **cosine similarity**) is simply the **dot product**: multiply the numbers position by position, then add them up.

$$
\text{score} = q_1 d_1 + q_2 d_2 + \dots + q_{384}\, d_{384}
$$

For the first four positions of the question and note 193:

$$
(-0.107)(-0.088) + (0.017)(0.017) + (0.012)(0.042) + (-0.005)(0.014)
$$

$$
= 0.0094 + 0.0003 + 0.0005 - 0.0001 = 0.0101
$$

Do the same for all 384 positions, and the total is **0.745**. For note 187, the total is **0.754**.

So the dense vector gives the *wrong* note a slightly higher score. Why? For the model, both notes say almost the same thing: "an invoice was paid late". The invoice numbers are just noise to it.

### The sparse vector

A sparse vector is not made by a neural network. It is made by **counting**.

First, the text is cut into **tokens**, using a fixed dictionary. My model's dictionary has 30,522 tokens, so the sparse vector has 30,522 positions, one for each token. Long or unusual words are cut into pieces. The invoice number becomes:

```text
INV-2024-000193  ->  in | ##v | - | 202 | ##4 | - | 000 | ##19 | ##3
```

(The `##` means "this piece continues the previous one".)

Each token that appears in the text gets a weight at its position. All other positions stay zero. For the weight, I used:

$$
w = 1 + \ln(\text{count})
$$

where *count* is how many times the token appears in the text. A token that appears once gets:

$$
w = 1 + \ln 1 = 1 + 0 = 1
$$

The dash appears twice in the invoice number, so it gets:

$$
w = 1 + \ln 2 = 1 + 0.693 = 1.693
$$

Why use the log and not just the count? A word that appears 10 times should count more than a word that appears once, but not 10 times more. With the log, it gets $$1 + \ln 10 = 1 + 2.303 = 3.303$$, which is about 3 times more.

This is the full sparse vector of the question. The position is the token's number in the dictionary:

| Token | Position | Count | Weight |
|---|---|---|---|
| - | 1011 | 2 | 1.693 |
| in | 1999 | 1 | 1.000 |
| 000 | 2199 | 1 | 1.000 |
| late | 2397 | 1 | 1.000 |
| ##3 | 2509 | 1 | 1.000 |
| ##4 | 2549 | 1 | 1.000 |
| ##v | 2615 | 1 | 1.000 |
| paid | 3825 | 1 | 1.000 |
| ##19 | 16147 | 1 | 1.000 |
| 202 | 16798 | 1 | 1.000 |

Only 10 of the 30,522 positions are used. The share of zeros is:

$$
1 - \frac{10}{30{,}522} = 1 - 0.00033 = 0.99967 \approx 99.97\%
$$

Nobody stores 30,512 zeros. We only store the positions that are not zero, together with their weights. In Qdrant, it looks like this:

```python
from qdrant_client.models import SparseVector

SparseVector(
    indices=[1999, 2615, 1011, 16798, 2549, 2199, 16147, 2509, 3825, 2397],
    values=[1.0, 1.0, 1.693, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0],
)
```

The score is again a dot product. But now almost every product is something × 0 = 0, so only the tokens that appear in *both* texts count. In both notes, "in" appears twice ("Invoice" becomes `in ##vo ##ice` and "INV" becomes `in ##v`), so its weight in the notes is 1.693:

| Token | Question × note 193 | Question × note 187 |
|---|---|---|
| in | 1.000 × 1.693 = 1.693 | 1.000 × 1.693 = 1.693 |
| ##v | 1.000 × 1.000 = 1.000 | 1.000 × 1.000 = 1.000 |
| - | 1.693 × 1.693 = 2.867 | 1.693 × 1.693 = 2.867 |
| 202, ##4, 000 | 3 × 1.000 = 3.000 | 3 × 1.000 = 3.000 |
| ##19 | 1.000 × 1.000 = 1.000 | not in the note: 0 |
| ##3 | 1.000 × 1.000 = 1.000 | not in the note: 0 |
| paid, late | 2 × 1.000 = 2.000 | 2 × 1.000 = 2.000 |
| **Total** | **12.560** | **10.560** |

Now note 193 wins. The whole difference is:

$$
12.560 - 10.560 = 2.000
$$

and it comes from exactly two tokens, `##19` and `##3`, the pieces of the invoice number that only note 193 has. When I ran this in Qdrant, it returned the same two scores.

Here is the small function I used to build it:

```python
import math
from collections import Counter
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("all-MiniLM-L6-v2")
tokenizer = model.tokenizer   # the same tokenizer as the embedding model

def to_sparse(text):
    counts = Counter(tokenizer.convert_tokens_to_ids(tokenizer.tokenize(text.lower())))
    return SparseVector(indices=list(counts), values=[1 + math.log(n) for n in counts.values()])
```

### The other side: when sparse is wrong

Now a different question: *"Can I stay home if I feel unwell?"*, and two rules from a leave policy.

| Rule | Shared tokens | Sparse score | Dense score |
|---|---|---|---|
| "Employees who are sick should inform their manager as soon as possible." | none | 0.000 | **0.262** |
| "Employees can work from home up to 2 days per week with manager approval." | can, home | **2.000** | 0.251 |

The sparse vector picks the work-from-home rule, because it shares the words "can" and "home". It gives the sick-leave rule a score of exactly zero: "unwell" (`un ##well`) and "sick" are different tokens, and counting tokens can't know they mean the same thing.

The dense vector picks the sick-leave rule, because it learned from millions of sentences that "unwell" and "sick" are close in meaning. The margin is small (0.262 against 0.251), but it's the right answer.

So each vector fails where the other one is strong.

### The classic formula: BM25

My weight $$1 + \ln(\text{count})$$ is a simple version. The classic formula for sparse search is **BM25** (Robertson & Zaragoza, 2009). For each token that appears in both the question and the document, it computes:

$$
\text{IDF}(t) \times \frac{f \times (k_1 + 1)}{f + k_1 \times \left(1 - b + b \times \frac{\text{doc length}}{\text{average doc length}}\right)}
$$

and adds these up over all shared tokens. It looks scary, but it has only two ideas.

**Idea 1: rare words matter more.** That's the IDF part:

$$
\text{IDF}(t) = \ln\left(\frac{N - n + 0.5}{n + 0.5} + 1\right)
$$

$$N$$ is the number of documents, and $$n$$ is how many of them contain the token. I had 5 notes about invoices. The piece `##19` is in only 1 of them:

$$
\text{IDF}(\#\#19) = \ln\left(\frac{5 - 1 + 0.5}{1 + 0.5} + 1\right) = \ln\left(\frac{4.5}{1.5} + 1\right) = \ln(3 + 1) = \ln 4 = 1.386
$$

The word "paid" is in 3 of the 5 notes:

$$
\text{IDF}(\text{paid}) = \ln\left(\frac{5 - 3 + 0.5}{3 + 0.5} + 1\right) = \ln\left(\frac{2.5}{3.5} + 1\right) = \ln(1.714) = 0.539
$$

So the rare ID piece gets more than twice the weight of the common word. That's exactly what we want when someone searches for an invoice number.

**Idea 2: repeating a word helps, but less and less.** That's the fraction. $$f$$ is how many times the token appears in the document. With the usual settings $$k_1 = 1.2$$ and $$b = 0.75$$, and a document of average length (so the part in the big brackets is 1), the fraction becomes:

$$
\frac{f \times 2.2}{f + 1.2}
$$

| Count $$f$$ | BM25 fraction | My $$1 + \ln(f)$$ |
|---|---|---|
| 1 | 2.2 ÷ 2.2 = 1.000 | 1.000 |
| 2 | 4.4 ÷ 3.2 = 1.375 | 1.693 |
| 10 | 22 ÷ 11.2 = 1.964 | 3.303 |

Both grow slowly, but BM25 grows even slower and never goes above $$k_1 + 1 = 2.2$$. A document that repeats a word 100 times can't cheat its way to the top.

The last part, $$\frac{\text{doc length}}{\text{average doc length}}$$, makes long documents score a bit lower, because a long document contains many words just by being long.

### How much space do they need?

A dense vector stores 384 numbers, 4 bytes each:

$$
384 \times 4 = 1{,}536 \text{ bytes}
$$

A sparse vector stores only the pairs that are not zero. Each pair is a position (4 bytes) and a weight (4 bytes). For our question:

$$
10 \times (4 + 4) = 80 \text{ bytes}
$$

The sparse vector is much longer on paper (30,522 positions against 384), but much smaller in storage. A long document has more tokens, so its sparse vector grows. The dense vector is always 1,536 bytes.

### Side by side

| | Dense | Sparse |
|---|---|---|
| Length | 384 | 30,522 (the dictionary size) |
| Positions used | all 384 | only the tokens in the text (10 in our example) |
| Made by | a neural network | counting tokens |
| Can you read it? | no | yes, each position is a token |
| Good at | meaning, synonyms ("unwell" = "sick") | exact words, IDs, codes, names |
| Bad at | IDs and exact numbers | words with the same meaning |
| Storage | always 1,536 bytes | 8 bytes per token used |

### Using both

Since each one fails where the other is strong, the best search uses both. This is called **hybrid search**. You run both searches, then merge the two ranked lists. In my [Qdrant post]({{ site.baseurl }}{% post_url 2026-08-12-vector-database-qdrant %}), I showed how Qdrant does this with **Reciprocal Rank Fusion**, and how it found the right invoice when the dense search alone put the wrong one first.

### Final thoughts

Before this, "dense" and "sparse" were just two words in the Qdrant documentation to me. Calculating the scores by hand made it click. A dense vector is a summary of the meaning, written in a language only the model can read. A sparse vector is a list of words with weights, and you can read every part of it. Neither one is better. They answer different questions, and a good search engine asks both.

**References**

- Robertson, S., & Zaragoza, H. (2009). [The probabilistic relevance framework: BM25 and beyond](https://doi.org/10.1561/1500000019). *Foundations and Trends in Information Retrieval*, 4(1-2), 1-174.
- Reimers, N., & Gurevych, I. (2019). [Sentence-BERT: Sentence embeddings using Siamese BERT-networks](https://doi.org/10.18653/v1/D19-1410). *Proceedings of EMNLP-IJCNLP 2019*, 3980-3990.
- Qdrant, [Vectors](https://qdrant.tech/documentation/concepts/vectors/) (dense and sparse vectors).
- Qdrant, [What is a sparse vector?](https://qdrant.tech/articles/sparse-vectors/)
