# pptx-exec-slide-skill

Skills to prepare and review exec-ready PowerPoint decks.

Two Claude skills covering the two halves of the job: getting the argument right *before* slides are built, and pressure-testing a deck *after* it is.

## Skills

| Skill | Use it when |
|---|---|
| [`exec-slide-planning`](skills/exec-slide-planning/SKILL.md) | Someone is preparing a deck, board update, steerco readout, or QBR — or hands over raw material and says "turn this into slides". Produces a storyline and a slide-by-slide outline with action titles, before anything is built. |
| [`exec-slide-review`](skills/exec-slide-review/SKILL.md) | A deck exists and needs a critique, sanity check, or red-team before it reaches leadership. Extracts the deck, runs deck- and slide-level checks, returns prioritized fixes with rewritten titles. |

Both work from the same standards, documented in `references/exec-slide-principles.md` inside each skill — answer-first structure, action titles, evidence that matches the claim, density limits, chart choice, and sourcing.

## Layout

```
skills/
├── exec-slide-planning/
│   ├── SKILL.md
│   └── references/exec-slide-principles.md
└── exec-slide-review/
    ├── SKILL.md
    └── references/exec-slide-principles.md
```

Each skill folder is self-contained, so either one can be installed on its own.

## Installing

Copy either skill folder (or both) into your skills directory:

```bash
cp -r skills/exec-slide-planning ~/.claude/skills/
cp -r skills/exec-slide-review   ~/.claude/skills/
```

Claude selects them based on the `description` in each `SKILL.md`, so no explicit invocation is needed.

The review skill reads `.pptx` files with [`python-pptx`](https://python-pptx.readthedocs.io/):

```bash
pip install python-pptx
```

## License

MIT — see [LICENSE](LICENSE).
