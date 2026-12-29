---
layout: post
title:  "Vector Databases Explained with Qdrant: Search by Meaning, Not by Words"
subtitle: "How an AI agent finds the right paragraph, with real scores, simple math, and three traps I hit at work"
author: audhi
categories: [ article ]
tags: [ vector database, qdrant, ai agent, python ]
math: true
---
Imagine you ask a chatbot at your office: *"Can I stay home if I feel unwell?"*

The answer is in the company policy. But the policy never uses the words "stay home" or "unwell". It says *"Employees who are sick should inform their manager"*. A normal keyword search would miss it. Worse, it might return the work-from-home rule, because that one contains the word "home".

This is the problem a **vector database** solves. It doesn't search for words. It searches for *meaning*. I needed one at work: an AI agent had to find the right part of long technical reports before answering a question. I used **Qdrant**, a free, open-source vector database. This post shows how it works with a tiny example that you can run yourself.

### Step 1: turn text into numbers

A computer can't compare meanings directly. So first, we use an **embedding model** to turn each piece of text into a list of numbers, called a **vector**. I used `all-MiniLM-L6-v2`, a small free model that runs on a laptop. It turns any sentence into exactly **384 numbers**.

Here are the first five numbers for one sentence:

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("all-MiniLM-L6-v2")
vector = model.encode("Employees receive 14 days of annual leave per year.")
print(len(vector), vector[:5].round(3))
# 384 [ 0.051  0.053  0.059  0.042 -0.028]
```

One number alone means nothing. The magic is in the full list: sentences with similar meaning get similar lists. You can think of each vector as an address on a huge map with 384 directions. "Sick" and "unwell" live in the same neighborhood.

### Step 2: measure how close two vectors are

To compare two vectors, we use **cosine similarity**. It measures the angle between two arrows. Same direction gives 1, unrelated gives about 0.

$$
\cos(a, b) = \frac{a \cdot b}{\lVert a \rVert \times \lVert b \rVert}
$$

Let me show it with 3 numbers instead of 384. Take three vectors:

$$
a = (0.6,\ 0.8,\ 0) \qquad b = (0.8,\ 0.6,\ 0) \qquad c = (0,\ 0.6,\ 0.8)
$$

The top part is the **dot product**: multiply number by number, then add.

$$
a \cdot b = 0.6 \times 0.8 + 0.8 \times 0.6 + 0 \times 0 = 0.48 + 0.48 + 0 = 0.96
$$

$$
a \cdot c = 0.6 \times 0 + 0.8 \times 0.6 + 0 \times 0.8 = 0 + 0.48 + 0 = 0.48
$$

The bottom part is the length of each vector. For $$a$$:

$$
\lVert a \rVert = \sqrt{0.6^2 + 0.8^2 + 0^2} = \sqrt{0.36 + 0.64} = \sqrt{1} = 1
$$

All three vectors have length 1, so the bottom part is $$1 \times 1 = 1$$. That gives $$\cos(a, b) = 0.96$$ (very close) and $$\cos(a, c) = 0.48$$ (not so close).

This is not luck. The model makes every vector exactly length 1 (this is called **normalizing**). For example, $$(3, 4)$$ has length $$\sqrt{9 + 16} = 5$$, so we divide by 5 and get $$(0.6, 0.8)$$. After that, cosine similarity is just the dot product, which is very fast to compute.

### Step 3: store the vectors in Qdrant

Qdrant keeps vectors in a **collection** (like a table). Each row is called a **point**, and a point has three parts:

- an **id**, like `0`, `1`, `2`
- the **vector**, the 384 numbers you search *by*
- the **payload**, normal data you get *back*: the original text, the source, any labels

The payload matters because you can't turn a vector back into words. If you don't store the text, you only get back numbers.

You can run Qdrant with Docker (`docker run -p 6333:6333 qdrant/qdrant`, see my [Docker post]({{ site.baseurl }}{% post_url 2026-09-06-dockerfile-vs-docker-compose %})). For a quick try, `QdrantClient(":memory:")` works with no server at all.

My test document was a short, made-up leave policy:

```text
# Company Leave Policy

## Annual Leave
Employees receive 14 days of annual leave per year.
Annual leave should be requested at least 3 working days before the planned leave date.

## Sick Leave
Employees who are sick should inform their manager as soon as possible.
A medical certificate may be required for sick leave.

## Work From Home
Employees can work from home up to 2 days per week with manager approval.
```

I split it at every empty line. That gave 9 small pieces of text, called **chunks** (the headings became chunks too). Then I put them into Qdrant:

```python
from pathlib import Path
from qdrant_client import QdrantClient
from qdrant_client.models import Distance, VectorParams, PointStruct

client = QdrantClient("http://localhost:6333")
client.create_collection(
    collection_name="company_knowledge",
    vectors_config=VectorParams(size=384, distance=Distance.COSINE),
)

text = Path("knowledge.md").read_text(encoding="utf-8")
chunks = [c.strip() for c in text.split("\n\n") if c.strip()]
vectors = model.encode(chunks)

client.upsert(
    collection_name="company_knowledge",
    points=[
        PointStruct(id=i, vector=v.tolist(), payload={"text": chunk, "source": "knowledge.md"})
        for i, (chunk, v) in enumerate(zip(chunks, vectors))
    ],
)
```

Two settings must match the model: `size=384` (the model gives 384 numbers) and `Distance.COSINE` (the measure from step 2).

### Step 4: search

A question goes through the **same model**, and Qdrant returns the chunks with the closest vectors.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/qdrant-store-search.png" alt="Diagram with two rows. Store row: a text chunk goes into the embedding model all-MiniLM-L6-v2, which gives a vector of 384 numbers starting with 0.051, 0.053, 0.059, and the vector is saved in Qdrant as a point with id, vector and payload. Search row: a question goes into the same model, gives a query vector of 384 numbers, which is compared in Qdrant. The closest chunks are 14 days of annual leave with score 0.869, request 3 days before with 0.631, and work from home with 0.551." />
  <figcaption>Figure 1: Storing and searching. The text and the question must go through the same embedding model.</figcaption>
</figure>

```python
question = "How many annual leave days do employees get?"
results = client.query_points(
    collection_name="company_knowledge",
    query=model.encode(question).tolist(),
    limit=3,
)
for point in results.points:
    print(round(point.score, 3), point.payload["text"])
```

```text
0.869 Employees receive 14 days of annual leave per year.
0.631 Annual leave should be requested at least 3 working days before the planned leave date.
0.551 Employees can work from home up to 2 days per week with manager approval.
```

The right answer is at the top with a clear gap. Now the question from the start:

```text
Q: Can I stay home if I feel unwell?
0.384 A medical certificate may be required for sick leave.
0.288 ## Sick Leave
0.262 Employees who are sick should inform their manager as soon as possible.
```

All three results are about sick leave, and none of them contain "stay home" or "unwell". The work-from-home rule, which does contain the word "home", is not in the top three. That's search by meaning.

In a real AI agent, this is the first half of the job. The agent takes these chunks, gives them to a language model together with the question, and the language model writes the answer. This pattern is called **RAG** (retrieval-augmented generation).

The easy example worked. Then I moved to real reports at work, and I hit three traps.

### Trap 1: the vector doesn't see numbers

I asked a few questions with wrong numbers:

```text
Q: Do employees get 30 days of annual leave?
0.711 Employees receive 14 days of annual leave per year.

Q: Do employees get 100 days of annual leave?
0.754 Employees receive 14 days of annual leave per year.
```

It still returns the 14-day rule with a high score. Then I compared the 14-day sentence directly with other sentences:

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/qdrant-number-blindness.png" alt="Horizontal bar chart of cosine similarity to the sentence Employees receive 14 days of annual leave per year. Wrong numbers score high: 15 days 0.912, 30 days 0.801, 100 days 0.793. Same meaning in other words scores lower: fourteen days off each year 0.747, two weeks of paid holiday every year 0.602. Different topics score lowest: work from home 0.519, office canteen 0.230." />
  <figcaption>Figure 2: The sentence with "100 days" (wrong) is closer to the original than "fourteen days off" (same meaning). Real scores from all-MiniLM-L6-v2.</figcaption>
</figure>

A sentence with the wrong number (100 days, 0.793) scores higher than a sentence with the *same* meaning in other words (0.747). The model learned that "X days of annual leave" sentences are about the same topic. It never learned that 14 and 100 are very different.

**The fix: keep numbers in the payload, and filter on them.** Qdrant filters are exact, like a `WHERE` clause in SQL:

```python
from qdrant_client.models import Filter, FieldCondition, Range

# payload example: {"text": "...", "leave_type": "annual", "notice_days": 3}
points, _ = client.scroll(
    collection_name="leave_policy",
    scroll_filter=Filter(must=[FieldCondition(key="notice_days", range=Range(gt=2))]),
)
# -> only "Annual leave should be requested at least 3 working days before ..."
```

You can also mix both: search by meaning, but only inside `leave_type = "sick"`. My rule now: **the vector finds the right paragraph, the payload gives the exact value.**

### Trap 2: IDs break into pieces

The real reports were full of codes and IDs. The model reads text as **tokens**, pieces from a fixed dictionary of 30,522 entries. Normal words are one token each. IDs are not:

```text
"Employees receive 14 days of annual leave per year."
-> employees | receive | 14 | days | of | annual | leave | per | year | .      (10 tokens)

"INV-2024-000187"
-> in | ##v | - | 202 | ##4 | - | 000 | ##18 | ##7                              (9 tokens)
```

An invoice number becomes nine small pieces that mean nothing. Two invoice numbers look almost the same to the model. I tested this with five made-up notes about invoices:

```text
Q: Why was invoice INV-2024-000193 paid late?

Rank   Dense (meaning)   Sparse (exact words)   Hybrid
1      000811  (wrong)   000193                 000193
2      000193            000187                 000811
3      000187            000811                 000187
```

Dense search alone put invoice **000811** at the top. That's the one that was paid *on time*, the worst possible answer.

**The fix: hybrid search.** Qdrant can keep two vectors on each point:

- a **dense** vector (our 384 numbers) for meaning
- a **sparse** vector for exact words. It is mostly zeros, with one position for each word that appears in the text. So the exact ID pieces `##19` and `##3` can match.

Want to see what these two vectors actually look like, with every calculation? I wrote a separate post about it: [Dense vs Sparse Vectors]({{ site.baseurl }}{% post_url 2026-11-21-dense-vs-sparse-vectors %}).

Then Qdrant merges the two ranked lists with **Reciprocal Rank Fusion (RRF)** (Cormack et al., 2009). Each result gets points based on its *rank* in each list, not its score:

$$
\text{RRF}(d) = \sum_{\text{lists}} \frac{1}{k + \text{rank}(d)}
$$

With Qdrant's default setting, a result at rank $$r$$ gets $$\frac{1}{r + 1}$$ points from each list. For the table above:

$$
\text{000193: } \frac{1}{2 + 1} + \frac{1}{1 + 1} = 0.333 + 0.500 = 0.833
$$

$$
\text{000811: } \frac{1}{1 + 1} + \frac{1}{3 + 1} = 0.500 + 0.250 = 0.750
$$

$$
\text{000187: } \frac{1}{3 + 1} + \frac{1}{2 + 1} = 0.250 + 0.333 = 0.583
$$

The right invoice wins, because it ranked well in *both* lists. These are exactly the scores Qdrant returned. Why ranks and not scores? Dense scores are between 0 and 1, and my sparse scores went from 1 to 17. You can't add them directly, but you can always add ranks.

```python
from qdrant_client.models import Prefetch, FusionQuery, Fusion

results = client.query_points(
    collection_name="invoices",
    prefetch=[
        Prefetch(query=dense_vector, using="dense", limit=10),    # 384 numbers from the model
        Prefetch(query=sparse_vector, using="words", limit=10),   # word positions and weights
    ],
    query=FusionQuery(fusion=Fusion.RRF),
    limit=3,
)
```

### Trap 3: the model silently stops reading

`all-MiniLM-L6-v2` reads at most **256 tokens**. Everything after that is cut off. No error, no warning. You get a normal-looking vector back.

I tested it with a paragraph of 320 words. It had 340 tokens, so more than 80 tokens at the end were simply never read.

At work it was much worse. One report had about **23,000 tokens**. If I had embedded the whole report as one vector, the model would have read only:

$$
\frac{256}{23{,}345} \approx 1.1\%
$$

of it. The rest would be invisible to search.

Technical text is also "heavier" than normal English. Plain English is about 1.16 tokens per word. The reports were 2.61 tokens per word, because every code breaks into pieces (like the invoice number above). So "200 words per chunk" is not a safe rule. **Count tokens with the model's own tokenizer.** In the end I aimed for chunks of about 160 tokens and never more than 256.

### How big does it get?

Each number in a vector is a 4-byte float. One vector is:

$$
384 \times 4 \text{ bytes} = 1{,}536 \text{ bytes} \approx 1.5 \text{ KB}
$$

One million chunks:

$$
1{,}000{,}000 \times 1{,}536 \text{ bytes} \approx 1.5 \text{ GB}
$$

That's only the vectors, without payload and index. It fits in the memory of a normal server. Qdrant can also compress vectors (called quantization) if it gets too big.

### What I learned

1. **A vector database searches by meaning.** It finds "sick" when you type "unwell". This is its superpower.
2. **It doesn't understand numbers or IDs.** Put exact values in the payload and use filters. Add sparse vectors when people search for codes.
3. **Always store the original text in the payload.** The vector is for finding. The text is for reading.
4. **Watch the token limit.** Nothing warns you when text is cut. Count tokens, and keep chunks well under the limit.
5. **Test with wrong answers, not only right ones.** My easy test looked perfect. The "100 days" question and the wrong invoice showed the real weaknesses.

### Final thoughts

A vector database felt like magic at first. Type a question in normal words, and the right paragraph comes back. And for meaning, it really is that good. But it's not a normal database. It's very good at "what is this about?" and bad at "what is the exact value?". Once I used each part for its own job (vectors for meaning, payload and filters for facts, sparse vectors for IDs), the AI agent finally started to find the right paragraphs.

**References**

- Qdrant, [Documentation](https://qdrant.tech/documentation/), [Filtering](https://qdrant.tech/documentation/concepts/filtering/) and [Hybrid queries](https://qdrant.tech/documentation/concepts/hybrid-queries/).
- Reimers, N., & Gurevych, I. (2019). [Sentence-BERT: Sentence embeddings using Siamese BERT-networks](https://doi.org/10.18653/v1/D19-1410). *Proceedings of EMNLP-IJCNLP 2019*, 3980-3990.
- Sentence Transformers, [all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) model card.
- Cormack, G. V., Clarke, C. L. A., & Büttcher, S. (2009). [Reciprocal rank fusion outperforms Condorcet and individual rank learning methods](https://doi.org/10.1145/1571941.1572114). *Proceedings of SIGIR 2009*, 758-759.
