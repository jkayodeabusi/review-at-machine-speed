# What to produce, and in what shape

Two passes, never one. Script first. Screens only after John has approved the
script, because screen text must match final spoken wording.

## Pass one — the teleprompter script

Write to `scripts/ep0N-script.md`.

### Format rules

These are prompter rules, not prose rules. A prompter scrolls, and anything that
reads awkwardly at speed costs a take.

- **One sentence per line.** Hard wrap at roughly 12 words.
- **No markdown emphasis in spoken lines.** No `*`, `_`, `#` or backticks —
  they get read aloud by mistake or break the eye line.
- **Cues on their own line, in square brackets, upper case tag:**
  `[SCREEN: terminal, clean]`, `[ACTION: run the scanner]`,
  `[CUT TO: editor, invoices.py]`, `[PAUSE]`
- **A timing mark every 30 seconds:** `[01:30]` on its own line, flush left.
  John uses these to tell mid-take whether he is running long.
- **Blank line between beats**, so a section is findable at a glance.
- **Never a paragraph.** If a thought needs four sentences, that is four lines.

### Shape

```
# Episode 1 — The factory floor
Target: 12–14 min

[00:00]
[SCREEN: terminal, clean, no editor]

[ACTION: paste the prompt, hit enter]

I asked an agent for one endpoint.
It gave me this.

[00:30]
[CUT TO: editor, the generated handler, 6 lines visible]
...
```

### Content rules

- Every spoken claim traces to the brief or to something on screen. No invented
  numbers, durations, percentages or results.
- Never explain what a pattern is. Classify, convert, or review against it.
- No "in today's video", no "let's dive in", no "game-changer", no sign-off
  asking for likes.
- If a beat cannot be written without inventing something the repo does not
  contain, stop and say which file is missing.

## Pass two — the screens

Write to `screens/ep0N/`. Three kinds, each with its own convention.

### 1. Title and concept slides — `screens/ep0N/slides/NN-slug.html`

One self-contained HTML file per slide, 1920×1080, using the palette in
`CLAUDE.md`. No external fonts beyond what is already loaded in the repo's
`screens/_base.css`. These are screenshotted or captured directly, not
presented — no transitions, no build steps.

### 2. Code displays — `screens/ep0N/code/NN-slug.md`

Not an image. A fenced block holding exactly the 8–12 lines that appear, plus a
front-matter line naming which lines are highlighted:

```
---
file: src/api/invoices.py
highlight: [3, 4]
---
```

John renders these in his editor at capture time, so the file is the source of
truth and the line numbers must be real. Check them against `src/`.

### 3. Lower thirds and furniture — `screens/ep0N/furniture.md`

A plain list of every on-screen text element with its timecode from the script:
lower thirds, the three-category strip state, the timer start and stop, the
pattern-series link cards.

## What never to produce

- Thumbnails. John makes those. (If asked anyway: never a frame with his mouth
  open.)
- Audio, voice-over, or any synthesised narration.
- Video files of any kind.
- A description, title or tags unless explicitly asked in that session.
