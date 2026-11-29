# Episode 2 — Three states, and how to classify a check

**Runs:** 15–18 min · **Branch:** `ep2-states`

**Argues:** there are three things a check can be, not two — and once you can
name which one you are looking at, you know whether to delegate it, convert it,
or read it yourself.

This is the episode the series rests on. Give it the full 18 minutes if it needs
them.

## Part one — the three states, each demonstrated

**Present and wrong.** An HMAC compared with `==`. The scanner flags it in under
a second. Thirty seconds on screen — this is the state everyone already
understands and the only reason to show it is contrast.

**Absent.** The tenant-scope omission from episode one. There is no line to
highlight. Sit in the silence for a moment — pan the file, show there is
genuinely nothing to point at. That discomfort is the lesson.

**Declared but not reached.** The best three minutes in the series:

```python
@require_permission("invoice:read")   # correct, unit-tested, never runs
@app.route("/invoices/<invoice_id>")  # registers the *undecorated* function
def get_invoice(invoice_id):
    ...
```

Decorators apply bottom-up. `@app.route` sits nearest the function, so the route
is registered against the bare handler before `require_permission` ever wraps
it. The permission check exists. It is correct. Its unit test passes, because
the test calls the function directly. And it never executes on the path it was
written to protect.

Scanner: sees the decorator, satisfied. Review agent: sees the decorator,
satisfied. Test suite: green. `curl`: through.

Show it, then name the fix that makes the whole class impossible — a startup
assertion that walks the route table and refuses to boot when any route resolves
to a handler with no permission declared. **Mention only.** It is built in
episode three.

## Part two — the method

Two questions, in order, on each of the three:

1. Does our tooling flag this today, with the rules we actually run?
2. If not, could a rule flag it — given a convention we are willing to adopt?

Yes → Covered. No then yes → Convertible. No then no → Judgment.

Then the two points that must be said out loud, because they are the two
mistakes everyone makes:

- **Per check, never per pattern.** Walk the password hasher and show all three
  living inside it. MD5 is Covered. Hashing only inside the hasher module is
  Convertible. Whether a rehash path should exist at all is Judgment. One
  pattern, three answers.
- **Convertible is a decision, not a fact.** A check sits in Judgment until you
  decide a convention exists and write the rule. Nothing about the code changes.
  What changes is what the codebase guarantees about itself.

## Part three — the state sets the ceiling

Connect the two halves. The state a check is in decides how far any tool can
reach:

| State | Ceiling |
| --- | --- |
| Present and wrong | Covered today — pattern matching is enough |
| Absent | Convertible at best — a convention must create the presence |
| Declared but not reached | Convertible at runtime — a boot-time assertion, not source |

Land it with: a context error is neither present nor absent. The encoder is
there and it is correct, and what is wrong is the destination, which is usually
in another file.

## Get one wrong on camera — do not cut this

Before classifying the business-logic patterns, predict out loud that they will
be mostly Judgment, because that is the intuitive read and it is what the name
suggests. Then work through them and find the opposite: injection, weak hashing,
broken crypto and hardcoded secrets are the four best-served detection classes
in the industry, and only Scoped Repository is genuinely business-logic-shaped.

Leave the wrong prediction in. It teaches the method better than a finished
table, and almost nobody puts it in a video.

## The line to land

> A scanner is a machine for finding things that are there. Most of what matters
> in a security review is not there.

## Deliverable for the viewer

A filled-in classification worksheet — their own, for their own codebase, not a
copy of the handbook's table. Ships in the branch as a CSV: one row per check,
three columns.

## Guards

- Do not explain what any pattern *is*. Classify it and move on.
- The startup assertion is mentioned, not built. Episode three builds it.
- Keep the three-category strip lit in the corner from part two onward.
