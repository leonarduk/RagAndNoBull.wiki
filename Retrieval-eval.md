> Added in [PR 32](https://github.com/leonarduk/RagAndNoBull/pull/32), merged on 21 December 2026.

The retrieval eval is a test for search quality. [[Top-k retrieval]] returns passages for a question, and this measures whether they are the right ones. It doesn't change how search works.

## Try it

You need the downloaded pages and an index, as described in [[Top-k retrieval]], and at least one golden question marked `verified=yes`.

```
python -m evals travel
```

Without a verified question it stops with an error. To try it anyway, add `--include-unverified`: the output is marked as a debug run, and its numbers shouldn't be published.

## Results

| Every needed passage found | Run 0, 21 December 2026 | Current, 22 December 2026 |
|---|---|---|
| Top 5 chunks | 12/15 (55-93%) | 24/29 (65-92%) |
| Top 10 chunks | 14/15 (70-99%) | 28/29 (83-99%) |

The ranges are 95% intervals. The current run adds 14 questions, and the first 15 got the same ranks as before. All five misses at 5 chunks need more than one passage. See the [results in the README](https://github.com/leonarduk/RagAndNoBull#results) for the full table and its limits.

## How it works

The golden set (`travel/golden.csv`) lists questions along with the exact passages that answer them. For each question, the eval:

1. Runs the same search you'd run by hand, keeping the top 10 chunks.
2. Works down the results until each needed passage is fully covered, and notes that rank.
3. Combines the ranks into overall scores.

**Made-up example:** a question needs two passages. One is complete at rank 2 and the other at rank 7. With five chunks you'd get half of what you need, and with ten you'd get all of it.

## What the scores mean

| Score | Meaning | In the example |
|---|---|---|
| **Recall@k** | Average share of the needed passages found in the top `k` | 0.5 at 5, 1.0 at 10 |
| **Every passage found** | How many questions got everything they need in the top `k` | Not at 5, yes at 10 |
| **95% interval** | The uncertainty in that count (a Wilson interval, explained in [[The maths]]). With few questions it is wide, so small differences between runs mean little | |
| **MRR** (mean reciprocal rank) | How early the first complete passage appears: rank 1 scores 1, rank 2 scores 0.5, rank 4 scores 0.25, averaged over all questions | 0.5 |

"Every passage found" is the strictest: half the evidence is often not enough for a correct answer.

## What counts as found

- **All of the passage must be covered.** Chunk boundaries split some rules in two, and half a rule isn't an answer. The output shows how much of a missed passage was covered, so near misses are visible.
- **Several chunks can cover it together,** but only from the same source. Half from one page and half from another doesn't count.
- **Some facts appear on several pages.** The golden set lists each accepted page, and any one of them is enough.

## Safeguards

- Only verified questions are scored by default, and held-out questions are never run.
- It stops if the index doesn't match the recorded snapshot of the pages, so scores can't come from stale text.
- Each run records the snapshot, golden set version, provider and embedding model.
- Detailed results go to the git-ignored `evals/output/` folder, as ids and scores without source text.

## Comparing two runs

Every run is saved, so a change can be compared with the run before it, question by question:

```
python -m evals.compare <before.json> <after.json> -k 5 10
```

Runs with different chunk sizes need a fairer test, because five small chunks hold less text than five large ones. Add `--characters 4000` to both commands to score the chunks that fit in 4,000 characters instead.

It lists the questions that got better and worse, and works out how likely a split like that is by chance (an exact sign test). At least six questions must change, all in the same direction, before it says "clear effect". It works for the [[Refusal eval]] too, and refuses to compare runs made on different pages or questions.

## What changed

- **`evals/retrieval.py` (new):** the scoring and safety checks.
- **`evals/__main__.py` (new):** the command, its printed table and the saved results file.
- **`tests/test_retrieval_eval.py` (new):** eight offline tests.
- **`app/cli.py` and `pyproject.toml`:** small changes so the eval can reuse the existing model and index setup.
- **`PLAN.md`, `AGENTS.md` and `DECISIONS.md`:** updated status, and the full-coverage rule recorded as a decision.

## Not covered yet

- **Answers:** nothing measures yet whether the written answers are right. Refusals have their own test, the [[Refusal eval]].
