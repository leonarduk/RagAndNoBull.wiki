> Added in [PR 117](https://github.com/leonarduk/RagAndNoBull/pull/117).

Stored pages can't know tomorrow's trains, so `ask` refuses questions about them. Live lookups fill part of that gap: an AI assistant can ask this project for train times and the weather, and gets a fresh answer with its source and the time it was looked up.

## What MCP is

MCP (Model Context Protocol) is a standard way for an AI assistant to use tools in another program. It has two sides:

- **The server** offers tools. Each has a name, a description and a list of inputs. This project is the server.
- **The client** is the assistant's side. It reads the list, and the assistant's model decides which tool to call and with what inputs.

Because it is a standard, the server doesn't need to know which assistant is calling. The one unusual part is that **the descriptions are instructions to a model**: they are how the assistant learns when to use a tool, and what it can't do.

## The tools

| Tool | What it does | Where the answer comes from |
|---|---|---|
| `train_times` | Direct trains between two places on one date | Renfe's open timetable |
| `weather_forecast` | The forecast for a place in Spain or Portugal, up to 15 days ahead | Open-Meteo |
| `ask_documents` | The same as `ask`, with its citations and refusals | The stored pages |

**Ticket prices are still refused.** No open source of Spanish rail fares was found. Seats, delays and other train companies aren't covered either.

## An example

You ask an assistant: "Which trains run from Madrid to Seville tomorrow after 15:00, and what do they cost?"

1. The assistant works out tomorrow's date and calls `train_times` with the two cities, the date and `15:00`.
2. The server uses its copy of Renfe's timetable, or downloads a new one if the copy is a day old.
3. It finds which services run that day and which of them stop at both cities, in the right order.
4. It returns the trains, the source, the credit and two times: when the timetable was downloaded, and when you asked.
5. The result also lists what is not included. Fares are on that list, so the assistant should say it can't give the price.

Step 5 has a limit: the server controls what it returns, not what the assistant writes. `ask` can reject an answer with no citations, but an MCP server can't.

## Alternatives

**How to answer live questions**

| Approach | Good for | Drawback |
|---|---|---|
| **Separate lookup tools** (used here) | Each result shows what kind of evidence it is | The assistant has to pick the right tool |
| **Lookups inside `ask`** | One place to ask everything | Mixes fresh and stored evidence, and changes what the refusal tests measure |
| **Download the live pages more often** | No new code | Always out of date by the next change, and many sites don't allow it |
| **Let the assistant search the web** | Covers almost anything | No control over the source, its terms or how it is cited |

**How to speak the protocol**

| Approach | Good for | Drawback |
|---|---|---|
| **Official Python SDK** (used here) | Less code, and it handles old and new versions of the protocol | 29 packages |
| **Written by hand** | Learning how the protocol works; no packages | More code to maintain, for a protocol that changed a lot in 2026 |

The lookups themselves are written by hand and don't use the SDK, so it could be replaced later.

## Try it

From a copy of the repo:

```
pip install -e '.[mcp]'
```

Then tell your assistant to start this command from the repo folder:

```
python -m app mcp travel
```

In Claude Code, for example:

```
claude mcp add travel-lookups -- python -m app mcp travel
```

Train times and weather need no key and no model. `ask_documents` also needs the index and models that `ask` uses, as described in [[Cited answers]].

**Predict first, then try:** ask for Madrid to Seville trains on a date three months away. Will you get trains, "no trains" or something else? The first design choice below explains the answer.

## Design choices

- **"Not published yet" is not "no trains".** Renfe's file listed dates up to September 2027, but fell from about 1,500 trains a day on 24 January to 3 the next day. Trusting the dates would have meant telling people that no trains run in February. So a day with less than a quarter of the busiest day's trains counts as not published.
- **It never falls back to old data.** The timetable is kept for 24 hours and a forecast for 30 minutes. If a new copy can't be fetched after that, the lookup fails and says so.
- **It asks instead of guessing.** Madrid stands for its main stations, listed in `travel/live.yaml`. If another name matches several stations, the tool returns the choices.
- **Outside text is data, not instructions.** Text from a source could try to give the assistant orders, which is called prompt injection. So the tools return times, numbers and short names, never whole pages. Cleaning lowers the risk but can't remove it. The stronger protection is that no tool can book, pay or log in.
- **A refusal is not an error.** "No direct train" is a correct result. Only a lookup that couldn't be done is marked as an error.

## What to read

**Start with `app/mcp_server.py`.** It holds the three tools and what the assistant is told about each. Then, if you want more:

- **`app/gtfs.py`:** reads a timetable in GTFS, a common public format.
- **`app/train_times.py`** and **`app/weather.py`:** the two lookups.
- **`travel/live.yaml`:** the sources' addresses, licences and credits. The code has nothing specific to Renfe.
- **[The design document](https://github.com/leonarduk/RagAndNoBull/blob/main/docs/mcp-live-travel.md):** every source considered, with its terms, cost and limits.

## How it is tested

The tests use a small invented timetable and invented forecasts, so they run offline and always give the same result. The golden questions aren't used, because live answers have no fixed right answer.

The real server was also run once against the live sources. Two separate programs found the same 13 direct Madrid to Seville trains for 23 December 2026.

## Known gaps

- The train times haven't been compared with Renfe's website yet.
- The tests can't notice if a source changes its format. The lookup should then fail rather than give a wrong answer, but nothing warns us.
- There are no journeys with a change, commuter trains or trains inside Portugal. Portugal's timetable file has no licence.
- There are no official weather warnings.
- `ask_documents` leaves out the page quotes that `POST /ask` returns, because many assistants run on hosted models and Renfe's website doesn't allow reuse of its text. Answers written from those pages, in the model's own words, are still passed on.

Train data: [Renfe Data](https://data.renfe.com/dataset/horarios-de-alta-velocidad-larga-distancia-y-media-distancia) (Origen de los datos: Renfe Operadora), CC BY 4.0. [Weather data by Open-Meteo.com](https://open-meteo.com/), CC BY 4.0.
