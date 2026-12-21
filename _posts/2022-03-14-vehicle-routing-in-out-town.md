---
layout: post
title:  "Which Truck Goes Where?"
subtitle: "Planning in-town and out-of-town deliveries with integer programming"
author: audhi
categories: [ article ]
tags: [ optimization, python, logistics ]
math: true
---
Imagine you are the planner at a distribution depot. It is seven in the morning. Ten distributors have sent their orders, and you have a yard full of trucks: some belong to your company, and some you can rent from vendors. Some distributors are in the same city, and a truck can visit them two or three times in a day. Others are 40 or 60 km away, and one trip takes the whole day.

Who gets which truck? How many trips? When should you rent a vendor's truck, which costs more? Many planners answer with experience and a spreadsheet. That works, until the orders, the trucks and the costs all change every day.

This post is about one way to answer with math. I worked on a supply planning project in logistics, and I built a small optimization model in Python, with one version for **in-town** deliveries and one for **out-of-town** deliveries. Here I explain both with a small sample dataset from the project folder (distributors A to J, and trucks P1 to P5 and V1 to V5). These are sample numbers, not the real company data.

### Is this the vehicle routing problem?

Almost, but not exactly, and the difference is worth a minute.

The classic **vehicle routing problem (VRP)** was introduced by Dantzig and Ramser in 1959 under the name "truck dispatching problem". One truck leaves the depot, visits *several* customers in some order, and comes back. The hard part is the **order of the stops**. With only 20 stops, there are more possible orders than seconds since the Big Bang.

In my project, the model uses direct trips: each trip goes from the depot to **one** distributor and back, with a full truckload. There is no order of stops to choose. The question becomes simpler to say and still hard to solve:

> How many trips should each truck make to each distributor, so that every order is covered at the lowest cost?

That is a *vehicle assignment* problem, a close cousin of the VRP. It can be written as an **integer linear program**, and a solver can find the best answer.

Why not just try everything? One of my notebooks starts with exactly this idea: list all possible groups of items. For five items (A to E), it prints 31 groups. It looks fine, but the number doubles with each new item:

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/vrp-combinations.png" alt="Number of possible groups of distributors, 2 to the power n minus 1, growing from 31 for 5 distributors to over a billion for 30" />
  <figcaption>Figure 1: With n distributors, there are 2ⁿ − 1 possible groups. At 30 distributors, it is more than a billion, and that is before we choose trucks.</figcaption>
</figure>

A solver does not try everything. It uses smart rules to throw away most of the bad options. I used PuLP, a Python library, with the free CBC solver.

### The sample

Ten distributors (A to J), one depot (O). The demand is in kg:

| Distributor | A | B | C | D | E | F | G | H | I | J |
|---|---|---|---|---|---|---|---|---|---|---|
| Demand (kg) | 1,000 | 400 | 1,200 | 1,100 | 50 | 1,950 | 700 | 1,500 | 250 | 1,300 |
| Distance (km) | 30 | 55 | 30 | 40 | 25 | 45 | 60 | 55 | 30 | 40 |
| One trip, in-town case (hours) | 2 | 3.5 | 2.5 | 1 | 2 | 3 | 1.5 | 1.5 | 2 | 1 |

The same total demand is 9,450 kg. (The sample uses the same orders for both cases, so we can compare them. The distances are for the out-of-town case, and the hours are for the in-town case.) The fleet has two groups, each with five truck types:

| Type | P1 | P2 | P3 | P4 | P5 | V1 | V2 | V3 | V4 | V5 |
|---|---|---|---|---|---|---|---|---|---|---|
| Owner | own | own | own | own | own | vendor | vendor | vendor | vendor | vendor |
| Capacity (kg) | 100 | 200 | 300 | 400 | 500 | 100 | 200 | 300 | 400 | 500 |
| Trucks available | 10 | 5 | 7 | 4 | 1 | 10 | 15 | 10 | 10 | 15 |

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/vrp-hub-and-spoke.png" alt="Hub and spoke map: the depot O in the center and ten distributors A to J around it at distances from 25 to 60 km, with the size of each dot showing demand" style="max-width: 560px" />
  <figcaption>Figure 2: The depot (orange) and ten distributors. The distance from the center is the real distance in km, the size of the dot is the demand, and the dotted rings are 20, 40 and 60 km.</figcaption>
</figure>

In the project, each distributor was tagged as *in-town* or *out-town*, and the two groups were planned one after the other. I solved the in-town plan first, then I took the trucks it used out of the pool, and gave the rest to the out-of-town plan. Let me start with the out-of-town case, because it is simpler.

### Out-of-town: one truck, one trip

Far away, the model lets a truck make **one trip per day**. So the decision is a count: how many trucks of each type go to each distributor.

Let $$i$$ be a truck type and $$j$$ a distributor. The decision is

$$
x_{ij} = \text{number of trucks of type } i \text{ sent to distributor } j \qquad (x_{ij} \in \{0, 1, 2, \dots\})
$$

The cost of one trip is the distance times a price per km. In the sample, an own truck costs Rp 1,500 per km and a vendor truck costs **double**, Rp 3,000 per km:

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/vrp-cost-per-trip.png" alt="Line chart of the cost of one trip against distance for an own truck at Rp 1,500 per km and a vendor truck at Rp 3,000 per km" />
  <figcaption>Figure 3: The cost of one trip. The dots are the real distances in the sample. A vendor trip always costs twice as much as an own trip to the same place.</figcaption>
</figure>

Now we need four more symbols: $$c_{ij}$$ is the cost of one trip, $$q_i$$ is the truck capacity, $$a_i$$ is the number of trucks available, and $$d_j$$ is the demand. The model is:

$$
\min \;\; \sum_{i}\sum_{j} c_{ij}\, x_{ij} \;+\; \sum_{i} s_i \Big( a_i - \sum_{j} x_{ij} \Big)
$$

subject to

$$
\begin{aligned}
\sum_{j} x_{ij} &\le a_i && \text{for every truck type } i \quad \text{(do not use more trucks than you have)}\\
\sum_{i} q_i\, x_{ij} &\ge d_j && \text{for every distributor } j \quad \text{(cover every order)}\\
\sum_{i}\sum_{j} q_i\, x_{ij} &\le 1.1 \sum_{j} d_j && \text{(do not send more than 110\% of the total demand)}
\end{aligned}
$$

The first part of the objective is the cost of the trips. The second part, with $$s_i$$, is a "standby cost" for trucks that stay unused. In the out-of-town sample, an unused vendor truck costs Rp 1,000, and an unused own truck costs nothing. The last constraint is a safety rule, so that the solver does not send a lot of unneeded trucks.

The model is only a few lines in PuLP:

```python
import pandas as pd
import pulp

# Data (the files use ';' and some have a BOM, so use utf-8-sig)
read = lambda f: pd.read_csv(f, sep=";", encoding="utf-8-sig")
dem   = read("df-distributor-demand.csv").set_index("DISTRIBUTOR")["DEMAND"]
cap   = read("df-vehicle-capacity.csv").set_index("VEHICLE")["CAPACITY"]
avail = read("df-vehicle-availability.csv").set_index("VEHICLE")["AVAILABLE"]
cost  = read("df-delivery-cost.csv")
c = cost[cost["TYPE"] == "delivery"].pivot_table(index="VEHICLE", columns="TO", values="PRICE")
s = cost[cost["TYPE"] == "standby"].groupby("VEHICLE")["PRICE"].first()

V, D = list(cap.index), list(dem.index)

model = pulp.LpProblem("out_town", pulp.LpMinimize)
x = pulp.LpVariable.dicts("x", [(i, j) for i in V for j in D], lowBound=0, cat="Integer")

# Objective: cost of trips + cost of trucks that stay at the depot
model += (pulp.lpSum(c.loc[i, j] * x[i, j] for i in V for j in D)
          + pulp.lpSum(s[i] * (avail[i] - pulp.lpSum(x[i, j] for j in D)) for i in V))

# Constraints
for i in V:
    model += pulp.lpSum(x[i, j] for j in D) <= avail[i]
for j in D:
    model += pulp.lpSum(cap[i] * x[i, j] for i in V) >= dem[j]
model += pulp.lpSum(cap[i] * x[i, j] for i in V for j in D) <= 1.1 * dem.sum()

model.solve(pulp.PULP_CBC_CMD(msg=0))
print(pulp.LpStatus[model.status], pulp.value(model.objective))   # Optimal 2202500.0
```

(I tested this with PuLP 2.9. In newer PuLP 3.x versions, `LpVariable.dicts` has been removed, so you need to create the variables in a loop.)

### What the solver decided

The solver finds the best plan in a fraction of a second. But first, a quick check that explains why the problem is interesting at all. How much can our own trucks carry in one round?

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/vrp-outtown-cost.png" alt="Left: own fleet capacity of 6,200 kg compared with total demand of 9,450 kg. Right: total cost of vendor trucks only, Rp 2.93 million, compared with the best mix, Rp 2.20 million, which is 25% cheaper" />
  <figcaption>Figure 4: Left: the own fleet can carry 6,200 kg, and the demand is 9,450 kg. Right: the best mix costs 25% less than using only vendor trucks.</figcaption>
</figure>

Own trucks alone are **not enough**: with all of them, we can carry 6,200 kg, and we need 9,450 kg. (The solver says the problem is infeasible, if we only allow own trucks.) So we must rent. Renting everything is possible, but the same model gives a cost of **Rp 2,932,000** for it. The optimal mix costs **Rp 2,202,500**, which is **25% cheaper**.

Here is the plan, as the number of kg that each truck type delivers to each distributor:

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/vrp-outtown-solution.png" alt="Stacked bar chart of kg delivered to each distributor, split by truck type, with a mark for the demand of each distributor" />
  <figcaption>Figure 5: The out-of-town plan. Each bar is one distributor, split by the truck types that go there. The grey marks show the demand. The bars end almost exactly on the marks.</figcaption>
</figure>

And the same plan as a list of trucks:

| Type | Own or vendor | Used / available | Goes to |
|---|---|---|---|
| P1 (100 kg) | own | 1 / 10 | E |
| P2 (200 kg) | own | 2 / 5 | C, D |
| P3 (300 kg) | own | **7 / 7** | F ×2, G, H ×2, I, J |
| P4 (400 kg) | own | **4 / 4** | B, F, G, H |
| P5 (500 kg) | own | **1 / 1** | H |
| V4 (400 kg) | vendor | 1 / 10 | D |
| V5 (500 kg) | vendor | 9 / 15 | A ×2, C ×2, D, F ×2, J ×2 |

In total: 25 trips, 15 by own trucks and 10 by vendors. Some things I like about this answer:

- **The big own trucks are all used** (P3, P4, P5), while the small ones (P1, P2) mostly stay home. In this sample, a trip costs the same for every own truck, whatever its size, so a bigger truck is simply a better deal.
- **The rented trucks are the big ones too** (V4 and V5), for the same reason. The solver rents only what it must.
- **It fits the orders very well.** The plan delivers 9,600 kg for 9,450 kg of demand. Only three distributors get more than they asked: E (100 kg for 50 kg), F (2,000 for 1,950) and I (300 for 250). Our smallest truck carries 100 kg, so E *cannot* get less than 100.

How strict should the "110%" rule be? I tried different values. The cost stays at Rp 2,202,500 for every limit from 102% to 200%. Below 102%, the problem has no answer at all, because with these fixed truck sizes the smallest possible extra is 150 kg (1.6%). So in the out-of-town case, the rule is not what drives the plan. Keep this in mind, because it is *not* true for the in-town case.

### In-town: one truck, many trips

In the city, the story changes. A trip takes one to three and a half hours, so a truck can do several in a working day. Now we count **trips**, and the limit is not the number of trucks but the **hours in the day**.

Each truck is its own item here (the sample has 87: 27 own and 60 from vendors). Let $$x_{ij}$$ be the number of trips that truck $$i$$ makes to distributor $$j$$, $$t_j$$ the hours of one trip, and $$T_i = 8$$ the length of the day:

$$
\sum_{j} t_j \, x_{ij} \;\le\; T_i
$$

That one line is the main difference with the out-of-town model. Everything else looks the same, with a new idea in the cost: instead of a fixed fee for a truck that stays at the depot, the standby cost is **per unused hour**, $$s_i \big( T_i - \sum_j t_j x_{ij} \big)$$. The sample costs are:

| | Cost of a trip | Cost of an idle hour |
|---|---|---|
| Own truck (P) | 10 | 1,000 |
| Vendor truck (V) | 1,000 | 10 |

This says: our own trucks and drivers are paid anyway, so an idle hour is a waste, but a trip is cheap. A vendor truck is the opposite: nothing to pay when it is not used, but expensive when it is.

The code only changes in a few lines:

```python
# t[i, j]: hours of one trip, T[i]: hours in the day, cd[i]: cost of a trip, cs[i]: cost of an idle hour
model = pulp.LpProblem("in_town", pulp.LpMinimize)
x = pulp.LpVariable.dicts("x", [(i, j) for i in V for j in D], lowBound=0, cat="Integer")

model += (pulp.lpSum(cd[i] * x[i, j] for i in V for j in D)
          + pulp.lpSum(cs[i] * (T[i] - pulp.lpSum(t.loc[i, j] * x[i, j] for j in D)) for i in V))

for i in V:   # a truck cannot work more than its day
    model += pulp.lpSum(t.loc[i, j] * x[i, j] for j in D) <= T[i]
for j in D:   # cover every order
    model += pulp.lpSum(cap[i] * x[i, j] for i in V) >= dem[j]
model += pulp.lpSum(cap[i] * x[i, j] for i in V for j in D) <= 1.2 * dem.sum()
```

### The first result, and a surprise

I ran it on the 87 trucks. This is a harder problem for the solver. Many trucks of the same type are identical, so there are huge numbers of equal solutions, and the solver wastes time looking at all of them. After 90 seconds, it had a good plan; I let it run for seven minutes, and it found nothing better. (It could not *prove* the plan was the best, but the best possible value was at most 0.7% lower.)

The notebooks use a trick to speed this up: solve once with all trucks, keep only the trucks that were used, and solve again with this smaller set. In the sample, it reduced the plan from 22 trucks to 21, and the second run took about ten seconds. Here is the day of each truck in the second plan (the order of the trips in a day is my choice, because the model only knows the total hours):

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/vrp-intown-day-plan.png" alt="Day plan of 21 own trucks, drawn as bars of trips to distributors over an 8-hour working day. Fifteen trucks are full for the whole day" />
  <figcaption>Figure 6: The in-town plan with the utilization-first model. Each bar is one truck. The letters are the distributors, and the width of a block is the time of that trip.</figcaption>
</figure>

It looks like a very efficient day: 15 trucks work all 8 hours. All the trips are made by our own trucks (63 trips), and the plan does not rent any vendor truck. A planner would be happy.

But I checked what each distributor receives, and something was wrong:

| Distributor | A | B | C | D | E | F | G | H | I | J |
|---|---|---|---|---|---|---|---|---|---|---|
| Demand (kg) | 1,000 | **400** | 1,200 | 1,100 | 50 | 1,950 | 700 | 1,500 | 250 | 1,300 |
| Delivered (kg) | 1,000 | **2,100** | 1,200 | 1,100 | 100 | 2,000 | 700 | 1,500 | 300 | 1,300 |

Distributor B asked for 400 kg and receives **2,100 kg**. In total, the plan delivers 11,300 kg for 9,450 kg of demand, which is **19.6% more** than needed.

### Why it happened

Look at what the model is rewarding. For an own truck, one hour of work saves Rp 1,000 of idle cost, and a trip costs only Rp 10. So the "cost" of a 3.5-hour trip to B is

$$
10 - 1{,}000 \times 3.5 = -3{,}490
$$

It is a **negative** cost. The model earns money by sending trucks to B, and B is the longest trip. For a vendor truck, the same trip is $$1{,}000 - 10 \times 3.5 = +965$$, so it is a real cost. The solver does exactly what we asked: it keeps our own trucks as busy as possible. The only thing stopping it is the "120% of total demand" rule, and that rule is for the total, not for each distributor. So it puts the extra trips where they are cheapest.

I checked this by changing the limit. With the same 21 trucks, a limit of 105%, 110% and 120% gave 4.8%, 9.0% and 19.6% extra delivery (the first two are from short solver runs of 40 seconds). The plan always uses the room that we give it. When I added a limit for each distributor, the extra kilograms were spread more evenly, but the total was still 18.5% above the demand. The real problem is in the objective, not only in the rule.

### Asking a different question

What if idle time of our own trucks is simply a fixed cost that we pay anyway? Then it does not belong in the objective, and we only minimize the cost of the trips, with a limit of 120% for each distributor. Same data, same constraints, one term less:

```python
model += pulp.lpSum(cd[i] * x[i, j] for i in V for j in D)      # only the cost of trips
```

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/vrp-intown-day-plan-mincost.png" alt="Day plan of 8 own trucks over an 8-hour working day, with 25 trips in total" />
  <figcaption>Figure 7: The in-town plan with the cost-first model. Same orders, same trucks, but only 8 trucks work.</figcaption>
</figure>

| Same sample, two questions | Utilization-first (idle hours cost money) | Cost-first (only trips cost money) |
|---|---|---|
| Trips | 63 | **25** |
| Own trucks used | 21 | **8** |
| Truck hours | 149.5 | **49.0** |
| Delivered vs demand | 11,300 vs 9,450 (+19.6%) | **9,600 vs 9,450 (+1.6%)** |
| Vendor trips | 0 | 0 |
| Solver time | minutes | **0.4 seconds** |

Both plans use no vendor trucks, and both cover every order. But the second one makes 60% fewer trips, and it is as precise as the out-of-town plan: the same +150 kg, which is the smallest extra that the truck sizes allow.

I do not want to say that one objective is wrong. If your company really wants its own fleet to be busy, for example because drivers are paid by the day and there is other cargo to add later, then the first model says that. But it is a *business choice*, and the numbers in the cost table decide the plan. A model is a written statement of what you want, and the solver will follow it very literally.

### In-town and out-of-town, side by side

| | In-town | Out-of-town |
|---|---|---|
| Trip length | 1 to 3.5 hours | 25 to 60 km, a full day |
| Trips per truck per day | several | one |
| What we count | trips of each truck | trucks of each type |
| Main limit | hours in the day (8) | number of trucks available |
| Cost driver | trip price and idle time | distance (own Rp 1,500/km, vendor Rp 3,000/km) |
| Own or rented? | own trucks first, vendors for the rest | own trucks are not enough, so the mix matters |
| Difficulty for the solver | high (identical trucks), needs a trick | low (trucks grouped by type) |

### What this model does not do

It is a useful first step, but I want to be clear about its limits:

- **No routes.** A trip goes to one distributor only. If one truck should visit three nearby distributors in a row, you need a real VRP model. Libraries such as OR-Tools are made for that.
- **No time windows.** A distributor may only accept deliveries from 8 to 11, and the model does not know it. It also does not know the order of trips in a day.
- **Same trip time for every truck.** A slow old truck and a new truck have the same hours.
- **Capacity in kg only.** Volume, loading time, and mixed products are not modelled.
- **Costs are simple.** Real costs include fuel, tolls, driver overtime and traffic. The sample numbers are just for illustration.
- **Sample, not reality.** The real data had many more trucks and distributors, and the answers there depend on the real costs.

### What I take from this

- **Start with the simple version.** Direct trips instead of routes made the problem small enough to solve in seconds, and good enough to answer real questions about own and rented trucks.
- **Look at the result by distributor, not only in total.** The totals looked fine, and one row of the table was wrong.
- **The objective is a policy.** "Use our own trucks as much as possible" and "do the job with as few trips as possible" are different goals. Decide which one you want *before* you run the solver.
- **Identical trucks slow the solver.** Group them by type when the model allows it (out-of-town), or solve twice (in-town).

For the next step, I would like to try the multi-stop version with OR-Tools, where one truck serves several nearby distributors in the right order, and compare it with the direct trips of this model.

**References**
- Dantzig, G. B., & Ramser, J. H. (1959). The truck dispatching problem. *Management Science*, 6(1), 80-91.
- Toth, P., & Vigo, D. (Eds.). (2014). *Vehicle Routing: Problems, Methods, and Applications* (2nd ed.). SIAM.
- [PuLP documentation](https://coin-or.github.io/pulp/) and the [COIN-OR CBC solver](https://github.com/coin-or/Cbc).
