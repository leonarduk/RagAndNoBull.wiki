Ingestion turns public web pages into an index that can be searched by meaning. It runs before any question is asked, and [[Top-k retrieval]] then searches the result.

```
sources.yaml → download → plain text → chunks → vectors → SQLite index
```

## Try it

You need `config.yaml` (copied from `config.example.yaml`) and Ollama running with `nomic-embed-text`, [explained below](#the-embedding-model-nomic-embed-text).

```
python -m app fetch travel
python -m app snapshot travel --check
python -m app ingest travel
```

To try it without a model server, add `--embedder hash` to `ingest`. That builds a separate, much cruder index for dry runs.

## Step by step

### 1. List the sources

Each topic has its own folder, called a corpus, such as `travel/`. Its `sources.yaml` lists every page with an id, title, URL and licence. Only listed pages are ever used. See [what the licences allow](#licences-and-local-only-sources).

### 2. Download the pages (`fetch`)

Each page is saved as it was received, with a small file recording its URL, retrieval date and checksum. The retrieval date is the one answers will cite.

- Pages already downloaded are skipped. `--refresh` downloads them again and archives the old copy.
- Downloads stay on your machine, in the git-ignored `data/` folder. The repo holds only the URLs.

### 3. Check the snapshot (`snapshot`)

Web pages change, so `snapshot.json` records the checksum of every download. `--check` tells you whether your copies are the ones the published results were measured on. Without `--check`, the command records your current downloads as the new snapshot.

### 4. Convert to plain text

`ingest` starts here. For web pages, it keeps the main content and drops menus, headers, footers, forms and scripts. Some structure is kept as simple marks: headings become `#` lines, list items start with `- `, and table cells are joined with ` | `. PDFs also work, with the optional `pdf` extra.

### 5. Split into chunks

The text is cut into chunks of up to 800 characters, each overlapping the one before by about 100.

- **Why split?** A whole page covers too many topics for one vector to describe well, and an answer should cite a specific passage.
- **Why overlap?** So a sentence at a boundary is less likely to be cut in half.
- **Why 800 and 100?** The second Week 2 experiment tried 400/50, 1200/150 and 800/200, and none did better. Smaller chunks split more rules in two, larger ones leave less room for a second page, and more overlap repeats the same text. See the [results](https://github.com/leonarduk/RagAndNoBull#week-2-experiments).
- Cuts are made at spaces, so words stay whole.
- Each chunk remembers its start and end position in the page. The [[Retrieval eval]] uses this to check which passages were found.

### 6. Turn chunks into vectors

An embedding model turns each chunk into a list of numbers that represents its meaning, so text about similar things gets similar numbers. [[The maths]] shows how two of these are compared. The default, `nomic-embed-text`, expects a label on its input, so chunks are sent as `search_document: ...` and questions as `search_query: ...`.

#### The embedding model: nomic-embed-text

```
ollama pull nomic-embed-text
```

This downloads the model to your computer, once per machine. [Ollama](https://ollama.com) then runs it for you.

- **What it does:** turns a piece of text into 768 numbers. It can't write anything, so answers come from a second model, described in [[Cited answers]].
- **When it runs:** on every chunk during `ingest`, and on your question each time you use `search` or `ask`.
- **Size and cost:** a 274 MB download, free to use (Apache 2.0 licence), and small next to the answer model.
- **Privacy:** it runs locally, so nothing is sent to a hosted service.
- **Using another one:** change the model name and its labels under `embed` in `config.yaml`, then build a new index. Vectors from two models can't be compared, and the relevance cut-off in [[Refusals]] has to be measured again.

### 7. Store them

Each chunk becomes one row in a SQLite file on your computer, `data/travel/index.sqlite`. Git ignores that folder, so the index never goes to GitHub. The row holds the chunk's text, its vector, title, URL, licence, retrieval date, position and the checksum of its page. The 15 travel pages make 442 chunks, and about two thirds of those come from two long Wikivoyage guides.

## Licences and local-only sources

A page being public doesn't mean it can be reused. The licences of all 15 travel pages were checked on 22 December 2026:

| Source | Pages | Licence | Can a demo show its text? |
|---|---|---|---|
| GOV.UK | 6 | Open Government Licence v3.0 | Yes, with credit |
| EU | 5 | CC BY 4.0 | Yes, with credit |
| Wikivoyage | 2 | CC BY-SA 4.0 | Yes, with credit and under the same licence |
| Renfe luggage pages | 2 | All rights reserved | No |

This is a reading of the published terms, not legal advice. The [full notes](https://github.com/leonarduk/RagAndNoBull/blob/main/docs/source-licences.md) list the evidence for each page.

The two Renfe pages are marked `local_only: true` in `sources.yaml`. The code then never sends their text to a hosted model, meaning one that isn't certain to run on your own computer:

| Where | What happens with a hosted model |
|---|---|
| `ingest` | The page is reported as failed, and the others are still indexed |
| `ask` | It stops with a message if the search found one of these pages |
| [[Answer eval]] | Questions that involve these pages are skipped and counted |

With local models, nothing changes. The block was added after the first answer eval run, which had sent seven Renfe extracts to a hosted judge. [Decisions](https://github.com/leonarduk/RagAndNoBull/blob/main/DECISIONS.md) records this.

Renfe's open timetable data is separate. It has its own licence, which allows reuse, and [[Live lookups]] uses it.

## Design choices

- **Safe to run again.** Each page's old chunks are replaced, not duplicated. If embedding fails, the page's existing chunks are left as they were.
- **One bad page doesn't stop the rest.** A page that is missing or has no text is reported, and the others are still indexed.
- **One model per index.** The index records which embedding model built it, and refuses to open with another, because their vectors can't be compared.
- **Little code, few dependencies.** Downloading and HTML conversion use only Python's standard library, and there is no RAG framework.

## Known gaps

- **Fixed-size chunks ignore meaning.** A rule can still be split across two chunks. With the current size, 37 of the 43 passages the golden questions need stay whole.
- **Only the chunk's own text is embedded.** The page title isn't included, so near-identical rules for Spain and Portugal can be hard to tell apart. Adding the title and headings was the first Week 2 experiment. It ranked the right country higher but crowded out other useful pages, with no clear effect overall, so it stays off. Set `add_headings: true` in `config.yaml` to try it. See the [results](https://github.com/leonarduk/RagAndNoBull#week-2-experiments).
- **Pages built by scripts don't work.** If the content only appears after JavaScript runs, there is little or no text to index.
- **Removed sources stay in the index.** Deleting a page from `sources.yaml` doesn't delete its chunks. Delete the index file and ingest again.

## Where the code is

| File | Job |
|---|---|
| `app/sources.py` | Reads and checks `sources.yaml` |
| `app/fetch.py` | Downloads and archives pages |
| `app/snapshot.py` | Records and checks checksums |
| `app/documents.py` | Converts pages to text |
| `app/chunking.py` | Splits text into chunks |
| `app/providers.py` | Calls the embedding model |
| `app/store.py` | Saves and searches the index |
| `app/ingest.py` | Runs steps 4 to 7 |
