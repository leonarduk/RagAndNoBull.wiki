A trace is the record of what happened to one question: which steps it went through, how long each took, and what came out. It lets you look back at a slow answer or a strange refusal instead of guessing.

## An example

One real question, asked on 22 December 2026 while another program was also using the model:

| Step | Time | What it does |
|---|---|---|
| `live_data` | 0.5 ms | Does this need live information? (see [[Refusals]]) |
| `embed` | 1,714 ms | Turns the question into a vector |
| `search` | 10 ms | Finds the 10 closest chunks |
| `relevance` | 0.05 ms | Is the best chunk close enough? |
| `hosted_model` | 0.03 ms | May this text go to the model being used? |
| `generate` | 16,329 ms | The model reads 2,228 tokens and writes 105 |
| `citations` | 0.1 ms | Does the reply cite sources it was given? |
| **Whole question** | **18,057 ms** | Status: `answered` |

**Where did the time go?** About 90% was the model (16,329 / 18,057). Making the search twice as fast would have saved 5 ms.

**A step that did not run is missing.** That tells you where a question stopped:

| Outcome | Last step in the trace |
|---|---|
| Refused as live data | `live_data` |
| Refused by the relevance cut-off | `relevance` |
| Blocked, because the text may not leave this computer | `hosted_model` |
| The model failed | `generate`, marked as an error |
| Answered, not covered (the model's own reply) or rejected | `citations` |

## Spans

The usual word for a timed step is a **span**. Every span carries the id of its trace, and one main span covers the whole question:

```
question  ├──────────────────────────────────────────────┤
live_data ├┤
embed      ├───┤
search          ├┤
generate          ├────────────────────────────────────┤
```

The chunks found are saved with the main span: where each one came from, its rank, its score, and whether the answer cited it.

## What is never saved

A question can hold personal details, and some sources forbid copying their text. So a trace never holds:

- the question or the answer (only the question's length)
- any source text (only where to find it: the source, the start and end position, and a checksum of the page)
- server addresses, keys, or error messages. An error message can repeat part of the question, so only the kind of error is saved.

**This is done with a list of what is allowed, not a list of what is banned.** A field that is not on the list is dropped before saving. A banned list only protects you from the leaks you thought of.

A test checks it. It puts a unique word in the question, a chunk, the model's reply, the key, the server address and an error message, asks through all four commands, then searches the file's raw bytes. None of the words may be there.

**A trace is still private.** The time and the sources used show what you were asking about. Traces stay on your computer, and are deleted after 30 days.

## If saving fails, you still get your answer

If the file is locked or the disk is full, a warning is printed and the answer is unchanged. Tracing helps you look after the service, so it must not be able to break it.

The planned audit trail will do the opposite. It records who allowed an action, so if the record cannot be written, the action must not happen.

## Why OpenTelemetry

[OpenTelemetry](https://opentelemetry.io/) is the common open standard for traces. The other choices were:

| Choice | For | Against |
|---|---|---|
| **OpenTelemetry (chosen)** | A widely used standard, and many tools can read it | Three more packages. It does not decide what is private |
| Writing it by hand | No new packages | Nothing to carry over to other projects |
| A hosted service, such as LangSmith | Ready-made screens | Questions would leave this computer |

OpenTelemetry makes the spans. The part that saves them is ours, about 100 lines, because that is where the privacy rule lives. Nothing is sent anywhere.

## What it costs

Tracing adds about **12 ms** to a question, against several seconds for the model. That is the median of 190 pairs, each asking the same question with and without tracing, using a fake model. A real model's own variation would have hidden so small a difference.

## Try it

There is no command to read a trace yet, so this prints the latest one. Run it from the project folder after asking a question:

```python
import json, sqlite3
from app.trace import TraceStore

path = "data/travel/traces.sqlite"
db = sqlite3.connect(path)
[latest] = db.execute("SELECT trace_id FROM traces ORDER BY started_at DESC LIMIT 1").fetchone()
db.close()
print(json.dumps(TraceStore(path).read(latest), indent=1))
```

**Predict first, then try:** ask "Are there any seats left on tomorrow's train to Seville?" How many steps will its trace have, and how many chunks?

## One file to read

[`app/trace.py`](https://github.com/leonarduk/RagAndNoBull/blob/main/app/trace.py). Start with the three lists of fields near the top, then `_allowed()`, which drops everything else.

## Check your understanding

1. A question was refused, and its trace ends at `relevance`. What do you know about the model's part in that refusal?
2. Why save a checksum of the page as well as the chunk's position in it?
3. A failed trace only prints a warning, but a failed audit record must stop the action. Why the difference?
