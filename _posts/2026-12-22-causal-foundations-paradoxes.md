---
layout: post
title: "Causal Foundations 4: Paradoxes That Dissolve with a Diagram"
date: 2026-12-22 18:00:00 +0530
description: "Monty Hall, Berkson's, Simpson's, and Lord's paradoxes, each explained with a causal diagram, and a rule for when to split data and when to pool it."
tags: causal-inference statistics
categories: research-notes
featured: false
giscus_comments: false
related_posts: true
toc:
  sidebar: left
---

_This is part 4 of my **Causal Foundations** series: the ideas I want in hand before working through applied causal inference methods such as matching, difference-in-differences, instrumental variables, regression discontinuity, and synthetic control. [Part 3]({% post_url 2026-12-22-causal-foundations-back-door %}) covered confounding and the back-door criterion; this part covers the classic paradoxes._

These are my study notes, written in my own words with worked examples. All figures are original, and the numbers in the worked examples are computed for these notes.

## Paradoxes that dissolve with a diagram

> ##### Core idea
>
> Famous paradoxes are not mathematical mysteries. They arise because our intuition is causal while the data are only associational. Draw the diagram and each paradox dissolves.

| Paradox           | What explains it                                                                                                                                                                                                                                                                                                                                       |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Monty Hall        | A collider. The host's door choice depends on both your pick and the car's location. Conditioning on it makes them dependent, so switching wins $$2/3$$ of the time.                                                                                                                                                                                   |
| Berkson's paradox | A collider. Selecting hospitalized patients creates false associations between diseases.                                                                                                                                                                                                                                                               |
| Simpson's paradox | A trend reverses when the data are split into groups. Whether to use the aggregate or the subgroup answer depends on the diagram, not the numbers. If the grouping variable is a confounder, use the subgroups. If it is a mediator, use the aggregate.                                                                                                |
| Lord's paradox    | Two statisticians analyze the same weight data: pooled, there is no difference in weight gain; split by initial weight, there is. In Lord's version the treatment (sex) causes initial weight, a mediator, so the pooled answer is right. In the dining-hall version initial weight decides the treatment, a confounder, so the split answer is right. |

### The Monty Hall problem

<div id="fig-monty-collider">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/monty-collider.svg" class="img-fluid rounded z-depth-1" alt="Your door and the car location both point to the door the host opens" caption="<strong>Figure 1.</strong> Monty Hall as a collider. Your pick and the car are independent. The host must avoid both, so once you see his door, your pick and the car's location become linked. Switching wins $2/3$ of the time." %}
</div>

**The puzzle.** There are three doors: one hides a car, two hide goats. You pick Door 1. The host, Monty, _knows_ where the car is. He opens Door 3 and shows a goat. He offers you Door 2. Should you switch?

**The intuition almost everyone has:** two doors are left, so it is 50/50 and switching does not matter. Thousands of readers, many with PhDs, wrote to the columnist Marilyn vos Savant to say this. They were wrong. Switching wins $$2/3$$ of the time.

There are two explanations. The Bayesian one shows _that_ the answer is $$2/3$$. The causal one shows _why_ it feels wrong.

#### Step 1: list the cases

You picked Door 1. The car is equally likely to be behind any door.

| Car is behind |       Monty opens        | Stay wins? | Switch wins? |
| :-----------: | :----------------------: | :--------: | :----------: |
|    Door 1     | Door 2 or 3 (his choice) |  **Yes**   |      No      |
|    Door 2     |     Door 3 (forced)      |     No     |   **Yes**    |
|    Door 3     |     Door 2 (forced)      |     No     |   **Yes**    |
|               |                          |   1 in 3   |    2 in 3    |

Staying wins only when your first guess was right, which happens 1 time in 3. Switching wins whenever your first guess was wrong, which happens 2 times in 3. Monty's reveal does not change how often your first guess was right.

#### Step 2: the Bayesian explanation

Treat it exactly like the coin and the mammogram: three hypotheses, a prior, data, and a likelihood.

- **Hypotheses:** the car is behind Door 1, 2, or 3.
- **Prior:** $$1/3$$ each.
- **Data:** Monty opened Door 3.
- **Likelihood:** if this hypothesis were true, how likely was Monty to open Door 3?

| Car behind | Prior | Chance Monty opens Door 3                                         | Prior $$\times$$ likelihood |  Posterior  |
| ---------- | :---: | ----------------------------------------------------------------- | :-------------------------: | :---------: |
| Door 1     |  1/3  | $$1/2$$: he can open 2 or 3, and picks either                     |           $$1/6$$           | **$$1/3$$** |
| Door 2     |  1/3  | $$1$$: he cannot open yours or the car's, so 3 is his only option |           $$1/3$$           | **$$2/3$$** |
| Door 3     |  1/3  | $$0$$: he never reveals the car                                   |            $$0$$            |    $$0$$    |
|            |       |                                                                   |       total $$= 1/2$$       |             |

Divide each product by the total $$1/2$$ to get the posterior. Door 2 doubles from $$1/3$$ to $$2/3$$. Door 1 stays at $$1/3$$.

<div id="fig-monty-posterior">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/monty-posterior.svg" class="img-fluid rounded z-depth-1" alt="Bar chart: before Monty opens a door, each door has one third; after, Door 1 has one third, Door 2 two thirds, Door 3 zero" caption="<strong>Figure 2.</strong> The $1/3$ that Door 3 had does not split evenly. All of it moves to Door 2." %}
</div>

**Why Door 2 gains and Door 1 does not, in words.** Monty was never allowed to open Door 1, because you picked it. So his not opening it tells you nothing. But he _was_ allowed to open Door 2 if it hid a goat. He did not. That makes it more likely he skipped Door 2 because he had to, that is, because the car is there.

The general rule: **a hypothesis that survives a test that could have killed it becomes more likely.** Door 2 faced a test (Monty might have opened it) and survived. Door 1 faced no test, so its probability stays put.

#### Step 3: change one rule and the answer changes

Imagine a different show. Monty still opens a door you did not pick, but now he picks **at random**. He does not care where the car is, and he might reveal it by accident. Suppose he opens Door 3 and, by luck, it hides a goat. It is the same scene as before. Should you switch?

Now there are six equally likely cases: 3 car locations $$\times$$ 2 doors Monty might open.

| Row | Car behind | Monty opens | Matches what we saw? | Switch wins? |
| :-: | :--------: | :---------: | :------------------: | :----------: |
|  1  |   Door 1   |   Door 2    |          no          |              |
|  2  |   Door 1   |   Door 3    |       **yes**        |      No      |
|  3  |   Door 2   |   Door 2    |  no (car revealed)   |              |
|  4  |   Door 2   |   Door 3    |       **yes**        |     Yes      |
|  5  |   Door 3   |   Door 2    |          no          |              |
|  6  |   Door 3   |   Door 3    |  no (car revealed)   |              |

Only rows 2 and 4 match "Monty opened Door 3 and showed a goat." In one you should stay, in the other you should switch. Now it really is 50/50.

The Bayes table agrees. The likelihood of "opens Door 3, shows a goat" is $$1/2$$ if the car is behind Door 1, $$1/2$$ if it is behind Door 2, and $$0$$ if it is behind Door 3. Doors 1 and 2 get equal likelihoods, so they keep equal probabilities: $$1/2$$ each.

In Bayesian terms, this time your door faced a test too. A random Monty could have opened Door 3 and shown the car, which would have proved your pick wrong. That did not happen, so Door 1 survived a test, just as Door 2 did. Both were equally at risk, so they stay equally likely.

**The lesson.** The data are identical in both games: you picked Door 1, Door 3 was opened, and a goat appeared. The answers differ ($$2/3$$ vs. $$1/2$$) only because of _how the data were produced_. The way we obtain information is no less important than the information itself.

<div id="fig-monty-simulation">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/monty-simulation.svg" class="img-fluid rounded z-depth-1" alt="Simulated win rates: with a knowing host, stay 0.33 and switch 0.67; with a random host, about 0.5 each" caption="<strong>Figure 3.</strong> A computer simulation of both shows, 30,000 games each. (For the random host, games where Monty revealed the car were thrown out, since they do not match what we saw.) The mathematician Paul Erd&#337;s refused to believe the $2/3$ answer until he saw a simulation like this." %}
</div>

#### Step 4: the causal explanation

Now draw how each game works.

<div id="fig-monty-two-shows">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/monty-two-shows.svg" class="img-fluid rounded z-depth-1" alt="Knowing host: your door and the car both point to the opened door. Random host: only your door points to it" caption="<strong>Figure 4.</strong> With a knowing host, the opened door depends on your pick <em>and</em> on the car, so it is a collider. With a random host, the arrow from the car is gone." %}
</div>

- **Before Monty acts,** your door and the car location are independent. There is no arrow between them and no common cause. The producers cannot read your mind.
- **With a knowing host,** the opened door listens to both. It is a collider, exactly like celebrity with talent and beauty.
- **Seeing which door opened** conditions on the collider. That creates a dependence between its two causes. Your pick now carries information about where the car is: if you picked Door 1 and he opened Door 3, the car is twice as likely to be behind Door 2. If you had picked Door 2 and he opened Door 3, the car would be twice as likely to be behind Door 1.
- **With a random host,** there is no arrow from the car, so there is no collider. Seeing the opened door creates no link between your pick and the car. Both remaining doors stay equally likely.

#### Step 5: see why it feels like a paradox

The dependence created by the collider has _no cause_. Your choice does not move the car. Nothing connects them physically. Yet once you see Monty's door, the two are correlated.

Our brains are built to read correlation as causation. If a car behind you makes all your turns, you assume it is following you, or that you are both going to the same place. A correlation with no cause feels like telepathy, so we reject it and fall back on "it must be 50/50."

So the two explanations do different jobs:

- **Bayesian:** computes the right number ($$2/3$$). It tells you _what_ is true.
- **Causal:** shows the collider. It tells you _why_ your intuition fails: you are seeing a correlation without causation, which your brain is not trained to accept.

Once you learn to spot colliders, the paradox stops being confusing.

<!-- prettier-ignore-start -->

> ##### Can you answer this?
>
> Now there are 100 doors. You pick Door 1. Monty, who knows where the car is, opens 98 other doors, all goats, leaving Door 1 and Door 57. Should you switch? What if Monty opened the 98 doors at random and they happened to all be goats?
{: .block-tip }

<!-- prettier-ignore-end -->

#### Answer: 100 doors

**Knowing host: switch, and win with probability $$99/100$$.** Your first pick was right only 1 time in 100. Monty had to avoid the car in all 98 of his choices. Door 57 survived 98 chances to be opened. Door 1 was never at risk. So Door 1 keeps its $$1/100$$, and Door 57 gets the remaining $$99/100$$. In the diagram, the opened doors are a collider of your pick and the car location, and seeing them links the two very strongly.

**Random host: it is 50/50.** If he opened doors with no knowledge, every unopened door was equally at risk, including yours. Surviving 98 random openings is equally lucky for Door 1 and Door 57. There is no arrow from the car to Monty's choice, so there is no collider and no link. Each remaining door has probability $$1/2$$.

**Rule to remember.** Before updating on evidence, ask how the evidence was produced. If the process that produced it depended on the thing you want to learn, you are conditioning on a collider, and the answer changes.

### Berkson's paradox

Monty Hall picked which door to show you. In the examples below, _you_ (or a hospital, or your dating habits) pick which cases end up in the data. It is the same collider trick, with **selection** playing the role of Monty.

#### 1. The hospital

**The claim** (Berkson, 1946). Two diseases can be unrelated in the general population yet look related among hospital patients.

<div id="fig-berkson-hospital">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/berkson-hospital.svg" class="img-fluid rounded z-depth-1" alt="Disease 1 and Disease 2 both point to hospitalized" caption="<strong>Figure 5.</strong> Each disease raises the chance of being admitted, so hospitalization is a collider. Studying only hospital patients is conditioning on it." %}
</div>

**A toy version with numbers.** Take 1,000 people. Each disease affects 10% of them, independently. Suppose neither disease alone is usually serious enough for a hospital stay, but having both always is. On top of that, 5% of everyone is in hospital for unrelated reasons.

| Group          | In population | Chance of admission | In hospital |
| -------------- | :-----------: | :-----------------: | :---------: |
| Both diseases  |      10       |        100%         |     10      |
| Disease 1 only |      90       |         5%          |     4.5     |
| Disease 2 only |      90       |         5%          |     4.5     |
| Neither        |      810      |         5%          |    40.5     |

- **In the population:** 10% of people with Disease 1 have Disease 2, and 10% of people without it do too. There is no relation.
- **In the hospital:** of the 14.5 patients with Disease 1, 10 have Disease 2, which is **69%**. Of the 45 patients without Disease 1, 4.5 have Disease 2, which is **10%**. A strong positive relation appears from nowhere.

**Real data** (Sackett, 1979), for respiratory disease and bone disease:

| Sample                    | Respiratory disease? | Bone disease: yes | Bone disease: no | % with bone disease |
| ------------------------- | :------------------: | :---------------: | :--------------: | :-----------------: |
| General population        |         Yes          |        17         |       207        |         7.6         |
| General population        |          No          |        184        |      2,376       |         7.2         |
| Hospitalized (last 6 mo.) |         Yes          |         5         |        15        |      **25.0**       |
| Hospitalized (last 6 mo.) |          No          |        18         |       219        |         7.6         |

<div id="fig-berkson-sackett">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/berkson-sackett.svg" class="img-fluid rounded z-depth-1" alt="Bar chart of bone disease rates: about 7 percent in the population with or without respiratory disease; 25 versus 7.6 percent among hospital patients" caption="<strong>Figure 6.</strong> Sackett's numbers. In the population, respiratory disease tells you nothing about bone disease. Among hospital patients, it more than triples the rate." %}
</div>

Sackett called this "admission rate bias." He admitted that other factors could contribute, but selection into the hospital is enough to produce it. A researcher who studies hospital patients "for convenience" is conditioning on a collider without knowing it.

#### 2. The two coins

**The experiment.** Flip two fair coins 100 times. Write down the result _only when at least one coin shows heads_.

| Coin 1 | Coin 2 | Expected count |    Written down?    |
| :----: | :----: | :------------: | :-----------------: |
|   H    |   H    |       25       |         yes         |
|   H    |   T    |       25       |         yes         |
|   T    |   H    |       25       |         yes         |
|   T    |   T    |       25       | **no, thrown away** |

Now look only at your list of about 75 entries:

- When Coin 1 is **tails**, Coin 2 is heads **every time** (25 of 25).
- When Coin 1 is **heads**, Coin 2 is heads only **half the time** (25 of 50).

So in your list, Coin 1 landing tails "makes" Coin 2 land heads. Did the coins talk to each other? No. You threw away every tails-tails row.

<div id="fig-two-coins">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/two-coins.svg" class="img-fluid rounded z-depth-1" alt="Coin 1 and Coin 2 both point to written down" caption="<strong>Figure 7.</strong> Whether a toss gets written down depends on both coins, so it is a collider. Keeping only the written-down rows conditions on it." %}
</div>

**Why this matters: Reichenbach's mistake.** The philosopher Hans Reichenbach claimed "no correlation without causation": if $$X$$ and $$Y$$ are correlated, either one causes the other or something causes both. The coins break this rule. Neither coin affects the other, and nothing causes both, yet they are correlated in your list. Reichenbach missed the third source of correlation: **how the data were selected**.

<div id="fig-three-correlations">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/three-correlations.svg" class="img-fluid rounded z-depth-1" alt="Three diagrams: X causes Y; Z causes both; X and Y both cause a selection node S" caption="<strong>Figure 8.</strong> Three ways two variables can end up correlated in your data. Our brains look for the first two. The third is common and easy to miss." %}
</div>

#### 3. Why the attractive people you date seem meaner

Suppose you will date someone who is attractive, or nice, or both. You will not date someone who is mean _and_ unattractive.

|                  |     Nice      |          Mean          |
| ---------------- | :-----------: | :--------------------: |
| **Attractive**   | you date them |     you date them      |
| **Unattractive** | you date them | **never in your data** |

This is the two-coin table, with "mean and unattractive" playing the tails-tails row. Among your dates, everyone unattractive is nice, while the attractive ones are a mix. So attractive dates seem meaner. In the population, looks and personality may be unrelated. You just never meet the people who would show it.

#### Positive or negative? It depends on the selection rule

| Example                 | Selection rule                             | Correlation created                 |
| ----------------------- | ------------------------------------------ | ----------------------------------- |
| Two coins               | at least one heads                         | negative                            |
| Dating                  | attractive _or_ nice                       | negative                            |
| Celebrities             | talented _or_ beautiful                    | negative                            |
| Monty Hall              | a door that is neither yours _nor_ the car | your pick and the car become linked |
| Hospital (extreme case) | mostly people with _both_ diseases         | positive                            |

**Rule of thumb.** If _either_ trait is enough to get selected, the traits look like substitutes, so they correlate negatively ("explaining away"). If you need _both_ to get selected, they look like they travel together, so they correlate positively.

**Why this matters for you.** Collider bias hides in convenience samples: survey responders, customers who left a review, users who stayed past the free trial, startups that got funded, campaigns that were not cancelled. If getting into the data depends on two things you want to compare, the relationship you see inside the data may be created by the selection.

<!-- prettier-ignore-start -->

> ##### Can you answer this?
>
> You study restaurants that have survived at least five years. A restaurant survives if it has great food or a great location (or both). Among survivors, you find that restaurants with great locations tend to have worse food. Does a good location make chefs lazy?
{: .block-tip }

<!-- prettier-ignore-end -->

#### Answer: the surviving restaurants

**Short answer.** Probably not. This is Berkson's paradox: survival is a collider of food and location, and studying only survivors conditions on it.

**Step 1: draw it.** Food quality $$\to$$ Survival $$\leftarrow$$ Location. There is no arrow between food and location.

**Step 2: think about who is missing.** Restaurants with bad food _and_ a bad location closed. They are the tails-tails row. Among survivors, a restaurant with a bad location must have great food to still be open. A restaurant with a great location can survive even with mediocre food.

**Step 3: read the result.** Inside the survivor sample, location and food look negatively related, even if they are unrelated among all restaurants that ever opened.

**Step 4: check it.** Look at all restaurants that opened, including the ones that closed. If the negative link disappears there, it came from selection. This is the same survivorship bias that makes surviving funds, firms, and products look better than they are.

**Rule to remember.** Before trusting a pattern, ask how cases got into your data. If getting in depended on both variables, the pattern may be an illusion you created by choosing what to look at.

### Simpson's paradox

#### The puzzle: a "bad/bad/good" drug

A doctor reads about Drug $$D$$, which is supposed to prevent heart attacks. The study was observational: 60 men and 60 women chose for themselves whether to take it.

|       | No drug: heart attacks | No drug: rate | Drug: heart attacks | Drug: rate |
| ----- | :--------------------: | :-----------: | :-----------------: | :--------: |
| Women |        1 of 20         |      5%       |       3 of 40       |    7.5%    |
| Men   |        12 of 40        |      30%      |       8 of 20       |    40%     |
| Total |        13 of 60        |      22%      |      11 of 60       |    18%     |

<div id="fig-simpson-bars">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/simpson-bars.svg" class="img-fluid rounded z-depth-1" alt="Heart attack rates: drug is worse for women and for men but better for everyone combined" caption="<strong>Figure 9.</strong> The drug group does worse among women and worse among men, yet better overall. Bad for women, bad for men, good for people: &quot;BBG.&quot;" %}
</div>

#### Part 1: the arithmetic (Simpson's reversal)

Two things need to be kept apart. The **reversal** is just arithmetic, and it is not really a paradox. The **paradox** is the feeling that a drug cannot be bad for everyone yet good for the population.

**Why the numbers can reverse.** An overall rate is a _weighted average_ of the subgroup rates, and the two groups have very different weights:

- The drug group is $$2/3$$ women (low risk): $$\tfrac{40}{60}(7.5\%) + \tfrac{20}{60}(40\%) \approx 18\%$$.
- The control group is $$2/3$$ men (high risk): $$\tfrac{20}{60}(5\%) + \tfrac{40}{60}(30\%) \approx 22\%$$.

The drug group looks better overall only because it is full of women, who rarely have heart attacks anyway.

<div id="fig-simpson-lines">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/simpson-lines.svg" class="img-fluid rounded z-depth-1" alt="Two lines of heart attack rate against share of men; the drug line is always above the no-drug line, but the actual groups sit at different mixes" caption="<strong>Figure 10.</strong> Simpson's paradox in one picture. Each line shows a group's rate as its mix of men changes. The blue line is above the gray one everywhere, so at any fixed mix the drug is worse. The dots show the actual groups: the drug group sits far left (mostly women), the control group far right (mostly men). Comparing two points at different mixes is what flips the answer." %}
</div>

**A real example.** Batting averages of two baseball players:

|               |        1995        |       1996        |        1997        |   All three years    |
| ------------- | :----------------: | :---------------: | :----------------: | :------------------: |
| David Justice | 104/411 = **.253** | 45/140 = **.321** | 163/495 = **.329** |   312/1,046 = .298   |
| Derek Jeter   |    12/48 = .250    |  183/582 = .314   |   190/654 = .291   | 385/1,284 = **.300** |

Justice wins every year, but Jeter wins overall. Jeter barely played in his weak year (48 at bats), while Justice had most of his at bats in his. There is nothing mysterious here: different weights again.

#### Part 2: the paradox, and the sure-thing principle

Even knowing the arithmetic, it still _feels_ impossible for a drug to hurt every man and every woman yet help people. That intuition is right. Savage's **sure-thing principle**, with one causal correction, says:

> If an action helps when $$C$$ is true and helps when $$C$$ is false, it helps when you do not know $$C$$, _provided the action does not change $$C$$_.

A drug cannot change anyone's sex. So a real BBG drug is impossible, and one of the three claims (bad for women, bad for men, good for people) must be wrong. The data cannot say which one. The causal story can.

#### Part 3: same numbers, two stories, opposite answers

<div id="fig-simpson-two-stories">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/simpson-two-stories.svg" class="img-fluid rounded z-depth-1" alt="Left: gender causes the drug choice and heart attacks. Right: the drug lowers blood pressure, which affects heart attacks" caption="<strong>Figure 11.</strong> The only difference between the stories is the direction of one arrow: into the drug, or out of it." %}
</div>

**Story 1: Drug $$D$$ and gender.** Gender affects who takes the drug (women preferred it) and heart attack risk (men are at higher risk). That is a fork, $$\text{Drug}\leftarrow\text{Gender}\to\text{Heart attack}$$, an open back door. Block it by splitting by gender, then average using the population's mix (half men, half women):

$$
\text{No drug: } \tfrac12(5\%)+\tfrac12(30\%) = 17.5\%, \qquad
\text{Drug: } \tfrac12(7.5\%)+\tfrac12(40\%) = 23.75\%.
$$

Drug $$D$$ is not BBG. It is BBB: bad for women, bad for men, bad for people. The "good for people" row was the lie, created by women choosing the drug more often.

**Story 2: Drug $$B$$ and blood pressure.** Now replace "Women" with "Low blood pressure" and "Men" with "High blood pressure." The numbers are _exactly the same_. But blood pressure is measured _after_ treatment, and Drug $$B$$ is designed to lower it. Look at the effect: 40 of 60 drug takers ended with low blood pressure, versus 20 of 60 controls. The drug moved people from the high-risk group into the low-risk group. That is how it works.

Blood pressure is a mediator: $$\text{Drug}\to\text{BP}\to\text{Heart attack}$$. There is no back door, so no adjustment is needed. Splitting by blood pressure would block the drug's main pathway and compare people the drug had already changed. Use the totals: 18% vs. 22%. **Drug $$B$$ works.**

#### Simpson's paradox in pictures

The reversal also happens with continuous variables, where you can see it. Imagine a study that measures weekly exercise and cholesterol in several age groups.

<div id="fig-exercise-scatter">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/exercise-scatter.svg" class="img-fluid rounded z-depth-1" alt="Left: five age groups, each sloping down. Right: the same points pooled, with one line sloping up" caption="<strong>Figure 12.</strong> Same points in both panels (simulated data). Within every age group, more exercise goes with lower cholesterol. Pooled together, more exercise goes with <em>higher</em> cholesterol, because older people both exercise more and have higher cholesterol." %}
</div>

<div id="fig-exercise-dag">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/exercise-dag.svg" class="img-fluid rounded z-depth-1" alt="Age causes exercise and cholesterol; exercise causes cholesterol" caption="<strong>Figure 13.</strong> Age causes exercise (not the reverse) and affects cholesterol. It is a confounder, so split by age. Panel (a) of Figure 12 is the right picture: exercise lowers cholesterol at every age." %}
</div>

**How to read the picture.** Each colored cloud is one age group. Moving right inside a cloud (more exercise, same age) goes down. Moving from cloud to cloud (older people) goes up and to the right. The pooled line follows the clouds, not the slope inside them. It mixes "the effect of exercise" with "the effect of being older."

**What to conclude.** Split by age: exercise is beneficial at every age. The reasoning has three steps.

1. _Look at who exercises._ In the data, older people exercise more. That is why the pooled cloud slopes up: moving right also means moving to older groups.
2. _Ask which way the arrow points._ Age plausibly causes exercise habits; exercising cannot make you older. Age also plausibly affects cholesterol. So the diagram is $$\text{Exercise}\leftarrow\text{Age}\to\text{Cholesterol}$$, plus the effect we want, $$\text{Exercise}\to\text{Cholesterol}$$.
3. _Apply the rule._ Age sits on an open back-door path, so it is a confounder. Condition on it: compare people of the same age, which is panel (a).

Note the wording: age _may be_ a confounder. The conclusion depends on the causal story being right, not on the scatter plot. If the grouping variable were something exercise _causes_ (fitness level, say), it would be a mediator, and you would pool instead, as with blood pressure and Drug $$B$$.

**From direction to a single number.** Splitting tells you the direction. To get one overall effect for the population, take the slope inside each age group and average the slopes using the population's age mix (the [adjustment formula]({% post_url 2026-12-22-causal-foundations-back-door %}#confounding-and-the-back-door-criterion)). In the simulated data behind Figure 12:

|                                          |  Age 20  |  Age 30  |  Age 40  |  Age 50  |  Age 60  | Pooled line  |
| ---------------------------------------- | :------: | :------: | :------: | :------: | :------: | :----------: |
| Cholesterol change per extra weekly hour | $$-7.0$$ | $$-7.2$$ | $$-6.2$$ | $$-7.0$$ | $$-7.8$$ | **$$+9.1$$** |

With equal group sizes, the adjusted effect is about $$-7$$ points per hour. The pooled $$+9$$ is not an effect of exercise at all. It mixes the small benefit of exercise with the large effect of being older.

**Two real cases.**

- _Kidney stones (1996):_ open surgery did better than endoscopic surgery for small stones _and_ for large stones, but worse overall. Large stones (with a worse prognosis) were more often treated with open surgery. Stone size is a confounder: split.
- _A thyroid study (1995):_ smokers had higher 20-year survival overall (76% vs. 69%), but lower survival in six of seven age groups. Smokers were younger on average (older smokers had already died). Age is a confounder: split. Smoking hurts.

### Lord's paradox

Lord's paradox is a cousin of Simpson's. Here the association does not reverse; it _disappears_ or _appears_ depending on whether you pool or split. Frederic Lord posed it in 1967, with made-up data.

**The setup.** A school wants to know whether its dining hall diet affects girls and boys differently. Every student is weighed in September ($$W_I$$, initial) and again in June ($$W_F$$, final). Weight gain is $$Y = W_F - W_I$$. Boys start heavier on average.

<div id="fig-lord-scatter">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/lord-scatter.svg" class="img-fluid rounded z-depth-1" alt="Final weight against initial weight for girls and boys: pooled, both centered on the diagonal; sliced at one starting weight, boys end heavier" caption="<strong>Figure 14.</strong> Lord's setup (simulated data). Left: each cloud is centered on the dashed line, so on average nobody gained weight. Right: slice at any starting weight $W_0$ and boys end up heavier than girls. Same points, two opposite readings." %}
</div>

**Two statisticians, opposite conclusions.**

- **Statistician 1 pools** (panel a). The girls' average weight is the same in June as in September, and so is the boys'. Average gain is zero for both. _Conclusion: no difference between girls and boys._
- **Statistician 2 splits by initial weight** (panel b). Take students who all started at the same weight $$W_0$$. The boys among them end the year heavier than the girls. _Conclusion: boys gain more, once you allow for starting weight._

Lord said both were "visibly correct" and concluded that the question cannot be answered from data. It can, once you draw the diagram.

**Why both pictures can be true.** Within each cloud, final weight goes up with initial weight, but with a slope below 1 ([regression to the mean]({% post_url 2026-12-21-causal-foundations-seeing-doing %}#answer-regression-to-the-mean)). A boy who starts at $$W_0$$ is light _for a boy_, so he drifts up toward the boys' average. A girl who starts at $$W_0$$ is heavy _for a girl_, so she drifts down toward the girls' average. That is all panel (b) shows. It is not a diet effect.

<div id="fig-lord-two-versions">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/lord-two-versions.svg" class="img-fluid rounded z-depth-1" alt="Left: sex causes initial and final weight. Right: initial weight decides the dining hall, which affects final weight" caption="<strong>Figure 15.</strong> The same variables, with one arrow reversed (red). On the left the arrow runs from the treatment into $W_I$. On the right it runs from $W_I$ into the treatment." %}
</div>

**Verdict on Lord's version: pool. Statistician 1 is right.** The "treatment" is sex. Sex causes initial weight (boys start heavier), so $$W_I$$ sits on the path $$S\to W_I\to W_F$$. It is a mediator, not a confounder. There is no back door from $$S$$ to $$Y$$, so nothing needs adjusting, and the pooled answer, no difference in gain, is the causal answer. Statistician 2 is adjusting "out of habit." At best his number is a _direct effect_ of sex, which is probably not what he meant. His argument, "isn't the overall gain just the average of the gains at each starting weight?", fails because the treatment itself changes how many students are in each weight slice.

**Now flip one arrow: the dining-hall version.** Lord never mentioned a comparison diet, so his question about "the effect of the diet" was not even well posed. Wainer and Brown (2006) fixed this. Now the two clouds are two dining halls serving different diets, and heavier students tend to eat in hall B.

<div id="fig-lord-halls">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/lord-halls.svg" class="img-fluid rounded z-depth-1" alt="The same scatter as Figure 14, relabeled as hall A and hall B" caption="<strong>Figure 16.</strong> The dining-hall version: exactly the same picture, but the clouds are now two dining halls with different diets." %}
</div>

The data and the picture are _identical_. Statistician 1 still says switching halls makes no difference to gain. Statistician 2 still says that, among students who started at $$W_0$$, those in hall B end up heavier.

**Verdict on this version: split. Statistician 2 is right.** The treatment is now the diet, and initial weight _decides_ which hall a student eats in: $$W_I\to D$$. Initial weight also affects final weight. So $$D\leftarrow W_I\to W_F$$ is an open back door, and $$W_I$$ is a confounder. Controlling for initial weight is essential. Statistician 1 is now measuring an association, not the effect of the diet.

**What to conclude.**

| Version                 | Treatment   | Role of $$W_I$$           | Right answer                                               |
| ----------------------- | ----------- | ------------------------- | ---------------------------------------------------------- |
| Lord (1967)             | Sex         | Mediator ($$S\to W_I$$)   | Pool: no difference in gain (statistician 1)               |
| Wainer and Brown (2006) | Diet / hall | Confounder ($$W_I\to D$$) | Split by $$W_I$$: hall B causes more gain (statistician 2) |

Lord's paradox is no more a paradox than Simpson's. In Simpson's the association reverses; in Lord's it disappears. Either way, the diagram tells you which procedure to use, and the same data can call for opposite procedures.

### Aggregate or split? How to choose

This is the part that confuses most people, because the examples above go both ways. Here is the whole rule in one sentence:

<!-- prettier-ignore-start -->

> ##### The rule
>
> **Split by a variable if doing so closes an open back-door path. Otherwise, pool.**
{: .block-warning }

<!-- prettier-ignore-end -->

The numbers never tell you which to do. The tables for Drug $$D$$ and Drug $$B$$ are identical. Only the diagram differs.

#### The decision, step by step

1. Draw the diagram with the treatment $$X$$, the outcome $$Y$$, and the third variable $$Z$$.
2. **Does $$Z$$ affect $$X$$** (an arrow into the treatment) and also affect $$Y$$? Then $$Z$$ is a confounder sitting on an open back door. **Split**, then average the subgroup results using the population's mix of $$Z$$.
3. **Does $$X$$ affect $$Z$$** (an arrow out of the treatment)? Then $$Z$$ is a mediator, or a consequence of treatment. **Pool.** Splitting would block part of the effect or compare people the treatment already changed.
4. **Is $$Z$$ a collider**, or did $$Z$$ decide who got into your data? **Pool** (or better, use all the data). Splitting opens a fake path.
5. Not sure? Run the [back-door recipe]({% post_url 2026-12-22-causal-foundations-back-door %}#deconfounding-without-a-randomized-trial-a-recipe) on the full diagram.

**A shortcut that usually works, but not always.** "Split on variables measured before treatment, pool on variables measured after." This handles Drug $$D$$ (gender comes first) and Drug $$B$$ (blood pressure comes after). But it fails for M-bias ([Game 4]({% post_url 2026-12-22-causal-foundations-back-door %}#game-4-m-bias)): there $$B$$ comes before treatment and you still must not split on it. Consult the causal structure, not the timeline.

**What "split" really means.** Splitting is not just "look at the subgroup tables." To get the effect for the whole population, average the subgroup effects using the population's mix. That is the adjustment formula:

$$
P(Y\mid\mathrm{do}(X)) = \sum_z P(Y\mid X,z)\,P(z).
$$

For Drug $$D$$ that gave 23.75% vs. 17.5%.

#### This is the three junctions again

The pool-or-split rule _is_ the [three junctions]({% post_url 2026-12-21-causal-foundations-d-separation %}#the-three-junctions), used with a goal in mind: _keep the causal flow from $$X$$ to $$Y$$ and block every other flow._

| Junction                        | Role of $$Z$$                                      | Examples in this series                                                                                          | Split or pool?                                            |
| ------------------------------- | -------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| Fork $$X\leftarrow Z\to Y$$     | Confounder: carries a fake association             | Gender (Drug $$D$$); age (exercise, thyroid); stone size; initial weight (dining halls); severity (drug example) | **Split** (conditioning closes it)                        |
| Chain $$X\to Z\to Y$$           | Mediator: carries the real effect                  | Blood pressure (Drug $$B$$); initial weight (Lord, sex as treatment); site visits (marketing game)               | **Pool** for the total effect (conditioning would cut it) |
| Collider $$X\to Z\leftarrow Y$$ | Common effect: carries nothing until you condition | Celebrity; birth weight; hospital; Monty's door                                                                  | **Pool** (conditioning opens a fake path)                 |

When you met "talent and beauty among celebrities," the collider told you that looking only at celebrities (splitting on fame) creates a fake link. The fork told you that comparing within severity groups removes the fake link in the drug example. Simpson's paradox is those same two lessons, with the bonus that the fake link can be strong enough to flip the sign.

<!-- prettier-ignore-start -->

> ##### Can you answer this?
>
> An online store offers a discount coupon. (a) The coupon was shown mostly to visitors from one region, and that region buys less in general. Within each region, coupon users buy more often, but overall they buy less. (b) Same numbers, but the split is "added an item to cart" vs. "did not," and the coupon makes people add items to their cart. For each case, should you trust the split or the total?
{: .block-tip }

<!-- prettier-ignore-end -->

#### Answer: the coupon, two ways

**(a) Region: split.** Region decides who sees the coupon and also affects buying, so it is a confounder: $$\text{Coupon}\leftarrow\text{Region}\to\text{Purchase}$$. The total compares a coupon group packed with low-buying regions to a no-coupon group from high-buying regions. Split by region, compare within each, then average with each region's share of visitors. The coupon helps.

**(b) Added to cart: pool.** The coupon causes adding to cart, which causes purchase: $$\text{Coupon}\to\text{Cart}\to\text{Purchase}$$. That is a mediator. Splitting by cart compares people the coupon already moved, and it blocks the main way the coupon works. Use the totals, which here say the coupon hurts. (If "added to cart" were also driven by an unmeasured trait such as purchase intent, it would be a collider too, which is one more reason not to split on it.)

**Rule to remember.** Ask which way the arrow points between the treatment and the third variable. Into the treatment: split. Out of the treatment: pool.

**The rule to carry forward:** the same table of numbers can support opposite decisions. The causal story, not the data, decides which analysis is right.

## Rules to remember

1. Before trusting a pattern, ask how the cases got into your data.
2. Split by a variable if doing so closes an open back-door path. Otherwise, pool.

---

**Previous:** [Part 3: Confounding and the Back-Door Criterion]({% post_url 2026-12-22-causal-foundations-back-door %})

**Next:** [Part 5: Front Doors, Do-Calculus, and Counterfactuals]({% post_url 2026-12-23-causal-foundations-beyond-adjustment %})
