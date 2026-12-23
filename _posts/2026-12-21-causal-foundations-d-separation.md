---
layout: post
title: "Causal Foundations 2: Bayes' Rule, Junctions, and d-Separation"
date: 2026-12-21 18:00:00 +0530
description: "Forward and inverse probability, Bayes' rule from counting, the chain, fork, and collider, and d-separation for reading a whole causal diagram."
tags: causal-inference statistics
categories: research-notes
featured: false
giscus_comments: false
related_posts: true
toc:
  sidebar: left
---

_This is part 2 of my **Causal Foundations** series: the ideas I want in hand before working through applied causal inference methods such as matching, difference-in-differences, instrumental variables, regression discontinuity, and synthetic control. [Part 1]({% post_url 2026-12-21-causal-foundations-seeing-doing %}) covered why data need a causal model; this part covers the three junctions and d-separation._

These are my study notes, written in my own words with worked examples. All figures are original, and the numbers in the worked examples are computed for these notes.

## From evidence to causes

> ##### Core idea
>
> Bayesian networks let a machine update beliefs efficiently across many variables. They are rung 1 tools, but their structure is built from three basic junctions, and those same junctions govern how information flows in a causal diagram.

### Forward vs. inverse probability

Everything else in this section rests on this distinction.

- **Forward probability:** $$P(\text{effect}\mid\text{cause})$$. You know the cause and predict the effect. _The table is 10 feet long; where will the ball stop?_
- **Inverse probability:** $$P(\text{cause}\mid\text{effect})$$. You see the effect and reason back to the cause. _The ball stopped 1 foot from the end; how long is the table?_

<div id="fig-forward-inverse">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/forward-inverse.svg" class="img-fluid rounded z-depth-1" alt="Cause and effect boxes with a forward arrow from cause to effect and an inverse arrow back" caption="<strong>Figure 1.</strong> Forward probability runs in the causal direction, from cause to effect. Inverse probability runs against it. Bayes' rule converts one into the other." %}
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
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/teahouse-venn.svg" class="img-fluid rounded z-depth-1" alt="Venn diagram of 12 customers: 8 ordered tea, 5 ordered scones, 4 ordered both" caption="<strong>Figure 2.</strong> The same 12 customers as a Venn diagram. The overlap (customers 1, 5, 8, 12) is the quantity we will count twice." %}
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
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/teahouse-routes.svg" class="img-fluid rounded z-depth-1" alt="Two routes from all 12 customers to the 4 who ordered both, one through tea and one through scones" caption="<strong>Figure 3.</strong> Two routes to the same overlap. Multiplying along each route must give the same number." %}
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

A positive test multiplies her probability of cancer by about 6. But six times a very small number is still a small number. [Figure 4](#fig-mammogram-tree) shows the same calculation with counts.

<div id="fig-mammogram-tree">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/mammogram-tree.svg" class="img-fluid rounded z-depth-1" alt="Tree of 7,000 women split by cancer status and then by test result" caption="<strong>Figure 4.</strong> Bayes' rule with counts. Of the $7+839=846$ positive tests, only 7 are cancer: $7/846 \approx 0.8\%$, about 1 in 116. A low base rate swamps a good test." %}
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
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/mammogram-stable.svg" class="img-fluid rounded z-depth-1" alt="Bar chart: forward probability is 73 percent for both women; inverse probability is 0.9 percent for a typical woman and 24 percent for a high-risk woman" caption="<strong>Figure 5.</strong> The forward probability is a property of the test, so it is the same for everyone. The inverse probability depends on who is being tested, through the prior." %}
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
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/three-junctions.svg" class="img-fluid rounded z-depth-1" alt="Chain A to B to C, fork with B pointing to A and C, collider with A and C pointing to B" caption="<strong>Figure 6.</strong> The three junctions, each with an everyday example." %}
</div>

- **Chain** $$A\to B\to C$$: $$A$$ and $$C$$ are associated. Conditioning on $$B$$ _blocks_ the flow.
- **Fork** $$A\leftarrow B\to C$$: $$A$$ and $$C$$ are associated through the common cause. Conditioning on $$B$$ _blocks_ the flow. This is confounding.
- **Collider** $$A\to B\leftarrow C$$: $$A$$ and $$C$$ are independent. Conditioning on $$B$$ _opens_ the flow and creates a false association. This is the dangerous one.

<div id="fig-conditioning-junctions">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/conditioning-junctions.svg" class="img-fluid rounded z-depth-1" alt="The three junctions with the middle node shaded: chain and fork are closed, collider is opened with a spurious link" caption="<strong>Figure 7.</strong> What happens when you condition on (control for, stratify by, select on) the middle node. Gray means &quot;conditioned on.&quot;" %}
</div>

<div id="fig-collider-bias">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/collider-bias.svg" class="img-fluid rounded z-depth-1" alt="Scatter of talent against beauty; famous people above a diagonal line show a negative relationship" caption="<strong>Figure 8.</strong> Collider bias (simulated data). Talent and beauty are unrelated across all the dots. Fame requires enough of either one, so among the famous (red, above the dashed line) they look negatively related." %}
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
2. **It tells you what to control for.** Confounding is an open non-causal path. The [back-door criterion]({% post_url 2026-12-22-causal-foundations-back-door %}) is just d-separation applied to those paths.
3. **It links pictures to probabilities.** It translates arrows (causal assumptions) into independences (things you can see in data). That bridge is what Bayesian networks contributed to causal inference.

### The rule

A **path** is any sequence of connected arrows between two variables, ignoring their direction. Given a set $$Z$$ of variables you condition on (adjust for; see the [box in Part 1]({% post_url 2026-12-21-causal-foundations-seeing-doing %}#how-to-adjust-for-a-variable)), a path is **blocked** if it contains at least one of these:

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
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/practice-dag.svg" class="img-fluid rounded z-depth-1" alt="Practice diagram with X, Y, a common cause A, a mediator M, a collider C, and its descendant D" caption="<strong>Figure 9.</strong> A practice diagram. $A$ is a common cause of $X$ and $Y$. $M$ carries $X$'s effect to $Y$. $C$ is a common effect of $X$ and $Y$, and $D$ is a descendant of $C$." %}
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

**What data cannot tell apart.** The chain $$A\to B\to C$$, the reverse chain $$A\leftarrow B\leftarrow C$$, and the fork $$A\leftarrow B\to C$$ all predict the same thing: $$A \perp\!\!\!\perp C \mid B$$. Data cannot distinguish them. The collider $$A \to B \leftarrow C$$ predicts something different: $$A \perp\!\!\!\perp C$$ without conditioning, and dependence once you condition on $$B$$. So data can reveal some structure, especially colliders, but not all of it. The rest must come from knowledge of the world, which is the lesson of the [priors versus diagrams]({% post_url 2026-12-21-causal-foundations-seeing-doing %}#priors-versus-diagrams) comparison.

<div id="fig-equivalent-diagrams">
{% include figure.liquid loading="eager" path="assets/img/blog/causal-foundations-seeing-doing/equivalent-diagrams.svg" class="img-fluid rounded z-depth-1" alt="Chain, reverse chain, and fork share one prediction; the collider makes a different one" caption="<strong>Figure 10.</strong> Three different diagrams, one set of predictions. Only the collider leaves a unique fingerprint in data." %}
</div>

### From d-separation to adjustment

The next question is: which variables must I adjust for to get $$P(Y\mid\mathrm{do}(X))$$? With d-separation, the answer is short.

- Paths that leave $$X$$ along its outgoing arrows (like $$X\to M\to Y$$) carry the causal effect. **Keep them open.**
- Paths that enter $$X$$ through an incoming arrow (like $$X\leftarrow A\to Y$$) are **back doors**. They carry spurious association. **Block them.**

So you want a set $$Z$$ that blocks every back-door path, contains no descendant of $$X$$ (that would block the causal path or open a collider), and nothing else. In the example diagram, $$Z=\{A\}$$ works. $$\{A,M\}$$ would block the effect itself. $$\{A,C\}$$ or $$\{A,D\}$$ would open the collider path. That is the back-door criterion, and it is d-separation with a purpose. [Part 3]({% post_url 2026-12-22-causal-foundations-back-door %}) develops it.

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

This is the same adjustment formula as in the [drug example]({% post_url 2026-12-21-causal-foundations-seeing-doing %}#seeing-versus-doing-a-worked-example), with $$A$$ in the role of severity.

**Rule to remember.** Adjusting is not "more is safer." Block back doors, keep causal paths open, and never condition on colliders, their descendants, or mediators of the effect you want.

## Rules to remember

1. Before using a conditional probability, ask which way it points.
2. Two independent causes of the same effect become dependent once you look only at cases where the effect happened.
3. Block back doors, keep causal paths open, and never condition on colliders, their descendants, or mediators.

---

**Previous:** [Part 1: Seeing, Doing, and Why Data Need a Model]({% post_url 2026-12-21-causal-foundations-seeing-doing %})

**Next:** [Part 3: Confounding and the Back-Door Criterion]({% post_url 2026-12-22-causal-foundations-back-door %})
