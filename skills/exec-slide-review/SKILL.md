---
name: exec-slide-review
description: Review a PowerPoint deck or individual slides for executive readiness and return specific, prioritized fixes. Use this whenever someone shares a .pptx or slide content and asks for a review, critique, feedback, a "sanity check", a red-team, or help tightening a deck before it goes to leadership, a board, a steering committee, or a client — including softer phrasings like "does this land?", "is this ready to send?", "can you make this sharper?" or "my VP is going to tear this apart". Also use it when a deck was just built and nobody has pressure-tested it yet.
---

# Reviewing a deck for executive readiness

A useful review is not a list of things that are wrong. It is a short, ordered list of changes that would most improve the odds the deck gets the decision it's asking for. Executives reject decks for a small number of recurring reasons — no clear ask, titles that describe instead of conclude, evidence that doesn't prove the claim above it, and density that makes the point impossible to find. Look for those first, before anything cosmetic.

## Step 1 — Read the deck as the audience, not as the author

Get the content first. If you're handed a .pptx, extract it before judging it — reviewing from the user's summary means reviewing a deck that doesn't exist. `python-pptx` is the reliable path:

```python
from pptx import Presentation
prs = Presentation("deck.pptx")
for i, slide in enumerate(prs.slides, 1):
    texts = [sh.text_frame.text for sh in slide.shapes if sh.has_text_frame]
    print(f"--- Slide {i} ---")
    print("\n".join(t for t in texts if t.strip()))
```

Note charts and tables too (`shape.has_chart`, `shape.has_table`) — a slide whose argument lives in a chart will look empty from text alone, and calling it empty would be wrong.

Then ask what you'd need to know to judge it fairly, if the user hasn't said: who the audience is, what decision is being asked for, and how long the slot is. A deck that's wrong for a 10-minute steerco can be perfect as a pre-read, and you can't tell the difference without knowing.

## Step 2 — Run the deck-level checks

These matter more than any individual slide, because they're the ones that sink a meeting:

- **Is the ask explicit?** Find the sentence that says what the audience must decide or do, and by when. If it isn't there, that's finding number one regardless of what else you notice.
- **Does the recommendation appear early?** Executives who reach slide 14 without knowing the conclusion stop listening around slide 5. Answer-first beats build-up.
- **Read the titles alone.** Extract every slide title in order and read them as a standalone paragraph. If they don't tell a coherent story, the deck doesn't have one — the audience only reliably reads titles, so this is close to what they'll actually absorb.
- **Does each section earn its place?** Anything that doesn't move the argument toward the ask belongs in the appendix. Length itself is a finding when the deck exceeds the time slot.
- **Is the logic MECE and complete?** Gaps in the argument and overlapping sections both read as sloppy thinking to a skeptical audience.

## Step 3 — Run the slide-level checks

For each slide, in roughly this priority:

- **Action title**: a full-sentence takeaway, not a topic label. "Cost breakdown" fails; "Support costs doubled because ticket volume outgrew headcount" passes.
- **Title–evidence match**: does what's on the slide actually prove the title? This is the most common substantive defect. A title claiming causation over a chart showing correlation is a real problem, not a nitpick.
- **One idea per slide**: two arguments on one slide means neither lands.
- **Density**: roughly one chart or one table or ~5 bullets, bullets under two lines. Beyond that, executives skim and take away nothing.
- **Numbers**: units, time periods, bases, and sources labeled. Do the numbers on the slide reconcile with each other and with other slides? Inconsistent totals across slides destroy credibility faster than any design flaw.
- **Chart choice**: does the visual form fit the comparison being made, is the message obvious within a few seconds, are axes labeled, and is the takeaway called out on the chart rather than left for the reader to derive?
- **Anticipated pushback**: name where a skeptic will attack and whether the deck has an answer. This is the highest-value thing you can offer that the author can't easily see themselves — they know their argument too well to spot its soft edge.

Formatting consistency (alignment, fonts, colors, capitalization) matters, but report it last and in aggregate. It is real and worth fixing, and it is also the thing reviewers over-index on because it's easy to spot.

## Step 4 — Report findings so they can be acted on

Order by impact, and be specific enough that the author knows exactly what to change. Vague feedback ("tighten this up") gets ignored because it can't be executed. Use this structure:

```markdown
## Verdict
[Ready / Ready with fixes / Needs rework] — one or two sentences on why.

## Top fixes (highest impact first)
1. **[Slide N] Problem** — why it costs you with this audience. Suggested fix: [concrete rewrite or change].

## Slide-by-slide notes
**Slide N — [current title]**
- Issue: ...
- Suggested title: "..."

## Anticipated pushback
- "[the question the skeptic asks]" → the deck currently [does / doesn't] answer this. Suggested: ...

## Consistency and formatting
- Grouped list of smaller items.
```

Rewrite weak titles rather than just flagging them — a proposed title is worth ten sentences of critique, and it also proves the critique was fair. Where a slide's problem is that its evidence doesn't support its claim, say which of the two you'd change and why.

Be direct about a deck that isn't ready. A soft review that lets a weak deck reach a board meeting fails the user in a way that bluntness never does. Being direct is not the same as being exhaustive, though — a hundred findings is a list nobody acts on. Lead with the handful that decide whether this deck works.

## Related

Planning a deck's storyline before it's built is covered by the `exec-slide-planning` skill; when a review concludes the structure is wrong, that's the skill to hand off to. The shared standards behind both live in `references/exec-slide-principles.md`.
