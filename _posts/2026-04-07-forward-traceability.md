---
layout: post
title:  "Where Did It Go? Forward Traceability"
subtitle: "Probability, Monte Carlo and agents on a supply chain graph"
author: audhi
categories: [ project ]
tags: [ traceability, probability, python, graph ]
math: true
---
In early 2013, supermarkets in Ireland and the UK found horse meat in products that were sold as beef. The hard part was not the lab test. The hard part was the question that came next: how did it get there, and where else did it go? The answer was spread across many companies and several countries.

This is the everyday problem of **traceability**. EU food law even has a simple name for the minimum requirement: "one step back, one step forward". A company must know who supplied it, and who it sold to.

There are two directions, and they answer different questions:

- **Backward tracing:** "Where did this come from?" You use it to find the root cause.
- **Forward tracing:** "Where did this go?" You use it to decide what to recall, block or test.

This post is about forward tracing. I had a small experiment: take one suspicious lot, follow it through a production network, and estimate how likely it is that every downstream lot contains some of it. I tried three methods: an exact formula, Monte Carlo simulation, and an agent-based model. The three methods did not agree, and the reason is the most useful part of the story.

A quick note on the data. It comes from a real supply chain, with tens of millions of stock movements. I removed all IDs, and in this post the nodes are just dots. The numbers are real, but they come from one single trace, so please read them as an example, not as a general rule.

### The data is a graph

Every stock movement is an **event**: a batch is received, moved, blended, processed or sold. A **link** says that event A fed into event B, with a quantity. So the whole supply chain is a directed graph:

- **Node:** one event (a lot or batch)
- **Edge** u → v: material from u went into v
- **Weight** on the edge: how much of v came from u

Because material only moves forward in time, the graph should have no cycles, and that will be useful later.

### Step 1: finding everything downstream

The first task is easy to say: starting from one lot, find all the lots that can be reached. This is a breadth-first search, level by level. Level 0 is the source lot. Level 1 is everything it fed directly. Level 2 is everything those lots fed, and so on.

$$
F_{k+1} = \{\, v \;:\; (u,v) \in E,\ u \in F_k \,\} \setminus \text{Visited}
$$

The "Visited" part is important. Without it, a lot that can be reached by two different routes would be processed twice, and the search could even go in circles on messy data.

With 26 million links, a loop over single nodes would be very slow. Instead, each level is one **join** between the current frontier and the links table. The Python loop only runs once per level, so 10 levels means 10 joins.

```python
def transversal_forward(links, start_nodes, max_depth=2000):
    visited = set(start_nodes)
    frontier = list(dict.fromkeys(start_nodes))
    out = []

    for level in range(max_depth):
        if not frontier:
            break
        # one join: all edges that start from the current frontier
        step = links.join(pl.DataFrame({"id1_id": frontier}), on="id1_id", how="inner")
        if step.height == 0:
            break
        out.append(step.with_columns(pl.lit(level).alias("level")))

        children = step["id2_id"].unique().to_list()
        frontier = [c for c in children if c not in visited]
        visited.update(frontier)

    return pl.concat(out)
```

For this example I stopped at 10 levels. The result is a small graph: **203 nodes and 216 edges**. Here it is, with every node coloured by the contamination probability that we will calculate in a moment.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/traceability-forward-network.png" alt="Layered network of 203 nodes by forward level, colored by contamination probability" />
  <figcaption>Figure 1: The downstream network of one lot. The number of nodes grows fast at levels 9 and 10 (43 and 44 nodes), and most of them are pale: low risk.</figcaption>
</figure>

### Step 2: not everything downstream is equally risky

If you only follow the links, you will tell the business to recall 203 lots. That is safe, but it is also very expensive, and many of those lots may contain almost nothing from the source.

The data helps here. For every edge, we can calculate a **mass fraction**: how much of the target lot came from the source lot.

$$
w_{uv} = \min\left(1,\ \frac{q_{uv}}{a_v}\right)
$$

Here $$q_{uv}$$ is the quantity that moved from u to v, and $$a_v$$ is the total amount of v. For example, if 2 tons of lot u went into a 10-ton batch v, then w = 0.2. I clip the value at 1, because bad data sometimes says that more material moved than the lot contains.

In this trace, the weights look like this:

- 153 of the 216 edges (71%) have w = 1. The target is made entirely from the source, so there is no dilution.
- 24 edges have a weight below 0.1. That is heavy dilution: a little material mixed into a big batch.
- The average weight is 0.77, and the median is exactly 1.

### Step 3: the law of total probability

Now the key idea. A lot gets its material from several parents. If you pick a random unit of lot v, it came from exactly one parent. So the chances "it came from parent A", "it came from parent B" and so on cannot happen together, and they add up. This is the law of total probability.

The chance that a unit of v is contaminated is then the sum, over all parents, of "the chance it came from this parent" times "the chance this parent is contaminated":

$$
P(v) = \sum_{u \,\in\, \text{parents}(v)} w_{uv}\; e^{-\lambda\, \Delta t_{uv}}\; \tau\; P(u), \qquad P(s) = 1
$$

The first part, $$w_{uv}$$, is the mass fraction from above. The source lot s has probability 1. The other two terms are optional knobs:

- $$e^{-\lambda\,\Delta t}$$ lets the risk fade with the days between two events (for example, a pathogen that dies over time). I set $$\lambda = 0$$, so there is no decay.
- $$\tau$$ is a transfer factor for losses at each step. I set it to 1.

Here is a tiny example you can do by hand. Lot A is the contaminated source. Lot B gets 30% of its material from A. Lot C is made 100% from A. Lot D gets 50% from B, 20% from C and 30% from a clean lot.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/traceability-toy-example.png" alt="Small example network with a source lot, nodes B, C, D and a clean lot, with weights on the edges and probabilities under the nodes" />
  <figcaption>Figure 2: A small example. The rest of B's material (70%) comes from other clean sources, which are not drawn.</figcaption>
</figure>

So P(B) = 0.3 and P(C) = 1, and for D:

$$
P(D) = 0.5 \times 0.3 \;+\; 0.2 \times 1 \;+\; 0.3 \times 0 \;=\; 0.35
$$

Notice that D is only 35% likely to contain the source, even though C, one of its parents, is 100% contaminated. C is just a small part of D.

There is one practical problem. To calculate P(v), you must already know P(u) for all parents. So we need to process the nodes in an order where parents always come before children. Because the graph has no cycles, such an order exists, and it is called a **topological order**. I used Kahn's algorithm: start with the nodes that have no parents, and remove them one by one, adding a child to the queue when its last parent is done.

```python
prob = {node: 0.0 for node in nodes}
prob[source] = 1.0

for node in topo_order:
    if node == source:
        continue
    prob[node] = sum(
        weight * math.exp(-lambda_decay * max(delta_days, 0)) * transfer * prob[parent]
        for parent, weight, delta_days in parents[node]
        if weight > 0
    )
```

(The full code computes `delta_days` from the two process dates of each edge. I simplified that line here.)

### What the numbers say

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/traceability-dilution-by-level.png" alt="Dot plot of contamination probability by forward level with the average of each level as a horizontal line" />
  <figcaption>Figure 3: Risk is diluted as it travels. The average probability falls from 1.0 at the start to about 0.04 at levels 9 and 10.</figcaption>
</figure>

Out of 203 nodes:

- 197 have a probability above zero, and 47 have a probability of 0.5 or higher.
- 26 nodes are practically certain (0.99 or more).
- 123 nodes have a probability between 0 and 0.1.
- The average probability falls from 1.0 at the first levels to about 0.04 at levels 9 and 10.

If you add up all the probabilities, you get about **48**. That is the expected number of lots that contain material from the source. So instead of "recall 203 lots", the data says "about 48 lots are really affected, and here is a ranked list".

But there is a trap. Levels 9 and 10 hold 87 nodes, which is more than 40% of the graph, and each of them has a tiny risk. Together they add up to only about 3.8 expected lots, but if the contaminant is dangerous, even a 3% chance on a lot that goes to customers can be too much. This is a business decision, not a math one. The math only makes the trade-off visible.

### Step 4: Monte Carlo

If we have an exact formula, why simulate? There are two reasons. First, the formula only gives you a probability per node. It cannot tell you, for example, "if lot X turns out to be contaminated, what else is probably contaminated too?", because it does not keep whole scenarios together. Second, once you add real-life rules (detection, thresholds, recalls), there is often no neat formula any more, and simulation is the way forward.

The method is simple. In each run, we go through the nodes in topological order. For each node, we add up the weights of its parents that are contaminated **in this run**, and roll a dice against that number. If it hits, the node is contaminated. We repeat this 100,000 times and count.

$$
\hat{p} = \frac{\text{count}}{n}, \qquad \text{SE}(\hat{p}) = \sqrt{\frac{p\,(1-p)}{n}}
$$

The standard error tells us how much to trust the estimate. With n = 100,000, the worst case (p = 0.5) is about 0.0016. The gap between this and the exact formula in my data is small: the average difference is 0.0006.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/traceability-monte-carlo-convergence.png" alt="Line chart showing the Monte Carlo estimate converging to the exact probability of 0.531 as the number of simulations grows" />
  <figcaption>Figure 4: One node, exact probability 0.531. After 10 runs the estimate is still wild. After a few thousand it sits on the exact answer. I ran 20,000 runs for this chart.</figcaption>
</figure>

This agreement is not luck. When the weights into a node add up to 1 or less, rolling a dice against "the sum of the weights of contaminated parents" gives, on average, exactly the same answer as the formula. Monte Carlo is just the formula, played many times.

### Step 5: the agent-based model

The third method treats every node as an **agent** with a small state: contaminated or not, a contamination level, detected, recalled, and active. Time moves in steps. At each step, an agent looks at its contaminated parents and rolls a dice. Other rules can be added on top: a contaminated lot can be detected with a probability that grows with its level, and a detected lot can stop its whole downstream branch (a recall).

This is the real value of the agent-based approach: it is a laboratory for "what if" questions. What if we test 5% of the lots? What if we recall after 3 days instead of 10? In my experiment, I switched off detection and recall, so that I could first check whether the model gives the same probabilities as the other two.

It did not.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/traceability-method-comparison.png" alt="Two scatter plots comparing exact probabilities with Monte Carlo (points on the diagonal) and agent-based (points scattered away from the diagonal)" />
  <figcaption>Figure 5: Monte Carlo lands on the diagonal. The agent-based model does not: it is too high for 28 nodes and too low for 65 (differences above 0.02).</figcaption>
</figure>

For one node with an exact probability of 0.531, the agent-based model said 0.95. To find out why, I rebuilt the model from the saved edge data (my copy matched the saved results, within normal random noise), and then changed one thing: the number of steps.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/traceability-abm-steps.png" alt="Line chart of the agent-based estimate for one node versus the number of steps, rising from 0 to almost 1, crossing the exact value of 0.531 at about 6 steps" />
  <figcaption>Figure 6: The agent-based answer for the same node depends on how long you run it. The exact answer does not.</figcaption>
</figure>

The answer is 0 for the first four steps, and then it climbs to almost 1. This node is five levels away from the source, so nothing can reach it before step 5. That is the first problem: contamination moves one level per step, so the answer depends on the number of steps.

I think there are two more reasons, but I only tested the first one directly:

1. **Re-rolling.** A node that is not yet contaminated rolls the dice again at every step. A 53% chance, rolled again and again, goes towards 100%.
2. **Dilution counted twice.** The model multiplies the weight by the parent's contamination *level* and also requires the parent to be contaminated. The weight already tells us how much of the node came from the parent, and the level already includes the dilution from earlier steps.

The lesson is simple. An agent-based model is flexible, but it does not give you a correct answer just because it looks realistic. In this case, the exact formula was my reference: without it, I would have trusted 0.95. A likely fix is to roll only once per node, in topological order, which is exactly what the Monte Carlo version does.

### What I take from this

- **Traceability is a graph problem first.** Before any probability, you need clean links between events. Most of the effort goes into data quality: missing links, wrong units, negative quantities and weights above 1.
- **Mass balance is a good prior.** "How much of this lot came from that lot" is data you often already have, and it turns a yes/no question into a ranked list.
- **Use three methods if you can.** The exact formula is fast and a good reference. Monte Carlo gives you full scenarios. The agent-based model lets you test actions. When they disagree, you learn something.
- **Know what the number means.** My "probability" is really the expected share of a lot that comes from the source. It assumes that material is well mixed in each batch, that the weights are right, and that every movement was recorded. If one of these is wrong, the ranking will be wrong too.

The next step I want to try is the one that I switched off: detection and recall. Then the model can answer the question that matters to the business: how fast do we need to act, and how many tests do we need, to keep the affected volume under a limit?

**References**
- Regulation (EC) No 178/2002 of the European Parliament and of the Council (General Food Law), Article 18: Traceability.
- Metropolis, N., & Ulam, S. (1949). The Monte Carlo method. *Journal of the American Statistical Association*.
- Kahn, A. B. (1962). Topological sorting of large networks. *Communications of the ACM*.
