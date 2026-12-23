> Added in [PR 27](https://github.com/leonarduk/RagAndNoBull/pull/27), merged on 21 December 2026.

Top-k retrieval is the "R" in RAG: you give it a question, and it returns the passages from the indexed pages that best match. [[Cited answers]] are then written from them.

## What "top-k" means

Every chunk gets a score for how closely it matches the question. Top-k means "keep the `k` highest-scoring chunks", where `k` is a number you choose. With `k = 5`, you always get the best five, whether they are excellent matches or poor ones.

Choosing `k` is a trade-off:

- **Too small:** the passage you need may be just below the cut. Questions that need several passages suffer most.
- **Too large:** the answer model gets more irrelevant text, which costs more and can distract it.

## Alternatives

Some of these replace top-k. Others change how chunks are scored, or run before or after it, so they can be combined.

| Approach | How it works | Good for | Drawback |
|---|---|---|---|
| **Top-k** (used here) | Keep the `k` best scores | Simple, predictable size, easy to measure | Returns results even when nothing is relevant |
| **Score threshold** | Keep every chunk above a set score | Can return nothing, which helps with refusals | The right cut-off depends on the embedding model and is hard to choose |
| **Token budget** | Add chunks, best first, until a text limit is reached | Controls cost when chunks vary in size | Still returns poor matches |
| **Keyword search** (such as BM25) | Score by matching words, giving rare words more weight | Exact names, codes and numbers | Misses different wording for the same thing |
| **Hybrid search** | Combine keyword and embedding rankings | Questions that mix exact terms and general meaning | More parts to build and tune |
| **Reranking** | Fetch more chunks, such as 20, then reorder them with a slower, more accurate model | Finding the right chunk when it ranks too low | Slower, and needs another model |
| **Diversity selection** (such as MMR) | Prefer chunks that match but don't repeat each other | Near-identical pages, and questions needing several sources | Can drop a useful chunk for being similar to another |
| **Metadata filters** | Search only some sources, such as the Portugal pages | Questions with a clear scope | Hides the answer if the filter is wrong |

### Why this project starts with top-k

It is the simplest baseline, so later changes can be measured against it. Anything added has to earn its place by improving the eval.

**Hybrid search didn't.** The third Week 2 experiment merged keyword search (BM25) into the vector search. At k=5, questions with every passage found went from 24 to 20 of 29, which is no clear effect but no gain either. BM25 rewards rare words, and in these formal pages everyday question words are rare too: in "My train was 90 minutes late. What compensation can I claim?", "my" outweighs "compensation". It is off by default. To try it, set `hybrid: true` under `search` in `config.yaml`. See the [results](https://github.com/leonarduk/RagAndNoBull#week-2-experiments).

**Reranking didn't either, though it looks more promising.** The fourth experiment raised questions with every passage in the top 3 from 17 to 22 of 29, but that could be chance, and refusals got slightly worse. See [[Reranking]].

### Why the answer model gets 10 chunks

`search` shows five results by default, but `ask` gives the answer model 10. The fifth experiment tested whether five would do, on 33 development questions where the whole reply could be checked:

| | 10 (today) | 5 | Best 5 of 20, [reranked](https://github.com/leonarduk/RagAndNoBull/wiki/Reranking) |
|---|---|---|---|
| **Right results, run 1 / run 2** | 26 / 25 | 20 / 20 | 21 / 21 |
| Compared with 10, run 1 | | 2 better, 8 worse | 2 better, 7 worse |
| Seconds per answer (median), run 1 / run 2 | 3.7 / 3.4 | 2.6 / 2.5 | 3.2 / 2.7 |

**The rule fixed beforehand calls this no clear effect, so 10 stays.** A 2 to 8 split, or one more uneven, happens about 11% of the time by luck, and this project asks for less than 5%. That doesn't prove the two are equal: the counts lean against five.

**Missing evidence was not the main cause.** Of the eight questions that got worse, only one had lost a passage marked as needed. The others still had all of theirs and got worse anyway. One reply said that strikes by rail staff rule out compensation, when its source says the opposite. The test can't show why.

**How far to trust it:** only Claude marked the replies, it could sometimes tell which setting wrote them, and at least three of the marks against five are judgement calls. Counting those three as right gives five a score of 23, still below 26. See the [results](https://github.com/leonarduk/RagAndNoBull#week-2-experiments).

A threshold alone looks unlikely to handle refusals. In a first debug run with `nomic-embed-text`, a question the sources can't answer had a best score of 0.747, higher than the 0.730 for one they can.

## Try it

Search needs an index, so download and ingest the pages first. The default setup also needs `config.yaml` (copied from `config.example.yaml`) and Ollama running with `nomic-embed-text`.

```
python -m app fetch travel
python -m app ingest travel
python -m app search travel "Do I need a visa for Spain?"
```

Add `-k 3` to change how many results you get. To try it without a model server, add `--embedder hash` to both `ingest` and `search`. That is only a dry run: its matches are much cruder.

## How a search works

1. **Embed the question.** The question becomes a vector, using the same model that indexed the pages.
2. **Compare it with every chunk.** The SQLite store scores each chunk by cosine similarity, explained in [[The maths]]. The travel pages make 442 chunks, so checking them all is fast enough.
3. **Return the best `k`.** The default is five, ranked, each with its score and source details.

## What changed

- **`app/rag.py` (new):** the core, a single `retrieve()` function. Each result carries:
    - **For citations:** title, URL, licence and retrieval date.
    - **For the eval:** the chunk's position in the page, so it can be compared with the golden passages.
    - **For traceability:** a checksum of the exact download it came from.
- **`app/cli.py`:** adds the `search` command. `ingest` and `search` share the code that picks the model and index file, so they can't drift apart.
- **`tests/test_rag.py` (new):** seven offline tests cover ranking, source details, limits, filters, errors and the command itself.
- **`PLAN.md` and `AGENTS.md`:** updated status, plus findings from the first run with a real embedding model.

## Design choices

- **It always returns something, even for a poor match.** `search` gives five results even for "What time is the first train tomorrow?". Deciding that nothing is relevant enough is left to `ask`, as described in [[Refusals]].
- **It stops with a clear error when a search can't work.** That covers an empty question, a missing or empty index, and an index built with a different model. Scores from different models can't be compared.
- **Scores are for ranking, not confidence.** A score of 0.75 doesn't mean "75% likely to be right".

## Known gaps

- `search` doesn't print the licence or page position, although `retrieve()` returns both.
- An index missing some source details would fail with a raw Python error instead of a helpful message. Indexes built with the current code include them all.
- With the default five chunks, some questions that need several passages get only part of them. See the [[Retrieval eval]] and the [results in the README](https://github.com/leonarduk/RagAndNoBull#results).
