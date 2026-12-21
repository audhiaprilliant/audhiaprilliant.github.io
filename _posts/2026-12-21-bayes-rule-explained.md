---
layout: post
title:  "Bayes' Rule: How to Change Your Mind with Numbers"
subtitle: "From a trick coin to a cancer test, the morning of 11 September 2001, and a courtroom in England"
author: audhi
categories: [ article ]
tags: [ statistics, probability ]
math: true
---
We change our minds all the time. You hear thunder, so you take an umbrella. A friend who is never late doesn't answer the phone, and you start to worry. A message says "You won a prize!" and you delete it without reading.

In each case you had an idea, you saw something new, and you updated the idea. **Bayes' rule** is the math version of this habit. It tells you *how much* to change your mind when you see new evidence. Not more, not less.

The rule is named after Thomas Bayes, an English minister who died in 1761. His friend Richard Price found the idea in his notes and published it in 1763. More than 250 years later it is everywhere: in spam filters, medical tests, weather forecasts, courtrooms and self-driving cars.

In this post I start with a very simple case, a coin, and then move to bigger ones. Every case has a full calculation. Some of the results surprised me the first time I saw them, and I hope they surprise you too.

### A simple case: the trick coin

A friend has two coins in their pocket. One is a normal coin. The other is a trick coin with heads on both sides. They take one out without looking, flip it, and it lands **heads**.

What is the chance they picked the trick coin?

Most people say 50%. There are two coins, and you don't know which one it is. But the heads result is evidence. The trick coin *always* gives heads, while the normal coin gives heads only half of the time. So heads should push us toward the trick coin.

The easiest way to see it is to imagine the same thing happening 100 times.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/bayes-coin-tree.png" alt="Tree diagram. 100 picks split into 50 normal coins and 50 trick coins. The normal coin gives 25 heads and 25 tails. The trick coin gives 50 heads. Heads happens 75 times, and 50 of those are the trick coin, so the chance is 2/3." />
  <figcaption>Figure 1: The trick coin, played 100 times. We only look at the blue boxes, because we know the result was heads.</figcaption>
</figure>

- In about 50 of the 100 picks, it is the normal coin. Half of those give heads: **25 heads**.
- In about 50 picks, it is the trick coin. All of them give heads: **50 heads**.

So heads happens 75 times, and the trick coin is behind 50 of them:

$$
P(\text{trick} \mid \text{heads}) = \frac{50}{25 + 50} = \frac{2}{3} \approx 67\%
$$

Now the friend flips the **same** coin again, and it is heads again. We do the same thing, but we start from 2/3 instead of 1/2. The trick coin gives heads with probability 1, the normal coin with probability 1/2:

$$
P(\text{trick} \mid \text{two heads}) = \frac{\frac{2}{3} \times 1}{\frac{2}{3} \times 1 + \frac{1}{3} \times \frac{1}{2}} = \frac{2/3}{5/6} = \frac{4}{5} = 80\%
$$

After a third heads it is 8/9, about 89%. After ten heads in a row it is 99.9%. Each heads is a small push in the same direction. This idea, that **today's answer becomes tomorrow's starting point**, is the heart of Bayesian thinking. Keep it in mind, because it comes back in the 9/11 case.

### The rule itself

Here is what we just did, written as a formula:

$$
P(A \mid B) = \frac{P(B \mid A) \times P(A)}{P(B)}
$$

It looks scary, but each part has a simple meaning. In the coin case, $$A$$ is "it is the trick coin" and $$B$$ is "it landed heads".

| Part | Name | Meaning | Coin case |
|---|---|---|---|
| $$P(A)$$ | Prior | What I believed **before** the evidence | 1/2 |
| $$P(B \mid A)$$ | Likelihood | How often I would see this evidence **if A is true** | 1 |
| $$P(B)$$ | Evidence | How often I would see this evidence **in total** | 3/4 |
| $$P(A \mid B)$$ | Posterior | What I should believe **after** the evidence | 2/3 |

Put the numbers in and you get $$\frac{1 \times 1/2}{3/4} = \frac{2}{3}$$, the same answer as the tree.

One small tip before we go on. The symbol $$P(A \mid B)$$ is read "the probability of A, given B". The order matters a lot. $$P(\text{heads} \mid \text{trick})$$ is 100%, but $$P(\text{trick} \mid \text{heads})$$ is only 67%. Mixing these two up is the most common mistake in probability. In the next three cases, it causes real trouble.

### Case 1: a positive cancer test

This one is about our own lives. It is also a famous test that doctors often fail.

The German psychologist Gerd Gigerenzer gave this problem to 160 gynecologists during a training session. I use the same numbers:

- About **1%** of women who come for breast cancer screening have breast cancer.
- If a woman has cancer, the test is positive **90%** of the time.
- If a woman does **not** have cancer, the test is still positive **9%** of the time (a false alarm).

A woman tests positive. What is the chance that she really has cancer?

Before you read on, make a guess. Many people say about 90%, because "the test is 90% accurate". The doctors could choose from four answers: 81%, 90%, 10% or 1%. **Only 21% of them picked the right one.** That is a bit worse than picking at random.

Let's use the same trick as with the coin and imagine 1,000 women.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/bayes-medical-tree.png" alt="Tree diagram. 1,000 women split into 10 with cancer and 990 without. Of the 10 with cancer, 9 test positive and 1 negative. Of the 990 without cancer, 89 test positive and 901 negative. In total 98 women test positive, and 9 of them have cancer, about 9 percent." />
  <figcaption>Figure 2: The screening test for 1,000 women. The blue boxes are all the positive results. Most of them are false alarms.</figcaption>
</figure>

- 10 women have cancer. The test finds 9 of them.
- 990 women don't have cancer. The test still gives a positive result to 9% of them, which is about 89 women.

So 9 + 89 = 98 women get a positive result, and only 9 of them have cancer:

$$
P(\text{cancer} \mid \text{positive}) = \frac{0.90 \times 0.01}{0.90 \times 0.01 + 0.09 \times 0.99} = \frac{0.0090}{0.0981} \approx 9\%
$$

About **1 in 10**, not 9 in 10. The test is good. The problem is that healthy women are so many more than sick women that their small false-alarm rate (9%) produces many more positive results than the sick group does.

This doesn't mean the test is useless. Before the test, her chance was 1%. After it, it is 9%. The test made the chance nine times bigger, which is a good reason to do more checks. It just isn't a reason to panic.

**What happens with a second test?** Say she does a second, independent test and it is also positive. Now her starting point is 9.2%, not 1%:

$$
P(\text{cancer} \mid \text{two positives}) = \frac{0.90 \times 0.092}{0.90 \times 0.092 + 0.09 \times 0.908} = \frac{0.0826}{0.1643} \approx 50\%
$$

One positive test gives about 9%. Two give about 50%. Same test, same accuracy. The only thing that changed was the prior. Figure 3 shows how much the answer depends on how common the disease is before the test.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/bayes-prior-curve.png" alt="Line chart with a log scale x-axis from 0.1 percent to 50 percent for how common the disease is. The blue line for one positive test rises from about 1 percent to 91 percent and is 9 percent at 1 percent. The orange line for two positive tests rises from about 9 percent to 99 percent and is 50 percent at 1 percent." />
  <figcaption>Figure 3: The same test (90% detection, 9% false alarms) gives very different answers depending on the prior. In a group where 1% are sick, one positive result means about 9%. In a group where 30% are sick, it means about 81%.</figcaption>
</figure>

This is why doctors ask about your symptoms and family history before they read your test. They are not being slow. They are setting the prior.

> A real-life note: in real screening, two tests on the same person are not always independent. If something in your body fooled the first test, it may fool the second one too. So the 50% is a simple model, not medical advice.

### Case 2: the morning of 11 September 2001

This is the extreme case. It comes from Nate Silver's book *The Signal and the Noise* (2012). He uses it to show how fast Bayes' rule can move when the evidence is very strong.

On the morning of 11 September 2001, almost nobody thought about planes being flown into buildings in New York. Then a plane hit the North Tower of the World Trade Center. Seventeen minutes later, a second plane hit the South Tower. Almost 3,000 people died that day. It is a painful example, and I use it with respect, because it shows clearly how our minds update.

When the first plane hit, many people thought it was a terrible accident. When the second plane hit, everybody knew it was an attack. Bayes' rule gives the same result. Here are Silver's numbers:

- **Prior.** Before the first plane, say the chance of a terror attack on tall buildings in Manhattan was **1 in 20,000**, or 0.005%.
- **Likelihood if it is an attack.** If it is an attack, a plane hitting a tower is exactly what we would see. So I use 100%.
- **Likelihood if it is not an attack.** Accidents do happen. In the 25,000 days of aviation over Manhattan before 11 September, there were two accidents of this kind: a bomber hit the Empire State Building in 1945, and a military plane hit 40 Wall Street in 1946. That gives about **1 in 12,500** per day.

After the first plane:

$$
P(\text{attack} \mid \text{1st plane}) = \frac{1 \times \frac{1}{20{,}000}}{1 \times \frac{1}{20{,}000} + \frac{1}{12{,}500} \times \frac{19{,}999}{20{,}000}} \approx 38\%
$$

From 0.005% to 38% in one moment. Notice that it is still **less than 50%**. With one plane, an accident was still the more likely story, because accidents, while rare, were more common than attacks of this kind.

Then the second plane hit. Like with the coin, the 38% is now our prior:

$$
P(\text{attack} \mid \text{2nd plane}) = \frac{1 \times 0.38}{1 \times 0.38 + \frac{1}{12{,}500} \times 0.62} \approx 99.99\%
$$

One accident on a sunny morning was possible. Two accidents in the same place in 17 minutes was almost impossible.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/bayes-911-updates.png" alt="Bar chart of the chance of a terror attack: 0.005 percent on the morning of 11 September 2001, too small to see; 38 percent after the first plane; 99.99 percent after the second plane." />
  <figcaption>Figure 4: The chance of a terror attack after each piece of evidence, using the numbers from Nate Silver's <em>The Signal and the Noise</em>.</figcaption>
</figure>

There is an easier way to do this calculation, called the **odds form** of Bayes' rule:

$$
\text{odds after} = \text{odds before} \times \frac{P(\text{evidence} \mid \text{attack})}{P(\text{evidence} \mid \text{no attack})}
$$

The fraction on the right is the **likelihood ratio**. It tells you how strong the evidence is. Here it is $$\frac{1}{1/12{,}500} = 12{,}500$$. A plane hitting a tower is 12,500 times more likely if it is an attack.

- Odds before: 1 to 19,999.
- After the 1st plane: $$\frac{1}{19{,}999} \times 12{,}500 \approx 0.63$$, which is 0.63 to 1, or about 38%.
- After the 2nd plane: $$0.63 \times 12{,}500 \approx 7{,}800$$, so 7,800 to 1, or 99.99%.

This is why the case is so extreme. The prior was tiny, but the evidence was enormous. **A very small prior can still become almost certain if the evidence is strong enough, and especially if it comes twice.**

### Case 3: "1 in 73 million"

This case shows what happens when people ignore Bayes' rule. A woman went to prison because of it.

In 1996, Sally Clark, an English lawyer, lost her first baby, Christopher, at 11 weeks old. In 1998 her second baby, Harry, died at 8 weeks. She was arrested and charged with murdering both children. In 1999 she was found guilty and sent to prison for life.

The medical evidence was weak. A big part of the case was one number. A famous children's doctor, Sir Roy Meadow, told the jury that the chance of two babies in a family like hers both dying of sudden infant death syndrome (SIDS, also called cot death) was **1 in 73 million**.

Here is how he got that number. For a family like the Clarks (no smokers, good income, mother over 26), the chance of one SIDS death is about 1 in 8,543. He multiplied:

$$
\frac{1}{8{,}543} \times \frac{1}{8{,}543} \approx \frac{1}{73{,}000{,}000}
$$

The number sounds like proof. But it has two big mistakes.

**Mistake 1: the two deaths are not independent.** You can only multiply like this if the two events have nothing to do with each other, like two coin flips. Babies in the same family share genes, a home and habits. The mathematician Ray Hill studied the data and found that after one SIDS death in a family, a second one is 10 to 22 times more likely than normal. With his numbers, the chance of a second SIDS death is between 1 in 60 and 1 in 130. Using 1 in 1,303 for the first death (the rate for all families) and about 1 in 100 for the second:

$$
P(\text{two SIDS deaths}) \approx \frac{1}{1{,}303} \times \frac{1}{100} \approx \frac{1}{130{,}000}
$$

About 650,000 babies are born in England and Wales every year. So we should expect about 5 families each year to suffer this double tragedy. That is very different from "once in a hundred years".

**Mistake 2: the wrong question (the "prosecutor's fallacy").** This mistake is bigger, and it is the same one we saw with the coin. The number tells us:

$$
P(\text{two deaths} \mid \text{she is innocent})
$$

But the jury needed:

$$
P(\text{she is innocent} \mid \text{two deaths})
$$

These are not the same, just like $$P(\text{heads} \mid \text{trick})$$ is not $$P(\text{trick} \mid \text{heads})$$. Two babies dying in one family is very rare whatever the cause. The other explanation, a mother killing two of her babies, is **also** very rare. Bayes' rule says we must compare the two stories. If those were the only two explanations:

$$
P(\text{SIDS} \mid \text{two deaths}) = \frac{P(\text{two SIDS})}{P(\text{two SIDS}) + P(\text{two murders})}
$$

Here is a simple example. If double murder in a family like this were just as rare as double SIDS, the answer would be 50%. That is far from "1 in 73 million that she is innocent". Hill (2004) estimated that double SIDS is more likely than double murder. Other researchers, such as Sesardic (2007), argue for different numbers. People still debate the exact answer. But they all agree on one thing: **a rare event alone is not proof**, and you must always compare the explanations.

In 2001 the Royal Statistical Society wrote a public statement against the 1 in 73 million figure. In 2003 Sally Clark's conviction was overturned, after medical evidence that had not been shown at her trial came out. She had spent more than three years in prison. She died in 2007.

### Case 4: the spam folder on your phone

To end on a lighter note, here is a case you use every day without seeing it. Many spam filters, starting with Paul Graham's famous essay *A Plan for Spam* (2002), are built on Bayes' rule. The numbers below are made up to keep things simple.

- Say half of the email you get is spam. Prior: 50%.
- The word "FREE" appears in 20% of spam emails, but only in 1% of normal emails.

An email with "FREE" arrives:

$$
P(\text{spam} \mid \text{FREE}) = \frac{0.20 \times 0.5}{0.20 \times 0.5 + 0.01 \times 0.5} = \frac{0.100}{0.105} \approx 95\%
$$

Now say the same email also has the word "winner", which is in 10% of spam and 0.5% of normal email. The odds form is quicker here. The odds are now 95 to 5, or 20 to 1. The likelihood ratio of "winner" is $$\frac{0.10}{0.005} = 20$$:

$$
\text{odds} = 20 \times 20 = 400 \text{ to } 1 \quad \Rightarrow \quad P(\text{spam}) = \frac{400}{401} \approx 99.75\%
$$

The filter does this for hundreds of words, one after another, just like the coin flips and the two planes. Each word is a small piece of evidence. Together they are very strong.

### What these cases teach

When I put the four cases side by side, the same few lessons come out every time:

1. **Always ask about the prior.** A 90% accurate test can still mean only 9%, if the thing you are testing for is rare.
2. **$$P(A \mid B)$$ is not $$P(B \mid A)$$.** This one mistake explains the doctors' wrong guesses and the Sally Clark case.
3. **Strong evidence beats a small prior.** One plane took the chance from 0.005% to 38%. The likelihood ratio, not the prior, decided that jump.
4. **Update step by step.** The posterior from one piece of evidence is the prior for the next one. Two heads, two positive tests, two planes, two words in an email.
5. **Count instead of using percentages.** "9 out of 98" is much easier to understand than "0.9 times 0.01 divided by...". If a problem confuses you, imagine 1,000 people and draw a tree.

### Final thoughts

What I like most about Bayes' rule is that it doesn't ask you to be certain. You can start with a rough guess, even a bad one, and let the evidence fix it. Two people with different priors will slowly agree if they see the same evidence.

It also asks for some humility. Before you say "the test is positive, so I'm sick" or "this is so rare, she must be guilty", stop and ask two questions: *How likely was this before?* and *How likely is this evidence under the other story?* Those two questions would have helped those 160 doctors, and they would have helped the jury in 1999.

Next time your phone sends an email to spam, remember that a small piece of 18th-century math made that decision.

**References**

*Bayes' rule*
- Wikipedia, [Bayes' theorem](https://en.wikipedia.org/wiki/Bayes%27_theorem) (history, Thomas Bayes and Richard Price).

*Case 1: the cancer test*
- Gigerenzer, G., Gaissmaier, W., Kurz-Milcke, E., Schwartz, L. M., & Woloshin, S. (2007). [Helping doctors and patients make sense of health statistics](https://doi.org/10.1111/j.1539-6053.2008.00033.x). *Psychological Science in the Public Interest*, 8(2), 53-96.
- Scientific American, [Knowing your chances](https://www.scientificamerican.com/article/knowing-your-chances/) (the test with 160 gynecologists).

*Case 2: 11 September 2001*
- Silver, N. (2012). *The Signal and the Noise: Why So Many Predictions Fail, but Some Don't*. Penguin Press. Chapter 8, "Less and Less and Less Wrong".

*Case 3: Sally Clark*
- Joyce, H. (2002). [Beyond reasonable doubt](https://plus.maths.org/beyond-reasonable-doubt). *Plus Magazine*, University of Cambridge.
- Hill, R. (2004). [Multiple sudden infant deaths: coincidence or beyond coincidence?](https://doi.org/10.1111/j.1365-3016.2004.00560.x) *Paediatric and Perinatal Epidemiology*, 18(5), 320-326.
- Sesardic, N. (2007). [Sudden infant death or murder? A royal confusion about probabilities](https://doi.org/10.1093/bjps/axm015). *British Journal for the Philosophy of Science*, 58(2), 299-329.

*Case 4: spam filters*
- Graham, P. (2002). [A plan for spam](https://www.paulgraham.com/spam.html).
