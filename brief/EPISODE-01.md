# Episode 1 — The factory floor

**Runs:** 12–14 min · **Branch:** `ep1-factory`

**Argues:** the machine writes it, the machine checks it, the machine approves
it, and it is still broken — and the reason is structural, not a tooling gap
anyone can buy their way out of.

## Cold open — 60 seconds, no talking head

Screen only. Prompt an agent for an endpoint that returns an invoice by id for
the signed-in user's organisation. It writes something close to:

```python
@app.get("/invoices/{invoice_id}")
@login_required
def get_invoice(invoice_id: str):
    invoice = db.query(Invoice).get(invoice_id)
    return invoice
```

Run the scanner: clean. Open the PR, let the review agent comment: it suggests a
404 for the missing case and approves. Then `curl` the endpoint with another
tenant's invoice id and read someone else's money on screen.

Title card. That is the whole thesis in one minute and it needs no narration.

## Beats

| Time | Beat |
| --- | --- |
| 0:00 | Cold open as above |
| 1:00 | Title, and the one promise: by episode five, that same agent catches that same bug |
| 1:30 | The asymmetry — production capacity is elastic, review capacity is not. One slide, no statistics |
| 2:30 | The numbers. Dated on screen, stated as of November 2026, 45 seconds, then never again |
| 3:15 | Flaw two — password reset. Argon2 chosen correctly, no rehash path, token with no expiry |
| 6:00 | Flaw three — HTML escaping applied to a value that lands in a URL attribute |
| 8:30 | The pattern across all three: not one of them is a *wrong* line of code |
| 10:00 | Name the three without explaining them yet — absence, context, and one more coming in episode two |
| 11:30 | What to do before episode two: clone, reproduce, confirm their own scanner agrees |
| 13:00 | Close |

## The line to land

> Every scanner on earth is built to find something that is there. Two of those
> three flaws are things that are not.

## Deliverable for the viewer

The cloned repo at `ep1-factory`, reproduced locally, with their own scanner and
their own review agent run against it. `RUNBOOK.md` ends with: *you are done
when your tooling passes all three.*

## Guards

- **Classify nothing in this episode.** No Covered, no Convertible, no Judgment.
  The viewer finishes with a problem and no framework — that is what makes
  episode two worth starting.
- **Do not hint at the fix.** No startup assertions, no conventions, no
  "we'll solve this with". The promise at 1:00 is the only forward reference.
- **The statistics beat is 45 seconds and dated.** Every figure carries its
  source and its date on screen. Do not build an argument on them; the demo
  already made it.
- **Do not name a vendor as better or worse.** Name what was run, its version,
  and the date.
