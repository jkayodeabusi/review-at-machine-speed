# review-at-machine-speed

Companion repo for **Code Review at Machine Speed**, a five-episode series on SecureTechWithJKA by
John Kayode-Abusi, Cybersecurity Engineering Practitioner.

It is a small multi-tenant invoicing service (Python, FastAPI, SQLAlchemy). Several companies use
the same app. Each company is a *tenant*, and one tenant must never see another tenant's data.

Each episode has its own branch, and each branch has a `RUNBOOK.md` with the exact commands, the
output you should see, and a "you are done when" line.

| Branch | Episode | Start here |
| --- | --- | --- |
| `ep1-factory` | 1 · The factory floor | [RUNBOOK.md](RUNBOOK.md) |
| `ep2-states` | 2 · Three states, and how to classify a check | coming with episode 2 |
| `ep3-design` | 3 · Design review at machine speed | coming with episode 3 |
| `ep4-review` | 4 · Code review at machine speed | coming with episode 4 |
| `ep5-agent` | 5 · Reviewing the review agent | coming with episode 5 |

The code on `ep1-factory` is deliberately flawed. Do not deploy it.

## Layout

```
src/invoicing/        the service
  main.py             creates the app and loads demo data on start
  api/auth.py         login and password reset
  api/invoices.py     invoice endpoints
  templates/          the HTML invoice page
  seed.py             demo companies, users and invoices
  cli.py              helper commands used in the runbook
tests/                pytest suite
demo/                 request bodies the runbook sends with curl
brief/, CLAUDE.md     production briefs for the series
scripts/              teleprompter scripts
```

The database is a local SQLite file (`invoicing.db`) so the repo runs with no setup. Set
`DATABASE_URL` to point it at Postgres instead.
