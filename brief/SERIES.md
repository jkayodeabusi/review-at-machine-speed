# The series — decided

Five episodes, biweekly, ten weeks. Each ends with the viewer holding something
they did not have at the start.

| # | Episode | Runs | Branch | Viewer walks away with |
| --- | --- | --- | --- | --- |
| 1 | The factory floor | 12–14 min | `ep1-factory` | A reproduced repo where agent, scanner and review agent all pass broken code |
| 2 | Three states, and how to classify a check | 15–18 min | `ep2-states` | The two questions applied to real code, including one they get wrong |
| 3 | Design review at machine speed | 14–16 min | `ep3-design` | A component-and-check map, and two conventions committed to |
| 4 | Code review at machine speed | 14–16 min | `ep4-review` | A review checklist shorter than the one they started with |
| 5 | Reviewing the review agent | 16–18 min | `ep5-agent` | An agent instruction file built from their own catalogue, with before-and-after numbers |

## The arc

Episodes 1 and 5 are the same experiment run twice. In episode 1 the review
agent waves through a broken PR and the viewer is told nothing can be done about
it yet. In episode 5 the same agent, on the same repo, catches it — because a
human did the classification work in episodes 2 through 4 and handed the machine
a specification it did not have before.

That closes the loop and makes the argument structurally rather than
rhetorically. Nobody has to be told that human judgment is what makes the
machine useful; they watch it happen.

Every script must respect that arc. Episode 1 does not hint at the fix.
Episode 5 explicitly calls back to episode 1's cold open.

## The companion service

`review-at-machine-speed` — a small multi-tenant invoicing and payments service.
Money movement is in it because that is where authorization questions have
teeth.

**Stack:** Python, FastAPI, SQLAlchemy, Postgres, pytest, GitHub Actions.

**Branches:** `main` is the finished state, all conventions in place, rules in
CI. One branch per episode as listed above. Each carries a `RUNBOOK.md` with the
exact commands, the expected output, and a "you are done when" line.

## The flaw set — three, and only three

| Flaw | State | Appears in |
| --- | --- | --- |
| Tenant-scope omission on an invoice read | Absent | Ep 1, 2, 5 |
| Password reset: Argon2 correct, no rehash path, token with no expiry | Absent | Ep 1, 2 |
| HTML-escaped value landing in a URL attribute | Wrong context | Ep 1, 4 |

Episode 2 adds a fourth for the third state: a permission decorator that is
correct, unit-tested, and never executes.

Resist adding more. The point is not a vulnerable-app bingo card — it is one
clean example per category of the series' own argument.

## Publishing, per episode, in order

1. Branch tagged, `RUNBOOK.md` final
2. Video, with chapters, repo link in the first line of the description
3. One short, next day, cut from episode footage
4. One LinkedIn carousel, two days later, 1080×1350 template

Playlist framing: one playlist, two series in order — *17 Security Design
Patterns*, then *Code Review at Machine Speed*. First teaches the vocabulary,
second teaches the method.
