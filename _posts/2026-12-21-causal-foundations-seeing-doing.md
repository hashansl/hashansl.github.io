---
layout: post
title: "Causal Foundations 1: Seeing, Doing, and Why Data Need a Model"
date: 2026-12-21 12:00:00 +0530
description: "Why data alone cannot answer causal questions: seeing versus doing, three rungs of causal questions, regression to the mean, and Bayesian updating."
tags: causal-inference statistics
categories: research-notes
featured: false
giscus_comments: false
related_posts: true
toc:
  sidebar: left
---

_This is part 1 of my **Causal Foundations** series: the ideas I want in hand before working through applied causal inference methods such as matching, difference-in-differences, instrumental variables, regression discontinuity, and synthetic control._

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

> ##### How to adjust for a variable
>
> The calculation you just saw for "doing" has a name: _adjusting for severity_. It takes two steps.
>
> 1. **Compare within groups.** Split the patients by severity. Compare drug with no drug among mild patients only, then among severe patients only. Inside each group everyone has the same severity, so severity cannot explain any difference you see. Here the drug adds 10 points in both groups.
> 2. **Recombine with one set of weights.** Average the group results using the population's mix of severity, and use that same mix for both arms. Half the patients are mild and half severe, so each group gets weight $$0.5$$. That gives 70% with the drug and 60% without.
>
> **Why it works.** In the raw comparison, the drug group was full of severe patients, so severity made the drug look harmful. Step 1 takes that disadvantage away, because each comparison is between people who are alike in severity. Step 2 then puts both arms on the same footing, as if a coin had decided who got the drug. Severity stays in the calculation, but only as a sorting key and a weight. Its influence on _who got treated_ no longer leaks into the answer.
>
> **Same idea, many names.** These all mean the same thing: _adjust for_ $$Z$$, _control for_ $$Z$$, _condition on_ $$Z$$, _stratify by_ $$Z$$, _split by_ $$Z$$, and _hold $$Z$$ fixed_. "Condition on" is the probability word: $$P(Y\mid X, Z)$$ looks at $$Y$$ only among cases with a given value of $$Z$$.
>
> **Two warnings before you use it.**
>
> - _Adjust only for the right variables._ Adjusting for a confounder removes bias. Adjusting for a mediator removes part of the real effect, and adjusting for a collider creates a fake one. [Part 3]({% post_url 2026-12-22-causal-foundations-back-door %}) shows how to choose.
> - _You need data on the variable._ You cannot sort people by something you never measured. [Part 5]({% post_url 2026-12-23-causal-foundations-beyond-adjustment %}) covers what to do then.
>
> **More variables and regression.** With many variables, splitting by hand becomes impossible. Regression does the same adjustment automatically, as [Part 5]({% post_url 2026-12-23-causal-foundations-beyond-adjustment %}#the-back-door-adjustment-step-by-step) shows.

The doing formula is the **adjustment formula**: average the within-group effect over the population's mix of groups,

$$
P(R \mid \mathrm{do}(D)) = \sum_s P(R \mid D, s)\,P(s).
$$

This formula returns in [Part 3]({% post_url 2026-12-22-causal-foundations-back-door %}) as the back-door adjustment. A randomized experiment gets the doing answer automatically, because a coin, not severity, decides who is treated. (The [geo RCT post]({% post_url 2026-12-10-geo-rct %}) is one example of that idea at work.)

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

Bayesian statistics and causal inference share one thing: both admit that the analyst brings knowledge from outside the data. This subsection shows what Bayesian analysis actually does, step by step, so that the comparison at its end makes sense. [Part 2]({% post_url 2026-12-21-causal-foundations-d-separation %}) builds directly on it.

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

So Bayesian analysis and causal analysis both admit outside knowledge. The difference is the _kind_ of knowledge. A prior about $$\theta$$ can be corrected by enough data. An assumption about arrows cannot, because data describe associations and the same associations fit many diagrams. That is why causal inference needs a new language, which [Part 2]({% post_url 2026-12-21-causal-foundations-d-separation %}) begins to build.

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

## Rules to remember

1. Seeing conditions on a group that chose itself; doing removes the choice.
2. To answer "what if I make $$X$$ happen," delete the arrows into $$X$$ and reason only forward.
3. When you select on an extreme value, expect the next measurement to move toward the average.
4. Data correct beliefs about numbers, not about arrows.

---

**Next:** [Part 2: Bayes' Rule, Junctions, and d-Separation]({% post_url 2026-12-21-causal-foundations-d-separation %})
