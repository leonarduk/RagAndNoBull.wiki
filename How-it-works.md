This is the whole process, from public web pages to a cited answer or a refusal. Select a box to open its detail page, or use the links under the diagram.

```mermaid
flowchart TD
    subgraph prepare["1. Prepare, once per set of pages"]
        sources["List of public pages<br/>sources.yaml"] --> fetch["Download and record<br/>the retrieval date"]
        fetch --> chunk["Convert to text and<br/>split into chunks"]
        chunk --> embed["Turn chunks<br/>into vectors"]
        embed --> index[("Index<br/>442 chunks")]
    end

    subgraph answer["2. Answer, for every question"]
        question(["Question from ask<br/>or POST /ask"]) --> live{"Needs live data?"}
        live -- no --> search["Find the 10<br/>closest chunks"]
        search --> relevant{"Close enough?"}
        relevant -- yes --> model["Model writes an answer<br/>from numbered sources"]
        model --> covered{"Do the sources<br/>answer it?"}
        covered -- yes --> check{"Citations valid?"}
        check -- yes --> cited(["Answer with sources,<br/>dates and any warning"])
        live -- yes --> refused(["Refusal"])
        relevant -- no --> refused
        covered -- no --> refused
        check -- no --> rejected(["Error: no<br/>supported answer"])
    end

    subgraph measure["3. Measure, after a change"]
        golden["Golden questions<br/>checked by hand"] --> reval["Retrieval eval"]
        golden --> feval["Refusal eval"]
        reval --> scores(["Scores with<br/>95% intervals"])
        feval --> scores
    end

    index --> search
    search -. tested by .-> reval
    refused -. tested by .-> feval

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
    click golden "https://github.com/leonarduk/RagAndNoBull/wiki/Retrieval-eval"
    click reval "https://github.com/leonarduk/RagAndNoBull/wiki/Retrieval-eval"
    click feval "https://github.com/leonarduk/RagAndNoBull/wiki/Refusal-eval"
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

To try it, run `python -m app ask travel "your question"`, or start the `/ask` endpoint with `python -m app serve travel`.

## 3. Measure

| Test | Question it answers | Command | Details |
|---|---|---|---|
| **Retrieval eval** | Does search find the right passages? | `python -m evals travel` | [[Retrieval eval]] |
| **Refusal eval** | Does it decline the right questions? | `python -m evals travel refusal` | [[Refusal eval]] |

Both report 95% intervals, explained in [[The maths]].

**Not measured yet:** whether the answers themselves are right. Answer evals are planned next.
