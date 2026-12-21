---
layout: post
title:  "Who Talks to Whom in Friends?"
subtitle: "Ten seasons of dialogue as a network, and what it says about each friend"
author: audhi
categories: [ article ]
tags: [ network analysis, python, data analytics ]
math: true
---
Ask ten fans who the best pair in *Friends* is, and you will probably get ten different answers. Ross and Rachel. Monica and Chandler. Joey and Chandler, the roommates. Instead of arguing, I decided to count.

I took the transcripts of all ten seasons and asked one simple question: **who speaks in the same scene as whom?** From the answers, I built a network of the characters, and then I followed it season by season. The rule I used is easy to remember:

> Two or more characters have a relationship if they speak in the same dialogue scene.

This is a rough rule, and I will say what it cannot do at the end. But it gives us real numbers, and some of them surprised me.

### The data

The transcripts come from a fan website ([fangj.github.io/friends](https://fangj.github.io/friends/)). I collected them with a small Selenium script and saved one JSON file per episode, 228 files in total (a few double episodes are one file). Inside each file, the episode is a list of scenes, and each scene is a block of text where every line looks like `Monica: There's nothing to tell!`.

That sounds clean, but the names are a mess. The same person can be `Ross`, `ROSS`, or `RACH` for Rachel. Some lines are written for two people (`Ross and Rachel:`), some for a group (`All:`), and some have a note (`Chandler (to Monica):`). So the first job was cleaning:

```python
# One line of dialogue: NAME (optional note): text
LABEL_PATTERN = re.compile(r"^\s*([A-Za-z][A-Za-z0-9 .,'’&\-/]{0,40}?)\s*(?:\([^)]*\))?\s*:\s*(.*)$")

# Short names used in some transcripts
ALIASES = {'RACH': 'Rachel', 'MNCA': 'Monica', 'CHAN': 'Chandler', 'PHOE': 'Phoebe'}
```

I also split labels with many names into single characters, and I dropped group labels like `All` and roles like `Waiter`. Then I kept the characters who speak in at least 20 scenes: the six main characters and **16 recurring ones**. After cleaning, the numbers look like this:

| | Count |
|---|---|
| Scenes in total | 3,123 |
| Scenes with at least one known speaker | 3,047 |
| Scenes with two or more speakers (a relationship) | 2,573 |
| Pairs of characters sharing a scene (all scenes) | 13,075 |
| Lines of dialogue given to a known character | 87.8% |

The rest of the lines belong to minor characters, like waiters or one-time dates. I did the work in five notebooks, one for each step: preprocessing, exploration, network construction, visualization and relationship analysis.

### How to measure a relationship

Counting shared scenes is the obvious start, but it has a trap. The six friends are each in almost half of all scenes (44% to 49%), so they will meet each other often *by chance*. To see real closeness, I use three numbers. Let $$N$$ be the number of scenes with a known speaker, $$n_a$$ the scenes where character $$a$$ speaks, and $$n_{ab}$$ the scenes where $$a$$ and $$b$$ both speak.

**1. Chance of meeting.** When $$a$$ is in a scene, how often is $$b$$ there too?

$$
P(b \mid a) = \frac{n_{ab}}{n_a}
$$

**2. Lift.** Do they meet more often than two random characters would?

$$
\text{lift} = \frac{n_{ab} \cdot N}{n_a \cdot n_b}
$$

A lift of 1 means "just by chance". Above 1, they share more scenes than chance. Below 1, fewer.

**3. One-on-one scenes.** Scenes where *only* $$a$$ and $$b$$ speak. This is the closest I can get to a private conversation.

Here is an example with the pair that comes first in the ranking. Chandler speaks in 1,489 scenes, Monica in 1,423, and they speak together in 958 scenes, out of $$N = 3{,}047$$.

$$
P(\text{Chandler} \mid \text{Monica}) = \frac{958}{1{,}423} = 67.3\%, \qquad
\text{lift} = \frac{958 \times 3{,}047}{1{,}489 \times 1{,}423} = 1.38
$$

By chance alone, we would expect $$1{,}489 \times 1{,}423 / 3{,}047 \approx 695$$ shared scenes. They share 263 more than that.

In code, it is just counting all pairs in every scene:

```python
from itertools import combinations

# All pairs of speakers in a scene
list_pairs = []
for row in df_scenes[df_scenes['n_speakers'] >= 2].itertuples():
    for a, b in combinations(sorted(row.speaker_list), 2):
        list_pairs.append({'scene_id': row.scene_id, 'season': row.season,
                           'character_a': a, 'character_b': b, 'n_speakers': row.n_speakers})

# Lift of each pair
df_edges['lift'] = df_edges['scenes_together'] * N / (df_edges['n_a'] * df_edges['n_b'])
```

### The big picture: who is closest?

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/friends-pair-heatmap.png" alt="Two triangle heatmaps for the six main characters: scenes together (left) and lift (right)" />
  <figcaption>Figure 1: Scenes together (left) and lift (right) for the main six, all ten seasons.</figcaption>
</figure>

By the raw count, the top three are **Chandler and Monica (958 scenes)**, **Chandler and Joey (909)** and **Ross and Rachel (849)**. Lift gives almost the same top, with Monica and Phoebe (1.32) coming in second.

But look at the whole picture. All 15 pairs share between 661 and 958 scenes, and for eight of the 15 pairs the lift is between 1.03 and 1.13. In other words, the six friends really are one group, and the "special" pairs stand out only a little. There is also exactly one pair that meets *less* than chance: **Chandler and Rachel**, with a lift of 0.96.

The one-on-one scenes show the differences more clearly:

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/friends-one-on-one.png" alt="Bar chart of one-on-one scenes for the 15 pairs of main characters, from Rachel and Ross with 151 to Monica and Ross with 12" />
  <figcaption>Figure 2: Scenes where only these two characters speak.</figcaption>
</figure>

Three pairs are far ahead: **Ross and Rachel (151)**, **Chandler and Monica (148)** and **Chandler and Joey (122)**. After them, the number drops to 70. At the bottom, there is something that I did not expect: **Monica and Ross, brother and sister, have only 12 private scenes in ten seasons**, fewer than any other pair. They share 668 scenes, but almost always with other people in the room.

### Ten seasons: the group drifts apart

Now let us add time. First, how often does each friend speak, season by season?

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/friends-scene-share.png" alt="Line chart of the share of scenes in which each main character speaks, for each of the ten seasons" />
  <figcaption>Figure 3: The share of scenes in which each main character speaks.</figcaption>
</figure>

Chandler speaks in the largest share of scenes in seven of the ten seasons. Phoebe is at the bottom in each of the first six seasons. Most lines fall from Season 1 to Season 3, jump up in Season 5, reach a low around Season 9, and rise again in the final season.

The same shape appears when we look at pairs. For each season, I took the average share of scenes in which a pair speaks together, over all 15 pairs:

| Season | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| Average pair share | 35.0% | 28.9% | 24.4% | 25.0% | 30.8% | 21.5% | 20.8% | 20.7% | 17.5% | 25.3% |
| Scenes with all six speaking | 72 | 35 | 28 | 30 | 35 | 22 | 21 | 23 | 16 | 24 |

In Season 1, the whole gang speaks together in 72 scenes (22% of the season). In Season 9, it is only 16 scenes (5%). The scenes also get smaller: the average number of known speakers in a scene goes from 3.3 in Season 1 to 2.7 in Season 9. My reading is that the show moves from "six friends in one room" to many small storylines. In the last season, the group comes back together: the average goes up to 25.3%.

Here is the network of each season. The line between two characters is thicker when they share more scenes. The scale is the same in all ten pictures, so you can compare them.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/friends-season-networks.png" alt="Ten small network diagrams, one for each season, of the six main characters connected by lines of different thickness" />
  <figcaption>Figure 4: The network of the main six in each season. In Season 1, it is thick and tight. By Season 9, it is thin.</figcaption>
</figure>

### Where the stories are

The most interesting chart of the whole project, for me, is the one with one-on-one scenes by season. Each row is a pair and each column is a season.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/friends-one-on-one-seasons.png" alt="Heatmap of one-on-one scenes for 15 pairs in 10 seasons" />
  <figcaption>Figure 5: One-on-one scenes for each pair and each season. The bright cells are the relationships that the show was telling at that time.</figcaption>
</figure>

If you know the series, you can read the story right off the chart:

- **Chandler and Monica.** Private scenes: 0, 5, 3, 2 in Seasons 1 to 4. Then 21, 21, 29, 24, 25, 18 from Season 5 onward. They get together at the end of Season 4, and from then on they are the show's most regular pair.
- **Chandler and Joey.** 13 to 23 private scenes a season in Seasons 1 to 4 and 6, the roommate years. After Season 6, it is 2 to 8. Chandler has moved on to Monica.
- **Joey and Rachel.** Almost nothing for six seasons (0 to 6), then 16, 20 and 13 in Seasons 7 to 9. This is when the two are roommates in the story.
- **Ross and Rachel.** Two peaks, 24 private scenes in Season 3 (the year of "the break") and 23 in Season 8 (the pregnancy). Their share of all scenes is lowest in Season 7 (17%), when they are far apart.
- **Monica and Rachel.** 13 private scenes in Season 1, when Monica's new roommate is the whole premise. Then 3 to 10 per season, and almost nothing (1 or 3) from Season 7.
- **Joey and Phoebe.** A quiet pair that grows. At most 4 private scenes a season in Seasons 1 to 5, then between 7 and 12 in Seasons 6 to 10.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/friends-pair-trends.png" alt="Line chart of the share of scenes in which five key pairs speak together, by season" />
  <figcaption>Figure 6: Five key pairs, season by season. Monica and Chandler (green) are the only pair that goes up and stays up.</figcaption>
</figure>

Monica and Chandler are the only pair that gets *stronger* with time: they speak together in 28% of the scenes on average in Seasons 1 to 3, and in 33% in Seasons 8 to 10. Every other pair is lower in the last three seasons than in the first three. The strongest pair of each season is Chandler and Joey in Seasons 1 and 4, Ross and Rachel in Seasons 2 and 3, and Chandler and Monica in every season from 5 to 10. (In Season 8, they tie with Ross and Rachel, both at 82 scenes.)

### The six friends, one by one

This chart shows, for each main character, in what share of their scenes each of the others also speaks.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/friends-profiles.png" alt="Six small bar charts, one for each main character, showing the share of their scenes shared with each of the other five" />
  <figcaption>Figure 7: The "social circle" of each main character: how often each friend is in their scenes.</figcaption>
</figure>

**Ross** speaks in 1,388 scenes (46% of all scenes). Rachel is in 61% of them, and they have 151 private scenes. The next friend, Chandler, has 41. Ross is also the character with the most recurring partners in the data: for six of the 16 recurring characters, he is the main friend they share scenes with (Carol, Susan, Emily, Charlie, Elizabeth and Mona). Susan has 31 scenes in the data, and Ross speaks in every one of them. Monica is his sister, but she has the fewest private scenes with him of all (12).

**Rachel** speaks in 1,441 scenes (47%). Ross is her top partner (59%), followed by Monica (55%) and Phoebe (54%). Her private scenes are spread over four friends: Ross 151, Joey 70, Phoebe 60, Monica 49. The numbers also tell her housing story: private scenes with Monica are 13 in Season 1 and 1 to 3 in Seasons 7 to 10, while private scenes with Joey rise to 16, 20 and 13 in Seasons 7 to 9. Her weakest link is Chandler (lift 0.96, only 21 private scenes). Among the recurring characters, Tag (Season 7 and 8) belongs to her: 25 of his 27 scenes.

**Monica** speaks in 1,423 scenes (47%). Chandler is in **67%** of them, the highest chance of meeting for any pair of main characters. Phoebe comes next (57%). Her private scenes with Chandler jump from 0 to 5 a season to 18 to 29 once they are together, and she has 58 with Phoebe and 49 with Rachel. As we saw, only 12 are with Ross. Her recurring partners are family and the older boyfriend: Mr. Geller (42 of his 50 scenes), Mrs. Geller (39 of 47) and Richard (36 of 45).

**Chandler** speaks in 1,489 scenes (49%), more than anybody else. Monica is in 64% of his scenes and Joey in 61%, but with Ross (50%), Phoebe (46%) and Rachel (45%) the numbers are much lower. His 122 private scenes with Joey are second only to Monica among his partners (148), and the two are close in the early seasons. He has only 16 private scenes with Phoebe, the second-lowest of all 15 pairs. Janice, who comes back in all ten seasons, is *his*: he speaks in 36 of her 46 scenes.

**Joey** speaks in 1,438 scenes (47%). His profile is interesting because it is flat: Chandler is in 63% of his scenes, and all the others (Rachel, Ross, Monica, Phoebe) are at 49 to 50%. Everything special about Joey is in his private scenes: Chandler 122, Rachel 70, Phoebe 60, Ross 39, Monica 26. He is also the main partner of Gunther (47 of Gunther's 67 scenes), though Gunther is with everyone, a bit less with Monica (28 scenes), Phoebe (31) and Rachel (34).

**Phoebe** speaks in 1,326 scenes (44%), the fewest of the six, and the lowest share in each of the first six seasons. But she is the best-balanced friend. Her chance of meeting is between 50% (Ross) and 61% (Monica), and her private scenes are almost the same with Rachel (60), Joey (60) and Monica (58). Her top number of private scenes (60) is the lowest "best partner" among the six: the others have between 122 and 151. In plain words: Phoebe has no other half, but she is close to everyone. The one exception is Chandler, with only 16 private scenes. Her recurring partners are Mike (59 of his 65 scenes) and her half-brother Frank (19 of 21).

### Girls, guys and trios

How often does the group split by gender? The most common groups of exactly three main speakers are almost a tie:

| Trio | Scenes |
|---|---|
| Chandler, Joey, Ross | 66 |
| Monica, Phoebe, Rachel | 65 |
| Chandler, Joey, Monica | 60 |
| Chandler, Monica, Phoebe | 37 |

The third place is Chandler and Joey with Monica, the woman who is closest to them. If we count all scenes where *only* women speak (two or three of them), there are 232. For men, there are 268.

### The recurring characters

I also looked at the 16 recurring characters. They are all connected to several of the six, but each one is strongly tied to one or two. In this picture, each recurring character is linked to the two main characters with whom they share the most scenes.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/friends-secondary-network.png" alt="Network with the six main characters in the middle and 16 recurring characters around them, linked to their two closest main characters" />
  <figcaption>Figure 8: Recurring characters around the main six. The size of a dot is the number of scenes. The colour of a line is the colour of the main character.</figcaption>
</figure>

| Recurring character | Scenes | Seasons | Closest main character |
|---|---|---|---|
| Gunther | 67 | 2 to 10 | Joey (47 scenes), then Ross (43) |
| Mike | 65 | 3 to 10* | Phoebe (59) |
| Mr. Geller | 50 | 1 to 9 | Monica (42), then Ross (39) |
| Janice | 46 | 1 to 10 | Chandler (36) |
| Richard | 45 | 2 to 7 | Monica (36) |
| Carol | 42 | 1 to 7 | Ross (39) |
| Charlie | 33 | 9 to 10 | Ross (27) |
| Emily | 31 | 4 to 5 | Ross (29) |

(*Mike has one scene each in Seasons 3, 4 and 8 from other people with the same name. His real story is in Seasons 9 and 10, with 62 scenes.)

When I ran a community detection algorithm on the network, it found four groups: Ross and Rachel with Carol, Susan, Emily, Charlie, Tag, Gunther and others; Monica, Chandler and Joey with Janice and Richard; Phoebe with Mike and Frank; and Monica's parents on their own. I would not take this too seriously, because it depends on the settings (I kept only pairs with at least five shared scenes), but it matches what the numbers above say.

### What this method cannot tell you

I want to be careful here. A few limits:

- **Speaking is not the same as being there.** A character who is in the room but silent is not counted.
- **A scene is a scene.** A one-minute scene and a six-minute scene count the same.
- **Names are names.** I match people by the name before the colon, so two different people called "Mike" or "Paul" become one. It affects a few of the recurring characters, not the main six.
- **Fan transcripts are not perfect.** Scene breaks and spelling are decided by volunteers. About 12% of the lines come from minor characters, groups or roles that I left out, and the more than 300 lines labelled "All" are skipped.
- **Shared scenes are not friendship.** Monica and Ross are siblings with almost no private scenes. That does not mean they are not close. It means the show usually puts them in group scenes.
- **Most differences are small.** Lift is between 1.03 and 1.38 for all pairs but one. The clear signals are the one-on-one scenes and the changes over time.

### What I take from this

- **The six are one group, with a few special pairs.** Chandler and Monica, Ross and Rachel, and Chandler and Joey are the three that stand out.
- **The data follows the plot.** Without reading a single line of dialogue, the counts show who lives with whom, when couples form and when they break up.
- **Time matters more than totals.** The same pair can be the strongest in one season and nearly invisible in another. A single total number would hide this.
- **The group drifts apart.** In Season 1, the gang shares the screen. By Season 9, the show is made of small storylines.

If I do a second round, I want to look at *who answers whom*, line by line, and at the sentiment of the conversations. For now, I think that counting scenes was a good way to learn that the best pair depends on how you ask the question.

**References**
- Transcripts: [fangj.github.io/friends](https://fangj.github.io/friends/), a fan-made archive. The transcripts belong to their owners and are used here only for analysis.
- Analysis with `pandas`, `networkx` and `matplotlib`.
