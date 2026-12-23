> Added in [PR 53](https://github.com/leonarduk/RagAndNoBull/pull/53), with the first result in [PR 58](https://github.com/leonarduk/RagAndNoBull/pull/58).

The refusal eval tests whether the system declines the questions it should, and still answers the ones it can. [[Refusals]] explains how it decides.

It checks only *whether* a question was answered, not whether the answer is right. The [[Answer eval]] does that.

## Try it

You need the downloaded pages, an index and Ollama running, as described in [[Cited answers]].

```
python -m evals travel refusal
```

It asks the model every verified question, so it takes longer than the [[Retrieval eval]].

## The two mistakes

| | It refused | It answered |
|---|---|---|
| **Should refuse** | Correct | **Missed refusal:** an unsupported answer that looks real |
| **Should answer** | **Wrong refusal:** a useful answer withheld | Correct |

Reducing one mistake tends to increase the other. A stricter system misses fewer refusals but wrongly refuses more questions, so both have to be reported.

## What the scores mean

| Score | Question it answers | Also called |
|---|---|---|
| **Refused, of those that should be** | Of the questions it can't support, how many did it catch? | Recall |
| **Correct refusals, of all refusals** | When it refuses, how often is it right to? | Precision |
| **Wrongly refused, of those with an answer** | How many good questions did it turn away? | False refusal rate |

### Why one score isn't enough

Take 20 questions, of which 5 should be refused:

| System | Recall | Precision | Wrongly refused |
|---|---|---|---|
| Refuses everything | 5/5 | 5/20 | 15/15 |
| Never refuses | 0/5 | Nothing to count | 0/15 |

The first has perfect recall and is useless. The second never annoys anyone and makes things up.

## Results

| Measure | Run 0, 20 questions, 21 December 2026 | Current, 38 questions, 22 December 2026 |
|---|---|---|
| Refused, of those that should be | 4/5 (38-96%) | 7/9 (45-94%) |
| Correct refusals, of all refusals | 4/4 (51-100%) | 7/8 (53-98%) |
| Wrongly refused, of those with an answer | 0/15 (0-20%) | 1/29 (1-17%) |

The ranges are 95% intervals. All 20 questions from run 0 had the same outcome in the current run. It got three wrong:

- **Q16, answered but should be refused:** can a mixed UK and EU group all use the EU passport lane? The sources don't say.
- **Q9, answered but should be refused:** what can you claim for a suitcase lost on a Renfe train? The model gave the EU amounts for registered luggage, but the sources don't say whether they apply on Renfe trains.
- **Q20, refused but should be answered:** do Madeira and the Azores have different entry rules?

The intervals are wide because there are few questions. [[The maths]] explains how they are worked out.

## Rules it follows

- **Rejected replies count as neither.** If the model cites its sources badly, the user sees an error. That is not an answer, and not a clean refusal either, so rejected replies are counted separately.
- **Only verified questions are scored.** Held-out questions and ones marked unclear are never run.
- **The setup is recorded.** Each run saves the snapshot, golden set version, models, prompt version and cut-off, along with time and token counts.
- **It shows which step refused.** Each refusal is marked as live data, relevance or the model's own reply.

## Known limits

- **The result is probably flattering.** The word list and the relevance cut-off were set with these questions in view. New, held-out questions will be a fairer test.
- **Few hard cases.** Four of the nine questions that should be refused are caught by the simple live-data word check.
- **It can't spot a wrong answer.** That needs the [[Answer eval]]. In the fifth experiment, giving the model 5 passages instead of 10 raised this score from 35 to 37 of 38, while right results fell from 26 to 20 of 33. Part of the gain was Q20, which got an answer at last, but a wrong one. See [[Top-k retrieval]].

## Where the code is

| File | Job |
|---|---|
| `evals/refusal.py` | Runs the questions and counts the outcomes |
| `evals/common.py` | Picks the questions, checks the index and works out intervals |
| `tests/test_refusal_eval.py` | Offline tests |
