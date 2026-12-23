Attention is how a language model decides which earlier words matter for the word it is working on. It is what lets the answer model connect your question to the right numbered passage. It also explains why giving it more passages costs more and doesn't always help.

## From text to vectors

1. **Tokens.** Text is split into tokens, which are words or pieces of words. In this project a token is about four characters, so an 800-character chunk is about 200 tokens.
2. **Embeddings.** Each token becomes a vector, a list of numbers standing for its meaning (see [[The maths]]).

At first, a word's vector is the same in every sentence. "It" means nothing on its own. Attention fixes that by mixing in information from the other words.

## Queries, keys and values

For each token, the model works out three more vectors. It learned how to do this in training.

| Vector | Think of it as | For the word "it" |
|---|---|---|
| **Query** | What am I looking for? | "A thing that was just mentioned" |
| **Key** | What do I offer? | Each earlier word's label |
| **Value** | What do I pass on if chosen? | Each earlier word's meaning |

The model compares one word's query with every word's key. Good matches get a large weight, and the word takes in a blend of the values, mostly from the best matches.

```
attention = softmax( query · key / √d ) × value
```

- `query · key` is the dot product, the same sum used in [[The maths]].
- `d` is how many numbers are in each key. Dividing by its square root stops the scores growing too large.
- **Softmax** turns any scores into positive weights that add up to 1. It raises `e` (about 2.718) to each score, then divides by the total.

## A worked example

"The **passport** was on the **train**, but **it** had expired." What does "it" refer to?

This uses three words and invented numbers, small enough to check by hand. The query for "it" is `[1, 0, 1, 0]`, so `d` is 4 and `√d` is 2.

| Word | Key | Query · key | ÷ 2 | e^score | Weight |
|---|---|---|---|---|---|
| passport | `[2, 1, 2, 0]` | 4 | 2 | 7.389 | 7.389 / 11.107 = **0.665** |
| train | `[0, 1, 2, 1]` | 2 | 1 | 2.718 | 2.718 / 11.107 = **0.245** |
| it | `[0, 2, 0, 1]` | 0 | 0 | 1.000 | 1.000 / 11.107 = **0.090** |
| **Total** | | | | 11.107 | 1.000 |

Now blend the values using those weights:

```
passport  0.665 × [10, 0]  = [6.65, 0.00]
train     0.245 × [0, 10]  = [0.00, 2.45]
it        0.090 × [5, 5]   = [0.45, 0.45]
                       sum = [7.10, 2.90]
```

If the first number stands for "passport" and the second for "train", then "it" now mostly means the passport.

**Weights always add up to 1.** When one word gets more, the others get less. Every extra passage adds more words competing for a share.

## Multiple heads

One set of weights can follow only one kind of link. So a model runs several sets side by side, called heads, each with its own queries, keys and values. One might link "it" to "passport" while another links "three" to "months". Their results are joined together.

This is repeated over many layers, each working on the output of the one before. Heads learn their own jobs in training, and those jobs are often not as tidy as this example.

## Causal masking

A model that writes text produces one token at a time, so it must not look ahead. **Causal masking** blocks every later token: its score is set to minus infinity, which softmax turns into a weight of 0.

**Example:** "train" comes before "it", so it can see only "passport" and itself. With scores of 1 and 2, the weights are 0.269 and 0.731, and "it" gets exactly 0.

Models that only read don't need this. They can look both ways:

| Model in this project | Reads | Looks |
|---|---|---|
| **Embedding model** (`nomic-embed-text`) | The question or a chunk, never both together | Both ways |
| **Reranker** (`bge-reranker-v2-m3`, off by default) | The question and one chunk together | Both ways |
| **Answer model** (`qwen3.5:9b`) | All the passages, then the question | Back only |

## How the answer model reads the passages

The prompt is laid out in this order:

```
rules  →  [1] passage  →  [2] passage  →  …  →  question  →  answer
```

- **The passages are read before the question is seen.** The model can only look back, so it can't read a passage with the question in mind. The question and the answer look back at the passages instead.
- **Passage numbers are ordinary text.** `[2]` is just tokens near the passage. Nothing forces the model to cite the right one, which is why [[Cited answers]] checks the citations.
- **Passages can be compared.** Words in passage 5 can look back at passage 2, so the model can notice that two sources disagree.

### Not the same as cosine similarity

Both use dot products, but they do different jobs:

| | Cosine similarity in search | Attention in the answer model |
|---|---|---|
| **Compares** | One vector for the whole question with one for each chunk | Every token with every earlier token |
| **Happens** | Once per chunk | In every head and layer, for every token |
| **Result** | A score used to rank chunks | A blend of meaning passed to the next step |
| **Can you read it?** | Yes, `search` prints it | Not directly, and a high weight doesn't prove a source was used |

## Why more text costs more

**Time.** With full attention, each token is compared with every token before it. Twice the text means about four times the comparisons.

**Memory.** The model keeps the key and value of every token it has read, so it doesn't have to work them out again. This is called the KV cache, and it grows with every token.

Here is `qwen3.5:9b` reading one question's prompt on a laptop GPU, on 22 December 2026:

| Passages | Tokens | Time to read | Comparisons, next to 3 passages |
|---|---|---|---|
| 3 | 818 | 0.5 s | 1× |
| 5 | about 1,230 | 0.7 s | 2.3× |
| 10 (the default) | 2,252 | 1.3 s | 7.6× |

**The time grew only 2.7 times, not 7.6.** At this length, other work done once per token takes most of the time. This model is also built to avoid the problem: only 8 of its 32 layers use full attention. The other 24 use a cheaper kind, called linear attention, which keeps a fixed-size summary instead of comparing every pair.

**Its KV cache** takes about 32 KB per token (8 layers, 4 key-value heads, 256 numbers each for the key and the value, 2 bytes per number, if stored at 16 bits). That is about 74 MB for the default prompt, but about 8.6 GB at the model's full length of 262,144 tokens, more than the whole GPU has.

### When the text doesn't fit

To save memory, a model server sets its own limit, called the context window. On the computer used here, Ollama had set it to 4,096 tokens.

**Going over it used to give no error.** With 20 passages, the prompt was too long and its start was dropped. We put a code word in the rules and asked for it back:

| Passages | Tokens the model received | Did it know the code word? |
|---|---|---|
| 10 | 2,273 | Yes |
| 18 | 3,882 | Yes |
| 20 | 2,050 | **No** |

The lost part included the rules to use only the sources and to say when they don't cover the question. So "just send more passages" could quietly switch off the safeguards.

**Now it stops with an error.** With `api: ollama` in `config.yaml`, the project uses Ollama's own API, which can be told to refuse a prompt that is too long. If your `config.yaml` is older than 22 December 2026, add that line under the `ollama` provider. Other servers have their own behaviour, so test yours before sending more passages. Added in [PR 183](https://github.com/leonarduk/RagAndNoBull/pull/183).

## Does the position of a passage matter?

It can. A 2023 study, [Lost in the Middle](https://arxiv.org/abs/2307.03172), found that models often used facts at the start or end of a long text better than facts in the middle. That study used older models and often longer texts, so it may not hold here. The project hasn't tested it yet.

## Try it

This repeats the worked example. It needs only Python and `numpy`:

```python
import numpy as np

words  = ["passport", "train", "it"]
query  = np.array([1, 0, 1, 0])                                # what "it" is looking for
keys   = np.array([[2, 1, 2, 0], [0, 1, 2, 1], [0, 2, 0, 1]])  # what each word offers
values = np.array([[10, 0], [0, 10], [5, 5]])                  # what each word passes on

scores  = keys @ query / np.sqrt(len(query))
weights = np.exp(scores) / np.exp(scores).sum()
print(dict(zip(words, weights.round(3).tolist())), (weights @ values).round(2))
```

**Predict first, then try:** change the query to `[0, 1, 0, 1]`. Which word gets the most weight now? Work out the three dot products by hand before you run it.

## One file to read

[`app/answer.py`](https://github.com/leonarduk/RagAndNoBull/blob/main/app/answer.py), and in it `build_messages()`. It sets the order the model reads things in.

## Check your understanding

1. Why can the answer model use the question when it writes the answer, but not while it reads the passages?
2. Search and attention both use dot products. What does each one compare, and what is the result used for?
3. Give two reasons why sending 20 passages could give a worse answer than sending 5.

## Was it right about this project?

The trade-off sounds simple: too few passages and the rule may be missing, too many and it costs more, competes for attention, and may not fit. **Predict first:** would 5 passages give more right answers than 10, fewer, or about the same?

The fifth experiment tried it. Five gave 20 right results of 33, against 26 for 10. That is not a clear effect, but it leans towards "fewer", and most of the questions that got worse still had all the evidence they needed. So less text to compete for attention did not mean better answers here. [[Top-k retrieval]] has the numbers and their limits.
