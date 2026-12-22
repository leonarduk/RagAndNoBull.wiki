**RagAndNoBull answers questions from a small set of public documents. It shows its sources, refuses what they can't support, and measures how often it gets that right.**

RAG stands for retrieval-augmented generation: find the relevant passages first, then have a language model answer from those passages only. The first set of documents covers travel in Spain and Portugal.

**New here?** Start with [[How it works]], which shows the whole process in one diagram.

## What it does

| You ask | You get |
|---|---|
| At what amount must cash be declared when entering Spain? | 10,000 euros or more, with a link to the official page and the date it was retrieved |
| What does tomorrow's Madrid to Seville train ticket cost? | A refusal, because stored documents can't know that, and advice on where to look |
| What is the capital of Mongolia? | "Not covered", because the sources don't say |

## How well it works

Results from 22 December 2026, on 38 development questions:

| Test | Result |
|---|---|
| Search found every passage needed, in the top 10 | 28 of 29 questions |
| Refused a question it should refuse | 7 of 9 |
| Wrongly refused a question it could answer | 1 of 29 |

These are small samples, so treat them as a starting point. **The first scores for whether the answers are right are provisional:** a second model marked 20 of 29 correct, and no person has checked its marking (see [[Answer eval]]). So open the source before relying on one. The [README](https://github.com/leonarduk/RagAndNoBull#results) has the full results.

## Try it

You need Python 3.11 or later and [Ollama](https://ollama.com). From a copy of the repo:

```
pip install -e .
ollama pull nomic-embed-text
ollama pull qwen3.5:9b
```

Copy `config.example.yaml` to `config.yaml`, then:

```
python -m app fetch travel
python -m app ingest travel
python -m app ask travel "At what amount must cash be declared when entering Spain?"
```

## Read more

**1. Prepare the documents**
- [[Ingestion]]: how web pages become a searchable index

**2. Answer a question**
- [[Top-k retrieval]]: how a question finds its matching passages
- [[Reranking]]: a second look at the search results, off by default
- [[Cited answers]]: how the answer is written, cited and checked
- [[Refusals]]: how it decides not to answer

**3. Measure the results**
- [[Retrieval eval]]: does search find the right passages?
- [[Refusal eval]]: does it decline the right questions?
- [[Answer eval]]: are the answers right, and do the sources support them?

**4. Use live data**
- [[Live lookups]]: train times and weather for an AI assistant
- [[Trip agent]]: checks a trip for you, and asks before it saves anything

**5. See what happened**
- [[Tracing]]: the steps, timings and chunks behind each answer or refusal, without storing the question or answer

**Reference**
- [[The maths]]: cosine similarity and confidence intervals, with worked examples
- [[Attention]]: how the answer model reads the passages, and why more of them cost more
- [Decisions](https://github.com/leonarduk/RagAndNoBull/blob/main/DECISIONS.md): what was chosen, and why
- [Plan](https://github.com/leonarduk/RagAndNoBull/blob/main/PLAN.md): what is built, and what comes next
