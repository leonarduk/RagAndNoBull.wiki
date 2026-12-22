> Added in [PR 42](https://github.com/leonarduk/RagAndNoBull/pull/42), merged on 21 December 2026.

The `ask` command answers a question in a few sentences, using only the indexed pages, and shows which pages it used. It builds on [[Top-k retrieval]], which finds the passages the answer is written from.

## Try it

You need an index, as described in [[Ingestion]], and Ollama running with `nomic-embed-text` and `qwen3.5:9b`. Copy `config.example.yaml` to `config.yaml` again if yours is older than this feature.

```
python -m app ask travel "At what amount must cash be declared when entering Spain?"
```

The reply looks like this (shortened):

```
You must declare cash or travellers cheques if the value is 10,000 euros or more [1].

Sources:
[1] FCDO travel advice, Spain, entry requirements (retrieved 2026-12-21, Open Government Licence v3.0)
    https://www.gov.uk/foreign-travel-advice/spain/entry-requirements
```

## How it works

Questions that need live data are refused first, as described in [[Refusals]]. For the rest:

1. **Find the passages.** Retrieval returns the 10 chunks closest to the question. `-k` changes how many.
2. **Number them.** Each chunk is given to the model as a numbered source, with its title and retrieval date. Community-written sources go last and are labelled.
3. **Ask the model.** Its instructions are to use only those sources, cite one for every sentence, include any conditions, and say so if the sources don't cover the question.
4. **Check the reply.** The code looks at the citations before showing anything.
5. **Print the answer** with the sources it cited.

## The possible outcomes

| Outcome | When | What you see |
|---|---|---|
| **Answered** | The reply cites at least one source, and only sources it was given | The answer and its sources |
| **Live data** | The answer depends on a specific day or current conditions (see [[Refusals]]) | "Not answered", and where to look instead |
| **Not covered** | No indexed passage is close enough, or the model says the sources don't contain the answer | "Not covered" |
| **Rejected** | The reply is empty, cites nothing, or cites a source that doesn't exist | An error saying why, without the reply |
| **Blocked** | The search found text that must stay on this computer, and the answer model is hosted (see [[Ingestion]]) | An error naming the source, and advice to use a local model |

A reply cut off by the model's token limit is also an error, because the missing part could be an important condition. So is a prompt too long for Ollama, because cutting it would drop the rules at its start (see [[Attention]]).

## When sources disagree

Official pages and Wikivoyage sometimes give different rules. For example, GOV.UK says a UK passport must be valid for at least 3 months after you leave the Schengen area. Wikivoyage says some visitors only need one valid for their stay.

**Official sources win.** They set or publish the rules, while anyone can edit Wikivoyage. The system handles this in three ways:

1. **Order and labels.** Sources marked `community: true` in `sources.yaml` are listed last and labelled "community-written", because the model tends to lead with what it reads first.
2. **An instruction.** The model is told to follow the other source and say that they differ.
3. **A warning the model can't skip.** If an answer cites both kinds, the code adds a note saying which citations are community-written and to follow the others.

The first two only influence the model, so the third is there for when they fail. In a hand-read trial of five conflict questions, four answers led with the official rule. The fifth led with Wikivoyage, but showed the warning.

Added in [PR 63](https://github.com/leonarduk/RagAndNoBull/pull/63).

## Ask over HTTP

Other programs can ask questions too. Start the server:

```
python -m app serve travel
```

Then send a question from another terminal. In PowerShell:

```powershell
Invoke-RestMethod http://127.0.0.1:8000/ask -Method Post -ContentType application/json -Body '{"question": "At what amount must cash be declared when entering Spain?"}'
```

The reply is JSON:

| Field | Contents |
|---|---|
| `status` | `answered`, `live_data`, `not_covered`, `rejected` or `blocked`, as in the table above |
| `answer` | The answer, or empty unless the status is `answered` |
| `message` | A warning, or the reason there is no answer |
| `sources` | Each citation's title, link, licence, retrieval date and a snippet |
| `model` | The model that replied, or empty if it wasn't asked |
| `trace_id` | The id of this question's trace, or empty if tracing is off (see [[Tracing]]) |

- **Refusals return HTTP 200.** A refusal is a correct result, not a server error, so check `status`.
- **It only works on your own computer.** There is no login, so other machines can't reach it.
- **It answers one question at a time.** Others wait their turn.

Added in [PR 69](https://github.com/leonarduk/RagAndNoBull/pull/69).

## Design choices

- **The model writes only the answer and the source numbers.** Titles, links, licences and dates come from the index, so it can't invent them.
- **"Not covered" always wins.** If a reply contains the not-covered marker along with other text, it is treated as not covered. A hedged answer isn't a supported one.
- **Pages are information, not instructions.** The model is told to ignore any instructions inside a page. That lowers the risk of a page steering the answer, but doesn't remove it.
- **Ten chunks, not five.** The [[Retrieval eval]] found every needed passage for 28 of 29 questions with ten, and 24 with five. That difference is small, so it is a starting point to test.
- **The model is a setting.** Any server with an OpenAI-compatible API can be used by editing `config.yaml`.

## What the checks don't prove

A citation shows where a claim is said to come from, not that the source supports it. In a hand-read trial on the 25 golden questions, most answers looked sound, but some problems got through:

- **Too general:** in an extra test, "Do I need a visa for Spain?" got a rule for British citizens applied to all "other nationals".
- **Missing condition:** an answer about EU family members left out that they need the right residence documents.
- **Should have declined:** it answered "No" to a question about passport lanes that the sources don't cover.
- **Wrong detail:** after the conflict rule was added, an answer about Portugal said a passport issued over 10 years ago "could still be valid". It can't be used for entry.
- **Declined too soon:** it said "not covered" to a question the sources do help with.

So treat answers as drafts and open the source before relying on one, especially for travel rules.

## How it is measured

- **[[Refusal eval]]:** how often questions are wrongly answered or refused.
- **[[Answer eval]]:** whether answers are right and their sources support them. The first scores are provisional.

## Where the code is

| File | Job |
|---|---|
| `app/answer.py` | Builds the prompt and checks the reply |
| `app/providers.py` | Calls the model |
| `app/cli.py` | The `ask` and `serve` commands |
| `app/api.py` | The HTTP endpoint |
| `tests/test_answer.py` | Offline tests, using a scripted stand-in for the model |
