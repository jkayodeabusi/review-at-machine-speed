# Episode 5 — Reviewing the review agent

**Runs:** 16–18 min · **Branch:** `ep5-agent`

**Argues:** a review agent is only as good as the specification it is given, and
almost nobody gives it one. Hand it a catalogue a human classified and it stops
being a generic linter.

This is the most original episode in the series and the one nobody else is
making. It also closes the loop opened in episode one.

## Which agent

**Default: GitHub Copilot code review**, chosen for deployment breadth rather
than performance — a flattering result from an obscure tool is worth nothing. If
`.github/` in this repo configures a different review agent, use that instead
and say so on screen.

Name the agent and its version on screen, and date the result. This is a
measurement with a shelf life and it should look like one.

## Act one — benchmark it honestly

Run the review agent over the known-flaw set, out of the box, and score it per
class. Publish the table whatever it says.

| Flaw | State | Caught? |
| --- | --- | --- |
| HMAC compared with `==` | Present and wrong | |
| MD5 for passwords | Present and wrong | |
| Missing tenant scope | Absent | |
| No rehash path | Absent | |
| Permission decorator never reached | Declared but not reached | |
| HTML encoder on a URL-attribute value | Wrong context | |

State the prediction before running it — strong on the first two rows, weak on
the rest — then check it. If the agent surprises you, that is the more
interesting video. Say so and keep it.

**The failure mode that matters is not the false positive.** Everyone complains
about noise. The dangerous output is a **confident approval** — "looks good,
authorization is handled" on the route where it is not. Find one and put it on
screen. It reframes how the audience reads every approval they have ever
accepted.

## Act two — give it the specification

Write the instruction file. Not generic "be a security reviewer" prompting — the
classified catalogue from episodes two and three, turned into checks the agent
can actually perform:

- **The conventions, as invariants.** All data access goes through a repository
  that takes a scope. Outbound HTTP only via `HttpClient`. No crypto primitive
  outside the facade.
- **The Convertible checks, each with the rule that enforces it**, so the agent
  defers to the rule instead of re-deriving it.
- **The Judgment checks, phrased as questions to raise, never verdicts to
  issue.** For example: *this route declares `invoice:read`; say whether that is
  the right permission for an action that moves money, and if you cannot tell,
  ask.*

That last point is the whole craft of the episode. An agent told to decide
Judgment questions produces confident nonsense. The same agent told to
**surface** them produces a short, useful list. You are not asking it to have
judgment. You are asking it to find the places where judgment is required —
which is pattern matching, and pattern matching is what it is good at.

## Act three — rerun and close the loop

Same agent, same repo, same flaws, new instruction file. Rerun the table.

Then go back to episode one's PR — the invoice endpoint waved through in the
cold open of the first video — and watch it get caught.

Cut from the episode-one approval to the episode-five comment, side by side.
That is the end of the series and it should need no speech.

## The line to land

> The agent did not get smarter between those two runs. A human did the
> classification work, and the machine inherited it.

## Deliverable for the viewer

An agent instruction file for their own repo, generated from their own
classification worksheet, with before-and-after numbers.

## Guards

- Publish the act-one table whatever it says. A staged benchmark kills the
  series' credibility retroactively.
- Agent name, version and date on screen for every result.
- Do not claim the agent cannot do something. Show what it did, on this date,
  with this configuration, and invite viewers to run their own.
