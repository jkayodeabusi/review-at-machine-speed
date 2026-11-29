# Episode 4 — Code review at machine speed

**Runs:** 14–16 min · **Branch:** `ep4-review`

**Argues:** a security review that reads everything scales with the code. Read
only the residue and it scales with the judgment calls instead — a much smaller
number.

One real PR, reviewed on camera, with a visible timer.

> **Note for John, surface at the top of the generated script:** the six
> questions below are reconstructed from the method, not transcribed from your
> practice. Review a handful of real PRs and replace them with what you actually
> ask before filming. The difference between a plausible list and a practised
> one is audible on camera, and this is the episode where the audience decides
> whether the method is real.

## Three passes, in order

### Pass one — what the machine already cleared. Zero minutes.

Open the checks tab, confirm they ran and are green, close it. Do not re-read
code for injection, weak crypto, or hardcoded secrets.

If you find yourself scanning for those, your tooling is not trusted — and that
is a separate problem, to be fixed there, not here, every time, forever.

Give this a full minute on camera. It is the hardest habit to break, and most
reviewers re-read everything because they have never explicitly decided not to.

### Pass two — what your rules cover. Two minutes.

For each convention adopted in episode three, confirm the rule **ran**, not that
the code is right. Did the no-ORM-outside-`repo/` rule execute on these files?
Did the startup assertion pass in CI? You are reviewing the enforcement, not the
behaviour.

Then the move that catches the sophisticated case: **look for the escape
hatch.** A `# nosec`, a `noqa`, a new file added to the rule's exclude list in
the same PR. A convention is only as good as its exceptions, and exceptions are
the one thing a rule cannot police.

### Pass three — the residue. The rest of the time.

Only Judgment checks remain. On this PR: is the permission the right permission;
does the encoder match where the value actually lands; does swallowing this
exception fail open; what is the lifetime on this token.

## The questions for pass three

1. What does this change let a caller do that they could not do before?
2. Which check stands between the caller and that capability, and have I seen it
   execute on this path?
3. What leaves this component that did not before — in the response, the log,
   the webhook?
4. What happens on the failure path, and does it fail closed?
5. What is assumed here that the caller controls?
6. If this is wrong, what is the worst thing it reaches?

## The visible payoff

Stop the timer. Show it against the clock on the same PR reviewed cold in
episode one, before any conventions existed. The number should be dramatically
smaller and the finding quality higher.

If it is not, say so honestly on camera. A sincere negative result is worth more
than a staged win, and the audience can tell the difference.

## The line to land

> Everything the machine covers, I do not read. Everything my rules cover, I
> check once. What is left is the job.

## Deliverable for the viewer

Their own review checklist, visibly shorter than the one they started with, with
each removed line annotated by the rule that now covers it. That annotation is
the artifact — it proves the reduction instead of asserting it.

## Guards

- The timer is on screen for all three passes.
- Do not re-explain any pattern. Name the check, make the judgment, move on.
- The PR reviewed here must be the same one from episode one, for the comparison
  to mean anything.
