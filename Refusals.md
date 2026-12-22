> Added in [PR 47](https://github.com/leonarduk/RagAndNoBull/pull/47), merged on 21 December 2026.

Some questions shouldn't be answered from stored documents, because the answer changes daily or the documents don't contain it. The `ask` command checks for this in three steps, and the first two don't need the answer model at all.

## Try it

Set up `ask` as described in [[Cited answers]]. Copy `config.example.yaml` to `config.yaml` again if yours has no `min_score` setting.

```
python -m app ask travel "What does tomorrow's Madrid to Seville train ticket cost?"
python -m app ask travel "What is the capital of Mongolia?"
```

The first is refused as live data, with advice on where to look. The second gets "Not covered".

## Why was my question refused?

List your recent questions, then add an id from the list:

```
python -m app traces travel
python -m app traces travel 26de53c8
```

The reason comes first. For a relevance refusal, it gives the best score and the score needed. For live data, it can't yet say which rule matched. [[Tracing]] explains the rest.

## The three steps

| Step | Question it asks | If it fails |
|---|---|---|
| **1. Live data** | Does the answer depend on a specific day, departure or current availability? | Refused before searching, with a pointer to a better source |
| **2. Relevance** | Is any indexed passage close enough to the question? | "Not covered", without asking the model |
| **3. The model's reply** | Do the passages contain the answer? | "Not covered" |

An answer that gets through all three still has its citations checked, as described in [[Cited answers]].

## What counts as live data

| Question | Treated as | Why |
|---|---|---|
| What does tomorrow's train ticket cost? | Live | The price depends on the day |
| Is there a wildfire warning this week? | Live | Conditions change |
| What does an extra bag cost on Avlo? | Answered | It is a published fee |
| What is the latest official warning for Portugal? | Answered | It is on a stored page with a date |
| My train was cancelled today. What are my rights? | Answered | The rule is the same every day |

Published fees and warnings can change too, so each source is listed with the date it was retrieved.

## How the live-data check works

It is a word check, not a model. A question counts as live if it contains either:

- a phrase that is always live, such as "exchange rate" or "seats left", or
- a live subject, such as "ticket" or "weather", together with a specific day, date or time.

Words such as "compensation", "refund" or "passport" switch the check off, because they show the question is about a rule.

Each corpus lists its own subjects and message in `settings.yaml`. Recognising days, dates and times is shared code, in English only. A corpus without that file has no live-data check.

## How the relevance cut-off was chosen

With `nomic-embed-text`, unrelated questions such as "How do I reset my router?" scored at most 0.594 against the travel pages. The answerable golden questions scored at least 0.710. The cut-off, `min_score`, is 0.65, between the two.

It comes from a small sample, and it only makes sense for this embedding model. Measure it again if you change the model or the documents.

## Design choices

- **Cheap checks first.** The first two steps are fast and give the same result every time.
- **Say where to look.** A live-data refusal points to a better source instead of just saying no.
- **Prefer simple rules that can be read and edited.** The word lists are plain text, so anyone can see why a question was refused.

## Known limits

- **Near-misses get past the cut-off.** "How much luggage can I take on Eurostar?" scores 0.787, because the documents cover luggage and trains, just not Eurostar. Only the model can decline these, and it doesn't always do it cleanly.
- **The model sometimes gets it wrong.** In a hand-read trial, it answered "No" to a question about passport lanes that the sources don't cover. It also declined one about Madeira and the Azores that they do help with.
- **Word lists miss things.** "Is my flight to Faro delayed?" got past the check, and the model then declined it.
- **Small differences in wording matter.** "Seats left tomorrow" counts as live, but "Are there seats on the 9am train tomorrow?" doesn't. The model declined that one too, but without the advice on where to look.

## How well it works

In the first test, it refused 4 of the 5 questions it should have, and wrongly refused none of the 15 it could answer. That is a small sample. The [[Refusal eval]] explains the scores and their limits.

## Where the code is

| File | Job |
|---|---|
| `app/live_data.py` | The live-data check |
| `travel/settings.yaml` | The travel word lists and message |
| `app/answer.py` | Runs the three steps in order |
| `app/trace_text.py` | Explains a refusal, for the `traces` command |
| `config.example.yaml` | The `min_score` setting |
