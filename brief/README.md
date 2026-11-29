# Code Review at Machine Speed — brief package

Production briefs for a five-episode video series by John Kayode-Abusi
(SecureTechWithJKA).

## What to do with this

Drop these files at the root of the `review-at-machine-speed` repo, so a Claude
Code session opened there picks up `CLAUDE.md` automatically and can read the
actual service code alongside the briefs.

```
review-at-machine-speed/
  CLAUDE.md              <- persistent context, loads every session
  brief/
    SERIES.md            the five episodes, the arc, the flaw set
    EPISODE-01.md …-05   one per episode, decided
    PATTERNS.md          the 17 patterns classified (reference, not content)
    VOICE.md             how the scripts should sound
    OUTPUT-SPEC.md       exactly what to produce and in what format
  src/ …                 the service (build this first)
  scripts/               generated teleprompter scripts
  screens/               generated on-screen content
```

Without the repo, the briefs still work, but any session will have to invent
code and terminal output — which is the one failure that only shows up while
filming, when the screen does not match the words.

## Order of work

1. Build `src/` and the `ep1-factory` branch so the three flaws reproduce.
2. Open a session, one episode at a time: *"Read CLAUDE.md, brief/SERIES.md and
   brief/EPISODE-01.md. Generate the teleprompter script per
   brief/OUTPUT-SPEC.md."*
3. Edit the script until it sounds like you.
4. Second session or second pass: generate the screens against the final script.

One episode per session. Script before screens, always.

## Three things the briefs flag rather than decide

- **The six review questions in EPISODE-04** are reconstructed from the method,
  not from John's actual practice. Replace them before filming that episode.
- **VOICE.md is derived from written material.** Adding a transcript of any
  existing video to `brief/` will improve every script that follows.
- **The review agent in EPISODE-05** is a default picked for how widely it is
  deployed, not for how well it performs. Swap it for whatever is really in use.

## Source

Built from the handbook *Designing Securely, Reviewing at Scale* and the series
build plan. Both remain the fuller reference; these files are the decided
subset, written for a machine to act on rather than for a person to think with.
