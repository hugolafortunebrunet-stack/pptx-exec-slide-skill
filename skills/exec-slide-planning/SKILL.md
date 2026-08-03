---
name: exec-slide-planning
description: Plan the storyline and slide-by-slide outline of an executive PowerPoint deck before any slide gets built. Use this whenever someone is preparing a deck, presentation, board update, steering-committee readout, QBR, investment case, or "a few slides" for leadership — including when they hand over raw material (notes, a doc, spreadsheets, findings) and ask to "turn this into slides", or when they ask what the deck should say. Use it even if they don't say the words "plan" or "outline"; jumping straight into building slides without a storyline is the single most common way exec decks fail.
---

# Planning an exec-ready deck

Executives read decks the way they read a memo they didn't ask for: fast, skeptical, and looking for the decision they're being pulled into. A deck that was built slide-by-slide reads like a tour of the author's work. A deck that was planned first reads like an argument. The whole point of this skill is to force the argument to exist on paper before anyone opens PowerPoint, because restructuring a storyline costs minutes and restructuring 30 formatted slides costs hours.

Work through the four steps below in order. Steps 1 and 2 are where the value is — resist the pull to rush to the outline.

## Step 1 — Pin down the situation

You cannot write a storyline without knowing who is in the room and what they are supposed to do. Ask the user for anything you can't infer from what they've given you:

- **Audience**: who specifically, and what do they already believe? A CFO and a CTO will not accept the same evidence for the same claim.
- **The ask**: what do you want them to *do* when the meeting ends — approve, fund, choose between options, unblock, or simply stay informed? "Inform" is a valid ask but it changes everything downstream: an informational deck needs no recommendation slide and no options comparison.
- **Forum and time**: 10 minutes in a packed steerco is a different deck from a 60-minute working session. Time budget is roughly one substantive slide per 2–3 minutes of discussion.
- **Pre-read or presented live?** A pre-read has to stand alone and can carry denser slides. A live deck can lean on the presenter and should be sparser.
- **Landmines**: what will the skeptic in the room push back on, and who is that person?

If the user is vague on the ask, that's the most important gap to close — say so and ask. Everything else you can make a reasonable assumption about and flag it.

## Step 2 — Write the storyline as sentences, not slide titles

Before any structure, write the argument as 5–9 declarative sentences that could be read aloud as a paragraph and would convince the audience on their own. If the sentences don't hold together as prose, the deck won't hold together either — this is the cheapest possible place to discover that.

A reliable spine for most exec decks is **Situation → Complication → Question → Answer → Evidence → Ask**:

- *Situation*: the shared, uncontroversial starting point. Facts the audience already accepts.
- *Complication*: what changed or what's broken. This is the reason the meeting exists.
- *Question*: the decision that follows from the complication, stated explicitly.
- *Answer*: your recommendation, stated up front — not saved for the end. Executives who don't know where you're heading spend the whole deck guessing instead of listening.
- *Evidence*: the two to four reasons the answer holds. Each becomes a section.
- *Ask*: what you need from this room, by when, from whom.

Check the evidence for MECE-ness — the reasons shouldn't overlap, and together they should be enough to carry the recommendation. If a reason isn't load-bearing for the answer, cut it; interesting-but-irrelevant analysis is what makes decks long.

Show the storyline to the user and get agreement on it before outlining. This is the natural checkpoint, and it's much easier for them to redirect here.

## Step 3 — Turn the storyline into a slide outline

Each sentence of the storyline becomes one slide, sometimes two. For every slide, specify four things:

1. **Action title** — the full-sentence takeaway, not a topic label. "Q3 revenue" is a label; "Q3 revenue grew 12% but entirely from one account" is a takeaway. Read the action titles in sequence with nothing else: they should reproduce your storyline. If they don't, the outline has drifted from the argument.
2. **Evidence that proves the title** — the specific chart, table, or three points that make the title true. Name the actual data, and flag anything you don't have yet.
3. **Visual form** — chart type, comparison table, timeline, matrix, or plain text. Choosing this now surfaces missing data early. Skip precise formatting; that's the build phase.
4. **So-what** — one line on why an executive should care. If you can't write it, the slide is probably backup.

Anything supporting-but-not-essential goes to an appendix section rather than the main flow. Executives respect a short main deck with deep backup; they don't respect a long deck.

## Step 4 — Deliver the plan

Produce the plan as a markdown document (or, if the user prefers, a table) before generating any .pptx. Use this structure:

```markdown
# Deck plan: [title]

**Audience:** ... | **Ask:** ... | **Forum / time:** ... | **Format:** pre-read / presented

## Storyline
[the 5–9 sentences as a paragraph]

## Slide outline
| # | Action title | Evidence | Visual | So-what |
|---|---|---|---|---|
| 1 | ... | ... | ... | ... |

## Appendix / backup
- ...

## Open questions and data gaps
- ...
```

Always end with the open questions and data gaps. Being explicit about what you assumed and what's missing is what makes the plan usable — the user knows exactly where to intervene, and nothing fabricated slips into a deck that goes in front of leadership.

## After the plan

Once the user signs off, building the deck is a separate job. Reviewing a built deck against exec-readiness criteria is covered by the `exec-slide-review` skill. The shared standards both skills work from live in `references/exec-slide-principles.md` — read it if you need more detail on action titles, density limits, or the pyramid structure.
