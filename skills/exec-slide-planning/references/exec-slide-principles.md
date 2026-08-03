# Exec slide principles

Shared standards behind the `exec-slide-planning` and `exec-slide-review` skills. Read this when you need more depth than the SKILL.md summary — writing a title that resists compression, deciding whether a slide is too dense, or explaining to a user *why* a change matters.

## Contents

- [Why exec decks differ](#why-exec-decks-differ)
- [Answer-first / pyramid structure](#answer-first--pyramid-structure)
- [Action titles](#action-titles)
- [Evidence that matches the claim](#evidence-that-matches-the-claim)
- [Density limits](#density-limits)
- [Charts](#charts)
- [Numbers and sourcing](#numbers-and-sourcing)
- [Deck length and appendices](#deck-length-and-appendices)
- [Common failure modes](#common-failure-modes)

## Why exec decks differ

Executive audiences read under three constraints that ordinary presentations don't face: they have less context than the author, less time than the deck assumes, and a decision to make. Nearly every rule below follows from those three facts. When a rule seems to conflict with a specific situation, resolve the conflict by asking which choice helps a busy, skeptical, decision-making reader — not by applying the rule mechanically.

## Answer-first / pyramid structure

Put the conclusion at the top, then the reasons that support it, then the data supporting each reason. This is the reverse of how analysis is usually done, which is why it feels unnatural to write and why so many decks arrive in chronological "here's what we did" order.

The payoff is that the audience can stop reading at any depth and still have something true and useful. An executive who reads only the recommendation slide leaves with the right conclusion. One who has time for the full deck gets the proof. A build-up structure gives the first reader nothing.

Applied at deck level: recommendation within the first two or three slides. Applied at slide level: the takeaway is the title, and everything below it is support.

## Action titles

An action title states the conclusion of the slide in a full sentence. A topic title names the subject and leaves the reader to derive the point — which they usually won't, and when they do they may derive a different one than you intended.

| Topic title (weak) | Action title (strong) |
|---|---|
| Q3 results | Q3 revenue grew 12%, but entirely from one account |
| Migration timeline | Migration slips to Q1 unless we add two engineers by October |
| Competitive landscape | Two entrants now undercut us on price in our core segment |
| Customer survey findings | Churn risk concentrates in customers who never onboarded |

Practical tests:

- Could this title be true of a different quarter, project, or company? If yes, it's a label.
- Does it contain a verb and a specific fact? Titles without either are almost always labels.
- Read all titles in sequence. They should read as the deck's argument in miniature. This is also the fastest structural diagnostic available — most structural problems show up here before anywhere else.

Keep titles to one line where possible; two is acceptable when the nuance is load-bearing. A title that needs three lines is usually two slides.

## Evidence that matches the claim

The most common substantive defect in exec decks is a title asserting more than the slide's evidence supports. Recurring patterns:

- **Causation claimed, correlation shown.** "Price increases drove churn" over a chart of both trending together.
- **General claim, single instance shown.** "Customers want X" backed by one quote.
- **Directional claim, no baseline.** "Costs are under control" with no prior period or target to compare against.
- **Aggregate hiding the story.** A flat total masking two segments moving hard in opposite directions — the segments are usually the actual finding.

The fix is one of two moves: weaken the title to what the data supports, or bring evidence that supports the title. Which one depends on whether the stronger claim is true — so ask, don't assume.

## Density limits

Roughly one chart, or one table, or about five bullets per slide, with bullets under two lines each. These aren't sacred numbers; they're the point past which readers switch from reading to skimming, and a skimmed slide transmits only its title.

If a slide is over the limit, the options in order of preference: cut what isn't load-bearing, split into two slides with two distinct takeaways, or move detail to an appendix and reference it.

A dense pre-read can be more generous than a dense presented slide, because the reader controls the pace. Presented slides compete with the presenter's voice, and the slide always loses.

## Charts

Match the visual form to the comparison:

| Comparison | Form |
|---|---|
| Change over time | Line (many periods) or column (few periods) |
| Ranking across categories | Horizontal bar, sorted |
| Part of a whole | Stacked bar, or a table — pie charts beyond three slices are hard to read |
| Two variables' relationship | Scatter |
| Progress against a target | Bar with a reference line |
| Composition of a change | Waterfall |

Regardless of form: label axes and units, call the takeaway out on the chart itself (an annotation, a highlighted bar, a callout), and cut gridlines, 3D effects, and decorative color that don't encode data. The reader should get the message in a few seconds without decoding a legend.

## Numbers and sourcing

- State units, currency, time period, and the base of any percentage.
- Reconcile totals across slides. Two slides disagreeing about the same number costs more credibility than any other single defect, because it makes every other number suspect.
- Cite the source and as-of date for external or contested figures.
- Distinguish actuals from forecasts and estimates visually or in the label. Blurring the two invites a challenge you will lose.
- Never invent a number to fill a gap. Mark it as missing — an explicit gap is a manageable problem, a fabricated figure discovered in the room is not.

## Deck length and appendices

Budget roughly one substantive slide per 2–3 minutes of the slot. A 15-minute steerco supports perhaps 5–7 main slides.

Everything that supports but isn't required goes to an appendix: methodology, detailed financials, alternative scenarios considered and rejected, background. This is not a demotion — a short main deck with deep, well-organized backup signals that the author knows what matters, and it's the structure that survives contact with an audience that asks hard questions.

## Common failure modes

- **No ask.** The deck informs and then stops. The audience doesn't know what's expected of them and the meeting ends without a decision.
- **Chronological structure.** "Here's what we did" instead of "here's what you should do." The audience doesn't care about the journey.
- **Topic titles throughout.** The deck can only be understood by reading every slide in full, which nobody does.
- **Analysis dumping.** Every chart produced during the work makes it in, because it took effort. Effort spent is not a reason to include a slide.
- **Buried recommendation.** The conclusion arrives on the last slide, after the audience has already formed its own.
- **Unanticipated pushback.** The obvious objection isn't addressed anywhere, and the presenter improvises badly in the room.
- **Inconsistent numbers.** Totals that don't tie across slides.
