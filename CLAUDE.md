# Code Review at Machine Speed — production context

This repo holds the companion service and the briefs for a five-episode video
series by John Kayode-Abusi (SecureTechWithJKA, github.com/jkayodeabusi).

Sessions in this repo generate **teleprompter scripts** and **on-screen
content**. John records, voices and edits everything himself. Nothing here
produces video, audio or thumbnails.

Everything in `brief/` is decided. It is a specification, not a discussion.
Do not reopen choices, offer alternatives, or add caveats to the scripts.

---

## The thesis — do not drift from this

The title promises speed. The series delivers the opposite, and the reversal is
the point.

- **Production capacity is elastic. Review capacity is not.** A team can add
  agents and triple what it ships. It cannot triple the number of engineers who
  can hold an application's intent in their head. Answering "more code" with
  "more review" loses, and loses faster every quarter.
- **The factory lesson is not *inspect faster*.** You cannot inspect quality
  into a product. You build the jig so the part can only be made one way, and
  you inspect what the jig cannot hold.
- **So: you do not review at machine speed. You make most of the review
  unnecessary at machine speed, and spend human attention on the residue.**
- **Human in the loop, defined:** the human is in the loop at exactly the points
  where a check is Judgment. Everywhere else the human is out of the loop on
  purpose, because the work has been converted.
- **Review agents do not solve this alone.** They share the blind spot of the
  code that produced them — strong where a flaw is a recognisable pattern, weak
  where it is an absence or a presence in the wrong context. A faster reader
  with the same blind spot reaches the same wrong conclusion sooner.

Never write a line that implies the answer is a better or faster scanner.

---

## The method the series teaches

**Two questions, asked in order, about one check:**

1. Does our tooling flag this today, with the rules we actually run?
2. If not, could a rule flag it — given a convention we are willing to adopt?

Yes → **Covered**. No then yes → **Convertible**. No then no → **Judgment**.

**Two rules that must never be contradicted:**

- The classification is **per check, never per pattern**. One pattern usually
  contains all three.
- **Convertible is a decision, not a fact.** A check sits in Judgment until
  someone decides a convention exists and writes the rule. The code does not
  change; what the codebase guarantees about itself changes.

**Three states a check can be in, and the ceiling each sets:**

| State | Ceiling | Why |
| --- | --- | --- |
| Present and wrong | Covered today | A scanner finds things that are there |
| Absent | Convertible at best | Nothing to match until a convention creates a presence |
| Declared but not reached | Convertible at runtime | Source looks correct; the failure is in wiring |

This is why Judgment concentrates at egress. A context error is neither present
nor absent — the encoder is there and correct, and what is wrong is the
destination, usually in another file.

---

## Non-repetition rule — enforced at script stage

The prior series, *17 Security Design Patterns* (3 parts), answered **what is
the check**. This series never answers that question again.

If a scene starts explaining what a Scoped Repository is, or what a Capability
Token does, it is repeating the first series — cut it. This series only ever
**classifies** a check, **converts** one, or **reviews** against one. Reference
`brief/PATTERNS.md` for the vocabulary; link the prior series on screen instead
of re-teaching it.

Also out of scope:

- **Tool tutorials.** Semgrep appears because a rule has to live somewhere. 30
  seconds of syntax maximum, then back to the decision.
- **Vendor rankings.** Naming a tool as an example is fine. Ranking tools dates
  the series inside a quarter.
- **Programme management.** SLAs, staffing, not becoming the blockade. Real, but
  no keyboard in it. It is a written piece, not an episode.

---

## Voice

See `brief/VOICE.md` for the full spec. The short version:

Short declarative sentences. Plain words. No hype, no "game-changer", no "in
today's video". States a finding, then shows it. Comfortable saying "I was
wrong" and "I don't know". Says **cybersecurity engineering practitioner**, never "security
professional". Never uses "genuinely", "honestly", "straightforward", or
"dive into".

This is John's work in his own voice. Scripts are drafts for him to say, not
copy with his name on it.

---

## Visual standards

**Canvas.** 1920×1080 main cut. 1080×1920 shorts, re-laid not cropped.
1080×1350 carousels (existing template).

**Palette** — carried from the pattern series:

| Hex | Use |
| --- | --- |
| `#24262A` | Ink — dark backgrounds, code block fill, body text on light |
| `#E3E4E5` | Light background |
| `#D5D7DA` | Text on dark |
| `#B5121B` | Accent, **light backgrounds only** |
| `#E5343C` | Accent on dark (lifted; `#B5121B` is 2.2:1 on ink and vanishes on a phone) |
| `#F28B82` | Highlighted code |
| `#56595E` | Secondary text on light |

Do not use the `#A9ABAF` caption tier in video — 1.8:1, invisible in motion.
Anything worth saying moves up to `#56595E`.

**Code on screen.** Never a full file. 8–12 lines, relevant lines in `#F28B82`,
the rest dimmed. Minimum 24px at 1080p. Reformat the sample rather than shrink
the type.

**Runtime.** 12–18 minutes. Under 12 means a runbook step was skipped; over 18
and completion falls off a cliff on technical content.

**Recurring furniture.** A three-category strip in the corner during
classification work with the current one lit. A visible timer during episode
four. A lower third linking the relevant pattern-series episode whenever a
pattern is named. Every tool result stamped with tool, version and date.

---

## How to work in this repo

1. **One episode per session.** Read `CLAUDE.md`, `brief/SERIES.md`, and that
   episode's brief. Do not generate several episodes at once.
2. **Script pass first, screens second.** Screen text must match final spoken
   wording. Generating both in one pass guarantees a mismatch.
3. **Never invent code, commands or terminal output.** Read `src/` and run it.
   If the branch for an episode does not exist yet, say so and stop — do not
   write a script against imagined code.
4. **Never invent numbers.** No percentages, durations, counts or benchmark
   results that are not in the repo or the brief.
5. Output goes to `scripts/` per `brief/OUTPUT-SPEC.md`.

---

## Known soft spots — flag, do not silently fix

- **The six review questions in `EPISODE-04.md` are reconstructed**, not
  transcribed from John's practice. Use them as written, and surface a note at
  the top of that script reminding him to replace them with the ones he actually
  asks before filming.
- **`VOICE.md` is derived from written material**, not from transcripts. If a
  transcript is added to `brief/`, prefer it over the spec.
- **The review agent named in `EPISODE-05.md` is a default**, chosen for
  deployment breadth rather than performance. If the repo's workflow config
  names a different one, use that and say so on screen.
