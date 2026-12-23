> Added in [PR 172](https://github.com/leonarduk/RagAndNoBull/pull/172), merged on 22 December 2026. It is off by default, because it had no clear effect.

Reranking gives search a second look. [[Top-k retrieval]] quickly finds 20 likely chunks, then a slower, more careful model reads each one with the question and puts them in a new order. The best 10 go to the answer model as usual.

## Why a second look can help

Normal search never reads the question and a chunk together. Each becomes a vector on its own, and the chunks' vectors are made before anyone asks anything. That is fast, but a chunk can be about the right topic without answering the question.

A reranker reads both at once, so it can notice whether this text answers this question. It can't prepare anything in advance, which makes it too slow for every chunk. So the two are combined:

| | Vector search | Reranker |
|---|---|---|
| **Reads** | The question and each chunk separately | The question and one chunk together |
| **Prepared in advance** | Yes, when the pages are indexed | No, it runs for every question |
| **Checks** | All 442 chunks | The best 20 |
| **Good at** | Not missing the right chunk | Putting the right chunk near the top |

**A reranker can only reorder what search found.** If the right chunk is 25th, it never sees it.

## An example

"What passport validity does Spain require for a UK passport holder?" The rule is split across two chunks of the same official page.

| | First half | Second half |
|---|---|---|
| Vector search | 1st | 5th |
| After reranking | 1st | 2nd |

With only three chunks, the answer model would have missed half the rule without reranking.

## Did it work?

Not clearly. These are the same 38 development questions as the other experiments, 29 of which have an answer to search for:

| Measure | Without | With | Questions that changed |
|---|---|---|---|
| **Every passage in the top 3** (main measure) | 17/29 | 22/29 | 7 better, 2 worse |
| Every passage in the top 5 | 24/29 | 25/29 | 3 better, 2 worse |
| Every passage in the top 10 | 28/29 | 28/29 | None |
| Right refusal outcome | 35/38 | 33/38 | 2 worse |

- **The top 3 looks better, but it could be chance.** A 7 to 2 split, or one more uneven, happens about 18% of the time by luck. This project asks for less than 5% (see [[Retrieval eval]]).
- **It gained nothing where it counts today.** The answer model gets 10 chunks, and search already found nearly everything at that depth.
- **Order can matter to the answer model.** One question was wrongly refused although both its passages were in the top 3. Another was answered when it should have been refused.

**Why the main measure was the top 3:** the other experiments used the top 5, but only five questions fail there. Even fixing all five would not count as a clear effect. Choosing a measure with room to improve, before seeing the results, keeps the test fair.

## Alternatives

| Option | Good for | Why not here |
|---|---|---|
| **`bge-reranker-v2-m3` on a local server** (used here) | One 636 MB file, no new Python package, open licence (Apache 2.0) | |
| **`Qwen3-Reranker-0.6B` on the same server** | A newer model of similar size | Some converted copies are reported to give meaningless scores |
| **A small model inside Python** | No extra server | Needs large packages such as PyTorch |
| **Asking the answer model to rank** | No new model | Probably slow, and not tested |
| **A hosted service** | Nothing to run yourself | Would be sent text that must stay on this computer |

## Try it

You need a working `search`, as described in [[Top-k retrieval]], and [llama.cpp](https://github.com/ggml-org/llama.cpp)'s `llama-server`.

1. Download `bge-reranker-v2-m3-Q8_0.gguf` from [Hugging Face](https://huggingface.co/gpustack/bge-reranker-v2-m3-GGUF).
2. Start the server:

    ```
    llama-server -m bge-reranker-v2-m3-Q8_0.gguf --rerank --pooling rank --port 8081 -ub 2048
    ```

3. In `config.yaml`, add these lines to the sections that are already there:

    ```yaml
    providers:
      llama-server:
        base_url: http://127.0.0.1:8081/v1
        api_key_fallback: none
    roles:
      rerank: { provider: llama-server, model: bge-reranker-v2-m3 }
    search:
      rerank: 20
    ```

4. Search:

    ```
    python -m app search travel "What passport validity does Spain require for a UK passport holder?"
    ```

Set `rerank: 0` to turn it off again.

**Predict first, then try:** set `rerank: 3` and run the same search. Where will the second half of the rule (chunk 1 of the Spain entry page) end up, and why?

## One file to read

[`app/rag.py`](https://github.com/leonarduk/RagAndNoBull/blob/main/app/rag.py), and in it two short functions: `depth()` decides how many chunks to fetch, and `rerank()` puts them in the new order.

## Design choices

- **The model must run on this computer.** Search results can include text that may not be sent elsewhere, so a hosted reranker is refused with an error.
- **The printed score is still the search score.** After reranking, a chunk with a lower score can come first. That is expected, because the order comes from the reranker.
- **The relevance cut-off uses the search scores,** as described in [[Refusals]]. The reranker's scores are on a different scale.
- **Nothing falls back silently.** If the rerank server isn't running, the command stops with an error.

## Known limits

- **Speed depends on the hardware.** Scoring 20 chunks took about 0.25 seconds on a laptop GPU and about 5 seconds on its processor.
- **Memory is tight.** With the answer model loaded too, it used 7.5 of 8 GB of GPU memory.
- **Results vary slightly by hardware.** At the top 5, the processor scored 24/29 and the GPU 25/29. The top 3 was the same on both.
- **Using it together with hybrid search is untested in the evals.**

## Check your understanding

1. Why not skip vector search and let the reranker read all 442 chunks?
2. Reranking put more of the right passages in the top 3, but nothing changed in the top 10. What does that say about when it would be worth turning on?
3. Seven questions got better and two got worse. Why is that not enough to call it an improvement?

## Does it help with fewer chunks?

Not clearly. Fewer chunks looked like reranking's best chance, so the fifth experiment gave the answer model only the best 5 of 20. It got 21 of 33 questions right, against 20 for the first 5 without reranking and 26 for today's 10. None of these differences is clear, so reranking stays off and the answer model still gets 10. [[Top-k retrieval]] has the details.
