> **Status, 21 December 2026:** this describes [PR 27](https://github.com/leonarduk/RagAndNoBull/pull/27), which is open and not yet merged into `main`.

Top-k retrieval is the "R" in RAG: you give it a question, and it returns the passages from the indexed pages that best match. It doesn't write answers yet.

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
2. **Compare it with every chunk.** The SQLite store scores each chunk by cosine similarity. The travel pages make 442 chunks, so checking them all is fast enough.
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

- **It always returns something, even for a poor match.** Deciding that nothing is relevant enough is left to the refusal step, planned for Session 4. Until then, "What time is the first train tomorrow?" still gets five results.
- **It stops with a clear error when a search can't work.** That covers an empty question, a missing or empty index, and an index built with a different model. Scores from different models can't be compared.
- **Scores are for ranking, not confidence.** A score of 0.75 doesn't mean "75% likely to be right".

## Known gaps

- `search` doesn't print the licence or page position, although `retrieve()` returns both.
- An index missing some source details would fail with a raw Python error instead of a helpful message. Indexes built with the current code include them all.
- Retrieval quality isn't measured yet. That needs the retrieval eval and verified golden answers.
