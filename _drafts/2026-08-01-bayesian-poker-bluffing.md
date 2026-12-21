---
layout: post
title:  "Is It a Bluff? Bayes' Rule at the Poker Table"
subtitle: "One hand of Texas Hold'em, street by street, with the math behind every update"
author: audhi
categories: [ article ]
tags: [ statistics, probability, python, poker ]
math: true
---
The river card is the 7♦. There is $69 in the middle. My opponent puts in $69 more, the full size of the pot. I hold K♦ Q♦, so I have a pair of kings. Should I call?

Most players answer with a feeling. "They look nervous." "They always bet big when they have it." But under the feeling there is a real math question, and it has a name: **Bayes' rule**. You start with a guess about the cards your opponent might hold. Every time they act, and every time a new card is turned over, you update that guess.

In this post I play one hand of No-Limit Texas Hold'em from the first card to the last decision. At every step I show what happened, the numbers, and the calculation. I also spend some time on bluffing: why it exists, why it breaks the simple rule "a big bet means a big hand", and how much it changes the right answer.

You don't need to be a strong player to follow this. If you know that a flush beats a straight, you know enough.

> **A quick refresher.** In Texas Hold'em each player gets two private cards. Then five shared cards are dealt face up in three steps: the **flop** (three cards), the **turn** (one card) and the **river** (one card). There is a round of betting before the flop and after each step. At the end, the best five-card hand made from your two cards and the five shared cards wins.

### Bayes' rule in one minute

Here is the rule:

$$
P(H \mid E) = \frac{P(E \mid H)\,P(H)}{P(E)}
$$

In poker words:

- $$H$$ is a guess about the cards, for example "my opponent has a strong hand".
- $$E$$ is the evidence, for example "my opponent bets".
- $$P(H)$$ is the **prior**: how likely the guess was before the bet.
- $$P(E \mid H)$$ is the **likelihood**: if they really have a strong hand, how often do they bet?
- $$P(H \mid E)$$ is the **posterior**: how likely the guess is after I see the bet.

The bottom part, $$P(E)$$, is the total chance of a bet from all hands together. It makes the answers add up to 100%.

Let me try it with simple numbers. Imagine a player who, in some spot, has a strong hand 40% of the time and a weak hand 60% of the time. With a strong hand they bet 90% of the time. With a weak hand they bet 20% of the time. Those weak-hand bets are their **bluffs**: bets made to get a better hand to fold.

$$
P(\text{strong} \mid \text{bet}) = \frac{0.9 \times 0.4}{0.9 \times 0.4 + 0.2 \times 0.6} = \frac{0.36}{0.48} = 75\%
$$

Now take a second player. Same strong hands, same 90%. The only difference is that they bluff with 50% of their weak hands.

$$
P(\text{strong} \mid \text{bet}) = \frac{0.9 \times 0.4}{0.9 \times 0.4 + 0.5 \times 0.6} = \frac{0.36}{0.66} \approx 55\%
$$

The formula can feel cold, so Figure 1 shows the same thing as 100 hands. Most people find this easier, and research agrees: people solve Bayes problems much better when the numbers are counts ("36 out of 48") instead of percentages (Gigerenzer & Hoffrage, 1995).

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/poker-bayes-icon-array.png" alt="Two grids of 100 dots. In both, 40 dots are strong hands and 36 of them bet. On the left, a careful player bluffs with 12 of 60 weak hands, so 36 of 48 bets are strong, 75%. On the right, a wild player bluffs with 30 of 60 weak hands, so 36 of 66 bets are strong, 55%." />
  <figcaption>Figure 1: The same 100 hands for two players. Blue dots are strong hands, orange dots are weak hands. A filled dot means the player bets. Both players bet the same 36 strong hands. The wild player adds more bluffs, so a bet from them is less likely to be strong.</figcaption>
</figure>

This is the first big idea of the post. **Bluffing doesn't change the strong hands. It changes how much a bet tells you.** Against a player who never bluffs, a bet is close to proof. Against a player who bluffs a lot, a bet is mostly noise.

It also shows why bluffing has to exist. If a player never bluffed, $$P(\text{strong} \mid \text{bet})$$ would be 100%. Everybody would fold every time that player bet, and their strong hands would never get paid. Bluffs are the reason a strong hand can win a big pot.

### Counting hands, and why the open cards matter

Before we play the hand, we need one more tool: counting.

There are 52 cards, so there are $$\binom{52}{2} = 1{,}326$$ different two-card starting hands. Poker players call each one a **combo**. Combos come in three types:

| Hand type | Example | Combos |
|---|---|---|
| Pair | K♠ K♣ | 6 |
| Suited (same suit) | A♥ K♥ | 4 |
| Offsuit (different suits) | A♠ K♦ | 12 |

Here is the second big idea. **Every card you can see is evidence.** If it is in your hand or on the table, it can't be in your opponent's hand. Bayes' rule handles this with no extra work: we remove the combos that are now impossible and share the probability among the ones that are left.

Look at the chance that one opponent holds two aces:

$$
P(\text{AA}) = \frac{\binom{4}{2}}{\binom{52}{2}} = \frac{6}{1326} \approx 0.45\%
$$

If I hold the A♠, only three aces are left, and there are 50 cards I can't see:

$$
P(\text{AA} \mid \text{I hold A}\spadesuit) = \frac{\binom{3}{2}}{\binom{50}{2}} = \frac{3}{1225} \approx 0.24\%
$$

If another ace then lands on the flop, only one AA combo is left among 47 unseen cards:

$$
P(\text{AA} \mid \text{A}\spadesuit \text{ in my hand, A}\diamondsuit \text{ on the flop}) = \frac{1}{\binom{47}{2}} = \frac{1}{1081} \approx 0.09\%
$$

From 1 in 221, to 1 in 408, to 1 in 1,081. Players call this **card removal**, and a card that takes away some of your opponent's hands is called a **blocker**.

Open cards do a second job too. They change what each combo is worth. Before the flop, 9♠ 9♣ is a medium pair. When a 9 lands on the flop, the same two cards are three of a kind. The combo is still there, but it has moved to a different group.

### The hand

Here is the hand I will use for the rest of the post. The game is No-Limit Hold'em with $1/$2 blinds. The hand is made up, but it is a very normal spot.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/poker-bayes-hand.png" alt="The hand in four columns. Before the flop: I hold K of diamonds and Q of diamonds; they raise to 6 dollars from the button and I call from the big blind; pot 13 dollars. Flop K of hearts, 9 of hearts, 4 of clubs: I check, they bet 8, I call, pot 29. Turn 2 of spades: I check, they bet 20, I call, pot 69. River 7 of diamonds: I check, they bet 69, the full pot. Call or fold?" />
  <figcaption>Figure 2: The hand, street by street. I hold K♦ Q♦ in the big blind. My opponent raised from the button and kept betting. On the river I have to decide.</figcaption>
</figure>

To use Bayes I need two things.

**A prior: what can they have before the flop?** A player on the button (the last seat to act) usually raises with a lot of hands. I gave this player about 30% of all hands: every pair, most aces, suited kings and queens, good offsuit cards like K♠ J♦, and some suited connectors like 7♠ 6♠. That is 394 combos. You can see the full range on the left side of Figure 5, later in the post.

**Likelihoods: how does this player bet with each kind of hand?** This part is my read of the player. It doesn't come from a book. I group hands by what they hold on each street and guess how often each group bets:

| Their hand | Bets the flop | Bets the turn |
|---|---|---|
| Two pair or better | 85% | 85% |
| Top pair or a higher pair | 90% | 75% |
| Flush draw | 80% | 60% |
| Weaker pair | 45% | 20% |
| No pair, no draw | 55% | 25% |

In plain words: they like to bet the flop with almost anything (this is very common), but on the turn they slow down with weak hands. Keep in mind that the final answer depends on these guesses. I come back to this at the end.

### Step 1: my cards and the flop take combos away

Before anyone bets, my own cards and the flop already change the picture. My K♦ and Q♦ remove 44 combos from their range. The flop K♥ 9♥ 4♣ removes 39 more. Out of 394 combos, 311 are left.

Some hands lose a lot:

| Hand | In their range | After my K♦ Q♦ | After the flop K♥ 9♥ 4♣ |
|---|---|---|---|
| KK | 6 | 3 | 1 |
| AK | 16 | 12 | 8 |
| KQ (same as my hand) | 16 | 9 | 6 |

There are only four kings in the deck. I have one and the flop has one, so my opponent can hold KK in just one way: K♠ K♣.

This is the code I used for the counting:

```python
from itertools import combinations

deck = [r + s for r in "23456789TJQKA" for s in "shdc"]

def combos(hand, dead=()):
    """All card pairs for a hand like 'KK', 'AKs' or 'AKo', without dead cards."""
    out = []
    for c1, c2 in combinations(deck, 2):
        if {c1[0], c2[0]} != {hand[0], hand[1]}:
            continue
        if len(hand) == 3 and (c1[1] == c2[1]) != (hand[2] == "s"):
            continue
        if c1 not in dead and c2 not in dead:
            out.append(c1 + c2)
    return out

me, flop = ["Kd", "Qd"], ["Kh", "9h", "4c"]
for hand in ["KK", "AKs", "AKo"]:
    print(hand, len(combos(hand)), len(combos(hand, me)), len(combos(hand, me + flop)))
# KK 6 3 1
# AKs 4 3 2
# AKo 12 9 6
```

So how often am I behind right now, before any bet? The hands that beat my pair of kings with a queen are AA (6 combos), AK (8), KK (1), 99 (3), 44 (3) and K9 suited (2). That is 23 of 311 combos:

$$
P(\text{they are ahead}) = \frac{23}{311} \approx 7.4\%
$$

Good news so far. But they haven't acted yet.

### Step 2: the flop bet

I check. They bet $8 into $13. Now Bayes does its work. For each group, I multiply the number of combos by the chance that the group bets. Then I divide by the total.

| Their hand on the flop | Combos | Share before | Chance to bet | Combos × chance | Share after the bet |
|---|---|---|---|---|---|
| Two pair or better (99, 44, KK, K9s) | 9 | 2.9% | 0.85 | 7.7 | 4.1% |
| Top pair or a higher pair (AK, KQ, KJ, AA...) | 44 | 14.1% | 0.90 | 39.6 | 21.2% |
| Flush draw (two hearts) | 22 | 7.1% | 0.80 | 17.6 | 9.4% |
| Weaker pair (QQ, A9, 98s...) | 81 | 26.0% | 0.45 | 36.5 | 19.5% |
| No pair, no draw | 155 | 49.8% | 0.55 | 85.3 | 45.7% |
| **Total** | **311** | | | **186.6** | |

For example, for top pair or a higher pair:

$$
P(\text{top pair+} \mid \text{bet}) = \frac{44 \times 0.90}{186.6} = \frac{39.6}{186.6} \approx 21.2\%
$$

The 186.6 at the bottom is $$P(E)$$ from the formula, written as combos. Out of 311 combos, about 187 would bet here.

In code, a Bayes update is just a few lines:

```python
def update(prior, p_action):
    """Bayes: multiply prior by likelihood, then divide by the total."""
    joint = {k: prior[k] * p_action[k] for k in prior}
    total = sum(joint.values())          # this is P(action)
    return {k: v / total for k, v in joint.items()}

flop_range = {"two pair+": 9, "top pair+": 44, "flush draw": 22, "weaker pair": 81, "no pair": 155}
p_bet = {"two pair+": 0.85, "top pair+": 0.90, "flush draw": 0.80, "weaker pair": 0.45, "no pair": 0.55}
update(flop_range, p_bet)
# {'two pair+': 0.041, 'top pair+': 0.212, 'flush draw': 0.094, 'weaker pair': 0.195, 'no pair': 0.457}
```

Look at the result. The flop bet is real information, but not much. Almost half of their betting hands still have nothing. This is normal. The player who raised before the flop bets the flop very often, and poker players have a name for it: the **continuation bet**. Also look at the flush draws. A bet with a draw is called a **semi-bluff**: right now the hand is weak, but it can still become the best hand on the next card.

I call. The pot is $29.

### Step 3: the turn card and the turn bet

The turn is the 2♠. It looks like nothing, but it does two small things. Combos with the 2♠ are gone (311 becomes 307). And 22, which was a weak pair on the flop, is now three of a kind. So "two pair or better" goes up from 4.1% to 4.9% before anyone acts. The card alone moved the numbers.

I check again, and they bet $20. I use the turn column of my table and do the same multiplication:

| Their hand on the turn | Share before the bet | Chance to bet | Share after the bet |
|---|---|---|---|
| Two pair or better | 4.9% | 0.85 | 10.1% |
| Top pair or a higher pair | 21.4% | 0.75 | 39.2% |
| Flush draw | 9.5% | 0.60 | 13.9% |
| Weaker pair | 18.9% | 0.20 | 9.2% |
| No pair, no draw | 45.3% | 0.25 | 27.6% |

This second bet says a lot more than the first one. Most weak hands give up on the turn, so the hands that keep betting are stronger. The chance that they are ahead of me goes from 12% to 23%. I call again. The pot is now $69.

### Step 4: the river and the big bet

The river is the 7♦. Again, the card does two things.

First, all the flush draws missed. Every hand that was a semi-bluff is now just a weak hand. There is no next card to hope for, so a bet from these hands can only win if I fold. These are the real bluffs.

Second, a few hands get better. 77 is now three of a kind, and K7 suited is now two pair. Before the river bet, my opponent is ahead about 25% of the time.

Then they bet $69, the size of the pot. For the river I group hands by how they compare with my hand, and I add one new likelihood: the **bluff rate**, which is how often they bet the pot with no pair. I think this player bluffs about 30% of the time here. To keep the numbers easy, the table imagines this exact spot 1,000 times.

| Their hand on the river | Times out of 1,000 | Chance to bet the pot | Times they bet |
|---|---|---|---|
| Beats me (AA, AK, sets, two pair) | 254 | 0.80 | 203 |
| Same hand as mine, KQ (we split) | 54 | 0.25 | 13.5 |
| Pair of kings with a weaker kicker (KJ, KT...) | 199 | 0.15 | 30 |
| Smaller pair (QQ, JJ, A9...) | 159 | 0.05 | 8 |
| No pair (missed draws, ace-high) | 333 | 0.30 | 100 |
| **Total** | **999** | | **354.5** |

(The numbers are rounded, so the total is 999 and not 1,000.)

Now I can read the answer from the last column. Out of about 355 times they make this bet:

$$
P(\text{they beat me} \mid \text{pot bet}) = \frac{203}{354.5} \approx 57\%
$$

$$
P(\text{I win} \mid \text{pot bet}) = \frac{30 + 8 + 100}{354.5} + \frac{1}{2} \times \frac{13.5}{354.5} \approx 38.9\% + 1.9\% = 40.8\%
$$

I count a split pot as half a win.

So they are ahead more often than not. Before the bet it was 25%, and now it is 57%. That sounds like a fold. It isn't, and the reason is the price.

### Step 5: is 41% enough? Pot odds

To call, I must pay $69. If I win, I get the $69 that was already in the pot plus their $69 bet, so $138. The chance I need to break even is:

$$
\text{needed chance} = \frac{\text{call}}{\text{call} + \text{what I can win}} = \frac{69}{69 + 138} = 33.3\%
$$

This is called **pot odds**. A pot-size bet always asks for 33.3%, whatever the amounts are. I have 40.8%, so calling is better than folding. I can also show it as expected value (EV). If I call, the final pot is $207:

$$
\text{EV(call)} = 0.408 \times 207 - 69 \approx +\$15
$$

Folding is worth $0 from this point. So if my read is right, I earn about $15 on average every time I make this call. I will lose this hand more often than I win it, and calling is still correct. This is the part of poker that feels strange at first.

I call.

### How the bluff rate changes everything

The 30% bluff rate was a guess. What if I'm wrong? Figure 3 runs the same river calculation for every bluff rate from 0% to 100%.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/poker-bayes-bluff-curve.png" alt="Line chart. The x-axis is the opponent's bluff rate from 0 to 100 percent. The y-axis is my chance to win when they bet. The line rises from 18 percent at no bluffs to 64 percent at 100 percent bluffs. It crosses the 33 percent pot-odds line at a bluff rate of 18 percent. Marked points: careful player 10 percent gives 27 percent, my read 30 percent gives 41 percent, wild player 50 percent gives 50 percent." />
  <figcaption>Figure 3: My chance to win when they bet the pot on the river, for different bluff rates. Below the dashed line, folding is better. The decision flips at a bluff rate of about 18%.</figcaption>
</figure>

Here are three players with the same cards and the same bets, but a different bluff rate:

| Opponent | Bluff rate | My chance to win when they bet | Best decision |
|---|---|---|---|
| Careful player | 10% | 27% | Fold |
| My read | 30% | 41% | Call |
| Wild player | 50% | 50% | Call |

If they never bluffed, my chance would be only 18%, and that would come from the few weaker hands they bet for value. At a bluff rate of about 18%, calling and folding are worth exactly the same. So the whole decision comes down to one question: when this person misses, do they bluff more or less than about one time in five? That is a much more useful question at the table than "do they look nervous?"

It also helps to look at the same bet from the other side of the table. Say I am the one with no pair. My $69 bluff is trying to win the $69 in the pot. It makes money if my opponent folds often enough:

$$
\text{fold needed} = \frac{\text{bet}}{\text{bet} + \text{pot}} = \frac{69}{69 + 69} = 50\%
$$

So a pot-size bluff must work at least half of the time. And for the caller, as we saw, at least 33.3% of the betting hands must be hands the caller beats. Game theory puts the two sides together. A "balanced" player bluffs just enough that the caller gains nothing by calling and nothing by folding. With a pot-size bet, that means about one bet in three is a bluff (Sklansky, 1999; Chen & Ankenman, 2006). My opponent goes past that point, so calling makes money. Against a player who stays below it, folding makes money.

### The whole hand in one picture

Figure 4 puts every update together. Each bar is my opponent's range at one moment. Some steps are cards and some are actions.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/poker-bayes-range-steps.png" alt="Stacked bar chart with six bars, one for each step of the hand. The share of opponent hands that are ahead of me: flop dealt 7 percent, after the flop bet 11 percent, turn dealt 12 percent, after the turn bet 23 percent, river dealt 25 percent, after the river pot bet 57 percent. Other segments show split hands, hands behind with a draw, and hands behind." />
  <figcaption>Figure 4: My opponent's possible hands after each card and each action, compared with my K♦ Q♦. Orange is the share that beats me at that moment. The river bluff rate is 30%.</figcaption>
</figure>

Three things stand out for me:

- **Cards move the bars, not only bets.** The 2♠ and the 7♦ changed the range before anyone put in a dollar. The river also turned every aqua "draw" into plain blue "behind".
- **Bets don't all carry the same weight.** The flop bet moved "ahead" from 7% to 11%. The turn bet nearly doubled it. The river pot bet more than doubled it again, from 25% to 57%. Bigger bets late in the hand come from stronger ranges.
- **Being behind 57% of the time can still mean "call".** The posterior tells me where I stand. The pot odds tell me what to do about it.

Figure 5 shows the same story on the usual 13 × 13 poker grid. On the left is every hand they raise with before the flop. On the right is where the probability sits after the river bet.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/poker-bayes-range-grid.png" alt="Two 13 by 13 hand grids. Left: the opponent's starting range, about 30 percent of hands, shaded evenly. Right: the posterior after the river pot bet. The darkest cells are AA 12 percent and AK offsuit 12 percent, then 99 7 percent, 44 7 percent, AK suited, K9 suited and K7 suited 4 percent each, KQ offsuit 3 percent, 22 3 percent, and KK, KJ offsuit and KT offsuit 2 percent each. Many ace-high cells stay light blue." />
  <figcaption>Figure 5: Left: their starting range (pairs on the diagonal, suited hands above it, offsuit hands below). Right: the posterior after the river bet. Darker cells hold more probability, and cells with at least 2% show the number.</figcaption>
</figure>

To me, the right side is the best picture of Bayes in poker. The weight piles up on the strong hands (AA, AK, 99, 44), but it doesn't drop to zero anywhere else. The light blue cells in the top rows and the left column are ace-high hands that missed and decided to bet anyway. Each one is small. Together, the no-pair hands are 28% of their bets.

### What about blockers?

You often hear advice like this: "If you hold a card that blocks their bluffs, fold more." In this hand, their bluffs are mostly missed heart draws and ace-high hands. My K♦ Q♦ doesn't block any heart draws.

So I ran the same hand with K♣ Q♥ instead, which holds one heart. My chance to win moved by less than one point at every bluff rate (40.7% against 40.8% at a 30% bluff rate). With a range of about 300 combos, one card takes away only a handful. Blockers are real, but in a spot like this they are a small effect. The bluff rate matters much more.

### What the model can't see

I like this way of thinking, but I want to be honest about its weak parts.

- **The likelihoods are guesses.** "Bets the flop 55% of the time with nothing" came from my head, not from data. With a tracking tool and a few thousand hands against the same player, you could measure these numbers. Without that, the answer is only as good as the read.
- **I used one bet size per street.** Real players bet different amounts with different hands, and the size itself is evidence. A small river bet and a pot-size bet should update the range in different ways.
- **People change.** A player who just lost a big pot may bluff more for the next hour. My model has one fixed bluff rate.
- **I left out tells and timing.** How long someone thinks, or how they put their chips in, is also evidence. Bayes can use it, but you need a likelihood for it, and that is even harder to guess.
- **The groups are simple.** I put ace-high hands and missed flush draws in one group with one bluff rate. A real player probably bluffs more with a missed draw, because ace-high can sometimes win at showdown without a bet.

None of these breaks the method. They just tell you where to spend your attention: on better likelihoods, not on harder math.

### Final thoughts

When I started this post, I thought the formula would be the interesting part. It turned out to be the bluff. Without bluffs, poker would be easy: a bet would mean a strong hand, and you would fold. Bluffs turn a bet into a probability instead of a fact. And the open cards keep moving that probability, even when nobody does anything.

If you take one thing from this post, take the two-step habit. First, **update**: which hands are still possible after this card and this bet? Second, **compare with the price**: is my chance higher than what the pot asks for? A good call can lose and a bad call can win. Over many hands, it is the habit that counts.

And if you play for real money, only play with money you can afford to lose. The math helps you make better decisions. It doesn't remove the luck.

**References**

- Wikipedia, [Bayes' theorem](https://en.wikipedia.org/wiki/Bayes%27_theorem).
- Wikipedia, [Texas hold 'em](https://en.wikipedia.org/wiki/Texas_hold_%27em) (rules and betting rounds).
- Wikipedia, [Poker probability](https://en.wikipedia.org/wiki/Poker_probability) (counting starting hands and combos).
- Wikipedia, [Pot odds](https://en.wikipedia.org/wiki/Pot_odds).
- Gigerenzer, G., & Hoffrage, U. (1995). [How to improve Bayesian reasoning without instruction: Frequency formats](https://doi.org/10.1037/0033-295X.102.4.684). *Psychological Review*, 102(4), 684-704.
- Sklansky, D. (1999). *The Theory of Poker*. Two Plus Two Publishing.
- Chen, B., & Ankenman, J. (2006). *The Mathematics of Poker*. ConJelCo.
