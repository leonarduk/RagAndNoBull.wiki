This is the whole process, from public web pages to a cited answer or a refusal. Select a box to open its detail page, or use the links under the diagram.

```mermaid
flowchart TD
    subgraph prepare["1. Prepare"]
        sources["Page list"] --> fetch["Download"]
        fetch --> chunk["Make chunks"]
        chunk --> embed["Make vectors"]
        embed --> index[("Index")]
    end

    subgraph answer["2. Answer"]
        question(["Question"]) --> live{{"Live data?"}}
        live -- no --> search["Find chunks"]
        search --> relevant{{"Close enough?"}}
        relevant -- yes --> model["Write answer"]
        model --> covered{{"Covered?"}}
        covered -- yes --> check{{"Citations OK?"}}
        check -- yes --> cited(["Cited answer"])
        live -- yes --> refused(["Refusal"])
        relevant -- no --> refused
        covered -- no --> refused
        check -- no --> rejected(["Error"])
        cited -.-> trace[("Trace")]
        refused -.-> trace
        rejected -.-> trace
    end

    subgraph measure["3. Measure"]
        golden["Golden set"] --> reval["Test search"]
        golden --> feval["Test refusals"]
        golden --> aeval["Test answers"]
        reval --> scores(["Scores"])
        feval --> scores
        aeval --> scores
    end

    index --> search
    trace ~~~ golden

    click sources "https://github.com/leonarduk/RagAndNoBull/wiki/Ingestion"
    click fetch "https://github.com/leonarduk/RagAndNoBull/wiki/Ingestion"
    click chunk "https://github.com/leonarduk/RagAndNoBull/wiki/Ingestion"
    click embed "https://github.com/leonarduk/RagAndNoBull/wiki/The-maths"
    click index "https://github.com/leonarduk/RagAndNoBull/wiki/Ingestion"
    click question "https://github.com/leonarduk/RagAndNoBull/wiki/Cited-answers"
    click live "https://github.com/leonarduk/RagAndNoBull/wiki/Refusals"
    click search "https://github.com/leonarduk/RagAndNoBull/wiki/Top-k-retrieval"
    click relevant "https://github.com/leonarduk/RagAndNoBull/wiki/Refusals"
    click model "https://github.com/leonarduk/RagAndNoBull/wiki/Cited-answers"
    click covered "https://github.com/leonarduk/RagAndNoBull/wiki/Refusals"
    click check "https://github.com/leonarduk/RagAndNoBull/wiki/Cited-answers"
    click cited "https://github.com/leonarduk/RagAndNoBull/wiki/Cited-answers"
    click refused "https://github.com/leonarduk/RagAndNoBull/wiki/Refusals"
    click rejected "https://github.com/leonarduk/RagAndNoBull/wiki/Cited-answers"
    click trace "https://github.com/leonarduk/RagAndNoBull/wiki/Tracing"
    click golden "https://github.com/leonarduk/RagAndNoBull/wiki/Retrieval-eval"
    click reval "https://github.com/leonarduk/RagAndNoBull/wiki/Retrieval-eval"
    click feval "https://github.com/leonarduk/RagAndNoBull/wiki/Refusal-eval"
    click aeval "https://github.com/leonarduk/RagAndNoBull/wiki/Answer-eval"
    click scores "https://github.com/leonarduk/RagAndNoBull/wiki/The-maths"
```

## 1. Prepare

| Step | What happens | Command | Details |
|---|---|---|---|
| **Download** | Each listed page is saved with its retrieval date and checksum | `python -m app fetch travel` | [[Ingestion]] |
| **Chunk** | Pages become plain text, then overlapping chunks of up to 800 characters | `python -m app ingest travel` | [[Ingestion]] |
| **Embed** | A model turns each chunk into a vector, so it can be found by meaning | Part of `ingest` | [[Ingestion]], [[The maths]] |

## 2. Answer

| Step | What happens | Details |
|---|---|---|
| **Live-data check** | Questions that depend on a specific day are refused before searching | [[Refusals]] |
| **Search** | The 10 chunks closest to the question are found | [[Top-k retrieval]] |
| **Relevance check** | If even the best chunk is too far off, the question is refused | [[Refusals]] |
| **Write the answer** | The model answers from numbered sources only, or says they don't cover the question | [[Cited answers]] |
| **Check the citations** | A reply that cites nothing, or a source it wasn't given, is thrown away | [[Cited answers]] |
| **Show the result** | The answer appears with links and retrieval dates, plus a warning if it mixes official and community-written sources | [[Cited answers]] |
| **Save a trace** | The steps, timings and chunks used are kept on this computer for 30 days, without the question or answer | [[Tracing]] |

To try it, run `python -m app ask travel "your question"`, or start the `/ask` endpoint with `python -m app serve travel`.

## 3. Measure

| Test | Question it answers | Command | Details |
|---|---|---|---|
| **Retrieval eval** | Does search find the right passages? | `python -m evals travel` | [[Retrieval eval]] |
| **Refusal eval** | Does it decline the right questions? | `python -m evals travel refusal` | [[Refusal eval]] |
| **Answer eval** | Are the answers right, and do the sources support them? | `python -m evals travel answers` | [[Answer eval]] |

All three report 95% intervals, explained in [[The maths]].

**Provisional scores:** a second model marks the answers, and no person has checked its marking of the first run yet.
