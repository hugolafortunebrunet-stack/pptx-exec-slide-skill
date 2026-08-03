# pptx-exec-slide-skill

Two Claude skills for internal executive **pre-reads** — the dense, self-contained decks a senior audience reads alone, on a screen, shortly before the meeting, with nobody narrating.

They cover the two halves of the job: getting the argument right before slides exist, and challenging a deck before the room does.

## Skills

| Skill | Use it when |
|---|---|
| [`planning-exec-presentations`](skills/planning-exec-presentations/SKILL.md) | You need a deck for an exec committee, steering committee, board or sponsor update, QBR, business case, or post-mortem — or two new slides inside an existing deck. It interviews you, pushes back on vague answers, sets the governing thought, and returns a storyline plus a slide-by-slide draft. |
| [`reviewing-exec-presentations`](skills/reviewing-exec-presentations/SKILL.md) | A deck exists and needs challenging — "poke holes in this", "is this ready for the steering committee", "what will my SVP ask", "cut this from 20 slides to 6". Runs thirteen checks, ranks findings by what happens in the room, and predicts the questions the deck cannot answer. |

Not for sales pitches, vendor pitches, or investor pitch decks — their conventions are wrong for an internal room.

Both share a house style: answer first, fewest slides, one idea per slide, headline pairs (a title of six words or fewer plus a takeaway subtitle), nothing unsettled left untagged, no invented numbers, every ask with an owner and a date, money in Canadian dollars.

## Layout

```
skills/
├── planning-exec-presentations/SKILL.md
└── reviewing-exec-presentations/SKILL.md
```

Each skill is a single self-contained `SKILL.md` — no bundled references, scripts, or assets to install alongside it.

## Installing

Copy either folder (or both) into your skills directory:

```bash
cp -r skills/planning-exec-presentations  ~/.claude/skills/
cp -r skills/reviewing-exec-presentations ~/.claude/skills/
```

Claude selects them from the `description` in each file's frontmatter, so no explicit invocation is needed.

## How they fit together

```
planning-exec-presentations  →  reviewing-exec-presentations  →  pptx
   storyline + slide draft         challenge and fixes            builds the file
```

Planning stops at the draft on purpose: once slides exist, people edit formatting instead of fixing the argument. Both skills hand off to `pptx` for the build, and the reviewing skill uses `pptx`'s read path (or `pdf-reading`) to extract a deck it has been given. Those two are separate skills and are not included here.

## License

MIT — see [LICENSE](LICENSE).
