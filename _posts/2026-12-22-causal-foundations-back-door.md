---
layout: post
title: "Causal Foundations 3: Confounding and the Back-Door Criterion"
date: 2026-12-22 12:00:00 +0530
description: "Why randomized trials work, how the back-door criterion picks what to adjust for, five deconfounding games, and the birth weight paradox."
tags: causal-inference statistics
categories: research-notes
featured: false
giscus_comments: false
related_posts: true
toc:
  sidebar: left
---

_This is part 3 of my **Causal Foundations** series: the ideas I want in hand before working through applied causal inference methods such as matching, difference-in-differences, instrumental variables, regression discontinuity, and synthetic control. [Part 2]({% post_url 2026-12-21-causal-foundations-d-separation %}) covered Bayes' rule, the three junctions, and d-separation; this part covers confounding and the back-door criterion._

These are my study notes, written in my own words with worked examples. All figures are original, and the numbers in the worked examples are computed for these notes.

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
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/rct-vs-observational.svg" class="img-fluid rounded z-depth-1" alt="Left: Z causes X and Y, with X causing Y. Right: the arrow from Z into X is cut and a coin points into X" caption="<strong>Figure 1.</strong> Why randomization works. It replaces every arrow into $X$ with one arrow from a coin, which closes all back doors at once, including ones through variables you never measured." %}
</div>

<div id="fig-three-roles">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/three-roles.svg" class="img-fluid rounded z-depth-1" alt="Three small diagrams: a mediator on the causal path, a collider of X and Y, and a confounder that causes both" caption="<strong>Figure 2.</strong> The three roles a third variable can play. Only the confounder belongs in your adjustment set." %}
</div>

### Why randomized trials work, step by step

**The problem randomization solves.** The earliest recorded controlled experiment is in the Book of Daniel: Daniel and his friends ate vegetables for ten days, while the other boys ate the king's food, and the vegetable eaters looked healthier at the end. The flaw is easy to see. If Daniel and his friends were healthier to begin with, their glowing faces say nothing about the diet. Whenever _the same thing_ decides who gets treated and also affects the outcome, the comparison is confounded. The definition is short:

$$
\text{confounding} = \text{anything that makes } P(Y\mid X) \neq P(Y\mid\mathrm{do}(X)).
$$

**Fisher's field in three pictures.** A farmer wants to know the yield if _every_ plot got Fertilizer 1, that is, $$P(\text{yield}\mid\mathrm{do}(\text{fertilizer}=1))$$.

<div id="fig-fertilizer-models">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/fertilizer-models.svg" class="img-fluid rounded z-depth-1" alt="Three diagrams of drainage, weather, fertilizer, and yield: the farmer chooses, fertilizer is set to 1, and a card chooses" caption="<strong>Figure 3.</strong> Three models of a fertilizer trial. Model 1 is confounded: drainage and weather affect both the fertilizer choice and the yield. Model 2 is what we want to know about, but it is imaginary: you cannot give every plot both fertilizers. Model 3 is what a randomized trial builds. It has the same arrows as Model 2 except for the card, which affects only the fertilizer. So seeing in Model 3 equals doing in Model 2." %}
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
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/fertilizer-bars.svg" class="img-fluid rounded z-depth-1" alt="Left: share of well-drained plots by group when the farmer or a card chooses. Right: estimated effect of 17 versus 5 bushels" caption="<strong>Figure 4.</strong> Left: when the farmer chooses, the groups differ in drainage. When a card chooses, they match. Right: the farmer's comparison credits the fertilizer with 12 bushels that really come from drainage." %}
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
6. **If no measured set works,** adjustment cannot identify the effect. Turn to a randomized trial, the front-door criterion, an instrumental variable, or a sensitivity analysis. [Part 5]({% post_url 2026-12-23-causal-foundations-beyond-adjustment %}) covers the front door and instruments, and the [smoking debate](#the-smoking-debate-causal-answers-without-a-trial) below shows a sensitivity analysis.

**The rules you use at step 3**, in the pipe language from [d-separation]({% post_url 2026-12-21-causal-foundations-d-separation %}#the-rule):

- Chain or fork: conditioning on the middle node _closes_ the pipe.
- Collider: conditioning on the middle node _opens_ the pipe.
- Descendants: conditioning on a descendant of a node partly does the same thing as conditioning on the node itself.
- One closed junction closes the whole path. So on a long path with many junctions you have many choices, and conditioning on nothing may already be enough.

### The deconfounding games

The recipe turns into a puzzle. **The goal of each game:** find a set of variables that blocks every back-door path from $$X$$ to $$Y$$ and contains no descendant of $$X$$. Try each one yourself before reading the solution. In the diagrams, red arrows mark back-door paths and a gray node marks a collider on one.

#### Game 1: the tempting descendant

<div id="fig-game1">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/game1.svg" class="img-fluid rounded z-depth-1" alt="X causes A, A causes Y and B" caption="<strong>Figure 5.</strong> Game 1." %}
</div>

- **Back-door paths:** none. No arrow points into $$X$$.
- **Adjust for:** nothing. The plain comparison already gives the causal effect.
- **The trap:** $$B$$. It looks like a confounder: it is associated with $$X$$ (through $$X\to A\to B$$) and with $$Y$$ (through $$B\leftarrow A\to Y$$), and it is not on the causal path. It passes the classical three-part definition of a confounder. But $$B$$ is a descendant of the mediator $$A$$, so adjusting for it partly blocks the causal path $$X\to A\to Y$$ and biases the effect toward zero.
- **A real example:** $$X$$ = smoking, $$Y$$ = miscarriage, $$A$$ = an abnormality caused by smoking, $$B$$ = history of previous miscarriages. Adjusting for past miscarriages feels natural, but it underestimates smoking's effect.

#### Game 2: the path that is already blocked

<div id="fig-game2">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/game2.svg" class="img-fluid rounded z-depth-1" alt="Seven-node diagram with a back-door path from X through A, collider B, D, and E to Y" caption="<strong>Figure 6.</strong> Game 2. The back-door path is in red; $B$ is a collider on it." %}
</div>

- **Causal path:** $$X\to E\to Y$$. Keep it open, so never adjust for $$E$$.
- **Back-door path:** one, $$X\leftarrow A\to B\leftarrow D\to E\to Y$$. Walk it: fork at $$A$$, _collider_ at $$B$$, fork at $$D$$, chain at $$E$$. The collider at $$B$$ blocks it already.
- **Adjust for:** nothing. Also valid: $$\{A\}$$, $$\{D\}$$, $$\{A,B\}$$, $$\{B,D\}$$, $$\{A,C\}$$, $$\{C,D\}$$.
- **The trap:** $$\{B\}$$ or $$\{C\}$$ alone. $$B$$ is the collider and $$C$$ is its descendant, so either one opens the path. If you do condition on one, close the path again with $$A$$ or $$D$$.
- **A real example:** $$X$$ = smoking now, $$A$$ = smoking in the first pregnancy, $$B$$ and $$E$$ = abnormalities caused by smoking, $$D$$ = other physiological causes, $$C$$ = prior miscarriage. "Adjust for all pre-treatment variables" says to adjust for $$C$$. That is wrong unless you also adjust for $$A$$ or $$D$$.
- **Lesson:** several different sets are correct. Two careful analysts can adjust for different things and both get the right answer.

#### Game 3: when you must adjust

<div id="fig-game3">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/game3.svg" class="img-fluid rounded z-depth-1" alt="B causes X, Y, and A; X causes A and Y" caption="<strong>Figure 7.</strong> Game 3. The open back door $X \leftarrow B \to Y$ is in red." %}
</div>

- **Back-door path:** one, $$X\leftarrow B\to Y$$, a fork, and it is _open_.
- **Adjust for:** $$\{B\}$$. It is the only way to close the path. If $$B$$ cannot be measured, adjustment cannot identify the effect, and you need a randomized trial or another strategy.
- **The trap:** using $$A$$ as a proxy for an unmeasured $$B$$. Because $$A$$ is a descendant of $$B$$, adjusting for it closes the back door only partly. Worse, $$A$$ is a collider ($$X\to A\leftarrow B$$), so adjusting for it opens a new path $$X\to A\leftarrow B\to Y$$. You trade some confounding bias for collider bias. $$A$$ is also a descendant of $$X$$, which the criterion forbids.

#### Game 4: M-bias

<div id="fig-game4">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/game4.svg" class="img-fluid rounded z-depth-1" alt="M-shaped diagram: A causes X and B, C causes B and Y, no arrow from X to Y" caption="<strong>Figure 8.</strong> Game 4, the M shape. There is no arrow from $X$ to $Y$." %}
</div>

- **Back-door path:** one, $$X\leftarrow A\to B\leftarrow C\to Y$$, the "M" shape. There is a collider at $$B$$, so it is blocked already. (There is no arrow $$X\to Y$$ here: the true effect is zero, and the unadjusted comparison correctly finds zero.)
- **Adjust for:** nothing. Also valid: $$\{A\}$$, $$\{C\}$$, $$\{A,B\}$$, $$\{B,C\}$$.
- **The trap:** $$\{B\}$$. It is associated with $$X$$ and with $$Y$$, and it comes before treatment, so traditional rules call it a confounder. Adjusting for it opens the M path and creates a spurious effect. $$B$$ becomes a confounder only when you control for it.
- **A real example:** $$X$$ = smoking, $$Y$$ = lung disease, $$B$$ = seat-belt use, $$A$$ = attitudes toward social norms, $$C$$ = attitudes toward health and safety. In a 2006 tobacco case, seat-belt use was one of the first variables proposed for control. Since $$A$$ and $$C$$ are attitudes you usually cannot measure, the safe choice is to leave $$B$$ out.

#### Game 5: M-bias with a twist

<div id="fig-game5">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/game5.svg" class="img-fluid rounded z-depth-1" alt="M-shaped diagram plus an arrow from B to X and from X to Y" caption="<strong>Figure 9.</strong> Game 5. The M shape from Game 4, plus an arrow $B \to X$ (blue) and an arrow $X \to Y$." %}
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
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/marketing-game.svg" class="img-fluid rounded z-depth-1" alt="Ad diagram: season and income point to the ad, the ad drives visits and purchase, past purchases depend on income and unmeasured loyalty" caption="<strong>Figure 10.</strong> The marketing game. Dashed: the unmeasured loyalty trait $L$. Gray: past purchases $P$, a collider." %}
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
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/m-bias-check.svg" class="img-fluid rounded z-depth-1" alt="X and Y connected by a direct arrow and by the path X, A, B, C, Y with B a collider" caption="<strong>Figure 11.</strong> The diagram for the next question. The only back-door path is $X\leftarrow A\to B\leftarrow C\to Y$. Trace it and look at $B$." %}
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
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/smoking-and-birth-weight.svg" class="img-fluid rounded z-depth-1" alt="Left: a gene causes smoking and lung cancer. Right: smoking and birth defects both cause low birth weight, and all three affect infant death" caption="<strong>Figure 12.</strong> Left: the confounder story the tobacco industry relied on. Right: the birth weight paradox. Low birth weight is a collider of smoking and serious defects. Among low weight babies, a smoker's baby is &quot;explained&quot; by smoking, so it is less likely to carry a deadlier defect." %}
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

**Step 3: see why this is collider bias.** Smoking $$\to$$ Low weight $$\leftarrow$$ Defect. In the population, smoking and defects are unrelated. Once you look only at low weight babies, they become negatively related: knowing the mother smoked "explains away" the low weight and lowers the chance of a defect. It is the [celebrity example]({% post_url 2026-12-21-causal-foundations-d-separation %}#answer-collider-bias) again.

**Step 4: get the right answer.** Do not condition on birth weight. Compare all babies of smokers with all babies of non-smokers. Smokers' babies have higher mortality overall.

**Rule to remember.** Never condition on something that the treatment causes. Birth weight comes _after_ smoking, so stratifying on it can reverse the truth.

## Rules to remember

1. Randomization closes every back door at once, including the ones you cannot measure.
2. A variable correlated with both treatment and outcome is not automatically a confounder; only the diagram can tell.
3. Never condition on something the treatment causes.

---

**Previous:** [Part 2: Bayes' Rule, Junctions, and d-Separation]({% post_url 2026-12-21-causal-foundations-d-separation %})

**Next:** [Part 4: Paradoxes That Dissolve with a Diagram]({% post_url 2026-12-22-causal-foundations-paradoxes %})
