---
layout: post
title: "Causal Foundations 5: Front Doors, Do-Calculus, and Counterfactuals"
date: 2026-12-23 12:00:00 +0530
description: "Back-door adjustment by hand and by regression, the front-door criterion, the do-calculus, instrumental variables, and individual counterfactuals."
tags: causal-inference statistics
categories: research-notes
featured: false
giscus_comments: false
related_posts: true
toc:
  sidebar: left
---

_This is part 5 of my **Causal Foundations** series: the ideas I want in hand before working through applied causal inference methods such as matching, difference-in-differences, instrumental variables, regression discontinuity, and synthetic control. [Part 4]({% post_url 2026-12-22-causal-foundations-paradoxes %}) covered the classic paradoxes; this part covers adjustment in practice, the front door, the do-calculus, instruments, and counterfactuals._

These are my study notes, written in my own words with worked examples. All figures are original, and the numbers in the worked examples are computed for these notes.

## Beyond adjustment

> ##### Core idea
>
> Back-door adjustment is not the only way to identify a causal effect. The **do-calculus** is a complete set of three rules: if an effect can be identified from a diagram, the do-calculus will find the formula. The front-door criterion and instrumental variables are two practical results.

A few points to keep:

- **Front-door criterion:** if $$X\to M\to Y$$ and the confounder between $$X$$ and $$Y$$ does not affect $$M$$, you can identify the effect of $$X$$ on $$Y$$ through the mediator, even with an unmeasured confounder.
- **Do-calculus, three rules:** when you may (1) ignore an observation, (2) swap an action for an observation, and (3) ignore an action. You need the idea, not the proofs.
- **Completeness:** if the do-calculus cannot remove the do-operator, no method can. The effect is not identifiable without more assumptions or data.
- **Instrumental variables:** a variable $$Z$$ that affects $$X$$, affects $$Y$$ only through $$X$$, and shares no confounders with $$Y$$. It lets you estimate effects despite unmeasured confounding.

### The back-door adjustment, step by step

This is the simplest route to a causal effect. It connects [Part 3]({% post_url 2026-12-22-causal-foundations-back-door %}) (which variables?) to actual computation (how?).

**Two sides of one coin.**

- The **back-door criterion** says _which_ variables $$Z$$ you may use to deconfound. It is a check on the diagram. No data are needed.
- The **adjustment formula** actually _does_ the deconfounding. It is a calculation on the data.

<div id="fig-adjustment-flow">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/adjustment-flow.svg" class="img-fluid rounded z-depth-1" alt="Causal diagram to back-door criterion to set Z to adjustment formula to causal effect, with data feeding the formula" caption="<strong>Figure 1.</strong> The criterion works on the picture and picks $Z$. The formula works on the data and produces the number." %}
</div>

#### The formula, by hand

$$
P(Y\mid\mathrm{do}(X=x)) \;=\; \sum_z \underbrace{P(Y\mid X=x,\,Z=z)}_{\text{effect inside stratum } z}\;\times\;\underbrace{P(Z=z)}_{\text{share of stratum } z \text{ in the population}}
$$

It takes three steps:

1. **Split** the data into strata (groups) by the deconfounder $$Z$$.
2. **Within each stratum,** compute the outcome rate for treated and for untreated. The back-door criterion guarantees that, inside a stratum, the observed difference _is_ the causal effect, because no back door is left open there.
3. **Average across strata,** weighting each by how common it is in the _whole population_, $$P(z)$$.

**Drug $$D$$ from [Part 4]({% post_url 2026-12-22-causal-foundations-paradoxes %}#simpsons-paradox), worked through.** $$Z$$ = gender, half the population each.

|              | Weight $$P(z)$$ |          Rate with drug           |       Rate without drug        |
| ------------ | :-------------: | :-------------------------------: | :----------------------------: |
| Women        |       0.5       |               7.5%                |               5%               |
| Men          |       0.5       |                40%                |              30%               |
| **Adjusted** |                 | $$0.5(7.5)+0.5(40) =$$ **23.75%** | $$0.5(5)+0.5(30) =$$ **17.5%** |

**The one detail that matters: which weights?** The naive comparison also averages the same stratum rates, but with the wrong weights. It uses each _group's own_ mix, $$P(z\mid x)$$: the drug group is $$2/3$$ women, the control group $$2/3$$ men. That is how it got 18% vs. 22%. The adjustment formula uses the _same_ mix, $$P(z)$$, for both arms. That puts treated and untreated on an equal footing, as if a coin had assigned the drug. If the population were $$2/3$$ men instead, you would weight by $$2/3$$ and $$1/3$$.

#### The problem: the curse of dimensionality

The by-hand method works when $$Z$$ has a few categories. Real problems break it in two ways.

- **Numerical variables** (age, income, birth weight) have endless values. You can cut them into bins, but where to cut is arbitrary.
- **Several deconfounders** multiply. With 5 bins per variable, the number of strata is $$5^{p}$$ for $$p$$ variables.

| Number of deconfounders (5 bins each)          |   1   |  2  |  3  |   5   |    10     |
| ---------------------------------------------- | :---: | :-: | :-: | :---: | :-------: |
| Number of strata                               |   5   | 25  | 125 | 3,125 | 9,765,625 |
| Average people per stratum, with 10,000 people | 2,000 | 400 | 80  |  3.2  |   0.001   |

Strata blow up exponentially, and soon most of them are empty. An empty stratum, or one with only treated or only untreated people, cannot tell you $$P(Y\mid x, z)$$ for both arms. The formula has holes. This is the **curse of dimensionality**.

<div id="fig-strata-grid">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/strata-grid.svg" class="img-fluid rounded z-depth-1" alt="A five by five grid of strata with counts of treated and untreated people; seven cells have nobody in one arm" caption="<strong>Figure 2.</strong> A simulated study of 200 people with just two confounders, 5 levels each. Each cell shows <em>treated / untreated</em>. Treatment is more likely when $Z_1$ and $Z_2$ are high. The 7 red cells have nobody in one arm, so there is no comparison to make there. With five confounders there would be 3,125 cells for the same 200 people." %}
</div>

#### The fix: fill the holes with a smooth function

Statisticians handle the curse by **extrapolation**: fit a smooth function to the data and use it to fill in the empty strata. By far the most common smooth function is a straight line, that is, linear regression.

**Regression does the adjustment for you.** With one confounder $$Z$$, fit a plane instead of a line:

$$
Y = aX + bZ + c .
$$

The coefficient $$a$$ is the **partial regression coefficient**, written $$r_{YX\cdot Z}$$. It is the trend of $$Y$$ on $$X$$ _already adjusted for_ $$Z$$. You do not need to regress $$Y$$ on $$X$$ separately inside each level of $$Z$$ and then average; the fit does that averaging for you. If $$Z$$ satisfies the back-door criterion, then $$a$$ is the average causal effect of $$X$$ on $$Y$$. The same holds with many variables in $$Z$$.

**The [exercise data]({% post_url 2026-12-22-causal-foundations-paradoxes %}#simpsons-paradox-in-pictures) from Part 4, by regression.**

| Model       | Fitted equation                                                           | Coefficient on exercise |
| ----------- | ------------------------------------------------------------------------- | ----------------------- |
| Without age | Cholesterol $$= 9.07\cdot\text{Exercise} + 142.6$$                        | $$+9.1$$ (confounded)   |
| With age    | Cholesterol $$= -7.15\cdot\text{Exercise} + 3.64\cdot\text{Age} + 104.3$$ | **$$-7.1$$** (adjusted) |

Adding age to the regression gives about $$-7$$, the same answer we got in Part 4 by splitting into age groups and averaging the within-group slopes. One regression did all of that at once.

**But a regression coefficient is not causal by itself.** Adjusted coefficients carry no causal information on their own. $$r_{YX\cdot Z}$$ is the causal effect, and $$r_{YX}$$ is not, _only because_ the diagram shows that $$Z$$ is a confounder. Two conditions are needed:

1. the diagram is a plausible picture of reality, and
2. the variables in $$Z$$ satisfy the back-door criterion.

Put a mediator or a collider into the regression and the coefficient on $$X$$ is just as precise, and just as wrong. The software cannot tell the difference. That is the whole lesson of the [deconfounding games]({% post_url 2026-12-22-causal-foundations-back-door %}#the-deconfounding-games).

**And regression assumes straight lines.** A linear model cannot capture an effect of $$X$$ that depends on the level of $$Z$$ (an interaction), for example a drug that works for men but not for women. The back-door formula itself has no such limit: it works even when you have no idea what functions sit behind the arrows. In that **nonparametric** case you must do the adjustment explicitly, either by applying the formula to the data directly (if strata are well filled) or to a smoothed, extrapolated version of the data.

#### The toolbox at a glance

| Method                                                           | How it adjusts                                                                    | When to use                                                     |
| ---------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| Stratification                                                   | The formula by hand: split, compare, reweight by $$P(z)$$                         | Few, discrete deconfounders and plenty of data                  |
| Linear regression                                                | The partial coefficient on $$X$$ does the reweighting implicitly                  | Many variables, a roughly linear effect, no strong interactions |
| Flexible models (regression with interactions, machine learning) | Predict $$Y$$ for every unit under $$X=1$$ and under $$X=0$$, then average        | Nonlinear effects, effects that differ across $$Z$$             |
| Matching, propensity scores, weighting                           | Compare treated and untreated units with similar $$Z$$, or reweight them to match | Many deconfounders                                              |

Every method in this table is a way to compute the same back-door formula when strata are too many or too thin. None of them chooses $$Z$$. That job always belongs to the back-door criterion.

#### When to use back-door adjustment

Back-door adjustment is the method to use when you are confident you have _data on a sufficient set of deconfounders_ to block every back-door path between the treatment and the outcome. That is also where the method stops: adjustment _does not work at all_ if there is a back-door path you cannot block because you do not have the data for it. That gap is why the front door, instruments, and the do-calculus exist.

<!-- prettier-ignore-start -->

> ##### Checklist: use back-door adjustment when all four hold
>
> 1. **A credible diagram.** You can say, from knowledge of the setting, what causes the treatment and the outcome. The coefficient is causal only if the diagram is a plausible picture of reality.
> 2. **A measured set $$Z$$ that passes the back-door criterion.** It blocks every back-door path and contains no descendant of $$X$$: no mediators, no colliders, no descendants of colliders.
> 3. **Overlap.** Inside each level of $$Z$$ there are both treated and untreated units, so there is something to compare. Empty strata cannot provide any estimates; see the red cells in [Figure 2](#fig-strata-grid).
> 4. **An average-effect question.** You want to know "what happens on average if we do $$X$$," a rung 2 question. Rung 3 questions such as "did it work for this person?" need the [counterfactual tools](#counterfactuals) below.
{: .block-tip }

<!-- prettier-ignore-end -->

**When not to use it, and what to do instead.**

| Situation                                       | Why adjustment fails                                                                          | Go to                                                                             |
| ----------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| A confounder on an open back door is unmeasured | No adjustment can close a path through a variable you do not have (Game 3 with $$B$$ missing) | A randomized trial; the front door or an instrument (below); sensitivity analysis |
| The only candidates are mediators or colliders  | Adjusting cuts the effect or opens a fake path (Games 1 and 4, Lord's paradox)                | Adjust for nothing, or find a valid set                                           |
| No overlap in some strata                       | The data hold no comparison there; any model just extrapolates                                | Narrow the question to the strata with overlap, or collect more data              |

**Two more notes.**

- **After a randomized trial,** randomization has already closed every back door, so adjustment is not needed for an unbiased answer. Adjusting for pre-treatment variables can still make the estimate more precise.
- **Designs for unmeasured confounding.** Difference-in-differences and synthetic control use repeated measurements over time instead of a measured $$Z$$, at the price of their own assumptions (parallel trends, a good donor pool).

<!-- prettier-ignore-start -->

> ##### Can you answer this?
>
> Your marketing team wants the effect of an email campaign on purchase. You have 20,000 customers and 8 deconfounders (that pass the back-door criterion), each with 4 levels. Can you just stratify? What would you do instead, and what does the regression coefficient on "received email" mean?
{: .block-tip }

<!-- prettier-ignore-end -->

#### Answer: too many strata

**Step 1: count the strata.** There are $$4^{8} = 65{,}536$$ strata for 20,000 customers. Most strata are empty, and almost none have both emailed and non-emailed customers. Direct stratification fails.

**Step 2: extrapolate.** Fit a model that borrows strength across strata. The simplest is a regression of purchase on "received email" plus the 8 deconfounders. If the effect may differ across customers, use a model with interactions, or matching or weighting on the deconfounders.

**Step 3: interpret the coefficient.** The coefficient on "received email" estimates the average causal effect _only because_ the 8 variables block every back-door path and none is a mediator or collider. If you added "opened the email" or "visited the site," both caused by the email, the coefficient would no longer be the effect, however good the fit.

**Rule to remember.** The criterion picks the variables; the formula (or a regression standing in for it) does the arithmetic. More variables make the arithmetic harder, not the answer more causal.

### The front-door adjustment, step by step

**The problem it solves.** Back-door adjustment needs data on the confounder. What if the confounder is unmeasured, or you do not even know what it is? Fisher's "smoking gene" is the classic case: nobody knew whether it existed, so nobody could measure it, and the back door $$\text{Smoking}\leftarrow\text{Gene}\to\text{Cancer}$$ could not be blocked. The answer: if you cannot go in the back door, **go in the front door**.

<div id="fig-front-door">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/front-door.svg" class="img-fluid rounded z-depth-1" alt="Smoking causes tar, which causes cancer; an unmeasured gene affects smoking and cancer but not tar" caption="<strong>Figure 3.</strong> The front-door setup. Dashed = unmeasured. The red dotted lines mark two arrows that are assumed <em>absent</em>. Those two missing arrows are what make the front door work." %}
</div>

#### The two assumptions

1. **The mediator is shielded.** The gene does not affect tar. Tar comes only from the physical action of smoke (plus random factors unrelated to the gene).
2. **The mediator carries the whole effect.** Smoking causes cancer only through tar. There is no direct arrow and no other pathway.

You need data on $$X$$, $$M$$, and $$Y$$. You need _no_ data on $$U$$.

#### Key definitions: front door and shielding

> ##### Definitions
>
> **Adjustment.** To _adjust for_ a variable is to use it inside a calculation so that its influence drops out of the answer. In practice you split the data by that variable, compute the result within each group, and then recombine the groups with chosen weights. The goal is always the same: turn observed probabilities (seeing) into the answer to a do-question (doing).
>
> **Back-door adjustment.** This kind of adjustment uses a variable that sits _off_ the causal path, on a back door. You adjust for the confounder $$Z$$ itself: $$P(y\mid\mathrm{do}(x))=\sum_z P(y\mid x,z)P(z)$$. It needs data on $$Z$$.
>
> **Front-door path.** Every causal path from $$X$$ to $$Y$$ that runs through the mediator is a front-door path: $$X\to M\to Y$$, or Smoking $$\to$$ Tar $$\to$$ Cancer. A back door enters $$X$$ through an arrow pointing in. A front door leaves $$X$$ through an arrow pointing out.
>
> **Front-door adjustment.** This is the process of writing $$P(Y\mid\mathrm{do}(X))$$ using only do-free probabilities, by working along the front-door path. Two variables get adjusted, and both sit _on_ the causal path:
>
> - $$X$$ is adjusted for when you estimate the effect of $$M$$ on $$Y$$ (Link 2 below). Conditioning on smoking blocks the gene's back door there.
> - $$M$$ is adjusted for when you combine the links: you split by tar state and add up the tar and no-tar scenarios (Link 3 below).
>
> The confounder never appears. That is the point.
>
> **Shielded mediator.** A mediator is shielded when the confounder cannot reach it. In the diagram, no arrow runs from the confounder $$C$$ to $$M$$. The mediator may still change for random reasons, as long as those reasons have nothing to do with $$C$$. In the job study below, a bus strike or a sprained ankle would be fine. Motivation would not.
>
> **Front-door criterion, in words.** Suppose one set of variables $$C$$ confounds the effect of $$X$$ on $$Y$$, and another set $$M$$ carries that effect. If $$M$$ is shielded from $$C$$, you can estimate the effect from observational data, with no data on $$C$$ at all.
>
> **The formal version.** A set $$M$$ qualifies when:
>
> 1. every causal path from $$X$$ to $$Y$$ passes through $$M$$;
> 2. no open back door runs from $$X$$ to $$M$$ (this is shielding);
> 3. $$X$$ blocks every back door from $$M$$ to $$Y$$.

**The smoking example meets all three.** Condition 1 is the second assumption: smoking reaches cancer only through tar. Condition 2 is the first assumption: the gene does not touch tar. Condition 3 comes for free. The only back door from tar to cancer runs $$\text{Tar}\leftarrow\text{Smoking}\leftarrow\text{Gene}\to\text{Cancer}$$. Smoking sits on that path, so conditioning on smoking closes it.

#### How it works: three links in a chain

**Link 1: the effect of smoking on tar.** Is there a back door from $$X$$ to $$M$$? The only candidate is $$X\leftarrow U\to Y\leftarrow M$$, and it has a collider at $$Y$$, so it is already blocked. No adjustment is needed:

$$
P(m\mid\mathrm{do}(x)) = P(m\mid x).
$$

**Link 2: the effect of tar on cancer.** There is a back door here: $$M\leftarrow X\leftarrow U\to Y$$. We cannot condition on $$U$$, but we _can_ condition on $$X$$, which sits on the same path as a chain node. So use ordinary back-door adjustment with $$X$$ as the deconfounder:

$$
P(y\mid\mathrm{do}(m)) = \sum_{x'} P(y\mid m,x')\,P(x').
$$

**Link 3: chain them together.** If you force someone to smoke, they end up with tar or without it, with probabilities from Link 1. Each tar state then leads to cancer with the probability from Link 2. Weight the two scenarios and add:

$$
P(y\mid\mathrm{do}(x)) = \sum_m P(m\mid\mathrm{do}(x))\,P(y\mid\mathrm{do}(m)).
$$

Put the three links together and you get the **front-door formula**:

$$
\begin{equation}
\boxed{\;P(y\mid\mathrm{do}(x)) = \sum_m \underbrace{P(m\mid x)}_{\text{Link 1}}\;\underbrace{\sum_{x'} P(y\mid m,x')\,P(x')}_{\text{Link 2}}\;}
\label{eq:front-door}
\end{equation}
$$

**Compare it with the back-door formula,** $$P(y\mid\mathrm{do}(x)) = \sum_z P(y\mid x,z)P(z)$$. The back door adjusts for one variable that sits _off_ the causal path. The front door adjusts for two variables, $$X$$ and $$M$$, that sit _on_ it.

**The surprise.** Look for $$U$$ in \eqref{eq:front-door}. It is not there. Every term is a plain observed probability (a "see," with no "do"), so it can be computed from data. You have removed a confounder you never measured. To a statistician of Fisher's generation, this would have looked like a miracle.

#### A worked example with numbers

Below is a made-up world where we secretly know the gene, so we can check the answer. Half the population has the gene. Gene carriers smoke 80% of the time, non-carriers 20%. Smoking sharply raises the chance of tar. Tar adds 10 points to cancer risk, and the gene adds 20 more on its own. The **true effect** of smoking on cancer, computed from the full model, is $$23.5\% - 15.5\% =$$ **8 points**.

Now pretend we are researchers who can see only $$X$$, $$M$$, and $$Y$$:

| What we observe                                 | Smokers ($$X=1$$) | Non-smokers ($$X=0$$) |
| ----------------------------------------------- | :---------------: | :-------------------: |
| Share of population, $$P(x)$$                   |       0.50        |         0.50          |
| Have tar, $$P(M{=}1\mid x)$$                    |       0.85        |         0.05          |
| Cancer rate if tar, $$P(Y{=}1\mid M{=}1,x)$$    |       0.31        |         0.19          |
| Cancer rate if no tar, $$P(Y{=}1\mid M{=}0,x)$$ |       0.21        |         0.09          |

**Naive comparison.** Cancer among smokers is $$0.85(0.31)+0.15(0.21)=29.5\%$$; among non-smokers it is $$0.05(0.19)+0.95(0.09)=9.5\%$$. The difference is **20 points**, two and a half times too big, because smokers are mostly gene carriers.

**Front door, Link 2 first** (the effect of tar, adjusting for smoking):

$$
P(y\mid\mathrm{do}(\text{tar})) = 0.5(0.31)+0.5(0.19) = 0.25,
\qquad
P(y\mid\mathrm{do}(\text{no tar})) = 0.5(0.21)+0.5(0.09) = 0.15 .
$$

**Then Links 1 and 3** (mix by how smoking changes tar):

$$
P(y\mid\mathrm{do}(\text{smoke})) = 0.85(0.25)+0.15(0.15) = 0.235,
\qquad
P(y\mid\mathrm{do}(\text{no smoke})) = 0.05(0.25)+0.95(0.15) = 0.155 .
$$

The effect is $$23.5\% - 15.5\% =$$ **8 points**: exactly the truth, without ever seeing the gene.

#### How to do it in practice

1. **Find a mediator $$M$$** that carries all of $$X$$'s effect on $$Y$$ (every directed path from $$X$$ to $$Y$$ passes through $$M$$).
2. **Check shielding:** nothing that confounds $$X$$ and $$Y$$ also affects $$M$$. There must be no open back door from $$X$$ to $$M$$.
3. **Check that $$X$$ blocks the back doors from $$M$$ to $$Y$$.** In the basic setup it does automatically.
4. **Estimate the pieces from data:** $$P(x)$$, $$P(m\mid x)$$, and $$P(y\mid m,x)$$.
5. **Plug them into the formula** (Link 2, then Links 1 and 3, as above).
6. **With continuous variables and a linear model,** the effect is a product: (slope of $$M$$ on $$X$$) $$\times$$ (slope of $$Y$$ on $$M$$, controlling for $$X$$). This is [Wright's path rule]({% post_url 2026-12-21-causal-foundations-seeing-doing %}#how-statistics-lost-causation-and-how-path-diagrams-found-it) from Part 1, with $$X$$ as the adjustment set for the second link.

In general, any time the effect of $$X$$ on $$Y$$ is confounded by one set of variables $$C$$ and mediated by another set $$M$$, and $$M$$ is shielded from $$C$$, you can estimate the effect from observational data. Whenever you face incurable confounders, _go looking for shielded mediators_.

#### Are the assumptions realistic? Freedman's objections

The statistician David Freedman argued that the smoking diagram is unrealistic in three ways:

- The gene might affect how lungs clear tar, adding an arrow Gene $$\to$$ Tar. Then shielding fails.
- Smoking may cause cancer by other routes (say, chronic inflammation). Then tar does not carry the whole effect.
- Tar in a living person's lungs cannot be measured accurately enough.

These objections are fair for this example. The point was never the biology. It was that mathematics can remove a confounder without data on it _when the situation is right_, and that a diagram makes the assumptions visible so experts can argue about them.

#### A real test: the job training study

Glynn and Kashin (2014) applied the front door to the Job Training Partnership Act (JTPA) study (1987–1989). The study is unusual: it ran a randomized trial and an observational study side by side, so the trial gives a true benchmark.

<div id="fig-jtpa">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/jtpa.svg" class="img-fluid rounded z-depth-1" alt="Signing up causes showing up, which causes earnings; unmeasured motivation affects signing up, earnings, and possibly showing up" caption="<strong>Figure 4.</strong> The job training study. Signing up can only raise earnings if the person actually shows up, so there is no direct arrow from $X$ to $Y$. Motivation (unmeasured, and not even named in the original paper) drives signing up and earnings. The red arrow, from Motivation to showing up, is the threat to shielding." %}
</div>

**Is the mediator shielded?**

- **When you could justify it:** if services were offered only by appointment, and people missed appointments only for chance reasons (a bus strike, a sprained ankle), there would be no arrow from Motivation to Showed up. Then the front door applies exactly.
- **In the real study:** services were available all the time, so motivated people probably showed up more often. The red arrow is likely there. Shielding is imperfect.

#### What to do when shielding is weak

Glynn and Kashin used the front door anyway, treating it as a **sensitivity test**. The reasoning: if the leak from the confounder into the mediator is _weak_, pretending it is absent introduces only a small bias.

1. **Argue how strong the leak is.** Use knowledge of the setting: how much could the confounder plausibly change the mediator once treatment is fixed?
2. **Bound the bias.** Under reasonable assumptions, Glynn and Kashin derived inequalities saying whether the front-door estimate is likely too high or too low, and by roughly how much.
3. **Compare with a benchmark when you can.** Here they had the randomized trial.
4. **If the leak is strong,** the front door is not trustworthy. Look for a better-shielded mediator, an instrument, or an experiment.

**What happened,** compared with the trial benchmark:

| Method                                 | Result                                                                                              |
| -------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Back door (adjust for age, race, site) | Wildly wrong: off by hundreds or thousands of dollars. Expected, since Motivation was not measured. |
| Front door, men                        | Within the trial's experimental error, with the small positive bias Glynn and Kashin predicted.     |
| Front door, women                      | Matched the trial almost perfectly, with no visible bias.                                           |

**The weak-shielding idea in a picture.** Go back to the smoking example and add a leak: the gene now raises the chance of tar by $$\delta$$ even at fixed smoking. Watch what happens to the front-door estimate as the leak grows.

<div id="fig-weak-shielding">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/weak-shielding.svg" class="img-fluid rounded z-depth-1" alt="Line chart of estimated effect against leak size: the true effect stays at 8, the front-door estimate rises slowly from 8, and the naive comparison stays near 20" caption="<strong>Figure 5.</strong> Toy model. With no leak ($\delta=0$) the front door is exact: 8 points. With a small leak it is only slightly off (about 10 points at $\delta=0.05$), still far better than the naive 20. With a large leak the front door drifts toward the naive answer. This is the Glynn and Kashin logic: when the effect of the confounder on the mediator is weak, the front door gives a reasonably good estimate, and a much better one than not controlling at all." %}
</div>

#### Why the front door is so powerful

The job training results show what makes the method special. It **controls for confounders you cannot observe**, like Motivation, **including ones you cannot even name**. Glynn and Kashin never had to say what the confounders were. That is exactly why randomized trials are called the gold standard: randomization defeats every confounder, named or not. The front door does the same thing, with a bonus: it watches people behave in their natural setting instead of in a lab.

|                                 | Back door                                    | Front door                                                                    | Randomized trial                 |
| ------------------------------- | -------------------------------------------- | ----------------------------------------------------------------------------- | -------------------------------- |
| Handles unmeasured confounders? | No                                           | Yes                                                                           | Yes                              |
| Handles unnamed confounders?    | No                                           | Yes                                                                           | Yes                              |
| What you need                   | A measured set $$Z$$ blocking all back doors | A mediator that carries the whole effect and is shielded from the confounders | The ability to assign treatment  |
| Main risk                       | Missing a confounder                         | The confounder leaks into the mediator; the effect bypasses the mediator      | Cost, ethics, artificial setting |

**Thinking about it for marketing.** Suppose $$X$$ = saw a TV ad, $$M$$ = searched for the brand, and $$Y$$ = purchase, with unmeasured purchase intent confounding $$X$$ and $$Y$$. The front door would need two things: the ad affects purchase only through search, and intent does not affect searching once ad exposure is fixed. The second one usually fails, since high-intent people search more. So in practice the front door is a tool to use when a mediator is mechanical (like "showed up for the appointment"), and a sensitivity check otherwise.

<!-- prettier-ignore-start -->

> ##### Can you answer this?
>
> You observe $$P(X{=}1)=0.5$$; $$P(M{=}1\mid X{=}1)=0.8$$ and $$P(M{=}1\mid X{=}0)=0.2$$; and $$P(Y{=}1\mid M,X)$$ is $$0.6$$ for $$(M{=}1,X{=}1)$$, $$0.4$$ for $$(0,1)$$, $$0.5$$ for $$(1,0)$$, and $$0.3$$ for $$(0,0)$$. An unmeasured confounder affects $$X$$ and $$Y$$ but not $$M$$, and $$X$$ affects $$Y$$ only through $$M$$. Compute the naive difference and the front-door effect.
{: .block-tip }

<!-- prettier-ignore-end -->

#### Answer: a front-door calculation

**Naive.** $$P(Y\mid X{=}1) = 0.8(0.6)+0.2(0.4) = 0.56$$ and $$P(Y\mid X{=}0) = 0.2(0.5)+0.8(0.3) = 0.34$$. The difference is **22 points**.

**Link 2: the effect of $$M$$, adjusting for $$X$$.**

$$
P(y\mid\mathrm{do}(M{=}1)) = 0.5(0.6)+0.5(0.5) = 0.55,
\qquad
P(y\mid\mathrm{do}(M{=}0)) = 0.5(0.4)+0.5(0.3) = 0.35 .
$$

**Links 1 and 3: mix by $$P(m\mid x)$$.**

$$
P(y\mid\mathrm{do}(X{=}1)) = 0.8(0.55)+0.2(0.35) = 0.51,
\qquad
P(y\mid\mathrm{do}(X{=}0)) = 0.2(0.55)+0.8(0.35) = 0.39 .
$$

The front-door effect is **12 points**. The naive 22 nearly doubles it, because the confounder pushes the same people toward both $$X$$ and $$Y$$.

**Rule to remember.** When the back door is locked because the confounder is missing, look for a front door: a mediator that carries the whole effect and that the confounder cannot touch. Then estimate $$X\to M$$ plainly, estimate $$M\to Y$$ adjusting for $$X$$, and chain them.

### Do-calculus, simply

**Do you need this for applied work?** Mostly not. Applied methods lean on the back-door criterion and on research designs, not on these rules. Read this section to know what the do-calculus is, why it matters, and how it produces the two formulas you already know.

#### The goal: get rid of every "do"

Every causal question here starts as a _doing_ expression, $$P(Y\mid\mathrm{do}(X))$$. Data only give you _seeing_ expressions, such as $$P(Y\mid X)$$ or $$P(Y\mid X,Z)$$. If you can rewrite the first kind into the second kind, observational data answer the causal question. You have climbed from rung 1 to rung 2 without running an experiment.

The back door and the front door are two ways to do this rewriting. The bigger question is whether there is a _general_ method that works for any diagram, and that tells you when no rewriting is possible.

#### The idea: Euclid's method

Greek geometry starts from a few obvious rules (axioms) and builds surprising truths (theorems) one legal step at a time. Each step changes how a statement is written, not what it means, the way $$y = ax+b$$ can be rewritten as $$ax = y-b$$.

The do-calculus works the same way. You start from $$P(Y\mid\mathrm{do}(X))$$ and apply legal rewrites. Each rewrite needs a "license" from the causal diagram. If you reach an expression with no do's left, you are done.

#### The three rules

| Rule | What it permits                   | When the diagram allows it                                                         |
| :--: | --------------------------------- | ---------------------------------------------------------------------------------- |
|  1   | Add or delete an _observation_    | The observed variable tells you nothing more about $$Y$$, once you know the others |
|  2   | Swap a _do_ for a _see_ (or back) | There is no open back door left to worry about                                     |
|  3   | Add or delete a _do_              | The action has no causal path to $$Y$$                                             |

Each rule is a claim you already believe. These three obvious claims turn out to be enough to do everything.

**Rule 1: ignore an irrelevant observation.**

$$
P(Y\mid\mathrm{do}(X),Z,W) = P(Y\mid\mathrm{do}(X),Z)
$$

if $$Z$$ blocks every path from $$W$$ to $$Y$$, after deleting the arrows into $$X$$. _In words:_ if $$W$$ adds no information about $$Y$$ once you know $$Z$$, you may drop it.

<div id="fig-rule1-chain">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/rule1-chain.svg" class="img-fluid rounded z-depth-1" alt="Fire causes smoke, which causes the alarm; smoke is shaded" caption="<strong>Figure 6.</strong> The fire, smoke, and alarm chain from Part 2. Once you know there is smoke, also knowing there is fire tells you nothing more about the alarm. So $P(\text{alarm}\mid\text{smoke},\text{fire}) = P(\text{alarm}\mid\text{smoke})$. That is Rule 1." %}
</div>

**Rule 2: treat doing as seeing.**

$$
P(Y\mid\mathrm{do}(X),Z) = P(Y\mid X,Z)
$$

if $$Z$$ satisfies the back-door criterion. _In words:_ once you have controlled for a set that blocks every back door, any remaining association between $$X$$ and $$Y$$ is causal. Setting $$X$$ and observing $$X$$ give the same answer.

<div id="fig-rule2-gender">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/rule2-gender.svg" class="img-fluid rounded z-depth-1" alt="Gender, shaded, causes the drug choice and heart attacks; the drug causes heart attacks" caption="<strong>Figure 7.</strong> Drug $D$ from Part 4. Within one gender, the back door through gender is closed. So among women, the observed heart attack rate of drug takers equals the rate you would get by <em>giving</em> the drug to women. That is Rule 2." %}
</div>

This is the heart of back-door adjustment. It is also [Reichenbach's common-cause principle]({% post_url 2026-12-22-causal-foundations-paradoxes %}#2-the-two-coins), fixed so that you do not mistake a collider for a confounder.

**Rule 3: ignore an action that cannot matter.**

$$
P(Y\mid\mathrm{do}(X)) = P(Y)
$$

if there is no path from $$X$$ to $$Y$$ made only of forward arrows. _In words:_ if what you do cannot affect $$Y$$, doing it does not change $$Y$$'s distribution.

<div id="fig-rule3-rooster">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/rule3-rooster.svg" class="img-fluid rounded z-depth-1" alt="Sunrise causes the rooster to crow" caption="<strong>Figure 8.</strong> Dawn makes the rooster crow, so crowing and sunrise are strongly correlated. But no forward path runs from the rooster to the sun. Forcing the rooster to crow at midnight will not bring the sunrise: $P(\text{sunrise}\mid\mathrm{do}(\text{crow})) = P(\text{sunrise})$. That is Rule 3." %}
</div>

**One more tool, not a rule.** Ordinary probability lets you break a quantity into cases and add them back up:

$$
P(y\mid\ldots) = \sum_z P(y\mid z,\ldots)\,P(z\mid\ldots).
$$

This is the law of total probability: "average over the possible values of $$Z$$." It always holds, with or without do's. It is the auxiliary construction that lets the three rules get to work, like drawing an extra line in a geometry proof.

#### Rebuilding the back-door formula in three lines

Take Drug $$D$$: $$Z$$ = gender, which affects treatment but is not caused by it.

| Step | Expression                                                  | License                                               |
| :--: | ----------------------------------------------------------- | ----------------------------------------------------- |
|  0   | $$P(y\mid\mathrm{do}(x))$$                                  | The question                                          |
|  1   | $$\sum_z P(y\mid\mathrm{do}(x),z)\,P(z\mid\mathrm{do}(x))$$ | Break into cases by $$Z$$ (total probability)         |
|  2   | $$\sum_z P(y\mid\mathrm{do}(x),z)\,P(z)$$                   | **Rule 3**: giving the drug cannot change your gender |
|  3   | $$\sum_z P(y\mid x,z)\,P(z)$$                               | **Rule 2**: $$Z$$ blocks the back door                |

No do's are left. That is the back-door adjustment formula, and now you can see _why_ each piece is there. Rule 3 explains the weight $$P(z)$$ instead of $$P(z\mid x)$$. Rule 2 explains why the within-stratum rate counts as causal.

#### Rebuilding the front-door formula

You do not need to memorize this derivation. Read it to see that every step is one of the three rules, or a break into cases.

<div id="fig-front-door-dag">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/front-door-dag.svg" class="img-fluid rounded z-depth-1" alt="X causes M, which causes Y; an unmeasured U affects X and Y" caption="<strong>Figure 9.</strong> The front-door diagram: smoking $X$, tar $M$, cancer $Y$, and the unmeasured gene $U$." %}
</div>

| Step | Expression                                                                        | License                                                                                                           |
| :--: | --------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
|  0   | $$P(y\mid\mathrm{do}(x))$$                                                        | The question                                                                                                      |
|  1   | $$\sum_m P(y\mid\mathrm{do}(x),m)\,P(m\mid\mathrm{do}(x))$$                       | Break into cases by tar                                                                                           |
|  2   | $$\sum_m P(y\mid\mathrm{do}(x),m)\,P(m\mid x)$$                                   | **Rule 2**: no back door from $$X$$ to $$M$$ (it is blocked by the collider at $$Y$$)                             |
|  3   | $$\sum_m P(y\mid\mathrm{do}(x),\mathrm{do}(m))\,P(m\mid x)$$                      | **Rule 2** in reverse: once $$X$$ is set, nothing confounds $$M$$ and $$Y$$, so seeing $$M$$ equals setting $$M$$ |
|  4   | $$\sum_m P(y\mid\mathrm{do}(m))\,P(m\mid x)$$                                     | **Rule 3**: with tar fixed, smoking has no remaining causal path to cancer                                        |
|  5   | $$\sum_m P(m\mid x)\sum_{x'} P(y\mid\mathrm{do}(m),x')\,P(x'\mid\mathrm{do}(m))$$ | Cases by smoking                                                                                                  |
|  6   | $$\sum_m P(m\mid x)\sum_{x'} P(y\mid\mathrm{do}(m),x')\,P(x')$$                   | **Rule 3**: setting tar cannot change whether you smoke                                                           |
|  7   | $$\sum_m P(m\mid x)\sum_{x'} P(y\mid m,x')\,P(x')$$                               | **Rule 2**: smoking blocks the back door from tar to cancer                                                       |

Step 7 is the front-door formula \eqref{eq:front-door}. Steps 2 and 4 to 7 are exactly Links 1, 2, and 3 from the front-door section, now with a license for each.

The front door was the first causal effect identified by a method other than controlling for confounders, and it is hard to reach without the do-calculus: when the economists Heckman and Pinto derived it with "standard tools" in 2015, it took them eight pages.

#### Completeness: the rules are enough

When the three rules were proposed in 1994, nobody knew whether they were enough. Maybe some diagram needed a fourth rule. In 2006 two teams, Huang and Valtorta, and Ilya Shpitser, proved independently that **the three rules are complete**:

> If $$P(Y\mid\mathrm{do}(X))$$ can be computed from observational data for a given diagram, some sequence of Rules 1 to 3 will get you there. If no sequence works, _no_ method can do it.

Why this matters:

- A "no" is final. If the rules cannot remove the do, no clever analysis of observational data will. You need an experiment, or more assumptions.
- The rules also show _which_ extra assumptions or experiments would make the effect computable.

#### The catch, and the fix

Like any calculus, the rules _check_ a proof well but do not tell you _which_ step to try next. It is like geometry: the axioms do not tell you whether to draw a circle or a parallel line. This is called the decision problem.

Here the problem is solved. Shpitser, building on work by Jin Tian, found an efficient algorithm that decides whether a solution exists and finds it. That is why, in practice, you draw the diagram and let software do the search. Free tools such as DAGitty and the Python library DoWhy implement these checks.

#### Why it still matters

The rules stay useful even with the algorithm, for three reasons:

- **Surrogate experiments.** If you cannot randomize $$X$$ (cholesterol), can you randomize something easier, $$Z$$ (diet), and still recover the effect of $$X$$? Bareinboim found a complete method for this in 2012.
- **Transportability.** Can a result from one population be carried to another? The rules give a systematic answer, given a diagram of both settings.
- **Transparency.** In diagrams with several hidden confounders and no usable back or front door, intuition fails quickly. With the do-calculus, every step stays clear and checkable.

#### What to take with you

1. The do-calculus is three rules for turning "doing" into "seeing," each licensed by the diagram.
2. Back-door and front-door adjustment are two results of those rules, not separate tricks.
3. The rules are complete: if they cannot remove the do, nothing can.
4. In practice, software does the search. Your job is the diagram.

<!-- prettier-ignore-start -->

> ##### Can you answer this?
>
> Name the rule that licenses each statement. (a) In [Game 4]({% post_url 2026-12-22-causal-foundations-back-door %}#game-4-m-bias) there is no arrow from $$X$$ to $$Y$$, so $$P(Y\mid\mathrm{do}(X)) = P(Y)$$. (b) Among patients of the same gender, the heart attack rate of drug takers equals what you would get by giving the drug. (c) Once you know whether there is smoke, whether there is fire tells you nothing more about the alarm.
{: .block-tip }

<!-- prettier-ignore-end -->

#### Answer: matching statements to rules

**(a) Rule 3.** In Game 4 there is no forward path from $$X$$ to $$Y$$. The only connection is the M-shaped back-door path, which carries association but no effect. Doing $$X$$ cannot move $$Y$$, so the do can be deleted. The true effect is zero, which is also why adjusting for $$B$$ there would invent an effect.

**(b) Rule 2.** Gender blocks the back door. Within a gender, seeing someone take the drug is as good as making them take it.

**(c) Rule 1.** Smoke blocks the only path from fire to alarm. Fire is an observation you may drop once smoke is known.

**Rule to remember.** Rule 1 drops observations, Rule 2 swaps doing for seeing, and Rule 3 drops actions. Each one needs a license from the diagram.

### Instrumental variables

The front door is one way around an unmeasured confounder. An **instrument** is another: a variable that nudges the treatment but has no other route to the outcome. Two classic examples are John Snow's 1854 study of the London cholera outbreak, where the water company acted as a natural instrument, and Mendelian randomization, where genes that affect cholesterol act as instruments for cholesterol.

<div id="fig-front-door-vs-iv">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/front-door-vs-iv.svg" class="img-fluid rounded z-depth-1" alt="Top: smoking, tar, cancer with an unmeasured U. Bottom: water company to water purity to cholera, with an unmeasured U affecting purity and cholera" caption="<strong>Figure 10.</strong> Dashed $U$ = unmeasured confounder, so back-door adjustment is impossible in both. Top: the effect passes through tar, which $U$ does not touch, so you can chain $X\to M$ and $M\to Y$. Bottom: the water company shifts purity but has no other route to cholera and no link to $U$ (poverty, location)." %}
</div>

The front-door formula \eqref{eq:front-door} reads as two steps: how $$X$$ moves $$M$$ (no back door, so a plain conditional), then how $$M$$ moves $$Y$$ (a back door through $$X$$, so adjust for $$X$$). An instrument works differently, as the next question shows.

<!-- prettier-ignore-start -->

> ##### Can you answer this?
>
> State the three conditions a variable must satisfy to be a valid instrument.
{: .block-tip }

<!-- prettier-ignore-end -->

#### Answer: instrumental variables

**Short answer.** An instrument $$Z$$ must (1) **affect** $$X$$, (2) affect $$Y$$ **only through** $$X$$, and (3) share **no unmeasured cause** with $$Y$$.

**Each condition, using Snow's cholera study.** $$Z$$ = which water company served your house, $$X$$ = whether your water was dirty, and $$Y$$ = cholera. Poverty and neighborhood ($$U$$) confound $$X$$ and $$Y$$.

| Condition                                         | Snow's case                                                                                                  | What a violation looks like                                                                            |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| 1. Relevance: $$Z\to X$$                          | One company drew water downstream of the sewage, the other upstream. Company strongly predicts water purity. | An instrument that barely moves $$X$$ (a "weak instrument") gives noisy, unstable estimates.           |
| 2. Exclusion: no path $$Z\to Y$$ except via $$X$$ | The company name affects cholera only through what is in the water.                                          | If one company also served richer streets with better sanitation, $$Z$$ would reach $$Y$$ another way. |
| 3. Independence: no $$Z\leftarrow U\to Y$$        | The companies' pipes were laid house by house, mixed on the same streets, unrelated to wealth.               | If rich people chose the clean company, $$Z$$ would share poverty with $$Y$$.                          |

**How the estimate works.** Compare cholera rates between the two companies' customers, then divide by how different their water purity was:

$$
\text{effect of } X \text{ on } Y = \frac{\text{difference in } Y \text{ between } Z \text{ groups}}{\text{difference in } X \text{ between } Z \text{ groups}} .
$$

Because $$Z$$ is as good as random, the numerator is a clean effect of $$Z$$, and dividing scales it to a per-unit effect of $$X$$. This is the Wald estimator, the simplest instrumental variable estimate.

**Rule to remember.** Only condition 1 can be checked with data. Conditions 2 and 3 are assumptions about the diagram, so you must defend them with knowledge of the setting.

## Counterfactuals

> ##### Core idea
>
> Counterfactuals ask about specific individuals in a world that did not happen. A **structural causal model** (equations plus a diagram) is what lets you compute them. This rung is the basis of attribution, blame, and the potential outcomes framework.

A few points to keep:

- **Potential outcomes** $$Y_x(u)$$: what $$Y$$ would be for unit $$u$$ had $$X$$ been $$x$$. Rubin's potential outcomes framework and structural causal models express the same quantity. A diagram is often the clearer way to state assumptions such as ignorability.
- **Three steps for computing a counterfactual:** (1) _Abduction_: use the evidence to infer the unit's background $$u$$. (2) _Action_: set $$X=x$$ in the model. (3) _Prediction_: compute $$Y$$.
- **Probability of necessity (PN):** given that $$X$$ and $$Y$$ occurred, would $$Y$$ have failed to occur without $$X$$? This is "but-for" causation in law.
- **Probability of sufficiency (PS):** given that neither occurred, would $$X$$ have produced $$Y$$?
- Linear regression gives counterfactuals easily in linear models, but most real systems are not linear.

<div id="fig-counterfactual-recipe">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/counterfactual-recipe.svg" class="img-fluid rounded z-depth-1" alt="Three boxes in a row: abduction, action, prediction" caption="<strong>Figure 11.</strong> The recipe for any counterfactual. Step 1 is what makes it individual: you keep this person's $u$." %}
</div>

### Alice and the missing salaries: a counterfactual, step by step

#### What we are trying to solve

Alice works at a firm. She has a high school diploma, 6 years of experience, and earns \\$81,000. The question is about her alone:

_What would Alice earn if she had gone to college?_

This is a rung 3 question. We are not asking what college graduates earn on average (that would be rung 2). We are asking about _this_ Alice, whose real history we already know, in a world where one thing about her past was different. Her actual salary carries everything special about her: talent, luck, the fact that she is a friend of the company's president. The answer must keep all of that and change only her education.

In potential-outcome notation, $$S_0(u)$$ is person $$u$$'s salary with a high school diploma, $$S_1(u)$$ with a college degree, and $$S_2(u)$$ with a graduate degree. We want $$S_1(\text{Alice})$$.

#### The data and its holes

Here is a small table of fictitious data. $$EX$$ is experience in years, and $$ED$$ is education ($$0$$ = high school, $$1$$ = college, $$2$$ = graduate degree).

| Employee | $$EX$$ | $$ED$$ |  $$S_0$$  |  $$S_1$$   |  $$S_2$$  |
| -------- | :----: | :----: | :-------: | :--------: | :-------: |
| Alice    |   6    |   0    | \\$81,000 |   **?**    |     ?     |
| Bert     |   9    |   1    |     ?     | \\$92,500  |     ?     |
| Caroline |   9    |   2    |     ?     |     ?      | \\$97,000 |
| David    |   8    |   1    |     ?     | \\$91,000  |     ?     |
| Ernest   |   12   |   1    |     ?     | \\$100,000 |     ?     |
| Frances  |   13   |   0    | \\$97,000 |     ?      |     ?     |

Every row has question marks, because each person lived only one life. You see the salary for the education they actually got, never the others. Paul Holland called this the **fundamental problem of causal inference**. The bold question mark is the one we want.

One warning: the table holds no causal information at all. Nothing in it says whether education affects experience, or experience affects education. That missing information turns out to decide the answer.

#### Attempt 1: matching

Matching fills a hole by copying from someone similar. Bert and Caroline both have 9 years of experience, so matching says:

- Caroline's salary with only a college degree $$=$$ Bert's: \\$92,500.
- Bert's salary with a graduate degree $$=$$ Caroline's: \\$97,000.

For Alice there is no good match at all. But even Bert and Caroline are a bad match. An extra degree takes about four years. Had Caroline stopped at college like Bert, she would have spent those years working, and would have _more_ experience than Bert. So her college salary should be _higher_ than his. Matching on experience gets it wrong, because equal experience is not a sign of being alike. It is a result of different educations.

#### Attempt 2: regression

Fit a plane to the data and you get (in \\$1,000s):

$$
S = 65 + 2.5\,EX + 5\,ED .
$$

Plug in Alice with a college degree and her _current_ experience: $$65 + 2.5(6) + 5(1) = 85$$. Regression says \\$85,000.

The flaw is hidden in "her current experience." Regression holds $$EX$$ fixed at 6, as if college would not have cost her any working years. That answers a different, odd question: what if Alice had a degree _and_ somehow the same 6 years of experience? It is the wrong what-if.

#### The causal story

<div id="fig-salary-model">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/salary-model.svg" class="img-fluid rounded z-depth-1" alt="Education lowers experience by 4 and raises salary by 5; experience raises salary by 2.5; dashed personal factors point into experience and salary" caption="<strong>Figure 12.</strong> The salary model, with the coefficients and the personal factors $U$. Education affects experience (a degree uses up working years). Salary listens to both. Experience is a <strong>mediator</strong>." %}
</div>

This one picture explains both failures. Experience sits on the path from education to salary, so it is a mediator. Matching on it, or holding it fixed in a regression, cuts off part of the effect you want. If the arrow ran the other way ($$EX \to ED$$), experience would be a confounder, and matching would be the right move. Mistaking a mediator for a confounder is one of the deadliest sins in causal inference.

#### Why two equations?

A structural causal model gives **one equation to every variable that listens to something**. Each equation copies the arrows pointing into that variable.

- **Experience listens to education.** So it gets an equation:
  $$
  EX = 10 - 4\,ED + U_{EX}.
  $$
  On average a high school graduate has 10 years of experience, and each degree costs 4. Salary does not appear, even though the two are correlated, because there is no arrow $$S \to EX$$.
- **Salary listens to experience and education.** So it gets an equation:
  $$
  S = 65 + 2.5\,EX + 5\,ED + U_S .
  $$
- **Education listens to nothing in the model.** So it gets no equation. It is set from outside, and that is exactly what makes "what if her education had been different" a clean question.

**What the $$U$$'s are.** Each $$U$$ collects everything about a person that the model does not name: ability, luck, connections. $$U_{EX}$$ is how much more or less experience a person has than the model expects. $$U_S$$ is how much more or less they earn than the model predicts for their education and experience. The $$U$$'s are what make a person an individual.

**Same formula, different meaning.** The salary equation looks just like the regression in Attempt 2, but the resemblance is deceptive. A regression is "cause blind": you could just as well regress $$EX$$ on $$S$$ and $$ED$$. Calling an equation _structural_ is a commitment: salary truly listens to experience and education, and nothing else in the model listens to salary. That commitment, plus the second equation, is what lets the model answer what-ifs.

#### The three steps for Alice

| Step          | What we do                                                                      | For Alice                                                                                                               |
| ------------- | ------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| 1. Abduction  | Use what we know happened to work out the person's hidden factors $$U$$.        | Experience: $$6 = 10 - 4(0) + U_{EX}$$, so $$U_{EX} = -4$$. Salary: $$81 = 65 + 2.5(6) + 5(0) + U_S$$, so $$U_S = +1$$. |
| 2. Action     | Change the one thing in the question. Cut the arrows into it. Keep the $$U$$'s. | Set $$ED = 1$$. Nothing points into $$ED$$, so there is nothing else to cut. Keep $$U_{EX}=-4$$ and $$U_S=+1$$.         |
| 3. Prediction | Run the edited model forward, through every equation downstream.                | Experience: $$EX = 10 - 4(1) - 4 = 2$$. Salary: $$S = 65 + 2.5(2) + 5(1) + 1 = \mathbf{76}$$.                           |

**Read the hidden factors in plain words.** $$U_{EX} = -4$$: Alice has 4 fewer years of experience than a typical high school graduate (maybe she started work late). $$U_S = +1$$: she earns \\$1,000 more than the model predicts for someone like her. Both stay with her in the imagined world. That is what makes the answer about _Alice_, not about an average person.

**Why experience changes in step 3.** Going to college moves her down the education arrow, and the experience equation responds: she loses 4 years, ending with 2. Salary then responds to both changes: $$+5$$ for the degree, $$-10$$ for the lost experience.

<div id="fig-salary-bars">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/salary-bars.svg" class="img-fluid rounded z-depth-1" alt="Bar chart: actual salary 81, regression answer 85, structural model answer 76, in thousands of dollars" caption="<strong>Figure 13.</strong> Same data, two answers to &quot;What if Alice had gone to college?&quot; Regression says she would earn more, \$85,000, because it ignores the lost years. The structural model says she would earn <em>less</em>, \$76,000: for Alice, the degree is worth $+5$ but the four lost years cost $-10$." %}
</div>

**The first law of causal inference.** The three steps fit in one line:

$$
Y_x(u) = Y_{M_x}(u).
$$

Read it as: the potential outcome for person $$u$$ under $$X=x$$ is what the modified model $$M_x$$ (arrows into $$X$$ deleted, $$X$$ set to $$x$$) produces for that person. Every answerable question on rungs 2 and 3 follows from this.

**A sober note.** Here the equations were fully known, so the answer is exact. Such a model is called _completely specified_. Often you know only probabilities, not exact functions (_partially specified_). Then the answer becomes a range, such as "a 10 to 20 percent chance her salary would be \\$76,000." That is still useful.

<!-- prettier-ignore-start -->

> ##### Can you answer this?
>
> Using the same two equations, what would Frances (13 years of experience, high school, \\$97,000) earn with a college degree? What would regression say?
{: .block-tip }

<!-- prettier-ignore-end -->

#### Answer: Frances goes to college

**Step 1: abduction.** Experience: $$13 = 10 - 0 + U_{EX}$$, so $$U_{EX} = +3$$. Salary: $$97 = 65 + 2.5(13) + 0 + U_S = 97.5 + U_S$$, so $$U_S = -0.5$$.

**Step 2: action.** Set $$ED = 1$$. Keep $$U_{EX} = +3$$ and $$U_S = -0.5$$.

**Step 3: prediction.** Experience: $$EX = 10 - 4 + 3 = 9$$. Salary: $$S = 65 + 2.5(9) + 5 - 0.5 = \mathbf{92}$$. So about \\$92,000.

**Regression**, holding her 13 years fixed: $$65 + 2.5(13) + 5 = 102.5$$, or \\$102,500.

**Read it.** Like Alice, Frances would lose 4 years of experience by going to college, worth $$-10$$, and gain $$+5$$ from the degree. The structural answer is \\$5,000 below her actual salary. Regression is \\$10,500 too high because it pretends college is free in time.

**Rule to remember.** To answer a what-if about one person: first recover their hidden factors from what really happened, then change only what the question changes, then let every downstream equation respond.

### The three assumptions of potential outcomes, and SUTVA

A causal diagram states its assumptions in a picture. Rubin's potential outcomes framework, which most applied methods use, works without a diagram. Its users are usually asked to accept three assumptions instead.

| Assumption   | What it says                                                                                                       | Seen from the diagram side                                       |
| ------------ | ------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------- |
| SUTVA        | Each unit's outcome depends only on its own treatment, not on what treatment others receive.                       | Reasonably transparent; true in most cases                       |
| Consistency  | Someone who took the treatment and had outcome $$Y$$ would have the same outcome if given the treatment by design. | Benign; in a structural model it is a theorem, not an assumption |
| Ignorability | Given a set of confounders $$Z$$, the potential outcomes are independent of the treatment actually received.       | The crucial one, and the hard one to judge                       |

#### SUTVA: what it is

SUTVA stands for the **stable unit treatment value assumption**. A _unit_ is whatever gets treated: a person, a store, a region. The assumption says each unit gets the same effect from its own treatment, whatever the other units receive. A classic example: headaches are not contagious, so my response to aspirin does not depend on whether Joe takes aspirin.

<div id="fig-sutva">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/sutva.svg" class="img-fluid rounded z-depth-1" alt="Left: my aspirin affects only my headache and Joe's only his. Right: each vaccine also points to the other person's infection" caption="<strong>Figure 14.</strong> Left: aspirin. Each person's treatment affects only that person. Right: vaccines. If Joe is vaccinated, I am less likely to catch the disease from him, so his treatment reaches my outcome (red). This cross-arrow is called <em>interference</em> or <em>spillover</em>." %}
</div>

#### Why it is needed

The potential outcomes method gives each unit two possible results: $$Y_1$$ if treated and $$Y_0$$ if not. The unit's effect is the difference, and the average effect is the average difference. That only makes sense if each unit _has_ one $$Y_1$$ and one $$Y_0$$.

If my outcome depends on others' treatment, I do not have one $$Y_1$$. I have a different one for every way the rest of the group could be treated: my infection risk with the vaccine is different when everyone around me is vaccinated than when no one is. Then "the effect of the vaccine on me" is not a single number, and comparing treated with untreated people no longer measures it.

#### When it fails, in marketing

- **Geo experiments.** Ads in a test region push some shoppers to buy in a nearby control region. The control is partly treated, and the measured lift is too small.
- **Discounts.** A price cut on one product steals sales from a similar product. The untreated product's outcome depends on the treatment next to it.
- **Word of mouth.** Treated customers tell friends in the control group about an offer. Again the control is partly treated.

**The usual fix is design.** Choose units that do not interact much: whole regions instead of individual shoppers, regions far apart, or clusters of connected people treated together. Then SUTVA holds at the level of those larger units.

**A second part.** Textbook statements of SUTVA usually add _no hidden versions of treatment_. "Treated" must mean the same thing for every unit. A 10% discount sent by email and the same discount shown in an app may act as two different treatments.

#### Ignorability, and why diagrams help

Ignorability is the assumption that does the real work. It says that, once you account for $$Z$$, who got treated is unrelated to how they would have fared either way. It is essentially the same condition as exchangeability from [Part 3]({% post_url 2026-12-22-causal-foundations-back-door %}#why-randomized-trials-work-step-by-step), and it holds whenever $$Z$$ satisfies the back-door criterion.

The objection is not that ignorability is wrong. It is that almost nobody can judge it by looking at it. It is a statement about independence between imagined outcomes and real treatments. A diagram turns the same question into one people can answer: are there any unblocked back doors?

**Where this shows up in applied methods.** SUTVA comes up with potential outcomes, and again with difference-in-differences and synthetic control, where spillover from treated units into the comparison units is a real threat. Ignorability appears as "selection on observables," which is the back-door criterion in different words.

<!-- prettier-ignore-start -->

> ##### Can you answer this?
>
> You run a geo experiment: TV ads in 10 test cities, none in 10 control cities. Many control cities are suburbs of test cities, and people commute between them. Which assumption is at risk, which way would it bias the lift, and how would you redesign?
{: .block-tip }

<!-- prettier-ignore-end -->

#### Answer: spillover in a geo experiment

**The assumption:** SUTVA. Commuters see ads in a test city and buy at home in a control city. The control cities' sales depend on the test cities' treatment.

**The direction:** control sales go up for reasons caused by the ads, so the gap between test and control shrinks. The measured lift is _too small_.

**The redesign:** treat each metro area (a city and its suburbs) as one unit, so commuters stay inside one unit. Or pick control cities far enough away that few people travel between them. Some designs also leave a buffer zone of untreated, unmeasured cities between test and control. My [geo experiments post]({% post_url 2026-12-10-geo-rct %}) goes further into these designs.

**Rule to remember.** Before trusting a comparison of treated and untreated units, ask whether the treatment can travel from one unit to another. If it can, make the units bigger.

<div id="fig-did-preview">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/did-preview.svg" class="img-fluid rounded z-depth-1" alt="Outcome over time for a treated unit, its unobserved untreated path, and a control unit; the gap after treatment starts is the effect" caption="<strong>Figure 15.</strong> A preview of applied designs. The dashed line is a counterfactual nobody observed. Difference-in-differences builds it by assuming the treated unit would have followed the control's trend. Synthetic control builds it from a weighted mix of untreated units." %}
</div>

<!-- prettier-ignore-start -->

> ##### Can you answer this?
>
> Why can't a randomized trial, by itself, tell you whether the drug saved _this particular_ patient?
{: .block-tip }

<!-- prettier-ignore-end -->

#### Answer: individual causation

**Short answer.** A randomized trial measures an **average** effect over a population (rung 2). Whether the drug saved _this_ patient is a question about her own counterfactual (rung 3): would she have recovered without it? An average cannot tell you that for any one person.

**Step 1: the trial result.** Say 60% recover with the drug and 30% without. The average effect is $$+30$$ points.

**Step 2: the patient.** Rosa took the drug and recovered. Three kinds of people could look like her:

- _Always recover_: they would have recovered either way. The drug did nothing for them.
- _Helped_: they recover only with the drug. The drug saved them.
- (_Hurt_: they recover only without the drug. They would not have recovered on the drug, so Rosa is not one of them.)

The trial tells you how many recover in each arm, but not how many recovered patients belong to each type. Everyone in the trial got only one arm, so no one's counterfactual was ever observed.

<div id="fig-pn-split">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/pn-split.svg" class="img-fluid rounded z-depth-1" alt="A stacked bar of 60 percent: 30 percent would have recovered anyway and 30 percent were saved by the drug" caption="<strong>Figure 16.</strong> If the drug never hurts anyone, the 60% who recover on the drug split into 30% who would have recovered anyway and 30% saved by it." %}
</div>

**Step 3: say what you can.** With an extra assumption that the drug never hurts anyone (monotonicity), the 30% who recover without it would also recover with it. So among drug recoverers, half recovered anyway:

$$
\text{PN} = \frac{0.60 - 0.30}{0.60} = 0.5 .
$$

There is a 50% chance the drug was _necessary_ for Rosa's recovery. Without that assumption, you only get bounds. Combining experimental and observational data can narrow them.

**Why this matters.** Courts ask exactly this question ("but for the exposure, would the harm have occurred?"). So does marketing attribution: did _this_ ad cause _this_ purchase, or would the customer have bought anyway?

**Rule to remember.** Randomized trials answer "on average, what happens if we do $$X$$?" Individual attribution needs counterfactuals and extra assumptions, and it usually gives a probability, not a yes or no.

**Bridge to applied methods.** Difference-in-differences and synthetic control are both strategies for estimating a counterfactual: what the treated unit would have looked like without treatment. Parallel trends and a good synthetic donor pool are assumptions about that unobserved world.

## Rules to remember

1. The back-door criterion picks the variables; the adjustment formula, or a regression standing in for it, does the arithmetic.
2. When the confounder is missing, look for a front door: a mediator that carries the whole effect and that the confounder cannot touch.
3. Rule 1 drops observations, Rule 2 swaps doing for seeing, and Rule 3 drops actions. Each needs a license from the diagram.
4. An instrument must move the treatment, reach the outcome only through it, and share no hidden cause with the outcome. Only the first can be checked with data.
5. To answer a what-if about one person, recover their hidden factors, change only what the question changes, and let everything downstream respond.
6. SUTVA fails when treatment travels between units; the fix is bigger units.
7. Averages answer "what happens if we do $$X$$?"; questions about one person need counterfactuals.

---

**Previous:** [Part 4: Paradoxes That Dissolve with a Diagram]({% post_url 2026-12-22-causal-foundations-paradoxes %})
