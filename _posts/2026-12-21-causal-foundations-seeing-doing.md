---
layout: post
title: "Causal Foundations 1: Seeing, Doing, and Reading Causal Diagrams"
date: 2026-12-21 12:00:00 +0530
description: The causal ideas to have in hand before studying applied causal inference, from seeing versus doing and Bayes' rule to d-separation, the back-door criterion, and the paradoxes of Monty Hall, Berkson, Simpson, and Lord.
tags: causal-inference statistics
categories: research-notes
featured: false
giscus_comments: false
related_posts: true
toc:
  sidebar: left
---

_This is the first post in my **Causal Foundations** series: the ideas I want in hand before working through applied causal inference methods such as matching, difference-in-differences, instrumental variables, regression discontinuity, and synthetic control. Later posts will continue from where this one stops._

These are my study notes, written in my own words with worked examples. All figures are original, and the numbers in the worked examples are computed for these notes.

The whole series rests on one claim: **data alone cannot answer causal questions; you also need a model of how the data were generated.** Each section below adds a tool for writing that model down or for using it. Each one ends with a question. If you can answer it, move on.

## Mind over data

> ##### Core idea
>
> Statistics learned to describe associations and then forbade itself from talking about causes. Modern causal inference gives causation its own language, so that causal questions can be stated precisely and, when the assumptions allow, answered from data.

Three terms are worth keeping from the start.

- **The inference engine.** You feed it three things: assumptions (a causal diagram), a query, and data. It tells you whether the query can be answered (_identifiability_), gives you a formula (the _estimand_), and you compute the _estimate_ from data.
- **Causal diagram (DAG).** Arrows mean "listens to." $$X \to Y$$ means $$Y$$'s value is determined, in part, by $$X$$.
- **The do-operator.** $$P(Y \mid X=x)$$ is what you _see_ when $$X$$ happens to be $$x$$. $$P(Y \mid \mathrm{do}(X=x))$$ is what happens when you _set_ $$X$$ to $$x$$. The two differ whenever there is confounding. The next subsection works through an example.

<div id="fig-inference-engine">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/inference-engine.svg" class="img-fluid rounded z-depth-1" alt="Assumptions, query, and data feed an inference engine that decides whether the query can be answered, produces an estimand, and then an estimate" caption="<strong>Figure 1.</strong> The inference engine, simplified. The diagram and the query produce a formula. Data enter only at the last step, to turn the formula into a number." %}
</div>

### Seeing versus doing: a worked example

Suppose doctors give a drug ($$D$$) mostly to _severe_ patients ($$S$$). Severity also lowers recovery ($$R$$) on its own. The left diagram in [Figure 2](#fig-seeing-vs-doing) shows this world.

<div id="fig-seeing-vs-doing">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/seeing-vs-doing.svg" class="img-fluid rounded z-depth-1" alt="Two diagrams with severity, drug, and recovery; in the right one the arrow from severity into drug is cut" caption="<strong>Figure 2.</strong> Intervening deletes the arrows <em>into</em> the variable you set. Severity no longer predicts who is treated, so the back door $D \leftarrow S \to R$ is closed." %}
</div>

Here are the numbers. Half the patients are mild and half are severe.

|              | Share who take the drug | Recovery with drug | Recovery without drug |
| ------------ | :---------------------: | :----------------: | :-------------------: |
| Mild (50%)   |           20%           |        90%         |          80%          |
| Severe (50%) |           80%           |        50%         |          40%          |

Within each group the drug adds 10 points. Now compute both quantities.

**Seeing** (just look at who took the drug). Most drug takers are severe, so they recover less:

$$
P(R \mid D) = \frac{0.5(0.2)(0.9) + 0.5(0.8)(0.5)}{0.5(0.2)+0.5(0.8)} = 0.58,
\qquad
P(R \mid \text{no } D) = \frac{0.5(0.8)(0.8) + 0.5(0.2)(0.4)}{0.5} = 0.72 .
$$

**Doing** (imagine giving the drug to everyone, then to no one). Each severity group now keeps its natural 50% share:

$$
P(R \mid \mathrm{do}(D)) = 0.5(0.9) + 0.5(0.5) = 0.70,
\qquad
P(R \mid \mathrm{do}(\text{no } D)) = 0.5(0.8) + 0.5(0.4) = 0.60 .
$$

<div id="fig-drug-recovery">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/drug-recovery.svg" class="img-fluid rounded z-depth-1" alt="Bar chart: seeing gives 0.58 with drug and 0.72 without; doing gives 0.70 with drug and 0.60 without" caption="<strong>Figure 3.</strong> Same data, opposite conclusions. Seeing says the drug hurts by 14 points. Doing says it helps by 10. The difference is confounding by severity." %}
</div>

The doing formula is the **adjustment formula**: average the within-group effect over the population's mix of groups,

$$
P(R \mid \mathrm{do}(D)) = \sum_s P(R \mid D, s)\,P(s).
$$

This formula returns at the end of this post as the back-door adjustment. A randomized experiment gets the doing answer automatically, because a coin, not severity, decides who is treated. (The [geo RCT post]({% post_url 2026-12-10-geo-rct %}) is one example of that idea at work.)

<!-- prettier-ignore-start -->

> ##### Can you answer this?
>
> Why is $$P(\text{recovery} \mid \text{took drug})$$ not the same as $$P(\text{recovery} \mid \mathrm{do}(\text{take drug}))$$?
{: .block-tip }

<!-- prettier-ignore-end -->

#### Answer: seeing vs. doing

They differ because of **who chooses to take the drug**. In observational data, doctors give the drug mostly to severe patients. So the group that "took the drug" is mostly severe, and severe patients recover less no matter what.

- $$P(\text{recovery}\mid\text{took drug}) = 0.58$$ answers: _among people who happened to take it, how many recovered?_ That number mixes two things: the drug's effect (good) and the fact that drug takers are sicker (bad).
- $$P(\text{recovery}\mid\mathrm{do}(\text{take drug})) = 0.70$$ answers: _if everyone took it, how many would recover?_ Now severity no longer decides who is treated, so the severity mix stays at 50/50 and only the drug's effect remains.

The two numbers would be equal only if nothing (like severity) affected both treatment and outcome, which is exactly what a randomized experiment guarantees.

**Rule to remember.** Seeing conditions on a group that chose itself. Doing removes the choice. Whenever something drives both the treatment and the outcome, the two answers split apart.

## Three rungs of causal questions

> ##### Core idea
>
> Causal questions come in three levels, and you cannot climb to a higher level using only the tools of a lower one. Data sit on the first rung. Answering second- and third-rung questions requires a causal model.

| Rung              | Activity  | Typical question                             | Notation                    |
| ----------------- | --------- | -------------------------------------------- | --------------------------- |
| 1. Association    | Seeing    | What does a symptom tell me about a disease? | $$P(y\mid x)$$              |
| 2. Intervention   | Doing     | What happens if I raise the price?           | $$P(y\mid \mathrm{do}(x))$$ |
| 3. Counterfactual | Imagining | Would she be alive had she not smoked?       | $$P(y_x \mid x', y')$$      |

<div id="fig-causal-ladder">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/causal-ladder.svg" class="img-fluid rounded z-depth-1" alt="A three-rung ladder: seeing, doing, imagining, each with its notation, an example question, and who works there" caption="<strong>Figure 4.</strong> The ladder of causal questions. Each rung answers questions the rung below cannot." %}
</div>

A few points to keep:

- Machine learning and deep learning, however impressive, operate on rung 1. They fit curves to associations.
- Intervening on $$X$$ means deleting all arrows _into_ $$X$$ in the diagram. That one picture is the do-operator.
- Counterfactuals sit on the top rung because they compare the actual world with one that did not happen. A vaccine that causes a rare fatal reaction can still save many more lives than it costs; only a comparison with the world without the vaccine shows this.

### The firing squad

One small diagram answers questions on all three rungs, which makes it the best example to work through. A court order (CO) leads a captain (C) to signal two soldiers, A and B, who fire at a prisoner. The prisoner dies (D) if either soldier fires.

<div id="fig-firing-squad">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/firing-squad.svg" class="img-fluid rounded z-depth-1" alt="Firing squad diagram: court order to captain to soldiers A and B to death; on the right the arrow from captain to A is cut" caption="<strong>Figure 5.</strong> Left: the firing squad model. Right: $\mathrm{do}(A=\text{fires})$. The arrow from the captain into $A$ is cut, so A's firing tells you nothing about the court order or about B." %}
</div>

| Rung | Question                                                                  | Answer from the diagram                                                                                             |
| :--: | ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
|  1   | If A fired, did B fire?                                                   | Yes. A fired only if the captain signaled, so B fired too.                                                          |
|  2   | No court order, but A fires on his own. Is the prisoner dead? Did B fire? | Dead, yes. B did not fire, because no order came. Since the arrow into A is cut, A's choice cannot signal an order. |
|  3   | The prisoner is dead. Had A not fired, would he be alive?                 | No. B would still have fired, because the order existed.                                                            |

<!-- prettier-ignore-start -->

> ##### Can you answer this?
>
> In the firing squad, if soldier A decides on his own to fire, would the prisoner be dead? Which rung is this question on, and which arrow do you delete to answer it?
{: .block-tip }

<!-- prettier-ignore-end -->

#### Answer: the firing squad, step by step

**Short answer.** Yes, the prisoner is dead. This is a **rung 2** (doing) question, and you delete the arrow **Captain $$\to$$ Soldier A**. The interesting part is what happens to soldier B, so work through it slowly.

**Step 1: write down the rules the diagram encodes.** Every arrow is a rule about who listens to whom.

- The captain signals _if and only if_ the court orders the execution (CO $$\to$$ C).
- Each soldier fires _if and only if_ the captain signals (C $$\to$$ A, C $$\to$$ B).
- The prisoner dies if A fires _or_ B fires. One bullet is enough (A $$\to$$ D, B $$\to$$ D).

Assume today the court gave **no order**. Then normally nobody fires and the prisoner lives.

**Step 2: see why this is rung 2.** "A decides on his own to fire" means A breaks the rule. He does not fire because the captain signaled; he fires because he chose to. Nobody observed this in past data. You are asking what happens if you _reach into_ the system and set $$A = \text{fires}$$. That is $$\mathrm{do}(A=\text{fires})$$, the second rung.

**Step 3: delete the right arrow.** Intervening on a variable removes the arrows _into_ it, because its usual causes no longer decide its value. The only arrow into A is Captain $$\to$$ A. Delete that and keep everything else. Arrows _out of_ A stay, because A's bullet still kills.

**Step 4: compute in the edited diagram.**

1. Court order: none (unchanged).
2. Captain: no signal, because there is no order (unchanged).
3. Soldier B: does not fire, because B still listens to the captain, who gave no signal.
4. Soldier A: fires (we set this by hand).
5. Death: A fired, and one bullet is enough, so **the prisoner is dead**.

<div id="fig-firing-squad-see-do">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/firing-squad-see-do.svg" class="img-fluid rounded z-depth-1" alt="Two firing squad diagrams: observing A fire lets you infer backward to the order; setting A to fire does not" caption="<strong>Figure 6.</strong> Same event, &quot;A fires,&quot; two different meanings. Seeing it lets you reason backward up the arrows. Doing it does not, because A's firing no longer came from the captain." %}
</div>

**Step 5: compare with the rung 1 version.** Suppose instead you simply _saw_ A fire, with no explanation. Under the rules, A fires only when the captain signals, and the captain signals only when the court orders. So you would conclude that the court ordered it and that B fired too.

|                   | Seeing: A fires | Doing: $$\mathrm{do}(A=\text{fires})$$ |
| ----------------- | :-------------: | :------------------------------------: |
| Court order?      | Yes (inferred)  |             No (unchanged)             |
| Captain signaled? | Yes (inferred)  |                   No                   |
| B fired?          |     **Yes**     |                 **No**                 |
| Prisoner dead?    |       Yes       |                  Yes                   |

The prisoner dies either way, so that part is easy. The difference shows up in B. Seeing A fire tells you something about the past (there was an order), so it tells you about B. Setting A to fire tells you nothing about the past, because you, not the captain, caused it.

**Why this matters.** Imagine a machine trained on records of every past execution. In those records A and B always fire together, so it learns "A fires $$\Rightarrow$$ B fires." Asked about a rogue soldier, it would wrongly say B fired too. It cannot get the right answer from data alone, because the data never contain a rogue soldier. The diagram gets it right because it says _why_ A and B agree: they share a common cause, the captain. Rung 1 data cannot answer rung 2 questions without a causal model.

**Rule to remember.** To answer "what if I _make_ $$X$$ happen," delete every arrow pointing _into_ $$X$$, set $$X$$ by hand, and let the effects flow forward along the remaining arrows. Never reason backward from a variable you set.

## How statistics lost causation, and how path diagrams found it

> ##### Core idea
>
> Francis Galton and Karl Pearson built statistics around correlation and treated causation as an unnecessary special case of it. Sewall Wright invented path diagrams, the first method that combined a causal model with data, and the statistics establishment ignored him for decades.

Four ideas are worth keeping from this history:

- **Regression to the mean** is a purely statistical (rung 1) pattern, not a causal force. Galton, studying the heights of fathers and sons, first mistook it for one.
- **Spurious correlation:** two variables correlate because of a common cause, or because a sample mixes different populations, not because one causes the other. Pearson saw the problem but had no tool to fix it.
- **Path diagrams** (Wright, 1920s): arrows plus path coefficients let you compute causal effects from correlations, _given_ the diagram. Wright used them on guinea pigs, to separate heredity from environment in coat color and to separate gestation time from growth rate in birth weight. Path diagrams are the ancestors of today's DAGs and structural equation models.
- **Wright's lesson:** the causal assumptions come from you, not from the data. Data can only test some of them.

<div id="fig-regression-to-mean">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/regression-to-mean.svg" class="img-fluid rounded z-depth-1" alt="Scatter of father and son heights with a 45 degree line and a flatter best-fit line" caption="<strong>Figure 7.</strong> Regression to the mean (simulated data). Sons of very tall fathers are tall, but closer to average than their fathers. The fit line is flatter than the 45&deg; line only because the correlation is below 1, not because anything pulls sons toward the middle." %}
</div>

<div id="fig-path-diagram">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/path-diagram.svg" class="img-fluid rounded z-depth-1" alt="Path diagram: heredity and environment point to development, which points to the outcome, with path coefficients a, b, c" caption="<strong>Figure 8.</strong> A path diagram in Wright's style (simplified): heredity $H$ and environment $E$ shape development $D$, which shapes coat pattern or weight $W$. Each arrow gets a coefficient. The effect of $H$ on $W$ along the path is $a \times c$." %}
</div>

<!-- prettier-ignore-start -->

> ##### Can you answer this?
>
> Tall fathers tend to have slightly shorter sons. Does this mean anything is pulling the sons down?
{: .block-tip }

<!-- prettier-ignore-end -->

#### Answer: regression to the mean

**Short answer.** No. Nothing pulls the sons down. This is **regression to the mean**, a rung 1 pattern that appears whenever two measurements are imperfectly correlated.

**Step 1: split height into two parts.** Think of anyone's height as a _family_ part (genes shared with relatives) plus a _luck_ part (nutrition, chance, measurement) that is not passed on.

$$
\text{Father} = G + L_F, \qquad \text{Son} = G + L_S .
$$

<div id="fig-height-fork">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/height-fork.svg" class="img-fluid rounded z-depth-1" alt="Fork: a shared family part points to both father's and son's height, each with its own luck term" caption="<strong>Figure 9.</strong> Fathers and sons correlate only through the shared family part (a fork). Each has his own luck, which is not inherited." %}
</div>

**Step 2: ask why a father is very tall.** A father who is 6 inches above average is probably tall for two reasons: good genes _and_ good luck. Extreme values are where luck piles up.

**Step 3: ask what the son inherits.** The son gets the genes but not the father's luck. His own luck is average, on average. So he is tall, but closer to average than his father.

**With numbers.** Average height is 69 inches and the father–son correlation is about 0.5. A 75-inch father (6 above average) predicts a son of about $$69 + 0.5 \times 6 = 72$$ inches. Tall, but only 3 above average.

**Step 4: run the test that proves no force exists.** Run it backward. Tall _sons_ also tend to have shorter _fathers_. Sons cannot pull their fathers down through time. The pattern goes both ways because it comes from imperfect correlation, not from causation.

**Why this matters for you.** The stores, ads, or regions that did best last quarter will usually do a bit worse this quarter, even with no change. If you treat the worst performers and they "improve," some of that is regression to the mean, not your treatment. This is one reason difference-in-differences needs a control group: the controls regress too, and subtracting them removes it.

**Rule to remember.** Whenever you select on an extreme value, expect the next measurement to move toward the average. Do not invent a cause for it.

### Bayesian updating, simplified

Bayesian statistics and causal inference share one thing: both admit that the analyst brings knowledge from outside the data. This subsection shows what Bayesian analysis actually does, step by step, so that the comparison at its end makes sense. The next section builds directly on it.

**The idea in one line.** Prior belief $$+$$ new evidence $$\to$$ revised belief.

#### The ingredients

| Name                | Symbol              | What it is, in the coin example                                                             |
| ------------------- | ------------------- | ------------------------------------------------------------------------------------------- |
| Unknown (parameter) | $$\theta$$          | The coin's true chance of heads. You never observe it directly.                             |
| Data                | $$y$$               | What you observed: 9 heads in 10 tosses.                                                    |
| Prior               | $$P(\theta)$$       | How plausible each value of $$\theta$$ was _before_ the tosses.                             |
| Likelihood          | $$P(y\mid\theta)$$  | For each candidate $$\theta$$: if this were the true value, how likely were the data I saw? |
| Posterior           | $$P(\theta\mid y)$$ | How plausible each value of $$\theta$$ is _after_ the tosses.                               |

Bayes' rule ties them together:

$$
\underbrace{P(\theta\mid y)}_{\text{posterior}} \;=\; \frac{\overbrace{P(y\mid\theta)}^{\text{likelihood}}\;\times\;\overbrace{P(\theta)}^{\text{prior}}}{\underbrace{P(y)}_{\text{sum over all }\theta}}
\qquad\text{or simply}\qquad
\text{posterior} \;\propto\; \text{likelihood} \times \text{prior}.
$$

The denominator does no real work. It is just the total of the numerators, used to make the posterior add up to 1.

#### Under the hood: three candidate coins

To see the machinery, pretend the coin can only be one of three types: fair ($$\theta=0.5$$), somewhat loaded ($$\theta=0.7$$), or very loaded ($$\theta=0.9$$). We toss it 10 times and get 9 heads.

**Step 1: what the data do.** The data never touch $$\theta$$ directly. Instead, the data _score_ each candidate. For each $$\theta$$, ask how likely "9 heads, then 1 tail" would be if that $$\theta$$ were true:

$$
P(y\mid\theta) = \theta^{9}(1-\theta)^{1}.
$$

|                                   | Fair (0.5) | Somewhat loaded (0.7) | Very loaded (0.9) |
| --------------------------------- | :--------: | :-------------------: | :---------------: |
| Likelihood $$\theta^9(1-\theta)$$ |  0.00098   |        0.0121         |      0.0387       |
| Relative to fair                  |     1      |          12           |        40         |

The data favor "very loaded" 40 to 1 over "fair." This ratio is the entire contribution of the data. The data are the same no matter who analyzes them, so this row is the same for everyone.

**Step 2: what the prior does.** Now two people look at the same tosses with different backgrounds.

- _Grocery coin._ An ordinary quarter from the corner store. Almost certainly fair: prior $$0.90, 0.08, 0.02$$.
- _Gambler's coin._ Handed to you by a shady gambler. Possibly rigged: prior $$0.40, 0.30, 0.30$$.

**Step 3: multiply, then rescale to sum to 1.**

|             |                                   |   Fair   | Somewhat |   Very   |
| ----------- | --------------------------------- | :------: | :------: | :------: |
| **Grocery** | Prior                             |   0.90   |   0.08   |   0.02   |
|             | $$\times$$ Likelihood             | 0.00098  |  0.0121  |  0.0387  |
|             | $$=$$ Product                     | 0.00088  | 0.00097  | 0.00077  |
|             | **Posterior** (product ÷ 0.00262) | **0.34** | **0.37** | **0.30** |
| **Gambler** | Prior                             |   0.40   |   0.30   |   0.30   |
|             | $$\times$$ Likelihood             | 0.00098  |  0.0121  |  0.0387  |
|             | $$=$$ Product                     | 0.00039  | 0.00363  | 0.01162  |
|             | **Posterior** (product ÷ 0.01565) | **0.02** | **0.23** | **0.74** |

<div id="fig-coin-priors">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/coin-priors.svg" class="img-fluid rounded z-depth-1" alt="Two bar charts of prior and posterior over fair, somewhat loaded, and very loaded coins" caption="<strong>Figure 10.</strong> Same data, different priors. Both people shift belief toward &quot;loaded,&quot; because the data pushed them the same way. The grocery-coin person still gives &quot;fair&quot; a one-in-three chance. The gambler's-coin person is now fairly sure it is rigged." %}
</div>

**What just happened.** Each candidate's new weight is its old weight times how well it predicted the data. Candidates that predicted the data well grow; those that predicted badly shrink. Then everything is rescaled to total 1. That is all Bayes' rule does.

Two consequences follow:

- **A zero prior can never recover.** If you give "very loaded" a prior of 0, its product is 0 no matter how strong the evidence. Never put zero on something that is merely unlikely.
- **Uninformative data change nothing.** If the data were equally likely under every candidate, every weight is multiplied by the same number, and the posterior equals the prior.

#### The realistic version: every value of θ at once

In practice $$\theta$$ can be any number between 0 and 1, so the prior is a curve, not three bars. The standard choice for a probability is a **Beta**$$(a,b)$$ prior. Read $$a$$ and $$b$$ as _imaginary tosses you have already seen_: $$a$$ heads and $$b$$ tails. The update is then just counting:

$$
\text{Beta}(a,\,b) \;\xrightarrow{\;h \text{ heads},\ t \text{ tails}\;}\; \text{Beta}(a+h,\; b+t).
$$

The posterior mean is a weighted average of what you believed and what you saw:

$$
\text{posterior mean} = \frac{a+h}{a+b+n}
= \underbrace{\frac{a+b}{a+b+n}}_{\text{weight on prior}}\cdot\frac{a}{a+b}
\;+\; \underbrace{\frac{n}{a+b+n}}_{\text{weight on data}}\cdot\frac{h}{n}.
$$

The prior counts as $$a+b$$ tosses of evidence. The data count as $$n$$ tosses. Whichever is bigger dominates.

| Prior                          | Means                                  | After 9/10 | After 900/1000 |
| ------------------------------ | -------------------------------------- | :--------: | :------------: |
| Beta(1,1), "no idea"           | 2 imaginary tosses                     |    0.83    |      0.90      |
| Beta(50,50), ordinary quarter  | 100 imaginary tosses, centered on fair |    0.54    |      0.86      |
| Beta(8,2), suspect heads-heavy | 10 imaginary tosses, 80% heads         |    0.85    |      0.90      |
| No prior (just the data)       |                                        |    0.90    |      0.90      |

<div id="fig-beta-updates">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/beta-updates.svg" class="img-fluid rounded z-depth-1" alt="Two panels of prior, likelihood, and posterior curves for 10 and 1000 tosses" caption="<strong>Figure 11.</strong> Prior is Beta(50,50) in both panels. The posterior lands between the prior and the likelihood (each curve scaled to the same peak height). Left: 10 tosses are weak evidence against 100 imaginary fair tosses, so the posterior stays near 0.54. Right: 1000 real tosses overwhelm the prior, and the posterior moves to 0.86, close to what the data alone say." %}
</div>

#### Updating over time

Today's posterior becomes tomorrow's prior. If you see 5 tosses on Monday and 5 on Tuesday, updating twice gives exactly the same answer as updating once with all 10. The order does not matter either. This is why Bayesian analysis fits naturally with learning as evidence arrives.

#### Where do priors come from?

- **Earlier data.** A previous study, last year's campaign, or yesterday's posterior.
- **Domain knowledge.** Physical limits and expert judgment: a coin's $$\theta$$ is between 0 and 1, an ad's ROI is unlikely to be 50 to 1, a price elasticity is almost surely negative.
- **Experiments feeding models.** In marketing mix modeling, the lift measured in a geo experiment is often used as the prior for that channel's effect. The model then refines it with time series data.
- **Weakly informative defaults.** When you know little, use a wide prior that only rules out absurd values. It keeps estimates stable without pushing the answer.

A good habit is a _prior check_: simulate data from the prior alone and ask whether it looks like a believable world.

#### Priors versus diagrams

|                 | Bayesian prior                                                     | Causal diagram                                                                  |
| --------------- | ------------------------------------------------------------------ | ------------------------------------------------------------------------------- |
| What it states  | How plausible each parameter value is                              | Which variables listen to which                                                 |
| Language        | Probability                                                        | Arrows (and missing arrows)                                                     |
| Rung            | 1 (it updates associations)                                        | Needed for rungs 2 and 3                                                        |
| More data       | Washes the prior out; everyone converges                           | Does _not_ wash it out; two people with different diagrams can disagree forever |
| Shared strength | Once assumptions are agreed, a fully objective way to use new data | Same                                                                            |

So Bayesian analysis and causal analysis both admit outside knowledge. The difference is the _kind_ of knowledge. A prior about $$\theta$$ can be corrected by enough data. An assumption about arrows cannot, because data describe associations and the same associations fit many diagrams. That is why causal inference needs a new language, which the next section begins to build.

<!-- prettier-ignore-start -->

> ##### Can you answer this?
>
> Two analysts study the same coin. One starts with Beta(50,50), the other with Beta(1,1). After 10,000 tosses with 7,000 heads, will they disagree much? Would the same be true for two analysts with different causal diagrams?
{: .block-tip }

<!-- prettier-ignore-end -->

#### Answer: priors wash out, diagrams do not

**Short answer.** No, they will agree almost exactly. But two people with different causal diagrams can disagree no matter how much data they have.

**Step 1: compute both posteriors.**

$$
\text{Beta}(50,50) \to \text{Beta}(7050,\,3050):\ \text{mean} = \tfrac{7050}{10100} \approx 0.698,
\qquad
\text{Beta}(1,1) \to \text{Beta}(7001,\,3001):\ \text{mean} = \tfrac{7001}{10002} \approx 0.700.
$$

**Step 2: see why.** The first prior is worth 100 tosses, the second 2. Against 10,000 real tosses, both are tiny, so the data dominate. The weight on the prior is $$100/10100 \approx 1\%$$ for the first analyst and essentially 0 for the second.

**Step 3: compare with diagrams.** Suppose one analyst believes $$X\to Y$$ and another believes $$X\leftarrow Z\to Y$$ with no arrow from $$X$$ to $$Y$$. Both diagrams can produce the same correlation between $$X$$ and $$Y$$. More observational data only make that correlation more precise. Neither analyst is ever forced to change their mind. Only an intervention (rung 2), or extra knowledge about $$Z$$, can separate them.

**Rule to remember.** Data correct beliefs about _numbers_. Data alone cannot correct beliefs about _arrows_.

## From evidence to causes

> ##### Core idea
>
> Bayesian networks let a machine update beliefs efficiently across many variables. They are rung 1 tools, but their structure is built from three basic junctions, and those same junctions govern how information flows in a causal diagram.

### Forward vs. inverse probability

Everything else in this section rests on this distinction.

- **Forward probability:** $$P(\text{effect}\mid\text{cause})$$. You know the cause and predict the effect. _The table is 10 feet long; where will the ball stop?_
- **Inverse probability:** $$P(\text{cause}\mid\text{effect})$$. You see the effect and reason back to the cause. _The ball stopped 1 foot from the end; how long is the table?_

<div id="fig-forward-inverse">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/forward-inverse.svg" class="img-fluid rounded z-depth-1" alt="Cause and effect boxes with a forward arrow from cause to effect and an inverse arrow back" caption="<strong>Figure 12.</strong> Forward probability runs in the causal direction, from cause to effect. Inverse probability runs against it. Bayes' rule converts one into the other." %}
</div>

#### Why forward is easy and inverse is hard

**Bayes' billiard table.** A ball bounces around a table of length $$L$$ and stops at a random point.

- _Forward:_ if $$L=12$$ feet, the chance it stops within 1 foot of the end is $$1/12$$. In general it is $$x/L$$. This is easy, because you reason in the same direction as the physics.
- _Inverse:_ the ball stopped 1 foot from the end. Is the table 10, 50, or 100 feet long? Intuition says shorter is more likely, but it cannot say _how much_ more likely.

Bayes' rule answers it. Say the three lengths are equally likely beforehand. The forward probability of the ball landing at that spot is proportional to $$1/L$$, so each candidate's weight is:

| Table length $$L$$                             |  10 ft   |  50 ft   |  100 ft  |
| ---------------------------------------------- | :------: | :------: | :------: |
| Prior                                          |   1/3    |   1/3    |   1/3    |
| Forward probability $$\propto 1/L$$            |   0.10   |   0.02   |   0.01   |
| **Inverse probability** (rescaled to sum to 1) | **0.77** | **0.15** | **0.08** |

So 50 feet is exactly twice as likely as 100 feet, and 10 feet is the favorite. You never had to reason backward yourself. You supplied forward probabilities and a prior, and arithmetic did the reversing. That is Bayes' whole contribution.

**The general point.** A cause produces an effect in one way, so the forward direction is natural. An effect can come from many causes (a broken window: which boy, a ball or a rock, the wind?), so the inverse direction requires keeping track of all the alternatives and how common each one is. That is a detective's job.

#### Where Bayes' rule comes from: the teahouse

Bayes' rule can be derived from nothing more than counting customers. It is worth following every step, because the rule stops looking mysterious once you see that it is just one number counted two ways.

**The data.** Twelve customers walk into a teahouse (made-up data). For each one we record whether they ordered tea ($$T$$) and whether they ordered scones ($$S$$).

| Customer |   1   |  2  |  3  |  4  |   5   |  6  |  7  |   8   |  9  | 10  | 11  |  12   |
| -------- | :---: | :-: | :-: | :-: | :---: | :-: | :-: | :---: | :-: | :-: | :-: | :---: |
| Tea      |   ✓   |     |     |     |   ✓   |  ✓  |  ✓  |   ✓   |  ✓  |  ✓  |     |   ✓   |
| Scones   |   ✓   |  ✓  |     |     |   ✓   |     |     |   ✓   |     |     |     |   ✓   |
| Both     | **✓** |     |     |     | **✓** |     |     | **✓** |     |     |     | **✓** |

<div id="fig-teahouse-venn">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/teahouse-venn.svg" class="img-fluid rounded z-depth-1" alt="Venn diagram of 12 customers: 8 ordered tea, 5 ordered scones, 4 ordered both" caption="<strong>Figure 13.</strong> The same 12 customers as a Venn diagram. The overlap (customers 1, 5, 8, 12) is the quantity we will count twice." %}
</div>

**Step 1: count "both" starting from tea.** First ask how many ordered tea, then how many of those also ordered scones.

$$
P(T) = \frac{8}{12} = \frac{2}{3},
\qquad
P(S\mid T) = \frac{4}{8} = \frac{1}{2}
\quad\Longrightarrow\quad
P(S \text{ and } T) = P(S\mid T)\,P(T) = \frac{1}{2}\cdot\frac{2}{3} = \frac{1}{3}.
$$

In words: two thirds of customers order tea, and half of those add scones, so one third order both. Check against the table: 4 of 12 is indeed $$1/3$$.

**Step 2: count "both" starting from scones.** Now go in the other order: how many ordered scones, then how many of those also ordered tea.

$$
P(S) = \frac{5}{12},
\qquad
P(T\mid S) = \frac{4}{5}
\quad\Longrightarrow\quad
P(S \text{ and } T) = P(T\mid S)\,P(S) = \frac{4}{5}\cdot\frac{5}{12} = \frac{1}{3}.
$$

Same answer, as it must be: we counted the same four people. The order in which customers announce their choices makes no difference to how many ordered both.

<div id="fig-teahouse-routes">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/teahouse-routes.svg" class="img-fluid rounded z-depth-1" alt="Two routes from all 12 customers to the 4 who ordered both, one through tea and one through scones" caption="<strong>Figure 14.</strong> Two routes to the same overlap. Multiplying along each route must give the same number." %}
</div>

**Step 3: use Euclid's logic.** Two things equal to the same thing are equal to each other. Step 1 and Step 2 both equal $$P(S \text{ and } T)$$, so

$$
\begin{equation}
P(S\mid T)\,P(T) \;=\; P(T\mid S)\,P(S). \label{eq:bayes}
\end{equation}
$$

This innocent line _is_ Bayes' rule. It involves nothing more than conditional probability plus ancient Greek logic.

**Step 4: rearrange to the familiar form.** Divide both sides by $$P(S)$$:

$$
\boxed{\;P(T\mid S) = \frac{P(S\mid T)\,P(T)}{P(S)}\;}
$$

Read it as: if you know one direction, $$P(S\mid T)$$, and how common each event is, $$P(T)$$ and $$P(S)$$, you can compute the other direction, $$P(T\mid S)$$.

**Step 5: answer the boss's question.** You left the spreadsheet at home. You remember only three facts: half of tea drinkers order scones, two thirds of customers order tea, and five twelfths order scones. Your boss asks what fraction of scone eaters order tea. Plug into \eqref{eq:bayes}:

$$
P(T\mid S)\cdot\frac{5}{12} = \frac{1}{2}\cdot\frac{2}{3} = \frac{1}{3}
\quad\Longrightarrow\quad
P(T\mid S) = \frac{1/3}{5/12} = \frac{4}{5}.
$$

That is the only value that makes the equation true, and it matches the table (4 of the 5 scone eaters drank tea). You reversed a conditional probability without seeing the data.

**Step 6: read the same rule as belief updating.** Now picture one customer walking in.

- _Before she orders anything:_ from past customers, you believe she wants tea with probability $$P(T) = 2/3$$. This is the **prior**.
- _She orders scones first:_ new evidence. Your belief rises to $$P(T\mid S) = 4/5$$. This is the **posterior**. You might even ask, "Tea with that?"

How much did the evidence move you? Rewrite the rule as

$$
P(T\mid S) = \underbrace{\frac{P(S\mid T)}{P(S)}}_{\text{likelihood ratio}} \times P(T)
= \frac{1/2}{5/12}\times\frac{2}{3} = 1.2 \times \frac{2}{3} = \frac{4}{5}.
$$

Ordering scones is 1.2 times more common among tea drinkers than among customers in general, so it nudges the belief up by a factor of 1.2. The mammogram example below uses exactly this form, with a factor of about 6.

**Step 7: see what the teahouse hides.** The example is too easy, and it hides two objections that made Bayes' rule controversial for 250 years.

- **Philosophical.** In the teahouse, probabilities are proportions of customers. But we then used them as _degrees of belief_ about one customer. Who says beliefs should behave like proportions in data?
- **Practical.** Here we had all the data, so we could compute either direction directly and did not need Bayes' rule. In real problems you usually know only one direction well (for example, a test's sensitivity) and must supply a prior from judgment. That subjectivity is what bothered frequentists.

**Why tea and scones, not cause and effect?** Ordering tea does not cause ordering scones, so neither direction is "forward." The derivation works either way. Direction matters once one event causes the other, which is the mammogram case below.

#### The mammogram: confusing the two directions

Here $$D$$ = has cancer and $$T$$ = positive test, for a 40-year-old woman.

| Quantity                         | Value                                                           | Meaning                                      |
| -------------------------------- | --------------------------------------------------------------- | -------------------------------------------- |
| Prior $$P(D)$$                   | 1/700                                                           | How common the disease is in her group       |
| Forward $$P(T\mid D)$$           | 73%                                                             | Sensitivity: the test catches 73% of cancers |
| Forward $$P(T\mid \text{no }D)$$ | 12%                                                             | False positive rate                          |
| $$P(T)$$                         | $$\frac{1}{700}(0.73) + \frac{699}{700}(0.12) \approx 12.1\%$$  | All positive tests, from both groups         |
| **Inverse** $$P(D\mid T)$$       | $$\frac{0.73}{0.121}\times\frac{1}{700} \approx \frac{1}{116}$$ | What she actually wants to know: under 1%    |

A memorable way to write Bayes' rule here is

$$
\text{updated belief} = \underbrace{\frac{P(T\mid D)}{P(T)}}_{\text{likelihood ratio} \approx 6} \times \text{prior belief}.
$$

A positive test multiplies her probability of cancer by about 6. But six times a very small number is still a small number. [Figure 15](#fig-mammogram-tree) shows the same calculation with counts.

<div id="fig-mammogram-tree">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/mammogram-tree.svg" class="img-fluid rounded z-depth-1" alt="Tree of 7,000 women split by cancer status and then by test result" caption="<strong>Figure 15.</strong> Bayes' rule with counts. Of the $7+839=846$ positive tests, only 7 are cancer: $7/846 \approx 0.8\%$, about 1 in 116. A low base rate swamps a good test." %}
</div>

**The classic mistake** is reading the forward number as if it were the inverse number: "the test is 73% accurate, so I probably have cancer." $$P(T\mid D) = 73\%$$ but $$P(D\mid T) < 1\%$$. Same two events, opposite directions, wildly different values.

#### Forward probabilities are stable; inverse ones are not

Now take a woman with a high-risk gene: prior $$1/20$$ instead of $$1/700$$. The test is the same machine, so the forward probabilities do not change. The inverse probability does:

$$
P(T) = 0.05(0.73) + 0.95(0.12) \approx 0.15,
\qquad
P(D\mid T) = \frac{0.05 \times 0.73}{0.15} \approx 24\%.
$$

<div id="fig-mammogram-stable">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/mammogram-stable.svg" class="img-fluid rounded z-depth-1" alt="Bar chart: forward probability is 73 percent for both women; inverse probability is 0.9 percent for a typical woman and 24 percent for a high-risk woman" caption="<strong>Figure 16.</strong> The forward probability is a property of the test, so it is the same for everyone. The inverse probability depends on who is being tested, through the prior." %}
</div>

This is why doctors publish forward probabilities (sensitivity, false positive rate): they travel from patient to patient. It is also why Bayesian networks store forward probabilities along each arrow and compute inverse probabilities only when asked. And it is an early hint of a big theme: **relationships in the causal direction are stable across settings**, which is what makes causal models reusable.

<!-- prettier-ignore-start -->

> ##### Can you answer this?
>
> Of customers who cancel their subscription, 60% filed a complaint in the prior month. Of customers who stay, 10% did. Each month 5% of customers cancel. A customer just filed a complaint. Which of these numbers are forward probabilities, and what is the chance this customer cancels?
{: .block-tip }

<!-- prettier-ignore-end -->

#### Answer: forward vs. inverse in a churn problem

**Step 1: label the directions.** Here cancelling is the hidden state and the complaint is the signal we observe, so treat "cancels" like the disease and "complaint" like the test.

- Forward: $$P(\text{complaint}\mid\text{cancels}) = 0.60$$ and $$P(\text{complaint}\mid\text{stays}) = 0.10$$.
- Prior: $$P(\text{cancels}) = 0.05$$.
- Wanted (inverse): $$P(\text{cancels}\mid\text{complaint})$$.

**Step 2: find the total chance of a complaint.**

$$
P(\text{complaint}) = 0.05(0.60) + 0.95(0.10) = 0.030 + 0.095 = 0.125.
$$

**Step 3: apply Bayes' rule.**

$$
P(\text{cancels}\mid\text{complaint}) = \frac{0.030}{0.125} = 0.24.
$$

**In counts.** Out of 1,000 customers, 50 cancel and 30 of them complained. Of the 950 who stay, 95 complained. So there are 125 complaints, of which 30 come from cancellers: $$30/125 = 24\%$$.

**Read it.** A complaint raises the chance of cancelling from 5% to 24%, almost five times. But most complainers (76%) still stay. Saying "60% of churners complained, so complainers will churn" confuses the forward and inverse directions.

**Rule to remember.** Before using any conditional probability, ask which way it points. Forward numbers describe the mechanism; inverse numbers answer your question and always need the prior.

### The three junctions

Memorize these three; everything that follows in this series depends on them.

<div id="fig-three-junctions">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/three-junctions.svg" class="img-fluid rounded z-depth-1" alt="Chain A to B to C, fork with B pointing to A and C, collider with A and C pointing to B" caption="<strong>Figure 17.</strong> The three junctions, each with an everyday example." %}
</div>

- **Chain** $$A\to B\to C$$: $$A$$ and $$C$$ are associated. Conditioning on $$B$$ _blocks_ the flow.
- **Fork** $$A\leftarrow B\to C$$: $$A$$ and $$C$$ are associated through the common cause. Conditioning on $$B$$ _blocks_ the flow. This is confounding.
- **Collider** $$A\to B\leftarrow C$$: $$A$$ and $$C$$ are independent. Conditioning on $$B$$ _opens_ the flow and creates a false association. This is the dangerous one.

<div id="fig-conditioning-junctions">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/conditioning-junctions.svg" class="img-fluid rounded z-depth-1" alt="The three junctions with the middle node shaded: chain and fork are closed, collider is opened with a spurious link" caption="<strong>Figure 18.</strong> What happens when you condition on (control for, stratify by, select on) the middle node. Gray means &quot;conditioned on.&quot;" %}
</div>

<div id="fig-collider-bias">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/collider-bias.svg" class="img-fluid rounded z-depth-1" alt="Scatter of talent against beauty; famous people above a diagonal line show a negative relationship" caption="<strong>Figure 19.</strong> Collider bias (simulated data). Talent and beauty are unrelated across all the dots. Fame requires enough of either one, so among the famous (red, above the dashed line) they look negatively related." %}
</div>

<!-- prettier-ignore-start -->

> ##### Can you answer this?
>
> Among film stars, talent and beauty appear negatively correlated. Which junction explains this, and what did selecting "stars" do?
{: .block-tip }

<!-- prettier-ignore-end -->

#### Answer: collider bias

**Short answer.** A **collider**: Talent $$\to$$ Celebrity $$\leftarrow$$ Beauty. Selecting only celebrities **conditions on the collider**, which creates a negative link between two traits that are unrelated in the population.

**Step 1: set it up.** Suppose talent and beauty are independent coin flips, each 50/50. You become famous if you have _at least one_ of them.

| Type                   | Share of population | Famous? |
| ---------------------- | :-----------------: | :-----: |
| Talented and beautiful |         25%         |   Yes   |
| Talented only          |         25%         |   Yes   |
| Beautiful only         |         25%         |   Yes   |
| Neither                |         25%         |   No    |

**Step 2: look only at the famous.** Three types remain, each one third of celebrities.

- Among _beautiful_ celebrities (talented and beautiful, beautiful only), half are talented.
- Among _not beautiful_ celebrities (talented only), **all** are talented.

So among celebrities, being beautiful makes talent _less_ likely (1/2 instead of 1). A negative correlation appears from nothing.

**Step 3: get the intuition.** If a famous person is not beautiful, something else must explain the fame, so they must be talented. Knowing one cause of a collider tells you about the other cause. This is called _explaining away_.

**Why this matters for you.** Analyzing only customers who converted, only campaigns that were kept, or only firms that survived is conditioning on a collider. Patterns found inside that selected group can be pure artifacts of the selection.

**Rule to remember.** Two independent causes of the same effect become dependent once you look only at cases where the effect happened.

## d-separation: reading the whole diagram

**Why it matters.** The three junctions describe what happens at _one_ middle node. Real diagrams have long paths with many junctions, and often several paths between the same two variables. d-separation is the rule that combines all the junctions along all the paths into one verdict: _are $$X$$ and $$Y$$ independent once we condition on a set $$Z$$?_

If the junctions are keyholes, d-separation is the key. It does three jobs:

1. **It makes a diagram testable.** Every d-separation in the diagram is a prediction about the data: a conditional independence that must hold if the diagram is right. If the data violate it, the diagram is wrong.
2. **It tells you what to control for.** Confounding is an open non-causal path. The [back-door criterion](#confounding-and-the-back-door-criterion) is just d-separation applied to those paths.
3. **It links pictures to probabilities.** It translates arrows (causal assumptions) into independences (things you can see in data). That bridge is what Bayesian networks contributed to causal inference.

### The rule

A **path** is any sequence of connected arrows between two variables, ignoring their direction. Given a set $$Z$$ of variables you condition on, a path is **blocked** if it contains at least one of these:

- a **chain** $$\to B \to$$ or **fork** $$\leftarrow B \to$$ whose middle node $$B$$ is _in_ $$Z$$;
- a **collider** $$\to B \leftarrow$$ whose middle node $$B$$ is _not_ in $$Z$$ and has _no descendant_ in $$Z$$.

Otherwise the path is **open**. $$X$$ and $$Y$$ are **d-separated** by $$Z$$ if _every_ path between them is blocked. Then, in any data generated by the diagram,

$$
X \perp\!\!\!\perp Y \mid Z \qquad (\text{$X$ is independent of $Y$ given $Z$}).
$$

Think of each path as a pipe and each junction as a valve. Information flows from $$X$$ to $$Y$$ only through a pipe whose valves are all open. One closed valve closes the whole pipe. Chains and forks start open and close when you condition. Colliders start closed and open when you condition.

**The descendant clause.** Conditioning on a _consequence_ of a collider partly opens the collider too. Example: Talent $$\to$$ Celebrity $$\leftarrow$$ Beauty, and Celebrity $$\to$$ Magazine covers. Looking only at people with many magazine covers is almost the same as selecting celebrities, so talent and beauty become negatively related there as well.

### How to check, step by step

1. List every path between $$X$$ and $$Y$$ (the direction of arrows does not matter for being a path).
2. For each path, walk through each middle node and label the junction: chain, fork, or collider.
3. Mark each junction open or blocked using the rule and your conditioning set $$Z$$.
4. A path is blocked if any junction on it is blocked.
5. $$X$$ and $$Y$$ are d-separated if all paths are blocked.

### Worked example

<div id="fig-practice-dag">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/practice-dag.svg" class="img-fluid rounded z-depth-1" alt="Practice diagram with X, Y, a common cause A, a mediator M, a collider C, and its descendant D" caption="<strong>Figure 20.</strong> A practice diagram. $A$ is a common cause of $X$ and $Y$. $M$ carries $X$'s effect to $Y$. $C$ is a common effect of $X$ and $Y$, and $D$ is a descendant of $C$." %}
</div>

There are three paths between $$X$$ and $$Y$$:

$$
\text{(1)}\ X \to M \to Y \qquad
\text{(2)}\ X \leftarrow A \to Y \qquad
\text{(3)}\ X \to C \leftarrow Y
$$

| Condition on    | Path 1 (chain at $$M$$) | Path 2 (fork at $$A$$) | Path 3 (collider at $$C$$) | Verdict                                             |
| --------------- | :---------------------: | :--------------------: | :------------------------: | --------------------------------------------------- |
| nothing         |          open           |          open          |          blocked           | dependent                                           |
| $$\{A\}$$       |          open           |        blocked         |          blocked           | dependent (only through $$M$$)                      |
| $$\{A, M\}$$    |         blocked         |        blocked         |          blocked           | **d-separated**: $$X \perp\!\!\!\perp Y \mid A, M$$ |
| $$\{A, M, C\}$$ |         blocked         |        blocked         |          **open**          | dependent again                                     |
| $$\{A, M, D\}$$ |         blocked         |        blocked         | **open** (via descendant)  | dependent again                                     |

Two lessons from the table:

- Adding a variable to $$Z$$ can _create_ dependence. Going from $$\{A,M\}$$ to $$\{A,M,C\}$$ reopens path 3. "Control for more" is not always safer.
- You did not need any data to fill in this table. The diagram alone determines it.

**One more pair: $$A$$ and $$M$$.** The paths are $$A \to X \to M$$ (chain at $$X$$), $$A \to Y \leftarrow M$$ (collider at $$Y$$), and $$A \to Y \to C \leftarrow X \to M$$ (collider at $$C$$).

- Given $$\{X\}$$: the chain is blocked at $$X$$, and both colliders are closed. So $$A \perp\!\!\!\perp M \mid X$$.
- Given $$\{X, Y\}$$: conditioning on $$Y$$ opens the collider $$A \to Y \leftarrow M$$. Now $$A$$ and $$M$$ are dependent.

### Testing a diagram with data

Each d-separation is a prediction you can check. From the diagram above:

$$
X \perp\!\!\!\perp Y \mid \{A, M\} \qquad\text{and}\qquad A \perp\!\!\!\perp M \mid X .
$$

For example, regress $$M$$ on $$X$$ and $$A$$. The diagram predicts that the coefficient on $$A$$ is zero (in a linear model). If the data say it clearly is not, there must be a path between $$A$$ and $$M$$ that the diagram is missing, perhaps an arrow $$A \to M$$. This is how causal diagrams become falsifiable.

**What data cannot tell apart.** The chain $$A\to B\to C$$, the reverse chain $$A\leftarrow B\leftarrow C$$, and the fork $$A\leftarrow B\to C$$ all predict the same thing: $$A \perp\!\!\!\perp C \mid B$$. Data cannot distinguish them. The collider $$A \to B \leftarrow C$$ predicts something different: $$A \perp\!\!\!\perp C$$ without conditioning, and dependence once you condition on $$B$$. So data can reveal some structure, especially colliders, but not all of it. The rest must come from knowledge of the world, which is the lesson of the [priors versus diagrams](#priors-versus-diagrams) comparison.

<div id="fig-equivalent-diagrams">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/equivalent-diagrams.svg" class="img-fluid rounded z-depth-1" alt="Chain, reverse chain, and fork share one prediction; the collider makes a different one" caption="<strong>Figure 21.</strong> Three different diagrams, one set of predictions. Only the collider leaves a unique fingerprint in data." %}
</div>

### From d-separation to adjustment

The next question is: which variables must I adjust for to get $$P(Y\mid\mathrm{do}(X))$$? With d-separation, the answer is short.

- Paths that leave $$X$$ along its outgoing arrows (like $$X\to M\to Y$$) carry the causal effect. **Keep them open.**
- Paths that enter $$X$$ through an incoming arrow (like $$X\leftarrow A\to Y$$) are **back doors**. They carry spurious association. **Block them.**

So you want a set $$Z$$ that blocks every back-door path, contains no descendant of $$X$$ (that would block the causal path or open a collider), and nothing else. In the example diagram, $$Z=\{A\}$$ works. $$\{A,M\}$$ would block the effect itself. $$\{A,C\}$$ or $$\{A,D\}$$ would open the collider path. That is the back-door criterion, and it is d-separation with a purpose. The [next section](#confounding-and-the-back-door-criterion) develops it.

<!-- prettier-ignore-start -->

> ##### Can you answer this?
>
> In the practice diagram, you want the total causal effect of $$X$$ on $$Y$$. A colleague suggests adjusting for $$A$$, $$M$$, and $$D$$ "to be safe." Which paths does each choice open or block, and what should you adjust for instead?
{: .block-tip }

<!-- prettier-ignore-end -->

#### Answer: choosing an adjustment set with d-separation

**Step 1: sort the paths.** Path 1 ($$X\to M\to Y$$) is causal: keep it open. Path 2 ($$X\leftarrow A\to Y$$) is a back door: block it. Path 3 ($$X\to C\leftarrow Y$$) is non-causal but already blocked by the collider: leave it blocked.

**Step 2: check the colleague's set $$\{A, M, D\}$$.**

- $$A$$ blocks path 2. Good.
- $$M$$ blocks path 1. Bad: it removes the very effect you want to measure. You would get only the part of $$X$$'s effect that bypasses $$M$$, which here is zero.
- $$D$$ is a descendant of the collider $$C$$, so it reopens path 3. Bad: it adds a spurious association.

**Step 3: pick the right set.** $$Z = \{A\}$$. It blocks the only back door, leaves the causal path open, and leaves the collider closed:

$$
P(Y\mid\mathrm{do}(X)) = \sum_a P(Y\mid X, a)\,P(a).
$$

This is the same adjustment formula as in the [drug example](#seeing-versus-doing-a-worked-example), with $$A$$ in the role of severity.

**Rule to remember.** Adjusting is not "more is safer." Block back doors, keep causal paths open, and never condition on colliders, their descendants, or mediators of the effect you want.

## Confounding and the back-door criterion

> ##### Core idea
>
> A confounder is anything that makes $$P(Y\mid X)$$ differ from $$P(Y\mid \mathrm{do}(X))$$. Randomization removes confounding by cutting all arrows into the treatment. When you cannot randomize, the **back-door criterion** tells you exactly which variables to adjust for, using only the diagram.

A few points to keep:

- The old definitions of a confounder ("associated with both $$X$$ and $$Y$$") are wrong. Confounding is a causal concept, and it needs a diagram.
- **Why randomized trials work:** the coin flip is the only cause of treatment, so every back-door path is cut.
- **Back-door path:** any path from $$X$$ to $$Y$$ that starts with an arrow _into_ $$X$$.
- **Back-door criterion:** a set $$Z$$ is sufficient for adjustment if it blocks every back-door path and contains no descendant of $$X$$. Then

  $$
  P(y\mid \mathrm{do}(x)) = \sum_z P(y\mid x,z)\,P(z).
  $$

- **Do not adjust for everything.** Adjusting for a collider or a mediator can create bias. "Control for all covariates" is bad advice.

<div id="fig-rct-vs-observational">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/rct-vs-observational.svg" class="img-fluid rounded z-depth-1" alt="Left: Z causes X and Y, with X causing Y. Right: the arrow from Z into X is cut and a coin points into X" caption="<strong>Figure 22.</strong> Why randomization works. It replaces every arrow into $X$ with one arrow from a coin, which closes all back doors at once, including ones through variables you never measured." %}
</div>

<div id="fig-three-roles">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/three-roles.svg" class="img-fluid rounded z-depth-1" alt="Three small diagrams: a mediator on the causal path, a collider of X and Y, and a confounder that causes both" caption="<strong>Figure 23.</strong> The three roles a third variable can play. Only the confounder belongs in your adjustment set." %}
</div>

### Why randomized trials work, step by step

**The problem randomization solves.** The earliest recorded controlled experiment is in the Book of Daniel: Daniel and his friends ate vegetables for ten days, while the other boys ate the king's food, and the vegetable eaters looked healthier at the end. The flaw is easy to see. If Daniel and his friends were healthier to begin with, their glowing faces say nothing about the diet. Whenever _the same thing_ decides who gets treated and also affects the outcome, the comparison is confounded. The definition is short:

$$
\text{confounding} = \text{anything that makes } P(Y\mid X) \neq P(Y\mid\mathrm{do}(X)).
$$

**Fisher's field in three pictures.** A farmer wants to know the yield if _every_ plot got Fertilizer 1, that is, $$P(\text{yield}\mid\mathrm{do}(\text{fertilizer}=1))$$.

<div id="fig-fertilizer-models">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/fertilizer-models.svg" class="img-fluid rounded z-depth-1" alt="Three diagrams of drainage, weather, fertilizer, and yield: the farmer chooses, fertilizer is set to 1, and a card chooses" caption="<strong>Figure 24.</strong> Three models of a fertilizer trial. Model 1 is confounded: drainage and weather affect both the fertilizer choice and the yield. Model 2 is what we want to know about, but it is imaginary: you cannot give every plot both fertilizers. Model 3 is what a randomized trial builds. It has the same arrows as Model 2 except for the card, which affects only the fertilizer. So seeing in Model 3 equals doing in Model 2." %}
</div>

The punch line: **randomization is a way of simulating Model 2.** It disables all the old confounders and adds no new ones.

**The same thing with numbers.** Take 1,000 plots, half of them well drained. Well-drained plots yield 60 bushels, poorly drained ones 40. Fertilizer 1 adds 5 bushels anywhere. That 5 is the true effect.

| Who assigns    | Group        | Well-drained share |     Average yield      |     Estimated effect      |
| -------------- | ------------ | :----------------: | :--------------------: | :-----------------------: |
| Farmer chooses | Fertilizer 1 |   400/500 (80%)    | $$0.8(65)+0.2(45)=61$$ | $$61-44=$$ **17** (wrong) |
|                | Fertilizer 2 |   100/500 (20%)    | $$0.2(60)+0.8(40)=44$$ |                           |
| Card chooses   | Fertilizer 1 |   250/500 (50%)    | $$0.5(65)+0.5(45)=55$$ | $$55-50=$$ **5** (right)  |
|                | Fertilizer 2 |   250/500 (50%)    | $$0.5(60)+0.5(40)=50$$ |                           |

<div id="fig-fertilizer-bars">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/fertilizer-bars.svg" class="img-fluid rounded z-depth-1" alt="Left: share of well-drained plots by group when the farmer or a card chooses. Right: estimated effect of 17 versus 5 bushels" caption="<strong>Figure 25.</strong> Left: when the farmer chooses, the groups differ in drainage. When a card chooses, they match. Right: the farmer's comparison credits the fertilizer with 12 bushels that really come from drainage." %}
</div>

**Why this works, in four points.**

1. **It cuts every arrow into $$X$$.** The card is the only cause of treatment. Every back-door path starts with an arrow into $$X$$, so every back door is gone.
2. **It handles confounders you never thought of.** The card is blind to drainage, weather, soil bugs, and anything else, measured or not. Adjustment can handle only the confounders you measure; randomization handles all of them. This is its real power.
3. **It makes the groups exchangeable.** Exchangeable means the treated group would have done just as well as the control group had it been untreated, and the reverse. This is the property Greenland and Robins identified as "no confounding." Randomization guarantees it on average. Observational data never guarantee it, and you cannot check it from the data alone.
4. **It gives chance a known form.** Any imbalance left over is due to the random draw, which statistics knows how to measure. That is where Fisher's p-values and confidence intervals come from.

**What can still go wrong.** Randomization works only if the card affects the outcome _only through_ the treatment. Plants cannot read the card. People can: a patient who knows she got the real drug may feel better because of that knowledge alone. That adds an arrow Card $$\to$$ Outcome, which is why trials use placebos and blinding. Trials can also fail through dropout and non-compliance, and they are often too costly, too slow, unethical (you cannot assign people to smoke), or run on a population unlike the one you care about. That is why the rest of this section matters.

### Deconfounding without a randomized trial: a recipe

When you cannot randomize, you must recreate Model 2 with statistics instead of with a card. The back-door criterion tells you how.

1. **Draw the diagram.** Include every variable you believe affects both $$X$$ and $$Y$$, even ones you cannot measure (draw them dashed). This is the step where your knowledge enters.
2. **List the back-door paths.** These are all paths from $$X$$ to $$Y$$ that _start with an arrow into $$X$$_. Ignore paths that start with an arrow out of $$X$$: they are causal (or already blocked by a collider).
3. **Check each back-door path.** Is it already blocked by a collider? Then leave it alone. Is it open? Then you must block it by conditioning on a chain or fork node along it.
4. **Choose a set $$Z$$** that blocks every back-door path, contains **no descendant of $$X$$**, and does not reopen any path by conditioning on a collider. Prefer variables you have actually measured.
5. **Adjust for $$Z$$.** Use the adjustment formula $$P(y\mid\mathrm{do}(x)) = \sum_z P(y\mid x,z)P(z)$$ or one of its equivalents: stratification, regression with $$Z$$ as controls, matching, or inverse probability weighting.
6. **If no measured set works,** adjustment cannot identify the effect. Turn to a randomized trial, the front-door criterion, an instrumental variable, or a sensitivity analysis. Later posts cover these.

**The rules you use at step 3**, in the pipe language from [d-separation](#the-rule):

- Chain or fork: conditioning on the middle node _closes_ the pipe.
- Collider: conditioning on the middle node _opens_ the pipe.
- Descendants: conditioning on a descendant of a node partly does the same thing as conditioning on the node itself.
- One closed junction closes the whole path. So on a long path with many junctions you have many choices, and conditioning on nothing may already be enough.

### The deconfounding games

The recipe turns into a puzzle. **The goal of each game:** find a set of variables that blocks every back-door path from $$X$$ to $$Y$$ and contains no descendant of $$X$$. Try each one yourself before reading the solution. In the diagrams, red arrows mark back-door paths and a gray node marks a collider on one.

#### Game 1: the tempting descendant

<div id="fig-game1">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/game1.svg" class="img-fluid rounded z-depth-1" alt="X causes A, A causes Y and B" caption="<strong>Figure 26.</strong> Game 1." %}
</div>

- **Back-door paths:** none. No arrow points into $$X$$.
- **Adjust for:** nothing. The plain comparison already gives the causal effect.
- **The trap:** $$B$$. It looks like a confounder: it is associated with $$X$$ (through $$X\to A\to B$$) and with $$Y$$ (through $$B\leftarrow A\to Y$$), and it is not on the causal path. It passes the classical three-part definition of a confounder. But $$B$$ is a descendant of the mediator $$A$$, so adjusting for it partly blocks the causal path $$X\to A\to Y$$ and biases the effect toward zero.
- **A real example:** $$X$$ = smoking, $$Y$$ = miscarriage, $$A$$ = an abnormality caused by smoking, $$B$$ = history of previous miscarriages. Adjusting for past miscarriages feels natural, but it underestimates smoking's effect.

#### Game 2: the path that is already blocked

<div id="fig-game2">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/game2.svg" class="img-fluid rounded z-depth-1" alt="Seven-node diagram with a back-door path from X through A, collider B, D, and E to Y" caption="<strong>Figure 27.</strong> Game 2. The back-door path is in red; $B$ is a collider on it." %}
</div>

- **Causal path:** $$X\to E\to Y$$. Keep it open, so never adjust for $$E$$.
- **Back-door path:** one, $$X\leftarrow A\to B\leftarrow D\to E\to Y$$. Walk it: fork at $$A$$, _collider_ at $$B$$, fork at $$D$$, chain at $$E$$. The collider at $$B$$ blocks it already.
- **Adjust for:** nothing. Also valid: $$\{A\}$$, $$\{D\}$$, $$\{A,B\}$$, $$\{B,D\}$$, $$\{A,C\}$$, $$\{C,D\}$$.
- **The trap:** $$\{B\}$$ or $$\{C\}$$ alone. $$B$$ is the collider and $$C$$ is its descendant, so either one opens the path. If you do condition on one, close the path again with $$A$$ or $$D$$.
- **A real example:** $$X$$ = smoking now, $$A$$ = smoking in the first pregnancy, $$B$$ and $$E$$ = abnormalities caused by smoking, $$D$$ = other physiological causes, $$C$$ = prior miscarriage. "Adjust for all pre-treatment variables" says to adjust for $$C$$. That is wrong unless you also adjust for $$A$$ or $$D$$.
- **Lesson:** several different sets are correct. Two careful analysts can adjust for different things and both get the right answer.

#### Game 3: when you must adjust

<div id="fig-game3">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/game3.svg" class="img-fluid rounded z-depth-1" alt="B causes X, Y, and A; X causes A and Y" caption="<strong>Figure 28.</strong> Game 3. The open back door $X \leftarrow B \to Y$ is in red." %}
</div>

- **Back-door path:** one, $$X\leftarrow B\to Y$$, a fork, and it is _open_.
- **Adjust for:** $$\{B\}$$. It is the only way to close the path. If $$B$$ cannot be measured, adjustment cannot identify the effect, and you need a randomized trial or another strategy.
- **The trap:** using $$A$$ as a proxy for an unmeasured $$B$$. Because $$A$$ is a descendant of $$B$$, adjusting for it closes the back door only partly. Worse, $$A$$ is a collider ($$X\to A\leftarrow B$$), so adjusting for it opens a new path $$X\to A\leftarrow B\to Y$$. You trade some confounding bias for collider bias. $$A$$ is also a descendant of $$X$$, which the criterion forbids.

#### Game 4: M-bias

<div id="fig-game4">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/game4.svg" class="img-fluid rounded z-depth-1" alt="M-shaped diagram: A causes X and B, C causes B and Y, no arrow from X to Y" caption="<strong>Figure 29.</strong> Game 4, the M shape. There is no arrow from $X$ to $Y$." %}
</div>

- **Back-door path:** one, $$X\leftarrow A\to B\leftarrow C\to Y$$, the "M" shape. There is a collider at $$B$$, so it is blocked already. (There is no arrow $$X\to Y$$ here: the true effect is zero, and the unadjusted comparison correctly finds zero.)
- **Adjust for:** nothing. Also valid: $$\{A\}$$, $$\{C\}$$, $$\{A,B\}$$, $$\{B,C\}$$.
- **The trap:** $$\{B\}$$. It is associated with $$X$$ and with $$Y$$, and it comes before treatment, so traditional rules call it a confounder. Adjusting for it opens the M path and creates a spurious effect. $$B$$ becomes a confounder only when you control for it.
- **A real example:** $$X$$ = smoking, $$Y$$ = lung disease, $$B$$ = seat-belt use, $$A$$ = attitudes toward social norms, $$C$$ = attitudes toward health and safety. In a 2006 tobacco case, seat-belt use was one of the first variables proposed for control. Since $$A$$ and $$C$$ are attitudes you usually cannot measure, the safe choice is to leave $$B$$ out.

#### Game 5: M-bias with a twist

<div id="fig-game5">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/game5.svg" class="img-fluid rounded z-depth-1" alt="M-shaped diagram plus an arrow from B to X and from X to Y" caption="<strong>Figure 30.</strong> Game 5. The M shape from Game 4, plus an arrow $B \to X$ (blue) and an arrow $X \to Y$." %}
</div>

- **Back-door paths:** two.
  1. $$X\leftarrow A\to B\leftarrow C\to Y$$: collider at $$B$$, blocked.
  2. $$X\leftarrow B\leftarrow C\to Y$$ (the blue arrow, then red): chain at $$B$$, fork at $$C$$, _open_.
- **The puzzle:** path 2 runs _through_ $$B$$ as a chain, so conditioning on $$B$$ would close it. But on path 1, $$B$$ is a collider, so conditioning on $$B$$ opens path 1. Fixing one breaks the other.
- **Adjust for:** $$\{C\}$$ alone, the simplest choice. It closes path 2 and does not touch path 1. Also valid: $$\{A,B\}$$, $$\{B,C\}$$, $$\{A,C\}$$, $$\{A,B,C\}$$.
- **Not valid:** nothing (path 2 open), $$\{A\}$$ (path 2 still open), $$\{B\}$$ (closes path 2 but opens path 1).
- **A real example:** $$X$$ = smoking, $$Y$$ = adult asthma, $$B$$ = childhood asthma, $$A$$ = parental smoking, $$C$$ = an unmeasured predisposition to asthma. Since $$C$$ cannot be measured, the usable set is $$\{A,B\}$$.

#### All five games at a glance

| Game | Back-door paths     | Adjust for         | Trap           | Lesson                                                                   |
| :--: | ------------------- | ------------------ | -------------- | ------------------------------------------------------------------------ |
|  1   | none                | nothing            | $$B$$          | Never adjust for descendants of a mediator.                              |
|  2   | 1, blocked at $$B$$ | nothing            | $$B$$ or $$C$$ | Pre-treatment does not mean safe.                                        |
|  3   | 1, open             | $$B$$              | proxy $$A$$    | Sometimes adjustment is required, and impossible if $$B$$ is unmeasured. |
|  4   | 1, blocked at $$B$$ | nothing            | $$B$$          | M-bias: correlated with both is not a confounder.                        |
|  5   | 2, one open         | $$C$$ (or $$A,B$$) | $$B$$ alone    | One variable can block one path and open another.                        |

#### Your turn: a marketing game

You want the effect of seeing an ad ($$X$$) on purchase ($$Y$$). Ads are targeted by income ($$I$$) and season ($$S$$). Season also drives purchases. Past purchases ($$P$$) depend on income and on an unmeasured loyalty trait ($$L$$), which also affects purchase. The ad works by driving site visits ($$V$$).

<div id="fig-marketing-game">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/marketing-game.svg" class="img-fluid rounded z-depth-1" alt="Ad diagram: season and income point to the ad, the ad drives visits and purchase, past purchases depend on income and unmeasured loyalty" caption="<strong>Figure 31.</strong> The marketing game. Dashed: the unmeasured loyalty trait $L$. Gray: past purchases $P$, a collider." %}
</div>

<!-- prettier-ignore-start -->

> ##### Can you answer this?
>
> Which variables should you adjust for? A colleague wants to adjust for $$S$$, $$P$$, and $$V$$. What goes wrong?
{: .block-tip }

<!-- prettier-ignore-end -->

#### Answer: the marketing game

**Step 1: find the causal path.** It is $$X\to V\to Y$$. Keep it open, so do _not_ adjust for $$V$$. Adjusting for site visits would remove the very channel the ad works through.

**Step 2: list the back-door paths.** Two arrows point into $$X$$, from $$S$$ and from $$I$$.

1. $$X\leftarrow S\to Y$$: a fork, _open_. You must block it.
2. $$X\leftarrow I\to P\leftarrow L\to Y$$: fork at $$I$$, _collider_ at $$P$$, fork at $$L$$. Blocked already.

**Step 3: pick a set.** $$\{S\}$$ blocks path 1 and leaves path 2 blocked. $$\{S, I\}$$ is also fine. $$L$$ is unmeasured, so it cannot be used.

**Step 4: check the colleague's set $$\{S,P,V\}$$.**

- $$S$$ is correct: it closes path 1.
- $$P$$ is a collider on path 2, so adjusting for it opens $$X\leftarrow I\to P\leftarrow L\to Y$$. You can repair this by adding $$I$$, since $$L$$ is unmeasured.
- $$V$$ is a mediator, so adjusting for it blocks the ad's effect and pushes the estimate toward zero.

**Answer:** adjust for $$\{S\}$$ or $$\{S,I\}$$. If you insist on including past purchases, use $$\{S,I,P\}$$. Never include $$V$$.

**Why this matters for you.** "Control for past purchase behavior" is standard practice in marketing models. Whether it helps or hurts depends on the diagram, exactly as in Games 2 and 4.

<div id="fig-m-bias-check">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/m-bias-check.svg" class="img-fluid rounded z-depth-1" alt="X and Y connected by a direct arrow and by the path X, A, B, C, Y with B a collider" caption="<strong>Figure 32.</strong> The diagram for the next question. The only back-door path is $X\leftarrow A\to B\leftarrow C\to Y$. Trace it and look at $B$." %}
</div>

<!-- prettier-ignore-start -->

> ##### Can you answer this?
>
> In $$X \leftarrow A \to B \leftarrow C \to Y$$, must you adjust for $$B$$? What happens if you do?
{: .block-tip }

<!-- prettier-ignore-end -->

#### Answer: reading back-door paths

**Short answer.** No, you must not adjust for $$B$$. Without it, there is no confounding at all. Adjusting for $$B$$ alone creates bias.

**Step 1: list the back-door paths.** A back-door path starts with an arrow _into_ $$X$$. There is one: $$X \leftarrow A \to B \leftarrow C \to Y$$.

**Step 2: walk the path junction by junction.**

- At $$A$$: $$X \leftarrow A \to B$$ is a fork. It is open unless you condition on $$A$$.
- At $$B$$: $$A \to B \leftarrow C$$ is a **collider**. It is blocked unless you condition on $$B$$.
- At $$C$$: $$B \leftarrow C \to Y$$ is a fork. It is open unless you condition on $$C$$.

One blocked junction blocks the whole path. $$B$$ blocks it already, so the path carries no confounding. The simple comparison $$P(Y\mid X)$$ already equals $$P(Y\mid\mathrm{do}(X))$$.

**Step 3: see what adjusting for $$B$$ does.** Conditioning on a collider opens it. Now the path $$X \leftarrow A \to B \leftarrow C \to Y$$ is open end to end, and information leaks from $$X$$ to $$Y$$ that has nothing to do with $$X$$'s effect. Your estimate is biased.

**Step 4: repair it, if $$B$$ is already in your model.** Also adjust for $$A$$ or for $$C$$. That closes the fork at that node and blocks the path again. Valid adjustment sets here: $$\{\}$$, $$\{A\}$$, $$\{C\}$$, $$\{A,B\}$$, $$\{B,C\}$$, $$\{A,B,C\}$$. Invalid: $$\{B\}$$ alone.

**Why this matters for you.** $$B$$ looks like a confounder: it is correlated with both $$X$$ and $$Y$$. The old rule "adjust for anything associated with both" would add it and make things worse. Only the diagram shows the danger. This is the M-bias structure from Game 4.

**Rule to remember.** Check each path junction by junction. Forks and chains are blocked by conditioning; colliders are opened by it. A path is closed if any one junction is blocked.

## The smoking debate: causal answers without a trial

> ##### Core idea
>
> The fight over smoking and lung cancer shows what happens when science lacks a language for causation. Without randomized trials, researchers reached the right answer through sensitivity analysis and qualitative criteria, but slowly, and with plenty of room for the tobacco industry to stall.

A few points to keep:

- **Fisher's "constitutional hypothesis":** a gene might cause both smoking and cancer. This is a fork (confounder) argument.
- **Cornfield's inequality:** for a hidden confounder to explain away the effect, it would have to be at least as strongly associated with smoking as smoking is with cancer (roughly nine times). This was the first **sensitivity analysis**.
- **Hill's criteria** (strength, consistency, specificity, temporality, dose response, plausibility, coherence): useful but informal, and not a substitute for a causal model.
- **The birth weight paradox:** among low birth weight babies, those of smokers have _lower_ mortality. Conditioning on birth weight (a collider) opens a spurious path. Smoking is not protective.

<div id="fig-smoking-and-birth-weight">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/smoking-and-birth-weight.svg" class="img-fluid rounded z-depth-1" alt="Left: a gene causes smoking and lung cancer. Right: smoking and birth defects both cause low birth weight, and all three affect infant death" caption="<strong>Figure 33.</strong> Left: the confounder story the tobacco industry relied on. Right: the birth weight paradox. Low birth weight is a collider of smoking and serious defects. Among low weight babies, a smoker's baby is &quot;explained&quot; by smoking, so it is less likely to carry a deadlier defect." %}
</div>

<!-- prettier-ignore-start -->

> ##### Can you answer this?
>
> Why does conditioning on birth weight make smoking look protective?
{: .block-tip }

<!-- prettier-ignore-end -->

#### Answer: the birth weight paradox

**Short answer.** Low birth weight has two kinds of causes: smoking (fairly mild) and serious birth defects (often deadly). Low birth weight is their **collider**. Among low weight babies, a smoker's baby probably has the mild cause, and a non-smoker's baby probably has the deadly one. So smoking looks protective _inside_ that group, even though it harms babies overall.

**Step 1: ask why a baby is small.** A small baby of a smoking mother has an obvious explanation: smoking. A small baby of a non-smoking mother needs another explanation, and many of those explanations are serious defects.

**Step 2: put in illustrative numbers.** These are made up to show the logic, not taken from the studies. Suppose death rates are 2% for babies who are small because of smoking and 20% for babies who are small because of a defect.

| Low birth weight babies | Due to smoking | Due to defect |            Death rate            |
| ----------------------- | :------------: | :-----------: | :------------------------------: |
| Smoking mothers         |      80%       |      20%      | $$0.8(2\%) + 0.2(20\%) = 5.6\%$$ |
| Non-smoking mothers     |       0%       |     100%      |             $$20\%$$             |

Inside the low weight group, smokers' babies die less often. That says nothing good about smoking. It only says that their small size has a milder explanation.

**Step 3: see why this is collider bias.** Smoking $$\to$$ Low weight $$\leftarrow$$ Defect. In the population, smoking and defects are unrelated. Once you look only at low weight babies, they become negatively related: knowing the mother smoked "explains away" the low weight and lowers the chance of a defect. It is the [celebrity example](#answer-collider-bias) again.

**Step 4: get the right answer.** Do not condition on birth weight. Compare all babies of smokers with all babies of non-smokers. Smokers' babies have higher mortality overall.

**Rule to remember.** Never condition on something that the treatment causes. Birth weight comes _after_ smoking, so stratifying on it can reverse the truth.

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
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/monty-collider.svg" class="img-fluid rounded z-depth-1" alt="Your door and the car location both point to the door the host opens" caption="<strong>Figure 34.</strong> Monty Hall as a collider. Your pick and the car are independent. The host must avoid both, so once you see his door, your pick and the car's location become linked. Switching wins $2/3$ of the time." %}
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
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/monty-posterior.svg" class="img-fluid rounded z-depth-1" alt="Bar chart: before Monty opens a door, each door has one third; after, Door 1 has one third, Door 2 two thirds, Door 3 zero" caption="<strong>Figure 35.</strong> The $1/3$ that Door 3 had does not split evenly. All of it moves to Door 2." %}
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
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/monty-simulation.svg" class="img-fluid rounded z-depth-1" alt="Simulated win rates: with a knowing host, stay 0.33 and switch 0.67; with a random host, about 0.5 each" caption="<strong>Figure 36.</strong> A computer simulation of both shows, 30,000 games each. (For the random host, games where Monty revealed the car were thrown out, since they do not match what we saw.) The mathematician Paul Erd&#337;s refused to believe the $2/3$ answer until he saw a simulation like this." %}
</div>

#### Step 4: the causal explanation

Now draw how each game works.

<div id="fig-monty-two-shows">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/monty-two-shows.svg" class="img-fluid rounded z-depth-1" alt="Knowing host: your door and the car both point to the opened door. Random host: only your door points to it" caption="<strong>Figure 37.</strong> With a knowing host, the opened door depends on your pick <em>and</em> on the car, so it is a collider. With a random host, the arrow from the car is gone." %}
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
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/berkson-hospital.svg" class="img-fluid rounded z-depth-1" alt="Disease 1 and Disease 2 both point to hospitalized" caption="<strong>Figure 38.</strong> Each disease raises the chance of being admitted, so hospitalization is a collider. Studying only hospital patients is conditioning on it." %}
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
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/berkson-sackett.svg" class="img-fluid rounded z-depth-1" alt="Bar chart of bone disease rates: about 7 percent in the population with or without respiratory disease; 25 versus 7.6 percent among hospital patients" caption="<strong>Figure 39.</strong> Sackett's numbers. In the population, respiratory disease tells you nothing about bone disease. Among hospital patients, it more than triples the rate." %}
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
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/two-coins.svg" class="img-fluid rounded z-depth-1" alt="Coin 1 and Coin 2 both point to written down" caption="<strong>Figure 40.</strong> Whether a toss gets written down depends on both coins, so it is a collider. Keeping only the written-down rows conditions on it." %}
</div>

**Why this matters: Reichenbach's mistake.** The philosopher Hans Reichenbach claimed "no correlation without causation": if $$X$$ and $$Y$$ are correlated, either one causes the other or something causes both. The coins break this rule. Neither coin affects the other, and nothing causes both, yet they are correlated in your list. Reichenbach missed the third source of correlation: **how the data were selected**.

<div id="fig-three-correlations">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/three-correlations.svg" class="img-fluid rounded z-depth-1" alt="Three diagrams: X causes Y; Z causes both; X and Y both cause a selection node S" caption="<strong>Figure 41.</strong> Three ways two variables can end up correlated in your data. Our brains look for the first two. The third is common and easy to miss." %}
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
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/simpson-bars.svg" class="img-fluid rounded z-depth-1" alt="Heart attack rates: drug is worse for women and for men but better for everyone combined" caption="<strong>Figure 42.</strong> The drug group does worse among women and worse among men, yet better overall. Bad for women, bad for men, good for people: &quot;BBG.&quot;" %}
</div>

#### Part 1: the arithmetic (Simpson's reversal)

Two things need to be kept apart. The **reversal** is just arithmetic, and it is not really a paradox. The **paradox** is the feeling that a drug cannot be bad for everyone yet good for the population.

**Why the numbers can reverse.** An overall rate is a _weighted average_ of the subgroup rates, and the two groups have very different weights:

- The drug group is $$2/3$$ women (low risk): $$\tfrac{40}{60}(7.5\%) + \tfrac{20}{60}(40\%) \approx 18\%$$.
- The control group is $$2/3$$ men (high risk): $$\tfrac{20}{60}(5\%) + \tfrac{40}{60}(30\%) \approx 22\%$$.

The drug group looks better overall only because it is full of women, who rarely have heart attacks anyway.

<div id="fig-simpson-lines">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/simpson-lines.svg" class="img-fluid rounded z-depth-1" alt="Two lines of heart attack rate against share of men; the drug line is always above the no-drug line, but the actual groups sit at different mixes" caption="<strong>Figure 43.</strong> Simpson's paradox in one picture. Each line shows a group's rate as its mix of men changes. The blue line is above the gray one everywhere, so at any fixed mix the drug is worse. The dots show the actual groups: the drug group sits far left (mostly women), the control group far right (mostly men). Comparing two points at different mixes is what flips the answer." %}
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
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/simpson-two-stories.svg" class="img-fluid rounded z-depth-1" alt="Left: gender causes the drug choice and heart attacks. Right: the drug lowers blood pressure, which affects heart attacks" caption="<strong>Figure 44.</strong> The only difference between the stories is the direction of one arrow: into the drug, or out of it." %}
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
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/exercise-scatter.svg" class="img-fluid rounded z-depth-1" alt="Left: five age groups, each sloping down. Right: the same points pooled, with one line sloping up" caption="<strong>Figure 45.</strong> Same points in both panels (simulated data). Within every age group, more exercise goes with lower cholesterol. Pooled together, more exercise goes with <em>higher</em> cholesterol, because older people both exercise more and have higher cholesterol." %}
</div>

<div id="fig-exercise-dag">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/exercise-dag.svg" class="img-fluid rounded z-depth-1" alt="Age causes exercise and cholesterol; exercise causes cholesterol" caption="<strong>Figure 46.</strong> Age causes exercise (not the reverse) and affects cholesterol. It is a confounder, so split by age. Panel (a) of Figure 45 is the right picture: exercise lowers cholesterol at every age." %}
</div>

**How to read the picture.** Each colored cloud is one age group. Moving right inside a cloud (more exercise, same age) goes down. Moving from cloud to cloud (older people) goes up and to the right. The pooled line follows the clouds, not the slope inside them. It mixes "the effect of exercise" with "the effect of being older."

**What to conclude.** Split by age: exercise is beneficial at every age. The reasoning has three steps.

1. _Look at who exercises._ In the data, older people exercise more. That is why the pooled cloud slopes up: moving right also means moving to older groups.
2. _Ask which way the arrow points._ Age plausibly causes exercise habits; exercising cannot make you older. Age also plausibly affects cholesterol. So the diagram is $$\text{Exercise}\leftarrow\text{Age}\to\text{Cholesterol}$$, plus the effect we want, $$\text{Exercise}\to\text{Cholesterol}$$.
3. _Apply the rule._ Age sits on an open back-door path, so it is a confounder. Condition on it: compare people of the same age, which is panel (a).

Note the wording: age _may be_ a confounder. The conclusion depends on the causal story being right, not on the scatter plot. If the grouping variable were something exercise _causes_ (fitness level, say), it would be a mediator, and you would pool instead, as with blood pressure and Drug $$B$$.

**From direction to a single number.** Splitting tells you the direction. To get one overall effect for the population, take the slope inside each age group and average the slopes using the population's age mix (the [adjustment formula](#confounding-and-the-back-door-criterion)). In the simulated data behind Figure 45:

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
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/lord-scatter.svg" class="img-fluid rounded z-depth-1" alt="Final weight against initial weight for girls and boys: pooled, both centered on the diagonal; sliced at one starting weight, boys end heavier" caption="<strong>Figure 47.</strong> Lord's setup (simulated data). Left: each cloud is centered on the dashed line, so on average nobody gained weight. Right: slice at any starting weight $W_0$ and boys end up heavier than girls. Same points, two opposite readings." %}
</div>

**Two statisticians, opposite conclusions.**

- **Statistician 1 pools** (panel a). The girls' average weight is the same in June as in September, and so is the boys'. Average gain is zero for both. _Conclusion: no difference between girls and boys._
- **Statistician 2 splits by initial weight** (panel b). Take students who all started at the same weight $$W_0$$. The boys among them end the year heavier than the girls. _Conclusion: boys gain more, once you allow for starting weight._

Lord said both were "visibly correct" and concluded that the question cannot be answered from data. It can, once you draw the diagram.

**Why both pictures can be true.** Within each cloud, final weight goes up with initial weight, but with a slope below 1 ([regression to the mean](#answer-regression-to-the-mean)). A boy who starts at $$W_0$$ is light _for a boy_, so he drifts up toward the boys' average. A girl who starts at $$W_0$$ is heavy _for a girl_, so she drifts down toward the girls' average. That is all panel (b) shows. It is not a diet effect.

<div id="fig-lord-two-versions">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/lord-two-versions.svg" class="img-fluid rounded z-depth-1" alt="Left: sex causes initial and final weight. Right: initial weight decides the dining hall, which affects final weight" caption="<strong>Figure 48.</strong> The same variables, with one arrow reversed (red). On the left the arrow runs from the treatment into $W_I$. On the right it runs from $W_I$ into the treatment." %}
</div>

**Verdict on Lord's version: pool. Statistician 1 is right.** The "treatment" is sex. Sex causes initial weight (boys start heavier), so $$W_I$$ sits on the path $$S\to W_I\to W_F$$. It is a mediator, not a confounder. There is no back door from $$S$$ to $$Y$$, so nothing needs adjusting, and the pooled answer, no difference in gain, is the causal answer. Statistician 2 is adjusting "out of habit." At best his number is a _direct effect_ of sex, which is probably not what he meant. His argument, "isn't the overall gain just the average of the gains at each starting weight?", fails because the treatment itself changes how many students are in each weight slice.

**Now flip one arrow: the dining-hall version.** Lord never mentioned a comparison diet, so his question about "the effect of the diet" was not even well posed. Wainer and Brown (2006) fixed this. Now the two clouds are two dining halls serving different diets, and heavier students tend to eat in hall B.

<div id="fig-lord-halls">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/lord-halls.svg" class="img-fluid rounded z-depth-1" alt="The same scatter as Figure 47, relabeled as hall A and hall B" caption="<strong>Figure 49.</strong> The dining-hall version: exactly the same picture, but the clouds are now two dining halls with different diets." %}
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
5. Not sure? Run the [back-door recipe](#deconfounding-without-a-randomized-trial-a-recipe) on the full diagram.

**A shortcut that usually works, but not always.** "Split on variables measured before treatment, pool on variables measured after." This handles Drug $$D$$ (gender comes first) and Drug $$B$$ (blood pressure comes after). But it fails for M-bias ([Game 4](#game-4-m-bias)): there $$B$$ comes before treatment and you still must not split on it. Consult the causal structure, not the timeline.

**What "split" really means.** Splitting is not just "look at the subgroup tables." To get the effect for the whole population, average the subgroup effects using the population's mix. That is the adjustment formula:

$$
P(Y\mid\mathrm{do}(X)) = \sum_z P(Y\mid X,z)\,P(z).
$$

For Drug $$D$$ that gave 23.75% vs. 17.5%.

#### This is the three junctions again

The pool-or-split rule _is_ the [three junctions](#the-three-junctions), used with a goal in mind: _keep the causal flow from $$X$$ to $$Y$$ and block every other flow._

| Junction                        | Role of $$Z$$                                      | Examples in this post                                                                                            | Split or pool?                                            |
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

1. Seeing conditions on a group that chose itself; doing removes the choice.
2. To answer "what if I make $$X$$ happen," delete the arrows into $$X$$ and reason only forward.
3. When you select on an extreme value, expect the next measurement to move toward the average.
4. Data correct beliefs about numbers, not about arrows.
5. Before using a conditional probability, ask which way it points.
6. Two independent causes of the same effect become dependent once you look only at cases where the effect happened.
7. Block back doors, keep causal paths open, and never condition on colliders, their descendants, or mediators.
8. Randomization closes every back door at once, including the ones you cannot measure.
9. A variable correlated with both treatment and outcome is not automatically a confounder; only the diagram can tell.
10. Never condition on something the treatment causes.
11. Before trusting a pattern, ask how the cases got into your data.
12. Split by a variable if doing so closes an open back-door path. Otherwise, pool.
