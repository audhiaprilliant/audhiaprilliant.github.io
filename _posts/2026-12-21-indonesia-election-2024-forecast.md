---
layout: post
title:  "Could a Model Have Called Indonesia's 2024 Election?"
subtitle: "I built a poll average and 20,000 simulated elections, Nate Silver style, and then checked them against the real result"
author: audhi
categories: [ article ]
tags: [ election, forecasting, python, indonesia ]
math: true
---
On the evening of 13 February 2024, one day before the vote, almost every talk show in Indonesia asked the same question: *satu putaran atau dua putaran?* One round or two? Prabowo Subianto and Gibran Rakabuming Raka were clearly first in the polls. But were they above 50%? If not, the country would vote again in June.

People who follow American elections know Nate Silver and FiveThirtyEight. His method is not magic. You collect all the public polls, you average them in a careful way, you check which pollsters lean to one side, and then you ask: *if the polls are wrong by a normal amount, how often does each result happen?* The answer is a probability, not a single number.

I wanted to see what this method says about Indonesia. To make it a fair test, I pretended it was 13 February 2024. I only used polls that were already published on that day. I built the model, wrote down its forecast, and only then compared it with the official result. In forecasting this is called a **backtest**.

> **Before we start.** Some choices in this model (for example, how big a "normal" polling error is) come from my own judgement, and I say where. I also try to describe the politics in a neutral way. I am interested in the numbers here, not in supporting any side.

### Two rules that shape the whole race

Indonesian presidential elections have two numbers that you need to know.

**To get on the ballot**, a pair needs the support of parties with at least **20% of the seats** in the DPR (the House of Representatives), or 25% of the national vote, from the *previous* election (Article 222 of Law No. 7/2017). In 2019 the DPR had 575 seats, so the line was 115 seats.

**To win in one round**, a pair needs **more than 50% of the votes**, *and* at least 20% of the votes in more than half of the provinces (Article 6A of the Constitution). Indonesia has 38 provinces now, so that means at least 20 provinces. When there are only two candidates, this second part does not apply, but in 2024 there were three. If nobody meets both conditions, the top two go to a second round.

### The coalitions: how nine parties became three tickets

Only one party could nominate a candidate alone: PDI-P, with 128 seats. Everyone else had to build a coalition. This part of the story moved a lot in 2023, and it explains much of what happened later.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/pilpres2024-coalitions.png" alt="Stacked bar chart of DPR seats from the 2019 election behind each pair: Prabowo-Gibran 261 seats from Golkar, Gerindra, Demokrat and PAN; Anies-Muhaimin 167 seats from NasDem, PKB and PKS; Ganjar-Mahfud 147 seats from PDI-P and PPP; with a line at the 115-seat threshold" />
  <figcaption>Figure 1: DPR seats (from the 2019 election) of the parties behind each pair. All three were above the 115-seat line, but Prabowo–Gibran had almost as many seats as the other two together. Smaller parties without seats are not shown.</figcaption>
</figure>

**PDI-P and Ganjar.** PDI-P named Ganjar Pranowo, the governor of Central Java, as its candidate in April 2023. PPP, Hanura and Perindo joined. Mahfud MD, a former Constitutional Court chief justice and a minister in Jokowi's cabinet, was named as his running mate in October. On paper this was the ticket of the president's own party.

**Gerindra and Prabowo.** Prabowo had lost to Jokowi in 2014 and 2019, then joined Jokowi's cabinet as Minister of Defence. For 2024, Gerindra first worked with PKB. On 13 August 2023, Golkar and PAN joined them at an event in Central Jakarta. With four parties and 265 seats, it looked like a very large coalition.

**NasDem and Anies.** NasDem had already chosen Anies Baswedan, the former governor of Jakarta, in 2022. Demokrat and PKS joined to form the *Koalisi Perubahan untuk Persatuan* (Coalition of Change for Unity). Many people expected Demokrat's chairman, Agus Harimurti Yudhoyono, to be Anies's running mate.

Then, in one week, everything changed. At the end of August 2023, NasDem's chairman Surya Paloh chose **Muhaimin Iskandar**, the chairman of PKB, as Anies's partner. Demokrat said it had not been told, and it left the coalition on 1 September. PKB left Prabowo's side to join Anies. A few weeks later Demokrat joined Prabowo. So two parties changed sides, in opposite directions, in about a month. If you found this confusing, you were not alone.

**The last piece: Gibran.** The law said that candidates must be at least 40 years old. On 16 October 2023, the Constitutional Court (MK) ruled in Decision No. 90/PUU-XXI/2023 that a younger person can also run if they have been elected to a regional office before. Six days later, Prabowo named **Gibran**, the 36-year-old mayor of Surakarta and President Jokowi's eldest son, as his running mate. On 7 November, the court's ethics council found that the chief justice at the time, Anwar Usman, who is Jokowi's brother-in-law, had committed a serious ethics violation in this case, and removed him as chief justice. The ruling itself stayed in place.

The final coalitions were:

| Pair | Main parties | Smaller parties |
|---|---|---|
| Anies–Muhaimin (AMIN) | NasDem, PKB, PKS | Ummat |
| Prabowo–Gibran | Gerindra, Golkar, PAN, Demokrat | PBB, Gelora, Garuda, PSI, Prima |
| Ganjar–Mahfud | PDI-P, PPP | Hanura, Perindo |

One thing to remember: Jokowi never formally endorsed anyone. But his son was on one ticket, and PSI, now led by his younger son Kaesang, supported Prabowo–Gibran. Many voters read the signal. We will see later how much this mattered.

### The data

For the polls, I started from the Wikipedia page that lists the 2024 presidential polls, which gives a link to a source for each one. I kept only national, three-way polls taken after the pairs were announced. That gave me **42 polls from 23 pollsters**, with fieldwork between 25 October 2023 and 8 February 2024. The quiet period (*masa tenang*) began on 11 February, and no new polls could be published after that, so these are all the polls a reader could see before the vote.

I checked the important rows against news reports, and two rows were wrong. One Indikator poll was written as "458%" for Prabowo–Gibran (it should be 45.79%). Another Indikator row had the "top of mind" numbers, which come from a different question, instead of the three-way head-to-head question. I fixed both using the original reports.

Most polls also have some voters who do not know yet or do not answer. The median was 5.9%, but one Litbang Kompas poll in December had 28.7% undecided. So that polls can be compared, I used the **share of decided voters**:

```python
polls["decided"] = polls[["pg", "amin", "gm"]].sum(axis=1)
for p in ["pg", "amin", "gm"]:
    polls[p + "_d"] = 100 * polls[p] / polls["decided"]
```

This assumes that undecided voters will split in the same way as decided voters. That is a big assumption, and it comes back later.

### Step 1: the poll average

A simple average treats a poll from November the same as a poll from February. That is not right, because opinions move. My average gives each poll a weight from three parts:

- **Age.** A poll loses half of its weight every 14 days.
- **Size.** Bigger samples count more, but only by the square root of the size, and I stop at 3,000 respondents. A poll with 2,400 people is better than one with 1,200, but it is not twice as good.
- **Frequency.** A pollster with six polls should not count six times more than a pollster with one, so I divide by the square root of the number of polls from that pollster.

On each day, the average only uses polls that were already published on that day (I assume two days between the end of fieldwork and publication).

```python
def poll_average(day, df, cols, half_life=14):
    d = df[df["released"] <= day]                 # only what was public on that day
    age = (day - d["mid"]).dt.days
    w = 0.5 ** (age / half_life)                  # newer polls count more
    w *= np.sqrt(d["n"].clip(upper=3000) / 1200)  # bigger samples count a bit more
    w /= np.sqrt(d.groupby("pollster")["pollster"].transform("size"))
    avg = d[cols].mul(w, axis=0).sum() / w.sum()
    return 100 * avg / avg.sum()
```

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/pilpres2024-poll-trend.png" alt="Line chart of the poll average from November 2023 to February 2024: Prabowo-Gibran rises from about 43% to 53%, Anies-Muhaimin stays near 25%, Ganjar-Mahfud falls from 32% to 21%; diamonds at election day show the results 58.6%, 24.9% and 16.5%" />
  <figcaption>Figure 2: Each dot is one poll (share of decided voters). The lines are the average that a reader could have seen on each day. The diamonds on the right are the official results.</figcaption>
</figure>

The story in Figure 2 is quite clear:

| Date | Prabowo–Gibran | Anies–Muhaimin | Ganjar–Mahfud |
|---|---|---|---|
| 5 Nov 2023 | 42.6% | 25.0% | 32.4% |
| 15 Dec 2023 | 48.8% | 24.4% | 26.8% |
| 15 Jan 2024 | 49.9% | 26.5% | 23.6% |
| 13 Feb 2024 | **53.2%** | **25.4%** | **21.4%** |

In early November, Ganjar–Mahfud was second with about 32%. Then it went down every month. On 21 December, Anies–Muhaimin moved into second place, and on 16 January, Prabowo–Gibran went above 50% in the average for the first time. Anies–Muhaimin was the most stable of the three: between 24% and 27% the whole time.

### Step 2: does a pollster lean?

Some pollsters show one candidate a bit higher than everyone else, poll after poll. This is called a **house effect**. It can come from the method (how they choose people, how they ask the question, face-to-face or by phone) or from other reasons that we cannot see from outside. In Indonesia, many pollsters do not say who pays for their surveys, so this check is important.

To measure it, I compared every poll with the polls *from other pollsters* taken around the same date. A pollster's house effect is its average difference. I pulled the numbers a little towards zero, so that one strange poll does not give a pollster a big lean, and then I removed this lean from its polls before averaging.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/pilpres2024-house-effects.png" alt="Dot plot of house effects on Prabowo-Gibran for pollsters with two or more polls: Populi Center +2.7, SPIN +2.0, Polling Institute +0.9, LSI Denny JA +0.2, LSI -0.3, Indikator -0.5, Poltracking -1.0, Charta Politika -5.2 percentage points" />
  <figcaption>Figure 3: How much each pollster showed Prabowo–Gibran above or below the other polls at the same time (pollsters with two or more polls). This is the distance from the other polls, not from the real result.</figcaption>
</figure>

Charta Politika was the clearest case: about 5 points lower for Prabowo–Gibran than the others. Populi Center and SPIN were about 2 to 3 points higher. Among pollsters with only one poll, the biggest lean was Indonesia Political Opinion, about 4.6 points higher for Anies–Muhaimin. Please read the caption of Figure 3 carefully, because it becomes important later.

### Step 3: how wrong can the polls be?

This is the most important question in a forecast, and also the hardest. If the polls say 53%, can the result be 50%? 58%? 45%?

The honest way to answer is to look at history. Indonesia has had two presidential elections with only two candidates and plenty of published polls: 2014 and 2019. With two candidates, they are easy to compare. I took the last polls before each election and compared the average with the result.

| Election | Average of final polls (winner) | Result | Error |
|---|---|---|---|
| 2014, Jokowi vs Prabowo | 52.9% | 53.15% | −0.3 points |
| 2019, Jokowi vs Prabowo | 59.8% | 55.50% | +4.3 points |

The typical size of these two errors (root mean square) is about 3.1 points. A three-way race with some undecided voters has more uncertainty, so I added a bit more and used an error with a standard deviation of **σ = 3.4 points** for Prabowo–Gibran. Two elections is a very small sample. This is the weakest part of the model, and I will show what happens if I choose another number.

The simulation works in two steps. First it moves Prabowo–Gibran's share up or down by a random error. Then it splits the rest of the vote between Anies–Muhaimin and Ganjar–Mahfud, with its own small random error:

$$
PG_{sim} = \overline{PG} + \sigma \, \varepsilon, \qquad \varepsilon \sim t_5 \ \text{(scaled to a standard deviation of 1)}
$$

$$
q = \frac{AMIN}{AMIN + GM}, \qquad \text{logit}(q_{sim}) = \text{logit}(q) + \eta, \qquad \eta \sim N(0,\ 0.2^2)
$$

I used a *t*-distribution with 5 degrees of freedom instead of a normal distribution. It looks almost the same in the middle, but it has fatter tails: big surprises are rare, but not almost impossible. Nate Silver's models use the same idea.

```python
def simulate(avg, sigma=3.4, n=20_000):
    t = rng.standard_t(df=5, size=n) / np.sqrt(5 / 3)   # fat tails, SD = 1
    pg = avg["pg"] + sigma * t
    q0 = avg["amin"] / (avg["amin"] + avg["gm"])        # Anies's part of the rest
    q = expit(logit(q0) + rng.normal(0, 0.2, n))
    return pd.DataFrame({"pg": pg, "amin": (100 - pg) * q, "gm": (100 - pg) * (1 - q)})
```

### Step 4: 20,000 elections on 13 February

Here is the forecast that the model would have published on the evening of 13 February 2024.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/pilpres2024-simulation.png" alt="Histogram of Prabowo-Gibran's vote share in 20,000 simulated elections, centred at about 53%; 86% of simulations are above 50% (one round) and 14% below (second round); a line marks the actual result of 58.59% in the right tail" />
  <figcaption>Figure 4: Prabowo–Gibran's vote share in 20,000 simulated elections. Blue bars are a one-round win. The solid line is what really happened.</figcaption>
</figure>

| | Prabowo–Gibran | Anies–Muhaimin | Ganjar–Mahfud |
|---|---|---|---|
| Poll average | 53.2% | 25.4% | 21.4% |
| 80% range in the simulations | 49.3% to 57.1% | 21.8% to 29.1% | 17.9% to 24.9% |

**Chance of a one-round win: 86%.** In other words, if we could run this election seven times, the model expects one of them to go to a second round. I ran it again with other random seeds and got 85.5% to 86% each time.

What about the provinces? I had no reliable polls for each province, so I tried a pessimistic test. Imagine that Prabowo kept the same map as in 2019, when he was very weak in places like Bali, East Nusa Tenggara and Papua, and only moved up or down by the same amount everywhere. Even then, in a typical simulation he was above 20% in 33 of the 38 provinces. In every simulation where he had more than 50%, he also passed the province rule. So in practice, "one round" simply meant "more than 50%".

Because the error size is my own choice, here is how the answer changes with it:

| Error size (σ) | 2.0 | 3.0 | **3.4** | 5.0 | 6.0 |
|---|---|---|---|---|---|
| Chance of one round | 95% | 88% | **86%** | 78% | 74% |

Even with a much bigger error, one round was the more likely result. The polls were simply far enough above 50%.

It is also interesting to run the same model on every day of the campaign. For earlier days I add extra uncertainty, because there is still time for opinions to change.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/pilpres2024-chance-over-time.png" alt="Line chart of the model's chance that Prabowo-Gibran gets over 50%, rising from about 5% in early November 2023 to about 30% in mid-December, 43% in early January, 61% on 21 January and 86% on 13 February" />
  <figcaption>Figure 5: The model's chance of a one-round win, as it would have looked on each day of the campaign.</figcaption>
</figure>

In early November the chance was only about 5%. It jumped in December, when several new polls put Prabowo–Gibran near 46% to 50%. It was still below half in mid-January (43%), passed 60% on 21 January, and reached 86% on the last day.

### 14 February: grading the forecast

The quick counts came out on the afternoon of election day, and the official recount by the KPU was announced on 20 March 2024:

| | Model (13 Feb) | Official result | Difference |
|---|---|---|---|
| Prabowo–Gibran | 53.2% | **58.59%** (96,214,691 votes) | result 5.4 points higher |
| Anies–Muhaimin | 25.4% | **24.95%** (40,971,906 votes) | result 0.5 points lower |
| Ganjar–Mahfud | 21.4% | **16.47%** (27,040,878 votes) | result 4.9 points lower |

So, was the model right? The big call was right: one round, and the order of the three pairs. But the size of the win was much bigger than the polls said. Only **4.7%** of my simulations had Prabowo–Gibran at 58.6% or higher. A result like this was possible in the model, but it was in the far tail.

What surprised me most was that **every** final poll made the same mistake. Here are the last polls from each pollster that published after 25 January, as a share of decided voters:

| Pollster (fieldwork ended) | Prabowo–Gibran | Error vs result |
|---|---|---|
| SPIN (8 Feb) | 57.6% | −1.0 |
| Populi Center (3 Feb) | 57.4% | −1.2 |
| LSI Denny JA (6 Feb) | 56.7% | −1.9 |
| Political Weather Station (25 Jan) | 56.1% | −2.5 |
| Lembaga Point Indonesia (28 Jan) | 55.9% | −2.7 |
| Lembaga Survei Indonesia (5 Feb) | 54.4% | −4.2 |
| Indikator (4 Feb) | 54.2% | −4.4 |
| Poltracking (2 Feb) | 53.9% | −4.7 |

All eight were too low for Prabowo–Gibran, and all eight were too high for Ganjar–Mahfud. When all polls miss in the same direction, it is not random noise. It is a shared error, and averaging more polls does not remove it. This is exactly why a forecast needs the "how wrong can polls be" step.

There is also an uncomfortable lesson about house effects. The two pollsters that were closest to the result, SPIN and Populi Center, were the ones my model saw as leaning towards Prabowo–Gibran. Adjusting for their lean moved my average from 53.6% to 53.2%, a little *further* from the truth. A house effect only tells you how far a pollster is from the other pollsters. If the whole group is wrong, the "outlier" can be the one that is right. Interestingly, in 2019 the polls overestimated the Jokowi side, and in 2024 they underestimated the ticket that most people connected with Jokowi.

**Why were the polls too low?** I cannot prove it with this data, but there are a few possible reasons:

- **Late movement.** Some voters may have decided in the last two weeks, after the last polls. The distribution of social aid (*bansos*) in January and February was a big topic. When the Constitutional Court rejected the election disputes on 22 April 2024, three of the eight judges dissented, and their opinions discussed social aid and the neutrality of officials. A model built only on polls cannot see this.
- **Undecided voters did not split evenly.** My model assumed they would split like decided voters. If most of them went to Prabowo–Gibran, that explains part of the gap.
- **Voters did not follow their parties.** This one we can actually check. In the DPR election on the same day, the parties behind each ticket won very different numbers from their candidates:

| | Coalition parties' DPR vote | Ticket's vote | Difference |
|---|---|---|---|
| Prabowo–Gibran | 47.4% | 58.6% | +11.2 |
| Anies–Muhaimin | 29.1% | 25.0% | −4.2 |
| Ganjar–Mahfud | 22.6% | 16.5% | −6.1 |

Many people voted for PDI-P for the DPR and for Prabowo–Gibran for president, in the same voting booth. If pollsters weight their samples by party, or if respondents feel some loyalty to their party when a stranger asks them, this kind of split is easy to miss.

One more thing worked very well: the **quick counts**. These are not opinion polls. They take the real counted votes from a random sample of polling stations (TPS). The ten quick counts on election day were, on average, between 0.1 and 0.8 points away from the official result for each pair. The two closest, LSI Denny JA and Poltracking, were off by about 0.1 point. The problem in 2024 was with asking people *before* the vote, not with counting.

### The map turned upside down

Prabowo was the same person in 2019 and 2024, but his voters were very different.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/pilpres2024-province-flip.png" alt="Scatter plot by province of Prabowo's share in 2019 against Prabowo-Gibran's share in 2024: Aceh and West Sumatra fall from about 86% to 24% and 39%, while Bali, East Nusa Tenggara, North Sulawesi and the Papua provinces rise from 8-23% to 52-75%" />
  <figcaption>Figure 6: Each dot is a province. The four new Papua provinces use the result of the province they came from in 2019. The dotted line means "the same as 2019".</figcaption>
</figure>

The correlation between his 2019 share and his 2024 share is **−0.25**. That means the provinces where he was strongest in 2019 were, on average, among his *weaker* provinces in 2024. In Aceh he fell from 85.6% to 24.4%, and in West Sumatra from 85.9% to 39.5%. Both provinces went to Anies–Muhaimin, the only two provinces that Prabowo–Gibran did not win. At the same time, in Bali he went from 8.3% to 54.3%, in East Nusa Tenggara from 11.4% to 61.8%, and in North Sulawesi from 22.8% to 75.3%. In Central Java, the home province of both Ganjar and the PDI-P base, he went from 22.7% to 53.1%.

In 2019 Prabowo was the candidate of the opposition. In 2024 he was the candidate of continuity, with the president's son next to him. Anies took over most of the old opposition map. In the end, Prabowo–Gibran won 36 provinces and had at least 24% in every single one, so the province rule was never in danger.

### After the vote: almost everybody joins

The coalition story did not end on 14 February. The Constitutional Court rejected the challenges from both Anies–Muhaimin and Ganjar–Mahfud on 22 April 2024, and Prabowo and Gibran took office on 20 October 2024. Then many old rivals moved closer to the winner.

When the new cabinet (*Kabinet Merah Putih*) was announced, **PKB**, which had nominated Muhaimin, had ministers in it. **NasDem**, which had nominated Anies, said it fully supported the government but did not send any ministers. **PKS** also had no ministers. In the regional elections later in 2024, the parties around the government, including NasDem, PKB and PKS in several regions, worked together in what the media called **"KIM Plus"**. Prabowo even asked for it to become a permanent coalition until 2029.

Only **PDI-P** stayed outside the government. In the new DPR, elected in 2024, it is still the largest party with 110 of the 580 seats. PPP, which had supported Ganjar, fell below the 4% threshold and lost all its seats.

And the first rule in this post has changed too. On 2 January 2025, the Constitutional Court ruled in Decision No. 62/PUU-XXII/2024 that the 20% nomination threshold is against the Constitution. If the DPR follows the ruling, more parties can nominate their own candidates in 2029, so there could be more than three pairs. Then the questions in this post, "over 50%?" and "a second round?", become even more important, and a careful poll average becomes even more useful.

### What the model cannot see

To be fair to the polls and to the method, here are the limits of what I did:

- **Two past elections are not enough** to know the normal size of a polling error. My σ = 3.4 could easily be too small, and 2024 suggests that it was.
- **Pollsters' errors move together.** My model treats the error as one shared error for the whole group of polls, which is correct, but it cannot know which direction that error will go.
- **No province polls.** The province rule was tested only with a rough, pessimistic scenario.
- **Funding and herding.** I cannot check who paid for each poll, or whether some pollsters adjusted their numbers to look like the others.
- **The last days.** Anything that happened after 10 February, during the quiet period, is invisible to a poll-based model.

### Final thoughts

If you had read this model on 13 February 2024, you would have said: Prabowo–Gibran will probably win in one round, but a second round is still quite possible. That was the right call. But you would have been surprised by the size: 58.6% instead of about 53%.

For me, that is the real value of the Nate Silver approach. It does not tell you the future. It tells you how confident you should be, and it forces you to write down your assumptions. When the result came, I could see exactly which assumption was weak: all the polls missed together, and the voters did not follow their parties. With more parties allowed to nominate candidates in 2029, I think Indonesia will need this kind of careful, honest forecasting even more.

**References**

*Polls and results*
- Wikipedia, [Opinion polling for the 2024 Indonesian presidential election](https://en.wikipedia.org/wiki/Opinion_polling_for_the_2024_Indonesian_presidential_election) (list of polls and quick counts, with a source for each), accessed December 2026.
- Detik, [Survei Indikator: Prabowo-Gibran 45,79%, AMIN 25,47%, Ganjar-Mahfud 22,96%](https://news.detik.com/pemilu/d-7147603/survei-indikator-prabowo-gibran-45-79-amin-25-47-ganjar-mahfud-22-96) and [Survei Indikator: Prabowo-Gibran 45,8%, Ganjar-Mahfud 25,6%, AMIN 22,8%](https://news.detik.com/pemilu/d-7080644/survei-indikator-prabowo-gibran-45-8-ganjar-mahfud-25-6-amin-22-8) (used to correct two rows).
- Kompas, [Survei Litbang Kompas: Elektabilitas Prabowo-Gibran 39,3 Persen](https://nasional.kompas.com/read/2023/12/11/05433671/survei-litbang-kompas-elektabilitas-prabowo-gibran-393-persen-anies-muhaimin) (11 December 2023).
- KPU, [official national recapitulation of the 2024 presidential election](https://sirekap-obj-formd.kpu.go.id/cfcd/pemilu/0_DD1_ppwp_0_1711041703_22002b1a-f74f-48e9-a48f-b57d9cca09d4.pdf), with results by province as shown on Wikipedia, [2024 Indonesian presidential election](https://en.wikipedia.org/wiki/2024_Indonesian_presidential_election).
- Wikipedia, [2019 Indonesian general election](https://en.wikipedia.org/wiki/2019_Indonesian_general_election) and [2024 Indonesian general election](https://en.wikipedia.org/wiki/2024_Indonesian_general_election) (DPR seats and votes, 2019 polls and results by province).
- Indonesia at Melbourne, [June 2014: Summary of polls](https://indonesiaatmelbourne.unimelb.edu.au/?p=153), and Liputan6, [Charta Politika 2014 survey](https://www.liputan6.com/indonesia-baru/read/2075076/fadel-golkar-hasil-survei-internal-dan-charta-politika-mirip) (2014 final polls).

*Coalitions and courts*
- Detik, [Golkar dan PAN merapat ke Prabowo](https://news.detik.com/pemilu/d-6873865/golkar-dan-pan-merapat-ke-prabowo-pkb-ini-koalisi-super-jumbo) (13 August 2023).
- Kompas TV, [Partai Demokrat resmi keluar dari Koalisi Perubahan](https://www.kompas.tv/nasional/439830/partai-demokrat-resmi-keluar-dari-koalisi-perubahan-dan-cabut-dukungan-pada-anies-baswedan) (1 September 2023).
- Republika, [Prabowo dan Gibran resmi terdaftar di KPU](https://news.republika.co.id/berita/s32ltc377/prabowo-dan-gibran-resmi-terdaftar-di-kpu-siap-bersaing-di-pilpres) (25 October 2023).
- Hukumonline, [MK buka 2 pintu masuk syarat usia capres-cawapres](https://www.hukumonline.com/berita/a/mk-buka-2-pintu-masuk-syarat-usia-capres-cawapres-pemilu-2024-lt652d53072b648) (Decision No. 90/PUU-XXI/2023), and [MKMK berhentikan Anwar Usman sebagai Ketua MK](https://www.hukumonline.com/berita/a/mkmk-berhentikan-anwar-usman-sebagai-ketua-mk-lt654a3e7184536/) (7 November 2023).
- Katadata, [Pendapat berbeda tiga hakim MK](https://katadata.co.id/amp/berita/nasional/662666d8a862f/pendapat-berbeda-tiga-hakim-mk-minta-pemungutan-suara-ulang) (22 April 2024).
- Detik, [Tak ada perwakilan PDIP dan NasDem di Kabinet Merah Putih](https://news.detik.com/berita/d-7598266/tak-ada-perwakilan-pdip-dan-nasdem-di-kabinet-merah-putih-prabowo-gibran) (October 2024), and Antara, [Prabowo minta KIM Plus jadi koalisi permanen sampai 2029](https://gorontalo.antaranews.com/berita/300197/prabowo-minta-kim-plus-jadi-koalisi-permanen-sampai-2029).
- Mahkamah Konstitusi, [Presidential threshold bertentangan dengan konstitusi](https://www.mkri.id/berita/presidential-threshold-bertentangan-dengan-konstitusi-21997) (Decision No. 62/PUU-XXII/2024, 2 January 2025).

*Method*
- Nate Silver and FiveThirtyEight's published methodology notes on poll averages, house effects and simulations, which inspired the approach here. The model is my own, simplified version.
