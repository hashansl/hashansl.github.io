---
layout: post
title: "LLM Notebook 1: Transformer Self-Attention"
date: 2026-12-13 00:00:00 +0530
description: How Transformer self-attention works, from queries, keys, and values to scaling, softmax, matrix form, and multi-head attention, with a worked example and shape rules.
tags: llm transformers attention
categories: research-notes
featured: false
giscus_comments: false
related_posts: true
toc:
  sidebar: left
---

_This is the first post in my **LLM Notebooks** series: structured technical notes and a matrix flow reference for the building blocks of large language models._

**Notation.** Vectors are row vectors. Bold lowercase (e.g. $$\mathbf{q}_i$$) is one token's vector; uppercase (e.g. $$Q$$) stacks all $$n$$ tokens as rows.

### Motivation: why move beyond RNNs and LSTMs?

RNNs and LSTMs read a sequence one token at a time and carry everything they know in a single hidden state. That causes three problems:

- **Information loss over distance:** Early context has to survive many updates of the hidden state, so it fades. Long-range dependencies are hard to learn.
- **Recency bias:** The hidden state is dominated by nearby tokens, so the model effectively focuses on the surrounding words rather than the ones that actually matter.
- **No parallelism over time:** $$h_t$$ depends on $$h_{t-1}$$, so the time steps of a sequence cannot be computed in parallel on a GPU.

<!-- prettier-ignore-start -->

> ##### Core idea of self-attention
>
> At every step, whether translating, answering a question, or generating the next word, the model can _look at the whole input at once_ and decide how much each token should contribute. Any two tokens are one step apart, no matter how far apart they sit in the sequence.
{: .block-tip }

<!-- prettier-ignore-end -->

**Intuition.** In _"The animal didn't cross the street because it was too tired"_, the representation of _"it"_ should draw mostly on _"animal"_. Self-attention learns to put a large weight on that token, and that is exactly what attention visualizations of trained models show.

### Step-by-step self-attention calculation

Take a two-token input, `"Thinking"` and `"Machines"`, with embeddings $$\mathbf{x}_1, \mathbf{x}_2 \in \mathbb{R}^{1 \times d_{\text{model}}}$$ ($$d_{\text{model}} = 512$$ in the original Transformer ([Vaswani et al., 2017](#references))).

#### Projecting into queries, keys, and values

Each embedding goes through three linear layers (fully connected, no bias, no activation). The weight matrices are learned and **shared across every token position**:

$$
\mathbf{q}_i = \mathbf{x}_i W^Q, \qquad \mathbf{k}_i = \mathbf{x}_i W^K, \qquad \mathbf{v}_i = \mathbf{x}_i W^V
$$

with $$W^Q, W^K \in \mathbb{R}^{d_{\text{model}} \times d_k}$$ and $$W^V \in \mathbb{R}^{d_{\text{model}} \times d_v}$$. Queries and keys must share the dimension $$d_k$$ because we take their dot product; $$d_v$$ is free in principle. In the original paper $$d_k = d_v = 64$$.

**What each vector does:**

- $$\mathbf{q}_i$$ (_query_): what token $$i$$ is looking for.
- $$\mathbf{k}_j$$ (_key_): what token $$j$$ offers, used to match against queries.
- $$\mathbf{v}_j$$ (_value_): the content token $$j$$ actually passes on if it is attended to.

<div id="fig-qkv-projection">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-self-attention/qkv-projection.svg" class="img-fluid rounded z-depth-1" alt="Two token embeddings, each projected into query, key, and value vectors by the same three weight matrices" caption="<strong>Figure 1.</strong> Each embedding $\mathbf{x}_i$ is mapped to $\mathbf{q}_i, \mathbf{k}_i, \mathbf{v}_i$ by the same three learned matrices." %}
</div>

#### Scoring, scaling, softmax, and the context vector

To compute the output $$\mathbf{z}_1$$ for token 1 (`"Thinking"`):

1. **Score:** dot product of $$\mathbf{q}_1$$ with every key. This measures how much token 1 should attend to token $$j$$:

   $$
   s_{1,1} = \mathbf{q}_1 \mathbf{k}_1^\top = 112, \qquad s_{1,2} = \mathbf{q}_1 \mathbf{k}_2^\top = 96
   $$

2. **Scale by $$\sqrt{d_k}$$:** divide by the square root of the _key_ dimension ($$\sqrt{64} = 8$$), **not** $$\sqrt{d_{\text{model}}}$$:

   $$
   112 / 8 = 14, \qquad 96 / 8 = 12
   $$

3. **Softmax over $$j$$:** turn the scaled scores into attention weights $$\alpha_{1,j}$$ that are positive and sum to $$1$$:

   $$
   \alpha_{1,1} = \frac{e^{14}}{e^{14} + e^{12}} = \frac{1}{1 + e^{-2}} \approx 0.88, \qquad \alpha_{1,2} \approx 0.12
   $$

4. **Weighted sum of values:** the output is a blend of the _value_ vectors (not the inputs $$\mathbf{x}_j$$):

   $$
   \mathbf{z}_1 = 0.88\,\mathbf{v}_1 + 0.12\,\mathbf{v}_2
   $$

$$\mathbf{z}_1$$ is the **context vector** for `"Thinking"`: its value vector, enriched with information from the rest of the sequence. Repeat with $$\mathbf{q}_2$$ to get $$\mathbf{z}_2$$. [Figure 2](#fig-attention-steps) puts these numbers side by side.

<div id="fig-attention-steps">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-self-attention/attention-steps.svg" class="img-fluid rounded z-depth-1" alt="Worked attention numbers for the token Thinking: scores 112 and 96, scaled to 14 and 12, softmax weights 0.88 and 0.12, summed into z1" caption="<strong>Figure 2.</strong> Worked numbers for token 1 (<code>&quot;Thinking&quot;</code>), $d_k = 64$, $\sqrt{d_k} = 8$." %}
</div>

<!-- prettier-ignore-start -->

> ##### The confusing part: attention weights vs. weight matrices
>
> Two different things are both called "weights":
>
> - $$W^Q, W^K, W^V$$ are **learned parameters**. They are fixed after training and are the same for every input and every token.
> - $$\alpha_{i,j}$$ are **attention weights**. They are _not_ learned. They are computed fresh for every input from $$\mathbf{q}_i$$ and $$\mathbf{k}_j$$, so the same word gets different weights in different sentences.
>
> Training updates $$W^Q, W^K, W^V$$; that changes what the $$\alpha_{i,j}$$ come out to.
{: .block-danger }

<!-- prettier-ignore-end -->

#### Why divide by $$\sqrt{d_k}$$?

Assume the components of $$\mathbf{q}$$ and $$\mathbf{k}$$ are independent with mean $$0$$ and variance $$1$$. Then

$$
\operatorname{Var}(\mathbf{q}\mathbf{k}^\top) = \operatorname{Var}\Big(\textstyle\sum_{m=1}^{d_k} q_m k_m\Big) = d_k ,
$$

so raw scores grow with $$d_k$$. Large scores push softmax towards a one-hot output, where its gradients are close to zero and learning stalls. Dividing by $$\sqrt{d_k}$$ brings the variance back to $$1$$. This is a variance control, not a normalization of the scores to a fixed range.

#### General and matrix form

For token $$i$$ attending over all $$j \in \{1, \dots, n\}$$:

$$
\begin{equation}
\alpha_{i,j} = \frac{\exp\!\left(\mathbf{q}_i \mathbf{k}_j^\top / \sqrt{d_k}\right)}{\sum_{m=1}^{n} \exp\!\left(\mathbf{q}_i \mathbf{k}_m^\top / \sqrt{d_k}\right)}, \qquad \mathbf{z}_i = \sum_{j=1}^{n} \alpha_{i,j}\, \mathbf{v}_j
\label{eq:attention-token}
\end{equation}
$$

Stacking all tokens as rows ($$Q = XW^Q$$, $$K = XW^K$$, $$V = XW^V$$) gives every $$\mathbf{z}_i$$ in one shot:

$$
\begin{equation}
Z = \text{Attention}(Q, K, V) = \text{softmax}\!\left(\frac{Q K^\top}{\sqrt{d_k}}\right) V
\label{eq:attention-matrix}
\end{equation}
$$

where softmax is applied **row-wise** (each row of weights sums to $$1$$). Shapes:

$$
\underbrace{Q}_{n \times d_k}\;\underbrace{K^\top}_{d_k \times n} = \underbrace{QK^\top}_{n \times n}
\;\xrightarrow{\;\div\sqrt{d_k},\ \text{softmax}\;}\;
\underbrace{A}_{n \times n}\;\underbrace{V}_{n \times d_v} = \underbrace{Z}_{n \times d_v}
$$

Row $$i$$ of $$A$$ holds $$\alpha_{i,1}, \dots, \alpha_{i,n}$$. The $$n \times n$$ score matrix is why attention costs $$O(n^2)$$ in sequence length.

**Decoder (causal) masking.** When generating text, token $$i$$ must not see future tokens. Before the softmax in Equation $$\eqref{eq:attention-matrix}$$, set the scores for $$j > i$$ to $$-\infty$$, so their weights become $$0$$.

### Dimension flow with a toy example

Say a token embedding has $$d_{\text{model}} = 4$$ and we project to $$d_k = d_v = 3$$. Then $$W^Q, W^K, W^V \in \mathbb{R}^{4 \times 3}$$, and each projection is a $$(1 \times 4)(4 \times 3) = (1 \times 3)$$ product ([Figure 3](#fig-dimension-flow)).

<div id="fig-dimension-flow">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-self-attention/dimension-flow.svg" class="img-fluid rounded z-depth-1" alt="A 1 by 4 embedding multiplied by three 4 by 3 weight matrices to give 1 by 3 query, key, and value vectors" caption="<strong>Figure 3.</strong> Dimension flow for one attention head ($d_{\text{model}} = 4 \rightarrow d_k = d_v = 3$)." %}
</div>

Note that a single head's output $$\mathbf{z}_i$$ has dimension $$d_v$$ ($$3$$ here), which is _smaller_ than the input $$d_{\text{model}}$$. Multi-head attention is what brings it back to $$d_{\text{model}}$$ (next section).

### Multi-head attention

One head learns one notion of "relevance". Running $$h$$ heads in parallel, each with its own $$W^Q_\ell, W^K_\ell, W^V_\ell$$, lets the model attend to different relationships at once (e.g. syntax in one head, coreference in another):

$$
\text{head}_\ell = \text{Attention}(XW^Q_\ell,\, XW^K_\ell,\, XW^V_\ell), \qquad
\text{MultiHead}(X) = \text{Concat}(\text{head}_1, \dots, \text{head}_h)\, W^O
$$

with $$W^O \in \mathbb{R}^{h d_v \times d_{\text{model}}}$$. In the original Transformer $$h = 8$$ and $$d_k = d_v = d_{\text{model}} / h = 64$$, so concatenation gives $$8 \times 64 = 512$$ and the output matches $$d_{\text{model}}$$ for the residual connection $$X + \text{MultiHead}(X)$$.

### Key dimension rules for interviews

<div id="tab-dimension-rules" class="caption"><strong>Table 1.</strong> Shapes of every component in one attention layer.</div>

| Component                           | Shape                                                             | Why                                                                                                                             |
| :---------------------------------- | :---------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------ |
| Input embedding $$\mathbf{x}_i$$    | $$1 \times d_{\text{model}}$$                                     | Residual stream width (e.g. $$512$$).                                                                                           |
| $$W^Q, W^K$$ / $$W^V$$              | $$d_{\text{model}} \times d_k$$ / $$d_{\text{model}} \times d_v$$ | Learned, shared across all positions.                                                                                           |
| $$\mathbf{q}_i, \mathbf{k}_i$$      | $$1 \times d_k$$                                                  | Must match so $$\mathbf{q}_i \mathbf{k}_j^\top$$ is defined. $$d_k = d_{\text{model}} / h$$ (e.g. $$64$$).                      |
| $$\mathbf{v}_i$$                    | $$1 \times d_v$$                                                  | Usually $$d_v = d_k$$, but not required.                                                                                        |
| Scores $$QK^\top$$, weights $$A$$   | $$n \times n$$                                                    | One row per query token; each row of $$A$$ sums to $$1$$.                                                                       |
| Scaling factor                      | $$\sqrt{d_k}$$                                                    | Key dimension ($$64 \rightarrow 8$$), not $$d_{\text{model}}$$. Keeps score variance near $$1$$.                                |
| Single-head output $$\mathbf{z}_i$$ | $$1 \times d_v$$                                                  | Smaller than $$d_{\text{model}}$$ on its own.                                                                                   |
| Multi-head output                   | $$1 \times d_{\text{model}}$$                                     | Concatenate $$h$$ heads ($$h d_v = 512$$), then project with $$W^O$$ ($$h d_v \times d_{\text{model}}$$). Needed for $$X + Z$$. |

### Common mistakes

- Dividing by $$\sqrt{d_{\text{model}}}$$ instead of $$\sqrt{d_k}$$.
- Saying the output is a weighted sum of the _inputs_ $$\mathbf{x}_j$$. It is a weighted sum of the _values_ $$\mathbf{v}_j$$.
- Treating $$\alpha_{i,j}$$ as learned parameters. They are computed per input.
- Saying a single head's output has dimension $$d_{\text{model}}$$. Only the multi-head output (after $$W^O$$) does.
- Applying softmax over the whole matrix instead of row by row.

_Next in the series: [LLM Notebook 2: Building and Pretraining a GPT Model]({% post_url 2026-12-13-llm-gpt-from-scratch %})._

### References

- Vaswani, A., Shazeer, N., Parmar, N., Uszkoreit, J., Jones, L., Gomez, A. N., Kaiser, Ł., and Polosukhin, I. (2017). [Attention is all you need](https://arxiv.org/abs/1706.03762). _Advances in Neural Information Processing Systems 30_.
