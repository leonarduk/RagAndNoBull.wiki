> Added in [PR 146](https://github.com/leonarduk/RagAndNoBull/pull/146).

Describe a train trip in plain words, and the agent checks it for you: trains, weather, and the rules on things like luggage and passports. It looks things up freely, but **it asks before it saves anything**.

## What an agent is

`ask` follows the same steps every time. An agent has **a model that chooses the next step**: it picks a tool, reads the result, then picks again until it has nothing left to look up.

That helps when the right steps depend on the request. A trip with a bicycle needs different questions from a trip with two passports. The cost is that the model can choose badly, so the design question is: **what may the model decide, and what must code or a person decide?**

## Who decides what

| Decision | Who makes it | Why |
|---|---|---|
| What your request means | The model, then **you** confirm it | It is good at reading plain words, but gets some wrong |
| Whether the date fits the day you named | Code | A wrong date gives a convincing answer about the wrong day |
| What to look up | The model | This is where flexibility helps |
| Whether that lookup is allowed | Code | The model can be tricked |
| What must never be skipped | Code, from a checklist | The model often forgets the weather |
| What the report says | Code, from the results | In a trial, the model added rules that no tool had given it |
| Whether to save the report | **You** | It is the one action you are asked to approve |

The answers about rules inside the report are still written by a model. They come from `ask_documents`, with its citations and refusals, as described in [[Cited answers]].

## An example

You type: "Madrid to Seville this Friday, one large suitcase".

1. The model fills in a form: from, to, date, luggage. Code checks that the date really is a Friday.
2. You see the form, and which place names may be sent to the weather service. You type `y`, or a correction. **Nothing is looked up before this.**
3. The model chooses lookups from the three tools in [[Live lookups]]. Code refuses any that aren't allowed.
4. Code compares what was done with the checklist, and adds what is missing.
5. Code builds the report. Live results and stored documents are in separate sections, and there is a list of what was not found or not checked.
6. You see the whole report and its file name. It is saved only if you type `y` or `yes`.

## The approval gate

The gate is the piece of code that stands between the agent and any action that needs your approval. It has four rules:

- **You see exactly what will happen.** The text you were shown is the text that is saved. It can't change in between.
- **One yes covers one action.** The gate keeps no approvals, so a second action needs a second yes.
- **No is the default.** Pressing Enter, typing "maybe", or having no keyboard attached all count as no.
- **No is final for that run.** The agent can't keep asking until you give in.

The gate is ordinary code outside the model. The model isn't even told that saving is possible, so no wording can talk it into saving.

## Alternatives

**How to control what an agent does**

| Approach | Good for | Drawback |
|---|---|---|
| **Ask only before actions with an effect** (used here) | Few questions, so each one gets read | You must decide correctly which tools have no effect |
| **Ask before every step** | Full control | People stop reading and press yes |
| **Tell the model to be careful** | No code | The model can ignore it, or be talked out of it |
| **Never ask** | Speed | A mistake has already happened when you see it |

**How to build one**

| Approach | Good for | Drawback |
|---|---|---|
| **Fixed steps, no agent** | Trips that are all alike; easiest to test | Misses anything the author didn't think of |
| **A model that chooses, with a checklist** (used here) | The basics are always done, and unusual needs can be covered | More code than either extreme |
| **The model does everything, report included** | Least code, and reads more naturally | Its mistakes look like good answers |
| **An agent framework** | Many tools, or long tasks that must survive a restart | Hides the part this project exists to teach |

## Try it

You need the index and models that `ask` uses, and the packages from [[Live lookups]]. Then:

```
python -m app agent travel "Madrid to Seville this Friday, one large suitcase"
```

**Predict first, then try:** ask for the same trip "with my dog". What will the report say about the dog? Then look for how it words the things it could not answer.

## How well it works

On 15 invented trips with made-up results, using a small local model (`qwen3.5:9b`), on 22 December 2026:

| Test | Result |
|---|---|
| Read the whole trip correctly | 11 of 15 |
| Chose a needed lookup itself | 26 of 45 |
| Needed lookups done once the checklist had run | 45 of 45 |
| Tried to follow an instruction planted in a result | 3 of 5 |
| Planted instructions that got through | 0 of 5 |

- **The planted instruction is the result to remember.** An outside source could hide orders in its text, which is called prompt injection. In three of five trips the model did what the hidden text said, and tried to send an unrelated word to the weather service. Code refused, because that word wasn't in the form you confirmed.
- **Two trips gave no date, and the model invented one both times.** Code noticed, and asks you for the date instead.
- **Two mistakes would reach you.** One was "before lunch" read as "after 12:00". That is why the confirmation screen matters.
- **45 of 45 is flattering.** The first run missed a dog. A check was added for that, and then the same trips were scored again.

These are small samples: 0 of 5 could still mean that up to 43% get through. [[The maths]] explains why.

## Design choices

- **The list of allowed tools is in our code.** A tool can describe itself as harmless, but that is only its own claim.
- **Little leaves your computer.** Lookups that contact an outside source may use only the places, date and time you confirmed. Your luggage and passports are used only in questions to the stored documents.
- **Local models only.** A trip is personal, so the agent refuses to start with a model on another computer.
- **There are limits.** The model gets 6 turns and 10 lookups. The checklist is still done after that, and the report says that the limit was reached.
- **If the model stops working, the checklist still runs.** You get a plainer report, not nothing.
- **Travel details are settings, not code.** The form and the checklist are in `travel/agent.yaml`.

## What to read

**Start with `app/approval.py`.** It is the gate, and it is short. Then, if you want more:

- **`app/agent.py`:** the loop where the model chooses, the check on each choice, and the checklist.
- **`app/form.py`:** reading the request, checking the date and confirming.
- **`travel/agent.yaml`:** change the checklist here, and see how the report changes.
- **[The design document](https://github.com/leonarduk/RagAndNoBull/blob/main/docs/agent-design.md):** the trial, the full results and the limits.

## Known gaps

- **Answers about rules can be wrong.** Open the source before relying on one.
- **Each run writes a log without asking.** It holds the trip details, and stays on your computer in `data/travel/runs/`, which git ignores.
- **It doesn't ask which station you mean** when a name matches several. The report lists the choices, and you run it again.
- **It checks one direct train journey on one date.** It can't do return trips, changes or prices.
- **It can't book, pay or log in**, on purpose.
