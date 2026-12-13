---
layout: post
title: "LLM Notebook 2: Building and Pretraining a GPT Model"
date: 2026-12-13 12:00:00 +0530
description: Chapter notes on building GPT-2 from scratch (layer norm, GELU, shortcuts, transformer blocks), generating text, pretraining, decoding, and fine-tuning.
tags: llm transformers gpt pretraining
categories: research-notes
featured: false
giscus_comments: false
related_posts: true
toc:
  sidebar: left
---

_This is the second post in my **LLM Notebooks** series. [Notebook 1]({% post_url 2026-12-13-llm-self-attention %}) covered self-attention; this one builds the full GPT model around it, then trains it and uses it to generate text._

These are chapter summaries of [Raschka (2024)](#references), _Build a Large Language Model (From Scratch)_, Chapters 4 and 5, written in my own words with worked examples, plus notes on fine-tuning open-weight models. All figures are original, and the numbers in the worked examples are computed for these notes. The running configuration is GPT-2 small (124M parameters).

## Chapter 4: Implementing a GPT Model from Scratch

### The Big Picture

A GPT model takes a sequence of tokens and predicts the next one. It is built from three parts stacked on top of each other: **embedding layers** that turn token IDs into vectors, a stack of identical **transformer blocks** whose core is masked multi-head attention, and **output layers** that turn the final vectors back into scores over the vocabulary. Text is generated one token at a time by repeatedly feeding the growing sequence back in.

<div id="fig-gpt-overview">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-gpt-from-scratch/gpt-overview.svg" class="img-fluid rounded z-depth-1" alt="GPT model overview: embedding layers, a stack of transformer blocks with masked multi-head attention, and output layers" caption="<strong>Figure 1.</strong> A GPT model at a glance. The goal is to generate new text one token at a time." %}
</div>

### The Order We Build It In

The chapter starts with a **placeholder backbone** that has the right overall structure but does nothing inside the blocks, then fills in the parts one by one and assembles them.

<div id="fig-build-order">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-gpt-from-scratch/build-order.svg" class="img-fluid rounded z-depth-1" alt="Build order: placeholder backbone, then layer norm, GELU, feed-forward and shortcuts, then the transformer block and final GPT" caption="<strong>Figure 2.</strong> Build order: skeleton first, then the components, then the block, then the full model." %}
</div>

#### The Configuration

All sizes come from one dictionary. For GPT-2 small:

| **Key**          | **Value** | **Meaning**                                                                                                                                                                                                            |
| :--------------- | --------: | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `vocab_size`     |    50,257 | Number of tokens in the BPE tokenizer's vocabulary.                                                                                                                                                                    |
| `context_length` |     1,024 | Maximum number of input tokens the model can see at once (size of the positional embedding).                                                                                                                           |
| `emb_dim`        |       768 | Width of every token vector, $$d_{\text{model}}$$.                                                                                                                                                                     |
| `n_heads`        |        12 | Attention heads per block; each head has $$768/12 = 64$$ dimensions.                                                                                                                                                   |
| `n_layers`       |        12 | Number of transformer blocks.                                                                                                                                                                                          |
| `drop_rate`      |       0.1 | Dropout probability: during training, 10% of hidden units are randomly zeroed to reduce overfitting.                                                                                                                   |
| `qkv_bias`       |   `False` | Whether the $$Q$$, $$K$$, $$V$$ linear layers have a bias. Modern LLMs leave it out; it is switched on later only because OpenAI's GPT-2 weights include it ([Loading Pretrained Weights from OpenAI](#sec-loadgpt2)). |

```python
GPT_CONFIG_124M = {"vocab_size": 50257, "context_length": 1024, "emb_dim": 768,
                   "n_heads": 12, "n_layers": 12, "drop_rate": 0.1, "qkv_bias": False}
```

### Layer Normalization

#### The Idea

Training deep networks is unstable when the outputs (activations) of a layer drift to very large or very small values. **Layer normalization** rescales the activations of each token vector so they have **mean 0 and variance 1**, then lets the model undo this if useful with two learned vectors, a scale $$\boldsymbol{\gamma}$$ and a shift $$\boldsymbol{\beta}$$:

$$
\text{LayerNorm}(\mathbf{h}) = \boldsymbol{\gamma} \odot \frac{\mathbf{h} - \mu}{\sqrt{\sigma^2 + \epsilon}} + \boldsymbol{\beta},
\qquad \mu = \frac{1}{n}\sum_{m=1}^{n} h_m, \qquad \sigma^2 = \frac{1}{n}\sum_{m=1}^{n} (h_m - \mu)^2 .
$$

$$\epsilon$$ is a small constant ($$10^{-5}$$) added to the variance to avoid dividing by zero. $$\boldsymbol{\gamma}$$ starts at all ones and $$\boldsymbol{\beta}$$ at all zeros, so at initialization LayerNorm is a pure standardization.

<div id="fig-layernorm-example">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-gpt-from-scratch/layernorm-example.svg" class="img-fluid rounded z-depth-1" alt="Six activations before and after layer normalization" caption="<strong>Figure 3.</strong> One token's six activations before and after LayerNorm ($\boldsymbol{\gamma} = \mathbf{1}$, $\boldsymbol{\beta} = \mathbf{0}$). The pattern is kept; only the location and spread change." %}
</div>

#### Normalizing Along the Right Dimension

For a tensor of shape `[rows, columns]` = `[tokens, features]`, the statistics must be taken **per row**, across the features of one token. In PyTorch this is `dim=-1` (the last dimension), which works for 2-D and 3-D tensors alike.

<div id="fig-layernorm-dim">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-gpt-from-scratch/layernorm-dim.svg" class="img-fluid rounded z-depth-1" alt="LayerNorm statistics per row with dim=-1 versus per column with dim=0" caption="<strong>Figure 4.</strong> The <code>dim</code> argument. LayerNorm needs <code>dim=-1</code>: one mean and variance per token, computed across its features." %}
</div>

#### Biased Variance (`unbiased=False`)

The implementation computes the variance by dividing by $$n$$ (the number of features), not $$n-1$$:

$$
\sigma^2_{\text{biased}} = \frac{1}{n}\sum_m (h_m - \mu)^2
\qquad\text{vs.}\qquad
s^2_{\text{unbiased}} = \frac{1}{n-1}\sum_m (h_m - \mu)^2 .
$$

Dividing by $$n-1$$ is _Bessel's correction_, which removes the bias of the sample variance as an estimator of a population variance. That is irrelevant here: we are not estimating anything, just rescaling. With $$n = 768$$ the two differ by a factor $$768/767 \approx 1.0013$$, which is negligible. The biased version also matches GPT-2's original implementation, which matters when loading its weights.

```python
class LayerNorm(nn.Module):
    def __init__(self, emb_dim):
        super().__init__()
        self.eps = 1e-5
        self.scale = nn.Parameter(torch.ones(emb_dim))   # gamma
        self.shift = nn.Parameter(torch.zeros(emb_dim))  # beta
    def forward(self, x):
        mean = x.mean(dim=-1, keepdim=True)
        var = x.var(dim=-1, keepdim=True, unbiased=False)
        return self.scale * (x - mean) / torch.sqrt(var + self.eps) + self.shift
```

<!-- prettier-ignore-start -->

> ##### Where LayerNorm sits in GPT-2
>
> GPT-2 uses **Pre-LayerNorm**: LayerNorm is applied *before* the attention module and *before* the feed-forward network inside every block, plus **one final LayerNorm** after the last block. It is not applied after attention inside the block. The original 2017 Transformer used Post-LayerNorm (after the residual add); Pre-LN trains more stably in deep stacks.
>
> LayerNorm also differs from BatchNorm: it normalizes across the features of each token, so it does not depend on batch size and behaves the same in training and inference.
{: .block-danger }

<!-- prettier-ignore-end -->

### Feed-Forward Network with GELU

#### GELU vs. ReLU

ReLU is the classic activation, $$\text{ReLU}(x) = \max(0, x)$$. LLMs use smoother alternatives: **GELU** (Gaussian error linear unit) in GPT-2, and **SwiGLU** (Swish-gated linear unit) in many newer models. GELU weights the input by the probability that a standard normal variable is below it:

$$
\text{GELU}(x) = x \cdot \Phi(x) \;\approx\; 0.5\,x\left(1 + \tanh\!\left[\sqrt{2/\pi}\,\big(x + 0.044715\,x^3\big)\right]\right),
$$

where $$\Phi$$ is the standard normal CDF. GPT-2 was trained with the $$\tanh$$ approximation.

<div id="fig-gelu-vs-relu">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-gpt-from-scratch/gelu-vs-relu.svg" class="img-fluid rounded z-depth-1" alt="GELU and ReLU curves from -3 to 3" caption="<strong>Figure 5.</strong> GELU is smooth everywhere and slightly negative for negative inputs; ReLU has a sharp corner at $0$ and is flat for all $x < 0$." %}
</div>

**Why GELU helps:**

- **Smoothness.** No kink at $$0$$, so gradients change gradually, which tends to make optimization behave better.

- **Negative inputs still count.** ReLU outputs exactly $$0$$ (with zero gradient) for every negative input, so those neurons stop learning. GELU gives a small non-zero output and gradient for negative inputs, so they still contribute, just less than positive ones.

#### The Feed-Forward Module

Each block contains a small two-layer network applied to every token independently. It first **expands** the vector by $$4\times$$, applies GELU, then **projects back** to the original size so the output can be added to the shortcut:

<div id="fig-feed-forward">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-gpt-from-scratch/feed-forward.svg" class="img-fluid rounded z-depth-1" alt="Feed-forward network expanding 768 to 3072 and back to 768" caption="<strong>Figure 6.</strong> Feed-forward network: $768 \to 3072 \to 768$. Input and output shapes match." %}
</div>

```python
class FeedForward(nn.Module):
    def __init__(self, cfg):
        super().__init__()
        d = cfg["emb_dim"]
        self.layers = nn.Sequential(nn.Linear(d, 4 * d), GELU(), nn.Linear(4 * d, d))
    def forward(self, x):
        return self.layers(x)
```

### Shortcut (Residual) Connections

A shortcut connection adds a layer's input to its output, so the layer only has to learn a _correction_:

$$
\mathbf{y} = \mathbf{x} + F(\mathbf{x}) \qquad\Longrightarrow\qquad \frac{\partial \mathbf{y}}{\partial \mathbf{x}} = I + \frac{\partial F}{\partial \mathbf{x}} .
$$

The identity term $$I$$ gives gradients a direct path backwards. Without it, the gradient reaching early layers is a product of many per-layer Jacobians; if they are small, the product shrinks towards zero. This is the **vanishing gradient problem**.

<!-- prettier-ignore-start -->

> ##### Experiment: a 5-layer network with and without shortcuts
>
> Five layers (`Linear` + GELU, width 3, last layer width 1), input $$(1, 0, -1)$$, target $$0$$, squared-error loss. Same random weights in both runs; the plot shows the mean absolute gradient of each layer's weights. Without shortcuts the gradient at layer 1 is about $$4{,}700\times$$ smaller than at layer 5. With shortcuts (added wherever input and output shapes match, i.e. layers 1–4) every layer keeps a usable gradient.
{: .block-warning }

<!-- prettier-ignore-end -->

<div id="fig-shortcut-gradients">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-gpt-from-scratch/shortcut-gradients.svg" class="img-fluid rounded z-depth-1" alt="Bar chart of gradient magnitude per layer with and without shortcut connections, log scale" caption="<strong>Figure 7.</strong> Gradient magnitude per layer (layer 1 is closest to the input). Without shortcuts the gradient decays by roughly $10\times$ per layer going backwards." %}
</div>

### The Transformer Block

The block combines everything: masked multi-head attention and the feed-forward network, each wrapped as

LayerNorm $$\to$$ module $$\to$$ dropout $$\to$$ add shortcut

This ordering, with LayerNorm _before_ each module, is the **Pre-LayerNorm** design.

<div id="fig-transformer-block">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-gpt-from-scratch/transformer-block.svg" class="img-fluid rounded z-depth-1" alt="Pre-LayerNorm transformer block with two shortcut connections" caption="<strong>Figure 8.</strong> One transformer block (Pre-LayerNorm). Input and output have the same shape, so blocks can be stacked." %}
</div>

```python
class TransformerBlock(nn.Module):
    def __init__(self, cfg):
        super().__init__()
        self.att = MultiHeadAttention(d_in=cfg["emb_dim"], d_out=cfg["emb_dim"],
                       context_length=cfg["context_length"], num_heads=cfg["n_heads"],
                       dropout=cfg["drop_rate"], qkv_bias=cfg["qkv_bias"])
        self.ff = FeedForward(cfg)
        self.norm1, self.norm2 = LayerNorm(cfg["emb_dim"]), LayerNorm(cfg["emb_dim"])
        self.drop_shortcut = nn.Dropout(cfg["drop_rate"])
    def forward(self, x):
        shortcut = x                                   # attention sub-block
        x = self.drop_shortcut(self.att(self.norm1(x)))
        x = x + shortcut
        shortcut = x                                   # feed-forward sub-block
        x = self.drop_shortcut(self.ff(self.norm2(x)))
        return x + shortcut
```

<!-- prettier-ignore-start -->

> ##### Why the shape never changes
>
> Each token enters as a 768-dimensional vector and leaves as one. Attention mixes in information from earlier tokens; the FFN transforms each vector; the shortcuts and LayerNorms keep the scale under control. Preserving the shape is what lets 12 (or 48) blocks be stacked with no adapters in between.
{: .block-tip }

<!-- prettier-ignore-end -->

### Coding the GPT Model

<div id="fig-gpt-model">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-gpt-from-scratch/gpt-model.svg" class="img-fluid rounded z-depth-1" alt="Full GPT model from token IDs to logits" caption="<strong>Figure 9.</strong> The full GPT model. Only the transformer block is repeated; everything else appears once." %}
</div>

```python
class GPTModel(nn.Module):
    def __init__(self, cfg):
        super().__init__()
        self.tok_emb = nn.Embedding(cfg["vocab_size"], cfg["emb_dim"])
        self.pos_emb = nn.Embedding(cfg["context_length"], cfg["emb_dim"])
        self.drop_emb = nn.Dropout(cfg["drop_rate"])
        self.trf_blocks = nn.Sequential(*[TransformerBlock(cfg) for _ in range(cfg["n_layers"])])
        self.final_norm = LayerNorm(cfg["emb_dim"])
        self.out_head = nn.Linear(cfg["emb_dim"], cfg["vocab_size"], bias=False)
    def forward(self, in_idx):
        b, n = in_idx.shape
        x = self.tok_emb(in_idx) + self.pos_emb(torch.arange(n, device=in_idx.device))
        x = self.trf_blocks(self.drop_emb(x))
        return self.out_head(self.final_norm(x))      # logits
```

#### The Two Embedding Tables {#sec-embeddings}

`nn.Embedding(num_embeddings, embedding_dim)` is a **learnable lookup table**: a weight matrix of shape `(num_embeddings, embedding_dim)`. Passing it integer IDs simply returns the matching **rows**. This gives exactly the same result as multiplying a one-hot vector by the weight matrix, without doing the multiplication:

$$
\underbrace{\mathbf{e}_i}_{1 \times V\ \text{one-hot}} \; \underbrace{W}_{V \times D} = W[i,\,:\,] \qquad \text{(row } i \text{ of } W\text{)}.
$$

Multiplying by a vector that is all zeros except one $$1$$ wastes $$V \times D$$ multiplications to select one row; the lookup just indexes it. During training, only the rows that were looked up receive gradients.

`GPTModel` has **two** tables, because token identity and token position are stored separately and then added:

1.  `self.tok_emb = nn.Embedding(cfg["vocab_size"], cfg["emb_dim"])`: one row per vocabulary entry; maps each **token ID** to a vector of size `emb_dim`. Shape $$50{,}257 \times 768$$.

2.  `self.pos_emb = nn.Embedding(cfg["context_length"], cfg["emb_dim"])`: one row per **position** $$0, 1, \dots, \texttt{seq\_len} - 1$$; maps each position to a vector of size `emb_dim`. Shape $$1{,}024 \times 768$$.

<div id="fig-embedding-lookup">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-gpt-from-scratch/embedding-lookup.svg" class="img-fluid rounded z-depth-1" alt="Token and position embedding lookups added together for a toy vocabulary" caption="<strong>Figure 10.</strong> Two lookups and an addition, on a toy vocabulary of 6 tokens with $D = 3$. &quot;The cat sat&quot; has IDs $[5, 1, 4]$: the token table returns rows 5, 1, 4; the position table returns rows 0, 1, 2; their sum is what enters the first transformer block. The same word at a different position would get the same token row but a different position row." %}
</div>

**Shapes in the forward pass** (batch of $$B$$ sequences, $$T$$ tokens each):

```python
tok_embeds = self.tok_emb(in_idx)                                # (B, T) IDs -> (B, T, D)
pos_embeds = self.pos_emb(torch.arange(T, device=in_idx.device)) # positions 0..T-1 -> (T, D)
x = tok_embeds + pos_embeds                                      # broadcast over B -> (B, T, D)
x = self.drop_emb(x)
```

- The position table is shared by every sequence in the batch, so its $$(T, D)$$ output is **broadcast** across the $$B$$ dimension.

- GPT-2's position vectors are **learned**, like the token vectors, unlike the fixed sine/cosine encodings of the original Transformer.

- The position table only has `context_length` $$= 1{,}024$$ rows. There is no vector for position 1,024 or beyond, which is why generation crops the input to the last `context_length` tokens ([Generating Text](#sec-generate)).

<!-- prettier-ignore-start -->

> ##### Code check: a duplicated line
>
> If `self.drop_emb = nn.Dropout(cfg["drop_rate"])` appears twice on consecutive lines in `__init__`, nothing breaks: the second assignment simply replaces the first, so the model still has exactly one dropout module. It is harmless but redundant, and can be deleted.
{: .block-danger }

<!-- prettier-ignore-end -->

#### Counting Parameters and Memory

| **Component**                          | **Calculation**                                      |  **Parameters** |
| :------------------------------------- | :--------------------------------------------------- | --------------: |
| Token embedding                        | $$50{,}257 \times 768$$                              |      38,597,376 |
| Positional embedding                   | $$1{,}024 \times 768$$                               |         786,432 |
| One block: $$W_q, W_k, W_v$$ (no bias) | $$3 \times 768^2$$                                   |       1,769,472 |
| &emsp;attention output projection      | $$768^2 + 768$$                                      |         590,592 |
| &emsp;feed-forward                     | $$(768 \cdot 3072 + 3072) + (3072 \cdot 768 + 768)$$ |       4,722,432 |
| &emsp;two LayerNorms                   | $$2 \times (768 + 768)$$                             |           3,072 |
| &emsp;**block total**                  |                                                      |       7,085,568 |
| 12 blocks                              | $$12 \times 7{,}085{,}568$$                          |      85,026,816 |
| Final LayerNorm                        | $$768 + 768$$                                        |           1,536 |
| Output head                            | $$768 \times 50{,}257$$                              |      38,597,376 |
| **Total**                              |                                                      | **163,009,536** |

- **Why "124M" and not 163M?** The original GPT-2 uses **weight tying**: the output head reuses the token-embedding matrix (both are $$50{,}257 \times 768$$). Subtracting one copy gives $$163{,}009{,}536 - 38{,}597{,}376 = 124{,}412{,}160 \approx 124$$M. The two embedding-sized matrices alone are almost half of all parameters.

- **Memory.** At 32-bit floats (4 bytes each):

  $$
  163{,}009{,}536 \times 4 = 652{,}038{,}144 \text{ bytes}, \qquad 652{,}038{,}144 / 1024^2 \approx 621.83\text{ MB}.
  $$

  Even a "small" LLM needs over half a gigabyte just to store its weights, before activations, gradients, and optimizer state during training.

**GPT-2 family.** Only the sizes change; the code is identical.

| **Model**    |  **Parameters** | `emb_dim` | `n_layers` | `n_heads` |
| :----------- | --------------: | --------: | ---------: | --------: |
| GPT-2 small  |            124M |       768 |         12 |        12 |
| GPT-2 medium |            355M |     1,024 |         24 |        16 |
| GPT-2 large  |            774M |     1,280 |         36 |        20 |
| GPT-2 XL     | $$\approx$$1.5B |     1,600 |         48 |        25 |

### Generating Text {#sec-generate}

The model outputs logits of shape `[batch_size, num_tokens, vocab_size]`. To turn that into text, one step of generation does the following:

<div id="fig-generation-step">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-gpt-from-scratch/generation-step.svg" class="img-fluid rounded z-depth-1" alt="One text generation step from encoding to decoding" caption="<strong>Figure 11.</strong> One generation step. Only the last row of the logits matters: it scores the token that comes after the whole input." %}
</div>

| **Iteration** | **Input context**      | **Generated token** |
| :-----------: | :--------------------- | :------------------ |
|       1       | The cat sat            | **on**              |
|       2       | The cat sat on         | **the**             |
|       3       | The cat sat on the     | **mat**             |
|       4       | The cat sat on the mat | **.**               |

<div class="caption">Autoregressive generation: each new token is appended and the context grows by one per iteration.</div>

```python
def generate_text_simple(model, idx, max_new_tokens, context_size):
    for _ in range(max_new_tokens):
        idx_cond = idx[:, -context_size:]            # crop to the supported context length
        with torch.no_grad():
            logits = model(idx_cond)
        logits = logits[:, -1, :]                      # last position only: [batch, vocab]
        probas = torch.softmax(logits, dim=-1)
        idx_next = torch.argmax(probas, dim=-1, keepdim=True)
        idx = torch.cat((idx, idx_next), dim=1)        # append and repeat
    return idx
```

If the input grows past `context_length` (1,024), only the most recent 1,024 tokens are kept. An **untrained** model generates gibberish here, because its weights are random; Chapter 5 trains it.

<!-- prettier-ignore-start -->

> ##### Q: Why convert logits with softmax? Can't we just pick the largest logit?
>
> For picking the single most likely token, yes. Softmax is strictly increasing, so the largest logit is also the largest probability: `argmax(softmax(z)) == argmax(z)`. Taking `torch.argmax` on the logits directly gives identical results. This is **greedy decoding**.
>
> Softmax is still needed whenever we want actual probabilities:
>
> -   to **sample** the next token instead of always taking the top one (temperature, top-$$k$$; [Decoding Strategies to Control Randomness](#sec-decoding));
>
> -   to compute the **training loss**, which needs the probability of the correct token ([Calculating the Text Generation Loss](#sec-loss)).
{: .block-tip }

<!-- prettier-ignore-end -->

<!-- prettier-ignore-start -->

> ##### Q: What if the model predicts the wrong next word? Is that word fed back in?
>
> **At generation time, yes.** Whatever token is chosen is appended and becomes part of the input for every later step, so errors can compound. **During training, no.** The model always receives the true text (*teacher forcing*); a wrong prediction only produces a larger loss. [Pretraining vs. Inference: How Predictions and Mistakes Flow](#sec-trainvsinfer) compares the two in detail.
{: .block-tip }

<!-- prettier-ignore-end -->

## Chapter 5: Pretraining on Unlabeled Data

### Where Pretraining Fits

<div id="fig-llm-stages">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-gpt-from-scratch/llm-stages.svg" class="img-fluid rounded z-depth-1" alt="Three stages of building an LLM: building, pretraining into a foundation model, and fine-tuning" caption="<strong>Figure 12.</strong> The three stages. This chapter covers pretraining (step 4): the training loop, evaluation, saving and loading weights, and loading OpenAI's GPT-2 weights." %}
</div>

**Pretraining** means training on raw, unlabeled text with one objective: predict the next token. No human labels are needed; the text itself provides the targets.

### Calculating the Text Generation Loss {#sec-loss}

#### Inputs and Targets

The targets are simply the inputs **shifted one position to the left**. Every position is a separate training example: given everything up to here, predict the next token.

<div id="fig-inputs-targets">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-gpt-from-scratch/inputs-targets.svg" class="img-fluid rounded z-depth-1" alt="Inputs and targets offset by one token" caption="<strong>Figure 13.</strong> Inputs and targets come from the same text, offset by one token." %}
</div>

#### From Logits to Loss, Step by Step

For each position: turn the logits into probabilities, look up the probability the model gave to the _correct_ token, take its log, average over all positions, and negate. The result is the **cross-entropy loss**:

$$
\mathcal{L} = -\frac{1}{N}\sum_{t=1}^{N} \log p_\theta\big(x_{t+1} \mid x_1, \dots, x_t\big)
$$

<!-- prettier-ignore-start -->

> ##### Worked example: toy vocabulary of 6 tokens
>
> Vocabulary: (*a, cat, mat, on, sat, the*). Input "the cat sat", targets "cat sat on".
>
> | **Step** | **Input** | **Probabilities over** (a, cat, mat, on, sat, the) | **Target** | $$p_{\text{target}}$$ | $$\log p$$ |
> |:--------:|:----------|:---------------------------------------------------|:----------:|:-------------------:|:--------:|
> |    1     | the       | (0.08, **0.50**, 0.07, 0.08, 0.17, 0.10)           |    cat     |        0.504        | $$-0.686$$ |
> |    2     | cat       | (0.06, 0.09, 0.07, 0.08, **0.64**, 0.06)           |    sat     |        0.641        | $$-0.444$$ |
> |    3     | sat       | (0.11, 0.10, 0.09, **0.48**, 0.09, 0.14)           |     on     |        0.478        | $$-0.738$$ |
>
> 1.  **Logits** from the model (one row per position), then **softmax** gives the probabilities above.
>
> 2.  **Target probabilities:** pick the entry of the correct token in each row: $$(0.504,\ 0.641,\ 0.478)$$.
>
> 3.  **Log probabilities:** $$(-0.686,\ -0.444,\ -0.738)$$.
>
> 4.  **Average:** $$-0.623$$.
>
> 5.  **Negate:** cross-entropy $$\mathcal{L} = 0.623$$.
>
> Training pushes each target probability towards $$1$$, i.e. each $$\log p$$ towards $$0$$, i.e. the loss towards $$0$$.
{: .block-warning }

<!-- prettier-ignore-end -->

In PyTorch, `cross_entropy` does steps 2–5 (and the softmax) in one call. It expects 2-D logits, so the batch and token dimensions are flattened together:

```python
logits = model(input_batch)                                  # [batch, tokens, vocab]
loss = torch.nn.functional.cross_entropy(
    logits.flatten(0, 1),                                    # [batch*tokens, vocab]
    target_batch.flatten())                                  # [batch*tokens]
```

**Sanity check:** an untrained model spreads probability roughly evenly over all $$50{,}257$$ tokens, so its loss starts near $$-\log(1/50257) = \ln 50257 \approx 10.8$$.

#### Perplexity

Perplexity is the exponential of the cross-entropy loss:

$$
\text{Perplexity} = e^{\mathcal{L}} .
$$

It is easier to interpret: roughly, **the number of tokens the model is effectively choosing between** at each step. A perfect model has perplexity $$1$$. In the toy example, $$e^{0.623} \approx 1.86$$. An untrained GPT-2 has perplexity around $$e^{10.8} \approx 50{,}000$$, i.e. about the whole vocabulary: it has no idea. Perplexity measures how well the model's predicted distribution matches the actual next tokens in the data.

### Training and Validation Set Losses

The text is split into a **training set** (e.g. 90%) and a **validation set** (the remaining 10%). Both are cut into fixed-length chunks (e.g. `context_length` tokens) by a data loader that produces input–target pairs as above. The model learns only from the training set; the validation loss measures how well it generalizes to text it has not seen.

<div id="fig-train-val-loss">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-gpt-from-scratch/train-val-loss.svg" class="img-fluid rounded z-depth-1" alt="Schematic training and validation loss curves showing overfitting" caption="<strong>Figure 14.</strong> Schematic (not real data) of the usual pattern: both losses fall at first; then training loss keeps falling while validation loss flattens or rises. The growing gap means the model is memorizing the training text." %}
</div>

On a tiny training set, the model quickly memorizes it: training loss drops near zero while validation loss stays high, and generated text starts copying training passages verbatim. Real pretraining uses billions of tokens, so each token is seen only about once.

### Batch Processing {#sec-batch}

**Core idea:** batching stacks several examples into one tensor so the GPU computes each layer for all of them at once, instead of a Python loop running the model once per example. A matrix multiply over 8 sequences takes barely longer than over 1, because the hardware is built for large parallel arithmetic.

#### Tensor Shapes

- **Images:** `(B, C, H, W)`: $$B$$ images, each with $$C$$ channels (3 for RGB) and height $$\times$$ width $$H \times W$$.

- **LLM tokens:** `(B, T, D)`: $$B$$ sequences, each with $$T$$ tokens, each token a $$D$$-dimensional vector ($$D = d_{\text{model}}= 768$$ in GPT-2 small). Before the embedding layer the batch is just token IDs, shape `(B, T)`; the output logits are `(B, T, vocab_size)`.

<div id="fig-batch-shapes">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-gpt-from-scratch/batch-shapes.svg" class="img-fluid rounded z-depth-1" alt="Batch tensor shapes for images and LLM activations" caption="<strong>Figure 15.</strong> A batch is a stack of examples along a new first dimension $B$. Each LLM sequence is a $T \times D$ matrix: one row per token (highlighted: the token &quot;The&quot;, a vector of $D$ numbers)." %}
</div>

#### Batch Size vs. Context Length

These are **independent** settings:

- `context_length` is a property of the _model_: the maximum number of tokens one sequence can have (it sets the size of the positional embedding). Every sequence length $$T$$ must satisfy $$T \le$$ `context_length`. Within one batch all sequences share the same $$T$$ (training chunks are cut to equal length; otherwise shorter ones are padded).

- Batch size $$B$$ is a _training_ choice, limited mainly by GPU memory, and it affects gradient quality: the gradient is averaged over more examples, so it is less noisy, but each update costs more.

Memory grows with both. Activations scale with $$B \cdot T$$, and the attention score matrices with $$B \cdot h \cdot T^2$$ ($$h$$ = number of heads).

<!-- prettier-ignore-start -->

> ##### Worked example: GPT-2 small, $$B = 8$$, $$T = 1024$$
>
> -   Activations entering a block: $$8 \times 1024 \times 768 = 6{,}291{,}456$$ values $$\approx 24$$ MB in fp32.
>
> -   Attention scores in *one* layer: $$8 \times 12 \times 1024 \times 1024 = 100{,}663{,}296$$ values $$\approx 384$$ MB in fp32.
>
> Doubling $$B$$ doubles both. Doubling $$T$$ to 2048 quadruples the attention scores ($$\approx 1.5$$ GB per layer). This is why long contexts are expensive, and why practical implementations use memory-saving attention kernels (e.g. FlashAttention) that never store the full score matrix.
{: .block-warning }

<!-- prettier-ignore-end -->

When the batch size you want does not fit in memory, **gradient accumulation** runs several smaller batches, adds up their gradients, and updates the weights once, which behaves like one large batch.

#### Within One Step vs. Across Steps

- **Within one training step:** all $$B$$ sequences go through the forward pass together. The loss is averaged over all $$B \times T$$ token predictions (that is what `cross_entropy` on `logits.flatten(0, 1)` does), one backward pass computes the gradients, and the weights are updated **once**.

- **Across steps:** the next batch is loaded and the process repeats with the updated weights. One pass over all batches in the training set is one **epoch**.

```python
for input_batch, target_batch in train_loader:      # sequential over batches
    # input_batch: (B, T) token IDs, e.g. (8, 1024)
    logits = model(input_batch)                      # (B, T, vocab): all B*T positions at once
    loss = F.cross_entropy(logits.flatten(0, 1), target_batch.flatten())  # mean over B*T
    optimizer.zero_grad(); loss.backward(); optimizer.step()             # one update per batch
```

#### What Runs in Parallel, What Runs in Sequence

<div id="fig-parallel-vs-sequential">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-gpt-from-scratch/parallel-vs-sequential.svg" class="img-fluid rounded z-depth-1" alt="What runs in parallel during training versus generation" caption="<strong>Figure 16.</strong> Top: a training step processes a whole $B \times T$ block at once; batches run one after another. Bottom: generation processes the prompt in one parallel pass (<em>prefill</em>), then adds one token per step for all $B$ sequences together." %}
</div>

| **Parallel**                                                                                                  | **Sequential**                                                                                       |
| :------------------------------------------------------------------------------------------------------------ | :--------------------------------------------------------------------------------------------------- |
| Across the $$B$$ examples in a batch                                                                          | Across batches (one weight update after another)                                                     |
| Across the $$T$$ tokens of a sequence during training, and during _prefill_ (reading the prompt) at inference | Across new tokens $$t = 1, 2, 3, \dots$$ during generation, because each one depends on the previous |
| Across the $$h$$ attention heads                                                                              | Across the layers of the model (block 2 needs block 1's output)                                      |

#### Heads in Parallel: the Reshape

Multi-head attention runs all heads at once by turning "heads" into another batch-like dimension. The $$D = 768$$ features of each token are split into $$h = 12$$ heads of $$d_h = 64$$, and the head axis is moved in front of the token axis:

<div id="fig-multihead-reshape">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-gpt-from-scratch/multihead-reshape.svg" class="img-fluid rounded z-depth-1" alt="Reshaping (B, T, D) into (B, h, T, d_h) for multi-head attention" caption="<strong>Figure 17.</strong> Reshaping for multi-head attention. After attention, the steps are reversed (transpose back, then merge the heads into $D$) before the output projection." %}
</div>

<!-- prettier-ignore-start -->

> ##### Two different letters $$H$$
>
> In image tensors `(B, C, H, W)`, $$H$$ is the image *height*. For attention heads these notes use a lowercase $$h$$ (`n_heads`) to avoid mixing the two up.
{: .block-danger }

<!-- prettier-ignore-end -->

### Training an LLM

The pretraining loop is the standard PyTorch training loop:

<div id="fig-training-loop">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-gpt-from-scratch/training-loop.svg" class="img-fluid rounded z-depth-1" alt="Training loop steps for each epoch and batch" caption="<strong>Figure 18.</strong> The training loop. Steps 3–6 run once per batch; 7–8 run every so often." %}
</div>

```python
def train_model_simple(model, train_loader, val_loader, optimizer, device,
                       num_epochs, eval_freq, eval_iter, start_context, tokenizer):
    train_losses, val_losses, tokens_seen, global_step = [], [], [], -1
    for epoch in range(num_epochs):
        model.train()                                   # dropout on
        for input_batch, target_batch in train_loader:
            optimizer.zero_grad()                       # 3
            loss = calc_loss_batch(input_batch, target_batch, model, device)  # 4
            loss.backward()                             # 5
            optimizer.step()                            # 6
            global_step += 1
            if global_step % eval_freq == 0:            # 7
                tr, va = evaluate_model(model, train_loader, val_loader, device, eval_iter)
                train_losses.append(tr); val_losses.append(va)
        generate_and_print_sample(model, tokenizer, device, start_context)  # 8
    return train_losses, val_losses
```

The book trains with the **AdamW** optimizer (Adam with decoupled weight decay). `evaluate_model` switches to `model.eval()` and `torch.no_grad()` while computing the losses, then back to `model.train()`.

### Pretraining vs. Inference: How Predictions and Mistakes Flow {#sec-trainvsinfer}

**Core question:** when predicting the next token, does the model feed its _own_ prediction back in, or the _actual_ text?

- **Pretraining:** it uses the actual tokens from the dataset (**teacher forcing**). A wrong prediction is scored by the loss and drives a weight update; it is _never_ fed in as the input for the next position.

- **Inference (generation):** it appends its own predicted tokens one by one, because the future text does not exist yet.

#### Pretraining: Every Position Sees the True History

<div id="fig-teacher-forcing">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-gpt-from-scratch/teacher-forcing.svg" class="img-fluid rounded z-depth-1" alt="Teacher forcing: each position receives the true previous tokens" caption="<strong>Figure 19.</strong> Teacher forcing. At position 2 the model's top guess is &quot;is&quot; (it gave the true &quot;sat&quot; only $p = 0.04$), so that position has a large loss ($-\ln 0.04 = 3.22$). But the input at position 3 is still the real &quot;sat&quot;; the guess is only used for scoring." %}
</div>

All positions are computed **in parallel** in a single forward pass. The causal mask ensures each prediction depends only on the true tokens before it, so the whole sequence gives $$n$$ training examples at once.

#### Inference: The Model Builds on Its Own Outputs

<div id="fig-autoregressive-drift">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-gpt-from-scratch/autoregressive-drift.svg" class="img-fluid rounded z-depth-1" alt="Autoregressive generation drifting after an early wrong token" caption="<strong>Figure 20.</strong> Autoregressive generation. Each output is appended to the context. The model has no true continuation to fall back on, so an early wrong token stays in the context and shapes everything after it." %}
</div>

Generation is **sequential**: one token per step, until an end-of-sequence token is produced or a maximum number of new tokens is reached. (Real systems cache the keys and values of earlier tokens, the _KV cache_, so each step only computes the new position; but the steps themselves still run one after another.)

#### Side-by-Side Comparison

| **Dimension**         | **Pretraining (teacher forcing)**                                                                              | **Inference (autoregressive loop)**                                                |
| :-------------------- | :------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------- |
| Next-step input       | Ground-truth tokens from the training dataset                                                                  | Prompt tokens + the model's previously predicted tokens                            |
| On a wrong prediction | Loss is computed and weights are updated; the next position still receives the true dataset token              | The wrong token stays in the context and influences all later predictions          |
| Execution mode        | Parallel across all sequence positions in one forward pass                                                     | Sequential, one token per step, until a stop token or token limit                  |
| Main risk / trade-off | Fast, stable learning, but causes **exposure bias**: the model rarely practices recovering from its own errors | Natural open-ended generation, but early mistakes can compound into off-track text |

<!-- prettier-ignore-start -->

> ##### Key takeaway
>
> **During training**, the goal is to learn accurate next-token probabilities at every position, efficiently, using the true context.
>
> **During inference**, the model builds the sequence step by step from its own outputs, so any early error becomes part of the context for everything that follows.
{: .block-tip }

<!-- prettier-ignore-end -->

**Why not train on the model's own predictions?** It would make training sequential (no parallel forward pass) and, early on, the model's guesses are nearly random, so it would learn from garbage context. Methods such as _scheduled sampling_ mix in model predictions to reduce exposure bias, but standard LLM pretraining uses plain teacher forcing; in practice large models, good decoding strategies ([Decoding Strategies to Control Randomness](#sec-decoding)), and later fine-tuning keep compounding errors in check.

### Decoding Strategies to Control Randomness {#sec-decoding}

Greedy decoding (`argmax`) always picks the most likely token, so the same prompt always gives the same, often repetitive, text. Two techniques add controlled variety.

#### Sampling Instead of Argmax

Replace `torch.argmax` with `torch.multinomial(probs, num_samples=1)`: draw the next token at random, **in proportion to its probability**. The most likely token is still picked most often, but others get a chance, which gives more diverse text.

#### Temperature Scaling

Divide the logits by a temperature $$T > 0$$ before the softmax:

$$
p_i = \frac{e^{z_i / T}}{\sum_j e^{z_j / T}}
$$

- $$T = 1$$: no change; sample from the model's own probabilities.

- $$T < 1$$: sharper, more confident distribution. As $$T \to 0$$ it becomes greedy decoding.

- $$T > 1$$: flatter, closer to uniform. More variety, but also more nonsense.

<!-- prettier-ignore-start -->

> ##### Worked example: "The cat sat on the \_\_\_"
>
> Logits for seven candidates: mat $$5.0$$, sofa $$3.2$$, floor $$3.8$$, roof $$1.5$$, bed $$3.0$$, moon $$0.2$$, piano $$-0.5$$.
{: .block-warning }

<!-- prettier-ignore-end -->

<div id="fig-temperature">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-gpt-from-scratch/temperature.svg" class="img-fluid rounded z-depth-1" alt="Next-token probabilities at temperatures 0.1, 1 and 5" caption="<strong>Figure 21.</strong> Same logits, three temperatures. $T = 0.1$ puts essentially all mass on &quot;mat&quot; (greedy); $T = 5$ makes even &quot;piano&quot; a 7.6% pick." %}
</div>

#### Top-$$k$$ Sampling

Temperature alone can still pick absurd tokens from the long tail. **Top-$$k$$ sampling** keeps only the $$k$$ highest logits, sets the rest to $$-\infty$$, then applies the softmax. Non-top-$$k$$ tokens get probability exactly $$0$$, and the remaining $$k$$ probabilities sum to $$1$$ (the same $$-\infty$$ trick as the causal mask).

<div id="fig-top-k">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-gpt-from-scratch/top-k.svg" class="img-fluid rounded z-depth-1" alt="Top-3 sampling: logits, masked logits, and softmax probabilities" caption="<strong>Figure 22.</strong> Top-$k$ with $k = 3$: only &quot;mat&quot;, &quot;floor&quot;, and &quot;sofa&quot; survive." %}
</div>

Top-$$k$$ and temperature combine: first restrict to the top $$k$$, then divide by $$T$$, softmax, and sample. With $$k = 3$$ and $$T = 0.7$$ the example becomes $$(0.796,\ 0.061,\ 0.143)$$ for (mat, sofa, floor).

```python
def generate(model, idx, max_new_tokens, context_size, temperature=0.0, top_k=None, eos_id=None):
    for _ in range(max_new_tokens):
        with torch.no_grad():
            logits = model(idx[:, -context_size:])[:, -1, :]
        if top_k is not None:                          # keep only the top-k logits
            top_logits, _ = torch.topk(logits, top_k)
            logits = torch.where(logits < top_logits[:, -1:], torch.tensor(float("-inf")), logits)
        if temperature > 0.0:                          # sample
            probs = torch.softmax(logits / temperature, dim=-1)
            idx_next = torch.multinomial(probs, num_samples=1)
        else:                                          # greedy
            idx_next = torch.argmax(logits, dim=-1, keepdim=True)
        if eos_id is not None and idx_next.item() == eos_id:
            break                                      # stop at end-of-sequence
        idx = torch.cat((idx, idx_next), dim=1)
    return idx
```

### Saving and Loading Model Weights

Save the `state_dict` (a dictionary from layer names to weight tensors), not the whole Python object. To resume training later, also save the optimizer state: AdamW keeps running averages for every parameter.

```python
torch.save({"model_state_dict": model.state_dict(),
            "optimizer_state_dict": optimizer.state_dict()}, "model_and_optimizer.pth")

checkpoint = torch.load("model_and_optimizer.pth", map_location=device)
model = GPTModel(GPT_CONFIG_124M)                       # architecture must match
model.load_state_dict(checkpoint["model_state_dict"])
optimizer.load_state_dict(checkpoint["optimizer_state_dict"])
model.eval()                                             # inference: dropout off
```

`model.eval()` switches the model to evaluation mode, which disables dropout; `model.train()` switches it back on.

### Loading Pretrained Weights from OpenAI {#sec-loadgpt2}

Pretraining at GPT-2 scale is expensive, so instead we load the weights OpenAI released. Here "weights" means the tensors stored in the `.weight` (and `.bias`) attributes of layers such as `nn.Linear` and `nn.Embedding`, i.e. what `model.parameters()` returns.

The download gives two Python dictionaries:

- `settings`: the architecture, like our config (`n_vocab`, `n_ctx`, `n_embd`, `n_head`, `n_layer`).

- `params`: the actual weight arrays (`wte`, `wpe`, `blocks`, and the final LayerNorm `g`, `b`).

**Steps to use them:**

1.  Update the config to match: `context_length = 1024` and `qkv_bias = True`. OpenAI used bias vectors in the $$Q$$, $$K$$, $$V$$ layers; modern LLMs drop them because they do not improve results, but the shapes must match to load the weights.

2.  Build a `GPTModel` with that config. Its weights start random.

3.  Overwrite every random tensor with the matching OpenAI tensor, using a helper that **checks the shapes** first:

```python
def assign(left, right):
    if left.shape != right.shape:
        raise ValueError(f"Shape mismatch. Left: {left.shape}, Right: {right.shape}")
    return torch.nn.Parameter(torch.tensor(right))
```

| **Our model**                   | **GPT-2 `params`**       | **Note**                                                |
| :------------------------------ | :----------------------- | :------------------------------------------------------ |
| `tok_emb.weight`                | `wte`                    | token embeddings                                        |
| `pos_emb.weight`                | `wpe`                    | positional embeddings                                   |
| `att.W_query/W_key/W_value`     | `attn.c_attn` (w, b)     | one fused matrix, split into 3 along the last axis      |
| `att.out_proj`                  | `attn.c_proj`            | attention output projection                             |
| `ff.layers[0]`, `ff.layers[2]`  | `mlp.c_fc`, `mlp.c_proj` | FFN expand / project back                               |
| `norm1`, `norm2` (scale, shift) | `ln_1`, `ln_2` (g, b)    | $$\boldsymbol{\gamma}$$ = g, $$\boldsymbol{\beta}$$ = b |
| `final_norm`                    | `g`, `b`                 | final LayerNorm                                         |
| `out_head.weight`               | `wte`                    | weight tying: reuse token embeddings                    |

OpenAI stored linear weights as `(in, out)`, while `nn.Linear.weight` is `(out, in)`, so those matrices are transposed (`.T`) when assigned. After loading, the model generates coherent text, which also confirms that our architecture matches GPT-2 exactly.

## Fine-Tuning Open-Weight Models & Hugging Face

### The Architecture Must Match the Weights

Fine-tuning always needs an instantiated model whose architecture matches the pretrained weights, so every saved tensor lands in the right layer and the forward pass can run. A checkpoint is only a dictionary of named tensors; without the matching code it is just numbers. This is exactly what we did by hand with GPT-2 in [Loading Pretrained Weights from OpenAI](#sec-loadgpt2).

You do **not** have to write the architecture yourself unless you are building a custom model from scratch or changing the architecture.

### How the Approaches Compare

| **Approach**                                                  | **What you do**                                                                                                     | **What happens**                                                                                              |
| :------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------ |
| High-level libraries (`transformers`, PEFT, Unsloth, Axolotl) | Pass a model ID or checkpoint path.                                                                                 | The library reads `config.json`, builds the matching architecture class, and loads the weights automatically. |
| Custom or modified architectures                              | Start from a base model or config and attach or replace modules (classification head, reward head, adapter layers). | Pretrained parts load as usual; **new modules start with random weights**.                                    |
| Raw PyTorch, no model hub                                     | Write the `nn.Module` yourself with matching layer names and shapes.                                                | Call `load_state_dict(...)`; any name or shape mismatch fails (this is what Chapter 5 did).                   |

### What Hugging Face Does for You

<div id="fig-from-pretrained">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-gpt-from-scratch/from-pretrained.svg" class="img-fluid rounded z-depth-1" alt="from_pretrained steps: read config, build skeleton, load weights" caption="<strong>Figure 23.</strong> <code>from_pretrained</code> automates the three steps we did manually for GPT-2." %}
</div>

```python
from transformers import AutoModelForCausalLM, AutoTokenizer
tokenizer = AutoTokenizer.from_pretrained("gpt2")
model = AutoModelForCausalLM.from_pretrained("gpt2")    # config + architecture + weights
```

### Practical Gotchas

- **Shape and key mismatches.** Changing the number of layers or any dimension breaks direct weight loading unless handled on purpose (e.g. loading with `strict=False` and initializing the rest).

- **Randomly initialized additions.** A newly added head starts untrained and must be trained on the task.

- **PEFT / LoRA.** The base weights stay **frozen**; only small low-rank adapter matrices are trained (below).

- **`trust_remote_code=True`.** Needed only when a model repository ships its own modeling code (via `auto_map` in its config). It runs that code on your machine, so only enable it for sources you trust.

#### LoRA in One Picture

Instead of updating a large weight matrix $$W \in \mathbb{R}^{d \times k}$$, LoRA learns a low-rank update and adds it:

$$
W' = W + \frac{\alpha}{r}\, B A, \qquad B \in \mathbb{R}^{d \times r},\ A \in \mathbb{R}^{r \times k},\ r \ll \min(d, k).
$$

$$B$$ starts at zero, so at the start $$W' = W$$ and the model behaves exactly like the pretrained one.

<div id="fig-lora">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-gpt-from-scratch/lora.svg" class="img-fluid rounded z-depth-1" alt="LoRA: frozen W plus a low-rank product B times A" caption="<strong>Figure 24.</strong> LoRA: freeze $W$, train only the thin matrices $B$ and $A$." %}
</div>

_Next in the series: [LLM Notebook 3: Fine-Tuning for Classification and Instructions]({% post_url 2026-12-13-llm-fine-tuning %})._

### References

- Raschka, S. (2024). [_Build a Large Language Model (From Scratch)_](https://www.manning.com/books/build-a-large-language-model-from-scratch). Manning.
