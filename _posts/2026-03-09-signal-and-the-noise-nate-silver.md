---
layout: post
title:  "The Signal and the Noise by Nate Silver"
subtitle: "A book about prediction, randomness and being less wrong"
author: audhi
categories: [ book ]
tags: [ books, statistics ]
math: true
---
Nate Silver became famous after he called the 2008 and 2012 US elections almost state by state. I came to this book because I wanted to know how he did it. I expected a book about polls. What I got was a book about everything that people try to predict: the economy, the weather, earthquakes, poker, baseball, even terrorism.

And most of it is about failure. Silver's point is that we are very bad at prediction, and we are bad at it for the same few reasons again and again.

Below is my summary, the numbers that stayed with me, and a few small calculations I did myself to check them.

### Signal and noise

The title is the main idea. Every set of data has two parts. The **signal** is the real pattern, the thing that will still be true tomorrow. The **noise** is the random part, the things that happened only by chance.

$$\text{what we see} = \text{signal} + \text{noise}$$

The problem is that we only see the left side. We have to guess how much is signal and how much is noise. Silver says humans are very good at finding patterns, so good that we find them even in pure noise. And now we have more data than ever, which means more noise, not only more signal.

### 1. The crisis that the ratings did not see

The book starts with the 2008 financial crisis. Banks sold products called CDOs, which were packages of many home loans. Rating agencies gave many of them a AAA rating, the safest grade.

Standard & Poor's said a AAA CDO had a **0.12% chance** of failing to pay over five years. That is about 1 in 850. In reality, around **28%** of them failed, based on S&P's own later figures.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/signal-noise-cdo.png" alt="Bar chart: S&P said AAA CDOs had a 0.12 percent chance of default, but about 28 percent defaulted, about 233 times higher." />
  <figcaption>Figure 1: The promised risk and the real risk of AAA CDOs. The blue bar is so small you can barely see it. Source: numbers from <em>The Signal and the Noise</em>, chapter 1.</figcaption>
</figure>

The calculation is simple:

$$\frac{28\%}{0.12\%} \approx 233$$

So the real risk was more than 200 times higher than promised. How can a model be that wrong? Silver's answer: the agencies assumed that home loans fail **independently**, like separate coin flips. But in a housing crash, many people stop paying at the same time.

Here is my own small example of why this matters. Say a CDO holds 5 loans, and each loan has a 20% chance to fail. If the loans are independent, the chance that all 5 fail is:

$$0.2^5 = 0.2 \times 0.2 \times 0.2 \times 0.2 \times 0.2 = 0.00032 = 0.032\%$$

But if the loans are perfectly connected (when one fails, all fail), the chance that all 5 fail is just the chance that one fails: **20%**. That is 0.2 / 0.00032 = **625 times** bigger. Same loans, same 20%, but one wrong assumption about how they move together.

### 2. Economists are too sure of themselves

The second lesson is about confidence. Economists in the Survey of Professional Forecasters give a **90% prediction interval** for GDP growth. If the interval is honest, the real number should fall outside it only 10% of the time.

From 1993 to 2010, that is 18 years. We would expect about:

$$18 \times 10\% = 1.8 \approx 2 \text{ misses}$$

The real number fell outside the interval **6 times**. That is 6 / 18 = 33%, not 10%. If you go back to 1968, it was outside almost half the time.

The worst example was 2008. Economists forecast growth of 2.4%. The economy shrank by 3.3%. They had given only a 3% chance that the economy would shrink at all.

Silver estimates that an honest 90% interval would be about 6.4 points wide, or ±3.2 points. So when someone says "growth will be 2.5% next year", the honest version is:

$$2.5\% - 3.2\% = -0.7\% \quad \text{to} \quad 2.5\% + 3.2\% = 5.7\%$$

That covers everything from a recession to a boom. Not a very exciting forecast, but a true one. I think this is my favourite idea in the book: **a wide interval is not a weak forecast if the world really is that uncertain.**

### 3. Noise that looks like a signal

This is the chapter about randomness, and it is the one I think every data person should read.

Silver tells the story of the **Super Bowl indicator**. From 1967 to 1997, when a team from the old NFL won the Super Bowl, the stock market went up 14% on average for the rest of the year. When a team from the old AFL won, the market fell almost 10%. The rule was right in **28 of 31 years**.

How likely is that by luck? I did a quick check myself. If each year were a coin flip (50/50), the chance of 28 or more right out of 31 is:

$$P(X \ge 28) = \frac{\binom{31}{28} + \binom{31}{29} + \binom{31}{30} + \binom{31}{31}}{2^{31}} = \frac{4{,}495 + 465 + 31 + 1}{2{,}147{,}483{,}648} \approx \frac{1}{430{,}000}$$

Silver mentions a standard significance test that gives about 1 in 4,700,000. My simple coin-flip version is less extreme, but either way it looks like a very strong signal. And it is nonsense. Football does not move the stock market. In 1998, Denver (an AFL team) won, and the market went **up** 28%.

So how does a fake pattern pass a test like that? Because nobody tests just one idea. The US government publishes about **45,000** economic indicators. Here is another small calculation of my own: if you test 45,000 random variables with the usual 5% significance level, you expect

$$45{,}000 \times 0.05 = 2{,}250$$

of them to look "significant" by pure chance. Find enough of them, and you will find a Super Bowl indicator. Silver also notes that there were only 11 recessions in the US after World War II. Eleven events, thousands of possible causes. This is the perfect setting for **overfitting**: a model that learns the noise in old data instead of the signal.

I made a small simulation to show what overfitting looks like:

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/signal-noise-overfit.png" alt="Simulated data with a straight-line fit and a wiggly polynomial that passes through every old point but misses the new points." />
  <figcaption>Figure 2: Overfitting on simulated data. The orange curve fits the old points perfectly, but it misses the new ones. Simulated data, made for this post.</figcaption>
</figure>

On the 12 old points, the complex model has an average error of **0.00**. The straight line has 0.51. It looks like the complex model wins. But on 8 new points, the straight line has an average error of 0.83, and the complex model has **1.87**, more than twice as bad. The complex model did not learn the signal. It memorised the noise.

Silver has a similar story about a trading rule he calls "Manic Momentum": sell when the market falls, buy when it rises. From 1976 to 1985, $10,000 would have become about $25,000, better than the $18,000 from just buying and holding. But once you add trading costs, the result drops to about $1,100. A pattern in old data is not the same as a pattern you can use.

### 4. The weather: a real success story

Not all forecasting is bad. Weather forecasts have become much better, and Silver explains why: forecasters understand the physics, they get fast feedback every day, and they check their own results.

The way to check a probability forecast is **calibration**. If you say "20% chance of rain" on 100 days, it should rain on about 20 of them. The US National Weather Service is very well calibrated.

The commercial forecasters are more interesting. The Weather Channel has what Silver calls a **wet bias**. When it says 20%, it really rains only 5 to 10% of the time. They do this on purpose, and they admit it. People get angry when it rains after a "sunny" forecast, but they are happy when a predicted rain does not come. Local TV is worse. In one study, when a Kansas City TV station said 100% chance of rain, it did **not** rain about one-third of the time.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/signal-noise-calibration.png" alt="Calibration chart: the dashed diagonal is perfect calibration. The Weather Channel at 20 percent forecast sees rain only 5 to 10 percent of the time. Kansas City local TV at 100 percent sees rain about two times in three." />
  <figcaption>Figure 3: Calibration of rain forecasts. Only the two points come from the book. The diagonal is the ideal, not real data. Source: <em>The Signal and the Noise</em>, chapter 4.</figcaption>
</figure>

I like this chapter because it shows that a forecast can be wrong in two ways. It can be inaccurate, or it can be dishonest about its own uncertainty.

### 5. Earthquakes: when the signal is too weak

Earthquakes are the opposite of weather. We know a lot about how often they happen, but almost nothing about **when** the next big one will come.

What we do know is the **Gutenberg-Richter law**: for each step up in magnitude, earthquakes become about 10 times less common. Real data from the US Geological Survey shows it well:

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/signal-noise-earthquakes.png" alt="Bar chart on log scale of earthquakes per year: 1,319 of magnitude 5, 134 of magnitude 6, 15 of magnitude 7, 1 of magnitude 8 or more." />
  <figcaption>Figure 4: Average number of earthquakes per year worldwide, 2000 to 2012. Source: US Geological Survey, Earthquake Facts and Statistics.</figcaption>
</figure>

Check the ratios: 1,319 / 134 ≈ 9.8, and 134 / 15 ≈ 8.9. Close to 10 each time. At the same time, each step up in magnitude releases about **32 times** more energy. So a magnitude 7 is about

$$32 \times 32 = 1{,}024 \approx 1{,}000$$

times stronger than a magnitude 5. Few big earthquakes, but each one is huge.

This law lets us say "a magnitude 7 will probably hit this region once every few decades." It does not let us say "next Tuesday". Silver shows how scientists who tried to predict exact dates ended up fitting their models to noise in the past, the same overfitting problem from section 3.

### 6. Foxes and hedgehogs

Silver uses an idea from the psychologist Philip Tetlock. There are two types of experts:

- **Hedgehogs** have one big idea and explain everything with it. They are confident and they make bold predictions.
- **Foxes** know many small things. They mix different sources, they change their mind, and they talk in probabilities.

Foxes predict better. Tetlock also found that foxes get better with experience, while hedgehogs often get worse, because more knowledge gives them more ways to confirm what they already believe.

The problem is that hedgehogs are more fun to watch. Silver checked the predictions on a US political TV show, *The McLaughlin Group*. The four main panelists were right between **49% and 52%** of the time. A coin would do the same job.

### 7. Think like Bayes

The answer Silver gives is **Bayes' theorem**. Start with a prior belief, then update it when new evidence comes. Do not jump from 0% to 100%, and do not ignore new data either.

His most powerful example is 11 September 2001. Say that before the first plane, the chance of a terror attack on Manhattan's tall buildings was 1 in 20,000. Plane accidents into buildings were also rare, about 1 in 12,500 per day. After the first plane:

$$P(\text{attack} \mid \text{plane}) = \frac{1 \times \frac{1}{20{,}000}}{1 \times \frac{1}{20{,}000} + \frac{1}{12{,}500} \times \frac{19{,}999}{20{,}000}} \approx 38\%$$

After the second plane, using 38% as the new prior, it becomes about 99.99%. I wrote a full step-by-step version of this calculation in my post about [Bayes' rule]({{ site.baseurl }}{% post_url 2026-10-13-bayes-rule-explained %}), so I will not repeat it here.

For Silver, Bayes is not only a formula. It is an attitude: say your belief as a number, be honest about it, and change it a little each time the world gives you new information.

### Other things in the book

- **Chess.** The match between Kasparov and Deep Blue in 1997. Silver tells how one strange move by the computer, which may have been a bug, made Kasparov believe it was smarter than it really was. Sometimes we see a signal because we expect one.
- **Poker.** Silver played poker for a living for a few years. He describes a "Pareto principle of prediction": the first 20% of effort gets you most of the way. That is why average players are much closer to the best than to the worst.
- **Sports betting.** A top bettor needs about a 54% win rate just to cover the bookmaker's fee. One of the best in the world wins about 57%. Even for experts, the edge over pure chance is small.
- **Baseball.** Stats and scouts are not enemies. The best teams use both.
- **Terrorism.** Attacks follow a power law, like earthquakes. Using this, a 9/11-sized attack was a clear possibility even before it happened.

### What I take from it as a data person

I work with data, and this book changed some habits:

1. **I report ranges, not single numbers.** A forecast without uncertainty is only half a forecast.
2. **I check calibration.** For any classifier that outputs a probability, I ask: when it says 70%, is it right 70% of the time?
3. **I am more suspicious of strong patterns from many tests.** If I tried 50 features, one of them looking "significant" means very little.
4. **I prefer simple models when data is small.** Eleven recessions cannot support a model with a hundred variables.

When I made my own [Indonesia election forecast]({{ site.baseurl }}{% post_url 2025-08-11-indonesia-election-2024-forecast %}), I used a lot of these ideas: averaging many polls instead of trusting one, and showing a probability instead of a single winner.

### My critical view

- **It is long and sometimes slow.** Some chapters (baseball and chess) go deep into topics that not every reader cares about. You can skip parts of them without losing the main idea.
- **Bayes is not magic.** Silver presents it almost as the answer to everything. But a Bayesian model with a bad prior is still a bad model. The hard part is choosing the prior, and the book does not say much about that.
- **The book is from 2012.** Some examples feel old now, and Silver's own forecast of the 2016 US election became a famous example of how hard all this is. To be fair, his model gave Trump about a 30% chance, which is not small. But many people read it as "Clinton will win", which is exactly the kind of misunderstanding the book warns about.
- **It is very US-focused.** Almost all the examples are American.

### Final thought

The thing I remember most is not a number. It is the idea that being wrong is normal, but being **overconfident** is the real mistake. The rating agencies, the economists and the TV experts were not wrong because they were stupid. They were wrong because they were too sure.

Silver's advice is simple to say and hard to do: think in probabilities, check your results, and expect noise. If you work with data, or if you just watch the news and wonder why experts are so often wrong, this book is worth your time.

**References**
- Silver, N. (2012). *The Signal and the Noise: Why So Many Predictions Fail, but Some Don't*. Penguin Press.
- U.S. Geological Survey. *Earthquake Facts and Statistics* (number of earthquakes worldwide, 2000 to 2012).
- Tetlock, P. E. (2005). *Expert Political Judgment: How Good Is It? How Can We Know?* Princeton University Press.
