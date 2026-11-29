# Episode 3 — Design review at machine speed

**Runs:** 14–16 min · **Branch:** `ep3-design`

**Argues:** design review is where Convertible gets *created*. Every convention
adopted before the code exists is review work nobody has to do again.

No application code is reviewed in this episode — there is none yet. Say that
in the first thirty seconds, or viewers expecting more code will drift.

## The reframe

The design review question is not *is this secure*. Nobody can answer that about
a diagram. The question is:

> Which component owns each check, and is it the only component that can do it?

Two components that can both write to the database is two places a tenant filter
can be forgotten. One repository that will not compile without a scope is a rule
you can write.

## The activity — build the map live

Take the feature spec in the branch (recurring invoices, a new outbound webhook,
a CSV export) and fill this in on camera:

| Stage | Check | Component that owns it | Enforced how |
| --- | --- | --- | --- |
| Boundary | Caller is authenticated | Router default-deny | Startup assertion |
| Boundary | Caller may perform this action | `@require_permission` | Startup assertion + rule |
| Business logic | Query is scoped to the tenant | `InvoiceRepository` | Rule: no ORM query outside `repo/` |
| Egress | Value encoded for where it lands | `render.url()`, `render.html()` | Rule: no raw template interpolation |
| Egress | Secrets never reach a log | `SecretStr` type | Type checker |
| Construction | Outbound calls time out | `HttpClient` | Rule: no direct `httpx` outside `clients/` |

Argue with yourself about two of the rows. The arguing is the content — a table
handed over finished teaches nothing.

## The conversion moment — the heart of the episode

Stop on the tenant-scope row and name what just happened.

Before this meeting, "is this query scoped?" was a Judgment check — a human
reading every query in every PR, forever. The moment the team commits to *all
data access goes through a repository that requires a scope*, it becomes one
rule: no ORM query outside `repo/`. The check did not change. The codebase
changed what it guarantees about itself.

That single move is the highest-leverage thing a cybersecurity engineering practitioner
does, and it happens in a meeting with no code in it.

## Then build the jig — two artifacts, written on camera

1. **The startup assertion.** Walk the route table at boot, collect any route
   whose handler has no declared permission, raise and refuse to start. Fifteen
   lines. This is the fix for episode two's declared-but-not-reached case, and
   it converts a review burden into a deployment failure — something a team
   cannot forget and does not need to be taught.
2. **One Semgrep rule.** No ORM query outside `repo/`. Thirty seconds on the
   YAML, then straight to running it and watching it fail the build on the
   episode-one code.

## The line to land

> You cannot inspect quality into a product. You build the jig so the part can
> only be made one way, and then you inspect what the jig cannot hold.

## Deliverable for the viewer

A filled component-and-check map for one of their own services, and at least one
convention written down as a rule in CI.

## Guards

- Say early that there is no application code in this episode.
- Do not teach Semgrep. Thirty seconds of syntax, then run it.
- The map's rows must come from the spec in the branch, not from imagination.
