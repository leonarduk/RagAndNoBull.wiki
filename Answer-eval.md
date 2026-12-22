> Added in [PR 145](https://github.com/leonarduk/RagAndNoBull/pull/145), merged on 22 December 2026.

The answer eval tests whether the answers are right, and whether their sources back them up. The [[Retrieval eval]] and [[Refusal eval]] can't tell you either.

**The first scores are provisional.** In the run of 22 December 2026, 20 of the 29 questions with an answer were marked correct, and 20 of 30 answers fully supported by their sources. A second model did the marking, and no person has checked it. The [README](https://github.com/leonarduk/RagAndNoBull#results) has the full results.

## Try it

You need the downloaded pages, an index and Ollama running, as described in [[Cited answers]]. You also need a judge: a second model, set under `judge` in `config.yaml`. The example config uses DeepSeek, which needs an API key and charges for use.

```
python -m evals travel answers
```

## Two separate checks

Each answer is marked twice, in separate calls to the judge.

| Check | The judge sees | It decides |
|---|---|---|
| **Is it right?** | The question, the answer and the owner's notes on the right answer | Correct, partly correct or wrong, and whether it addresses the question |
| **Is it supported?** | The question, the answer and the sources the model was given | For each claim: do the sources support it, and do the ones it cites? |

**Why separate them?** Each check leaves out what could sway it. If the judge saw the notes while checking support, it could pass a claim because it is true, even though no source says so.

### Right and supported are different

Suppose the sources say that cash of 10,000 euros or more must be declared:

| Answer | Right? | Supported? |
|---|---|---|
| "Declare 10,000 euros or more [1]", where source 1 says so | Yes | Yes |
| The same answer, but no source gives the amount | Yes | No: the model may have known it or guessed |
| "Declare 10,000 euros or more [2]", where only source 1 says so | Yes | Yes, but the citation is wrong |
| "Declare 1,000 euros or more [1]" | No | No |

An answer can also be supported and still wrong, if the source itself is out of date.

## What the scores mean

| Score | Question it answers | Also called |
|---|---|---|
| **Correct** | Of the questions with an answer, how many did it get fully right? | Answer correctness |
| **Addresses the question** | Is the reply about what was asked? | Answer relevance |
| **Every claim supported** | Does everything it says come from the sources? | Faithfulness |
| **Every claim supported by what it cites** | Do the citations point to the right source? | Citation correctness |

Each is reported with a 95% interval, explained in [[The maths]].

The scoring is strict:

- **Partly correct counts as not correct.** A missing condition can matter as much as a wrong fact.
- **Refusing a question it could answer counts as not correct.**
- **One unsupported claim fails the whole answer.** The number of unsupported claims is also reported.

## Can you trust the judge?

Not without checking. A judge can misread a source, or be too strict or too lenient. In the first run it marked an answer correct that gave a passport rule wrongly, though the support check caught it. These steps reduce the risk:

- **A different model family.** The example config has Qwen write the answers and DeepSeek mark them, because a model may favour its own style.
- **Hand checks, not done yet.** A person should mark 30 answers before seeing the judge's verdicts, to measure how often they agree. The owner skipped this for the first run. Claude, the AI assistant that helped build this, read the 30 replies instead, and the [README](https://github.com/leonarduk/RagAndNoBull#results) lists where it disagreed. That is one model reviewing another, so it doesn't replace a person.
- **Failures are counted.** If the judge returns no usable verdict after two tries, that check is left out of the scores and reported.

## Questions it skips

Two sources, both Renfe luggage pages, may not be sent to a model on another computer. With a hosted judge, any question that involves them is skipped, counted and left out of the scores. [[Ingestion]] explains [the rule](Ingestion#licences-and-local-only-sources).

**Why skip the whole question?** Hiding only the Renfe text would make true claims look unsupported, and the answer itself can repeat that text.

## Known limits

- **It only knows what the notes say.** If the owner's expected answer is wrong or incomplete, so is the mark.
- **Few questions.** The intervals are wide, as they are for the other evals.
- **Runs can differ.** The judge may mark the same answer differently another time.
- **The saved results stay private.** They can quote restricted pages, so Git ignores them.

## Where the code is

| File | Job |
|---|---|
| `evals/answers.py` | The judge's instructions, both checks and the scoring |
| `evals/__main__.py` | The command, and what it prints and saves |
| `tests/test_answer_eval.py` | Offline tests, using a scripted stand-in for the judge |
| `tests/test_local_only.py` | Tests that restricted text never reaches a hosted model |
