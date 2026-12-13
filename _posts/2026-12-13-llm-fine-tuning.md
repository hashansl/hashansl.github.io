---
layout: post
title: "LLM Notebook 3: Fine-Tuning for Classification and Instructions"
date: 2026-12-13 18:00:00 +0530
description: Chapter notes on fine-tuning GPT-2 as a spam classifier and as an instruction follower, from data preparation and masking to LLM-as-a-judge evaluation.
tags: llm transformers gpt fine-tuning
categories: research-notes
featured: false
giscus_comments: false
related_posts: true
toc:
  sidebar: left
---

_This is the third post in my **LLM Notebooks** series. [Notebook 2]({% post_url 2026-12-13-llm-gpt-from-scratch %}) built and pretrained GPT-2; this one fine-tunes it, first to classify text and then to follow instructions._

These are chapter summaries of [Raschka (2024)](#references), _Build a Large Language Model (From Scratch)_, Chapters 6 and 7, written in my own words with worked examples. All figures are original, and the numbers in the worked examples are computed for these notes. Chapter 6 uses GPT-2 small (124M); Chapter 7 uses GPT-2 medium (355M).

## Chapter 6: Fine-Tuning for Classification

### Two Kinds of Fine-Tuning

A pretrained LLM can only continue text. Fine-tuning adapts it to a task by training further on labeled examples. The two most common kinds:

1.  **Instruction fine-tuning:** train on (instruction, response) pairs so the model learns to follow many kinds of requests written in natural language (Chapter 7).

2.  **Classification fine-tuning:** train the model to output one of a fixed set of class labels, e.g. "spam" / "not spam" (this chapter).

<div id="fig-two-kinds">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-fine-tuning/two-kinds.svg" class="img-fluid rounded z-depth-1" alt="Instruction fine-tuning handles many tasks described in words; classification fine-tuning outputs one of fixed labels" caption="<strong>Figure 1.</strong> Top: an instruction-tuned model reads a task description and can do many different tasks. Bottom: a classification-tuned model needs no instruction, but can only answer with one of its predefined labels." %}
</div>

<!-- prettier-ignore-start -->

> ##### Which one to choose
>
> **Instruction fine-tuning** suits models that must handle many tasks from complex user instructions; it improves flexibility and interaction quality, but needs larger and more varied datasets and more compute.
>
> **Classification fine-tuning** suits projects that need precise categorization into predefined classes, such as sentiment analysis or spam detection. It needs less data and compute, but the model can only do that one task.
{: .block-tip }

<!-- prettier-ignore-end -->

### The Three-Stage Plan

<div id="fig-classification-plan">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-fine-tuning/classification-plan.svg" class="img-fluid rounded z-depth-1" alt="Classification fine-tuning in three stages: dataset preparation, model setup, fine-tuning and use" caption="<strong>Figure 2.</strong> Classification fine-tuning in three stages." %}
</div>

### Preparing the Dataset

The example task is SMS spam detection on a public collection of text messages labeled `ham` (normal) or `spam`. Three preprocessing steps:

1.  **Balance the classes.** The raw data has far more ham than spam, so the book randomly undersamples ham to the same count as spam. A balanced dataset keeps the model from simply predicting the majority class. (Undersampling throws data away; class weights or oversampling are alternatives.)

2.  **Map labels to integers:** `"ham"` $$\to 0$$, `"spam"` $$\to 1$$. The loss function works with integer class indices.

3.  **Split randomly** (after shuffling) into 70% training, 10% validation, 20% test.

<div id="fig-data-split">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-fine-tuning/data-split.svg" class="img-fluid rounded z-depth-1" alt="70/10/20 split into training, validation and test sets" caption="<strong>Figure 3.</strong> The random 70/10/20 split. The test set is only used once, at the end." %}
</div>

```python
def random_split(df, train_frac, validation_frac):
    df = df.sample(frac=1, random_state=123).reset_index(drop=True)  # shuffle
    train_end = int(len(df) * train_frac)
    validation_end = train_end + int(len(df) * validation_frac)
    return df[:train_end], df[train_end:validation_end], df[validation_end:]

df["Label"] = df["Label"].map({"ham": 0, "spam": 1})
train_df, validation_df, test_df = random_split(df, 0.7, 0.1)  # test gets the remaining 0.2
```

### Creating Data Loaders

Messages have different lengths, but a batch must be one rectangular tensor (all rows the same length). Two options:

- **Truncate** every message to the length of the shortest one: cheap, but throws away text that may decide the label.

- **Pad** every message to the length of the longest one: keeps all information. This is the option used.

The padding token is `<|endoftext|>`, whose GPT-2 token ID is **50256**.

<div id="fig-padding">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-fine-tuning/padding.svg" class="img-fluid rounded z-depth-1" alt="Three messages padded with token ID 50256 to equal length" caption="<strong>Figure 4.</strong> Padding three messages (shown as tokens instead of IDs) to equal length so they fit in one batch tensor." %}
</div>

- The book pads every training message to the length of the longest training message, and truncates validation and test messages to that same length. Padding only to the longest message _in each batch_ also works and wastes less computation.

- GPT-2 accepts at most 1,024 tokens. If messages could be longer, pass `max_length=1024` when creating the dataset so every input is truncated to the supported context length.

<!-- prettier-ignore-start -->

> ##### Padding and the last token
>
> Because padding goes on the *right*, the very last position of a short message is a padding token, not part of the message. The book still reads the classification from the last position; this works in practice, because by that position the model has attended over the whole real message. Using the last *real* (non-padding) token is a common refinement.
{: .block-danger }

<!-- prettier-ignore-end -->

### Initializing the Model with Pretrained Weights

Load GPT-2 small with OpenAI's weights exactly as in Chapter 5 (same config, `qkv_bias=True`). A quick check before changing anything: give the pretrained model a spam question as a prompt. It produces fluent text but not a reliable answer, because it was never trained to follow instructions or to classify. That is what fine-tuning will fix.

### Adding a Classification Head

The original output layer maps each 768-dimensional hidden vector to 50,257 vocabulary scores. For classification, it is **replaced** by a much smaller layer that maps to just two scores: class 0 (not spam) and class 1 (spam).

<div id="fig-classification-head">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-fine-tuning/classification-head.svg" class="img-fluid rounded z-depth-1" alt="Original 50,257-way output layer replaced by a 2-class head" caption="<strong>Figure 5.</strong> Swapping the output layer: from 50{,}257 vocabulary scores to 2 class scores. The new layer starts with random weights." %}
</div>

<!-- prettier-ignore-start -->

> ##### Fine-tuning selected layers vs. all layers
>
> Because the model is already pretrained, it is not necessary to fine-tune every layer. Lower layers tend to capture general language structure and meaning that transfer across tasks; layers near the output are more task-specific. Fine-tuning only the last layers is often enough, and cheaper. In the book's experiments, however, training a few more layers noticeably improved accuracy, so the choice is a trade-off between compute and performance.
{: .block-tip }

<!-- prettier-ignore-end -->

**Recipe used:**

1.  **Freeze** the whole model: set `requires_grad = False` for every parameter.

2.  **Replace** `model.out_head` with `nn.Linear(768, 2)`. A newly created layer has `requires_grad = True` by default, so it is trainable.

3.  **Unfreeze** the last transformer block and the final LayerNorm as well, which gives better results than training the head alone.

```python
for param in model.parameters():
    param.requires_grad = False                        # 1) freeze everything
torch.manual_seed(123)
model.out_head = torch.nn.Linear(in_features=768, out_features=2)   # 2) new head: trainable
for param in model.trf_blocks[-1].parameters():
    param.requires_grad = True                         # 3) last block trainable
for param in model.final_norm.parameters():
    param.requires_grad = True                         #    final LayerNorm trainable
```

<div id="fig-trainable-layers">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-fine-tuning/trainable-layers.svg" class="img-fluid rounded z-depth-1" alt="Trainable top block, final LayerNorm and new head over frozen lower blocks" caption="<strong>Figure 6.</strong> What gets trained: only the top block, the final LayerNorm, and the new head." %}
</div>

#### Which Output Do We Use? The Last Token

With the new head, the model outputs 2 scores _per token_: shape `(B, T, 2)` instead of `(B, T, 50257)`. We need one prediction per message, so we use only the **last token's** two scores:

<div id="fig-last-token-output">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-fine-tuning/last-token-output.svg" class="img-fluid rounded z-depth-1" alt="Per-token class scores; only the last row is used for classification" caption="<strong>Figure 7.</strong> The model outputs a $T \times 2$ matrix per message (illustrative numbers). Only the last row is used for the prediction and the loss." %}
</div>

**Why the last token?** Because of the causal attention mask, each token can only attend to itself and the tokens before it. The last token is the only one that has attended to _every_ token in the message, so its vector carries information about the whole input.

<div id="fig-causal-attention-last-row">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-fine-tuning/causal-attention-last-row.svg" class="img-fluid rounded z-depth-1" alt="Causal attention weights where only the last token attends to all tokens" caption="<strong>Figure 8.</strong> Causal attention weights (illustrative). Only the last row is complete, which is why the last token is used for classification." %}
</div>

### Classification Loss and Accuracy

**Prediction:** softmax over the last token's two scores gives class probabilities; the predicted label is the larger one. Since softmax is monotonic, `argmax` on the logits gives the same label.

**Accuracy** $$= \dfrac{\#\,\text{correct predictions}}{\#\,\text{examples}}$$ is what we care about, but it is not differentiable: it changes in jumps, so it gives no gradient to follow. We therefore minimize **cross-entropy loss** on the last token as a smooth _proxy_: pushing up the probability of the correct class tends to push up accuracy.

<!-- prettier-ignore-start -->

> ##### Worked example: four messages
>
> | **Msg** | **Last-token logits** | **$$p$$(not spam), $$p$$(spam)** | **Pred.** | **True** | **Correct?** | **CE loss** |
> |:-------:|:---------------------:|:----------------------------:|:---------:|:--------:|:------------:|:-----------:|
> |    1    |    $$(-1.2,\ 2.3)$$     |      $$(0.029,\ 0.971)$$       |     1     |    1     | $$\checkmark$$ |    0.030    |
> |    2    |    $$(1.8,\ -0.6)$$     |      $$(0.917,\ 0.083)$$       |     0     |    0     | $$\checkmark$$ |    0.087    |
> |    3    |     $$(0.4,\ 0.9)$$     |      $$(0.378,\ 0.622)$$       |     1     |    0     |   $$\times$$   |    0.974    |
> |    4    |    $$(2.1,\ -1.5)$$     |      $$(0.973,\ 0.027)$$       |     0     |    0     | $$\checkmark$$ |    0.027    |
>
> Accuracy $$= 3/4 = 75\%$$. Mean cross-entropy $$= 0.279$$. The wrong prediction (message 3) contributes most of the loss, so training mainly pushes on it. If its logits shifted slightly towards class 0, accuracy would jump to 100% while the loss would fall smoothly: that smoothness is why the loss, not accuracy, is optimized.
{: .block-warning }

<!-- prettier-ignore-end -->

```python
def calc_loss_batch(input_batch, target_batch, model, device):
    input_batch, target_batch = input_batch.to(device), target_batch.to(device)
    logits = model(input_batch)[:, -1, :]                 # last token only: (B, 2)
    return torch.nn.functional.cross_entropy(logits, target_batch)

# accuracy for one batch
predicted_labels = torch.argmax(logits, dim=-1)
accuracy = (predicted_labels == target_batch).float().mean()
```

### Fine-Tuning on Supervised Data

The training loop is the same as for pretraining (zero gradients, compute loss, backward, optimizer step, periodic evaluation). The only change: instead of generating sample text to inspect progress, it periodically computes the **classification accuracy** on the training and validation sets. After training, the test accuracy gives the final estimate.

- **Using the model:** tokenize a new message, pad or truncate it to the training length, run the model, take `argmax` of the last token's logits: $$0 \to$$ "not spam", $$1 \to$$ "spam".

- **Saving:** `torch.save(model.state_dict(), "review_classifier.pth")`.

## Chapter 7: Fine-Tuning to Follow Instructions

### The Three-Stage Plan

<div id="fig-instruction-plan">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-fine-tuning/instruction-plan.svg" class="img-fluid rounded z-depth-1" alt="Instruction fine-tuning in three stages: prepare the dataset, fine-tune, evaluate" caption="<strong>Figure 9.</strong> Instruction fine-tuning in three stages." %}
</div>

### Preparing an Instruction Dataset

Each entry is a dictionary with an `instruction`, an optional `input`, and the desired `output`. The book uses a dataset of 1,100 such entries, split 85% training, 10% test, 5% validation.

#### Prompt Templates

The entry has to be turned into a single text the model reads. Two widely used styles:

- **Alpaca style** (from Stanford's Alpaca project): a fixed preamble plus `### Instruction:`, `### Input:`, `### Response:` sections. This is what the chapter uses.

- **Phi-3 style** (from Microsoft's Phi-3 models): shorter, with special `<|user|>` and `<|assistant|>` markers.

<div id="fig-prompt-templates">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-fine-tuning/prompt-templates.svg" class="img-fluid rounded z-depth-1" alt="One instruction entry formatted with the Alpaca and Phi-3 prompt templates" caption="<strong>Figure 10.</strong> One dataset entry (top) formatted with the two prompt styles. Alpaca uses more tokens; Phi-3 is more compact." %}
</div>

```python
def format_input(entry):
    instruction_text = (
        "Below is an instruction that describes a task. "
        "Write a response that appropriately completes the request."
        f"\n\n### Instruction:\n{entry['instruction']}")
    input_text = f"\n\n### Input:\n{entry['input']}" if entry["input"] else ""
    return instruction_text + input_text

# full training text = format_input(entry) + f"\n\n### Response:\n{entry['output']}"
```

If the `input` field is empty, the `### Input:` section is simply left out.

### Organizing Data into Training Batches

Instruction examples have very different lengths, so batching needs a custom **collate function** (the function a PyTorch `DataLoader` uses to merge a list of examples into one batch). It does five things:

<div id="fig-collate-steps">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-fine-tuning/collate-steps.svg" class="img-fluid rounded z-depth-1" alt="Five batching sub-steps: format, tokenize, pad, shift targets, replace padding with -100" caption="<strong>Figure 11.</strong> The five sub-steps of batching for instruction fine-tuning, with the shape of one example after each step (IDs abbreviated)." %}
</div>

**Step 2.2 detail.** Instead of appending the text `<|endoftext|>` to each example, it is simpler to append its _token ID_ to the already tokenized IDs. `tokenizer.encode("<|endoftext|>", allowed_special={"<|endoftext|>"})` returns `[50256]`.

#### Padding, Targets, and $$-100$$ in Detail

Toy example with three examples of IDs `[11, 12, 13, 14]`, `[21, 22]`, `[31, 32, 33]`. Unlike Chapter 6, padding is done **per batch** (to the longest example in that batch), so different batches can have different lengths.

<div id="fig-targets-and-ignore-index">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-fine-tuning/targets-and-ignore-index.svg" class="img-fluid rounded z-depth-1" alt="Padded inputs, shifted targets, and targets with extra padding replaced by -100" caption="<strong>Figure 12.</strong> From padded inputs to targets. Teal: the one end-of-text token each target keeps. Grey: padding. Red: padding replaced by $-100$." %}
</div>

- **Targets** are the inputs shifted one position, exactly as in pretraining: position $$i$$ predicts token $$i+1$$.

- **Keep one end-of-text token** (ID 50256) in each target. This teaches the model to _stop_: to produce `<|endoftext|>` when its response is finished.

- **Replace the rest of the padding with $$-100$$**, so these positions do not affect the loss. Without this, a large part of the loss would come from "predicting" padding, which teaches nothing useful.

#### Why $$-100$$? The `ignore_index`

PyTorch's `cross_entropy` has a parameter `ignore_index`, whose default value is $$-100$$. Any target equal to $$-100$$ is skipped: it contributes nothing to the loss and the average is taken only over the remaining positions.

<!-- prettier-ignore-start -->

> ##### Worked example: targets $$(0,\ 1,\ 2,\ -100)$$, vocabulary of 3
>
> Softmax probabilities of the correct token at the first three positions: $$0.786$$, $$0.658$$, $$0.722$$, giving per-position losses $$0.241$$, $$0.418$$, $$0.325$$. The 4th position (target $$-100$$) is ignored:
>
> $$
> \mathcal{L} = \tfrac{1}{3}(0.241 + 0.418 + 0.325) = 0.328 .
> $$
>
> If that padding position had instead been scored against a real token ID (here with uniform probabilities, loss $$= \ln 3 = 1.099$$), the mean would rise to $$0.521$$: the loss would be dominated by a position that carries no information.
{: .block-warning }

<!-- prettier-ignore-end -->

```python
loss = torch.nn.functional.cross_entropy(logits.flatten(0, 1), targets.flatten())
# identical to passing ignore_index=-100 explicitly: targets equal to -100 are skipped
```

The collate function also accepts an `allowed_max_length` (e.g. 1,024) to truncate examples that would exceed the model's context length, and a `device` argument so batches are moved to the GPU inside the data loader.

#### Optional: Masking the Instruction

Beyond padding, it is also common to set the target IDs of the **instruction and input part** to $$-100$$, so the loss is computed only on the response. The model still _reads_ the instruction (it is in the inputs); it is just not trained to _reproduce_ it.

<div id="fig-instruction-masking">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-fine-tuning/instruction-masking.svg" class="img-fluid rounded z-depth-1" alt="Instruction masking: the instruction part of the target text set to -100" caption="<strong>Figure 13.</strong> Instruction masking: only the response tokens (and the final end-of-text) contribute to the loss." %}
</div>

<!-- prettier-ignore-start -->

> ##### Not in the default code
>
> The book's main code (and the collate function above) only masks **padding** with $$-100$$. The instruction tokens stay in the targets, so by default the model *is* also trained on predicting the instruction text. Instruction masking is an optional variation, left as an exercise in the book (Exercise 7.2). Researchers are divided on whether it helps in general.
{: .block-danger }

<!-- prettier-ignore-end -->

**How to implement it.** Two small changes.

_1. In the dataset, record how many tokens the prompt has._ Encoding the prompt and the response separately and concatenating the IDs keeps that count exact:

```python
class InstructionDataset(Dataset):
    def __init__(self, data, tokenizer):
        self.items = []
        for entry in data:
            prompt = format_input(entry) + "\n\n### Response:\n"
            prompt_ids = tokenizer.encode(prompt)
            response_ids = tokenizer.encode(entry["output"])
            self.items.append((prompt_ids + response_ids, len(prompt_ids)))
    def __getitem__(self, i):
        return self.items[i]
    def __len__(self):
        return len(self.items)
```

_2. In the collate function, mask the prompt part of each target sequence._ One extra line after the padding replacement:

```python
def custom_collate_fn(batch, pad_token_id=50256, ignore_index=-100,
                      allowed_max_length=None, device="cpu"):
    batch_max_length = max(len(item) + 1 for item, _ in batch)
    inputs_lst, targets_lst = [], []
    for item, prompt_len in batch:
        new_item = item + [pad_token_id]
        padded = new_item + [pad_token_id] * (batch_max_length - len(new_item))
        inputs = torch.tensor(padded[:-1])
        targets = torch.tensor(padded[1:])                 # shifted by one
        mask = targets == pad_token_id                     # padding -> -100,
        indices = torch.nonzero(mask).squeeze()            # except the first 50256
        if indices.numel() > 1:
            targets[indices[1:]] = ignore_index
        targets[:prompt_len - 1] = ignore_index            # NEW: mask the instruction
        if allowed_max_length is not None:
            inputs, targets = inputs[:allowed_max_length], targets[:allowed_max_length]
        inputs_lst.append(inputs); targets_lst.append(targets)
    return torch.stack(inputs_lst).to(device), torch.stack(targets_lst).to(device)
```

**Why `prompt_len - 1`?** The targets are the inputs shifted left by one, so target position $$i$$ is the label for predicting input token $$i+1$$. The first response token sits at input index `prompt_len`, so it is predicted at target position `prompt_len - 1`. Positions $$0, \dots, \texttt{prompt\_len} - 2$$ predict prompt tokens and are masked; position `prompt_len - 1` must stay.

<div id="fig-prompt-len-masking">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-fine-tuning/prompt-len-masking.svg" class="img-fluid rounded z-depth-1" alt="Masking target positions before prompt_len minus 1" caption="<strong>Figure 14.</strong> Instruction masking with <code>prompt_len</code> $= 3$. Only targets that are response tokens (and the end-of-text token) remain in the loss." %}
</div>

This also explains why, in the masked target text, the first word of the prompt ("Below") is missing: target sequences start at the second input token. P1 never appears as a target at all.

### Loading the Pretrained LLM

Chapter 7 uses **GPT-2 medium (355M)**, because the 124M model is too small to give good results on instruction following. Load its weights as before.

**Baseline check.** To judge only the model's answer, the generated text is post-processed: remove the prompt from the output and strip the `### Response:` header, keeping just the response. Before fine-tuning, given "Convert the active sentence to passive: 'The chef cooks the meal every day.' ", the model writes a Response section but just repeats the input sentence and part of the instruction. It does not perform the conversion. It can continue text, but it has not learned to follow instructions.

### Fine-Tuning the LLM on Instruction Data

Everything from pretraining is reused: the same `calc_loss_batch` (next-token cross-entropy over all positions, with $$-100$$ positions ignored), the same training loop, and the same AdamW optimizer. Only the data is different. Training and validation losses fall quickly within a couple of epochs, and the generated responses go from repeating the prompt to actually answering it.

### Extracting and Saving Responses

After training, run the model on every test example, extract just the response text, and save it alongside the reference answer (e.g. in a JSON file). This allows manual inspection first, then automated scoring.

Evaluating an instruction-tuned model is harder than measuring classification accuracy: there is no single correct answer to compare against exactly. In practice three kinds of evaluation are used, and combining them gives the fullest picture:

<div id="fig-evaluation-types">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-fine-tuning/evaluation-types.svg" class="img-fluid rounded z-depth-1" alt="Benchmarks, human preference and LLM judges for evaluation" caption="<strong>Figure 15.</strong> Three complementary ways to evaluate instruction-following models." %}
</div>

Links: MMLU <https://arxiv.org/abs/2009.03300>; Chatbot Arena <https://lmarena.ai>; AlpacaEval <https://tatsu-lab.github.io/alpaca_eval/>.

### Evaluating the Fine-Tuned LLM

The book uses the third approach. A larger, already instruction-tuned model, **Llama 3 (8B) Instruct** from Meta AI, run locally with Ollama, acts as the judge. (GPT-4 through the OpenAI API works the same way.)

<div id="fig-llm-judge">
{% include figure.liquid loading="eager" path="assets/img/blog/llm-fine-tuning/llm-judge.svg" class="img-fluid rounded z-depth-1" alt="LLM-as-a-judge pipeline scoring model responses against reference answers" caption="<strong>Figure 16.</strong> LLM-as-a-judge: the judge sees the instruction, the reference answer, and our model's response, and returns a score from 0 to 100." %}
</div>

The prompt to the judge looks like: _"Given the input … and correct output …, score the model response … on a scale from 0 to 100, where 100 is the best score. Respond with the integer number only."_ Asking for the number only makes the scores easy to parse and average.

#### How to Improve the Score

- Tune hyperparameters: learning rate, batch size, number of epochs.

- Use more, or more varied, training data covering a broader range of topics and styles.

- Try different prompt templates or instruction formats (e.g. Phi-3 style instead of Alpaca).

- Start from a larger pretrained model, which can capture more complex patterns.

### Summary: Classification vs. Instruction Fine-Tuning

|                       | **Classification (Ch. 6)**            | **Instruction (Ch. 7)**                                                  |
| :-------------------- | :------------------------------------ | :----------------------------------------------------------------------- |
| Output layer          | Replaced: $$768 \to 2$$ classes       | Kept: $$d_{\text{model}}\to 50{,}257$$ vocabulary                        |
| Which positions train | Last token only                       | Every response token (padding $$-100$$; optionally instruction $$-100$$) |
| Layers trained        | Last block, final LayerNorm, new head | All layers                                                               |
| Padding               | To the longest training message       | To the longest example in each batch                                     |
| Loss                  | Cross-entropy over 2 classes          | Next-token cross-entropy over the vocabulary                             |
| Evaluation            | Accuracy (train / val / test)         | Manual reading, benchmarks, human votes, LLM judge                       |
| Model                 | GPT-2 small (124M)                    | GPT-2 medium (355M)                                                      |

### References

- Raschka, S. (2024). [_Build a Large Language Model (From Scratch)_](https://www.manning.com/books/build-a-large-language-model-from-scratch). Manning.
