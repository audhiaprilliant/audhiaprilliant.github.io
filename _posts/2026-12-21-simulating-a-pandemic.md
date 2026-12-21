---
layout: post
title:  "Simulating a Pandemic with Agents"
subtitle: "A small SIR model in Python, and what it can teach us about COVID-19"
author: audhi
categories: [ project ]
tags: [ agent-based modelling, python, covid-19 ]
---
In early March 2020, Indonesia announced its first confirmed COVID-19 cases (on March 2). A few days later, the WHO called the outbreak a pandemic (March 11). Suddenly everybody was talking about "the curve" and about how we had to "flatten" it.

But why would staying at home change a curve? It sounds strange at first. A tiny epidemic simulation gives a very clear answer. In this post, I will tell the COVID-19 story first, then show the model and what it says.

### A short story of 2020

The story started in December 2019, when doctors in Wuhan, China saw a group of strange pneumonia cases. The cause was a new coronavirus, later named SARS-CoV-2. It travelled fast, because people travel fast. Within a few weeks, it was in many countries.

Governments had one big problem: they had **no vaccine and no cure**. The only tools were behavior. Wear masks, keep distance, close schools and offices, stay at home. These tools were expensive for the economy and for mental health, so leaders needed to know if they would work.

That is where models came in. In March 2020, a team at Imperial College London published a simulation of the UK and the US. It did not treat people as one big number. It simulated individuals who live in households, go to school, go to work and meet others. The results said that without action, hospitals would be overwhelmed, and many governments changed their plans after reading it. The model was also criticized, for example for its code quality and its many assumptions. I think that is a healthy lesson: a model is a tool for thinking, not a crystal ball.

This kind of model is called **agent-based modelling**, or ABM. The idea is simple. Instead of writing one equation for the whole population, you create many small "agents", give each of them a few simple rules, and let them interact. Then you watch what happens.

### The model: SIR on a network

The simulation I built is a classic SIR model. Every person (agent) is in one of three states:

- **S**usceptible: healthy, but can catch the virus
- **I**nfected: sick, and can pass it to others
- **R**ecovered: no longer sick, and cannot be infected again

The rules for one day are:

1. Every infected person meets their contacts, one by one.
2. For each susceptible contact, there is a 10% chance to pass on the virus.
3. After 7 days, the infected person recovers.

The "contacts" come from a network. I used a random network of 500 people, where each pair of people has a 1.5% chance to be connected. This gives about 7.5 contacts per person. We start with 3 infected people ("patient zeros").

### How it is built

I wanted the code to be small and fast, so I avoided making a class for every person. A person is just a dictionary with two values, and the network is an *adjacency list*: for each person, a list of their contacts.

```python
# the network: {person: [contact, contact, ...]}
adj_list = {i: [] for i in range(n_agents)}

# the people: {person: {"state": "Susceptible", "days_infected": 0}}
population[i] = {"state": "Susceptible", "days_infected": 0}
```

With this structure, finding the contacts of a person is just one dictionary lookup. The heart of the model is one short function:

```python
def transmission_step(population, network, infection_prob, recovery_time):
    newly_infected = set()

    for agent_id, agent in population.items():
        if agent["state"] == "Infected":
            for neighbor_id in network[agent_id]:
                if population[neighbor_id]["state"] == "Susceptible":
                    if np.random.random() < infection_prob:
                        newly_infected.add(neighbor_id)

            agent["days_infected"] += 1
            if agent["days_infected"] >= recovery_time:
                agent["state"] = "Recovered"

    for new_patient_id in newly_infected:
        population[new_patient_id]["state"] = "Infected"
```

Two small details matter here. First, new infections go into a `set` and are applied **after** the loop. If we changed the state immediately, person A could infect B, and B could infect C on the same day, and the timeline would break. This is called a synchronous update. Second, using a set means nobody gets infected twice on the same day, even if two sick friends both pass the virus.

One more technical note. Building the random network checks every pair of people, so it takes O(N²) time. That is fine for 500 people, but it will be slow for 100,000. For big networks, you would use a smarter method.

### Run 1: what happens if nobody does anything?

Here is the result of the base simulation.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/pandemic-sir-curve.png" alt="Line chart of susceptible, infected and recovered people over time in the simulation" />
  <figcaption>Figure 1: The classic SIR shape. The infected curve rises fast, peaks around day 13 and falls.</figcaption>
</figure>

It is fast and brutal. The number of sick people peaks at 335 out of 500, which is two out of three people sick at the same time. In the end, 482 people (96%) were infected, and only 18 escaped. In a real country, this is the picture of a hospital with no free beds.

Why so bad? A quick calculation helps. Each person has about 7.5 contacts. The chance to pass the virus to one contact during 7 sick days is 1 − 0.9⁷ ≈ 52%. So one sick person infects about 7.5 × 0.52 ≈ **3.9** other people at the start. This number is called R₀, the basic reproduction number. Early estimates for COVID-19 were around 2 to 3, so my virus is a bit more aggressive than the real one. When R₀ is above 1, the outbreak grows. When it is below 1, it dies out.

### Run 2: flattening the curve

Now we can answer my old question. I ran the same model with the same random seed, but changed one thing at a time:

- **Masks:** the chance of infection goes down from 10% to 5%
- **Distancing:** people have half as many contacts
- **Both**

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/pandemic-flatten-curve.png" alt="Infected people over time for four scenarios: no action, masks, distancing, and both" />
  <figcaption>Figure 2: Same virus, same people, different behavior. One run per scenario.</figcaption>
</figure>

| Scenario | Peak (sick at once) | Ever infected |
|---|---|---|
| No action | 335 | 482 |
| Masks | 156 | 418 |
| Distancing | 139 | 370 |
| Masks + distancing | 19 | 65 |

Look at the first two lines of the chart. With only one measure, the peak becomes less than half as high, and it comes later. This is the "flat curve". It matters because a hospital has a fixed number of beds. The same number of people can be sick over a longer time, and the health system can survive.

The last line surprised me. Two measures that each "only" cut the risk by half did not give a quarter of the problem. They almost stopped the epidemic. The reason is R₀. With both measures, it falls from 3.9 to about 1.1, which is right at the edge of the threshold.

### Run 3: the tipping point

To see this edge clearly, I changed the number of contacts step by step. For each value, I ran the simulation 20 times with different random networks and measured how many people were ever infected.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/pandemic-contacts-sweep.png" alt="Share of people ever infected as a function of average contacts per person, with a dashed line at R0 = 1" />
  <figcaption>Figure 3: Average of 20 runs per point. The shaded area shows the lowest and highest result.</figcaption>
</figure>

The curve is not a straight line. With fewer than 2 contacts per person, the virus almost always dies out. At about 2 contacts, which is exactly where R₀ crosses 1, the outcome becomes uncertain: in some runs only a few people get sick, in others almost half. After 3 or 4 contacts, most people are infected, and with 8 or more it is almost everyone.

This is the technical reason behind the news stories of 2020. A small change in behavior can sometimes make a huge difference, and the difference is biggest close to the tipping point. It is also why one person who "only" goes to a party can matter. And it is a reminder that the same measures can work well in one place and not at all in another, depending on how close the population is to the edge.

### What this model gets wrong

This is a toy. I want to be clear about what is missing, because the real COVID-19 was much more complicated.

- **No incubation time.** Real people carry the virus for a few days before they feel sick, and they can already infect others. A model with an extra "Exposed" state (SEIR) handles this.
- **No deaths, no age.** COVID-19 was much more dangerous for older people. Here everybody is the same.
- **A too-simple network.** In a random network, everyone has a similar number of contacts (the maximum in my run was 19). Real life has "hubs": a teacher, a bus driver, a bar. A few people caused a large share of infections. Networks with hubs usually behave differently.
- **People never change their mind.** In reality, people got scared and stayed home, or got tired and went out again. Behavior changes with the news, and that changes the virus.
- **Immunity forever.** Real immunity faded, and new variants appeared.

### What I learned

Three things stay with me.

1. **Simple rules can make complex behavior.** Three simple rules ("meet, maybe infect, recover") are enough for a full epidemic curve.
2. **Averages hide the story.** The single run in Figure 2 tells a clean story, but Figure 3 shows that near the tipping point, results vary a lot. One run is not enough.
3. **Models help us ask "what if", not predict the future.** The value of the Imperial College model, and of my small one, is to compare choices. Not to say exactly how many people will be sick next Tuesday.

If you know some Python, I recommend building this yourself. It takes about 100 lines, and you can try your own ideas. What if only 30% of people wear masks? What if one super-connected person is infected first? Change one number and run it again.

I may write a follow-up with an SEIR version and a network with hubs. Let me know if you would like that.

**References**
- Ferguson, N. M., et al. (2020). *Impact of non-pharmaceutical interventions (NPIs) to reduce COVID-19 mortality and healthcare demand.* Imperial College COVID-19 Response Team, Report 9.
- Kermack, W. O., & McKendrick, A. G. (1927). A contribution to the mathematical theory of epidemics. *Proceedings of the Royal Society A*.
- WHO (2020). [WHO Director-General's opening remarks at the media briefing on COVID-19 - 11 March 2020](https://www.who.int/director-general/speeches/detail/who-director-general-s-opening-remarks-at-the-media-briefing-on-covid-19---11-march-2020).
