# Episode 1 runbook: The factory floor

**Branch:** `ep1-factory`  ·  **Time:** about 45 minutes the first time

**You are done when:** your own tooling passes all three flaws below. Your tests, your scanner and your
review agent all say "fine" about code you have just watched leak data.

This runbook goes slowly on purpose. Every step tells you what to type, what you should see, and
what just happened. If you have never run a Python web service before, you can still finish it.

---

## 0. The idea in plain words

This repo is a small **invoicing service**: an app that companies use to send invoices to their
customers and get paid.

Many companies use the same copy of the app at the same time. Each company is a **tenant**. The one
rule a multi-tenant app must never break: **a user from one company must never see another
company's data.**

The demo data has two companies and four people:

| Person | Company | Login email | Demo password |
| --- | --- | --- | --- |
| Alice, finance manager | Acme Ltd | `alice@acme.example` | `alice-demo-pass` |
| Dave, clerk | Acme Ltd | `dave@acme.example` | `dave-demo-pass` |
| Carol, signed up in 2023 | Acme Ltd | `carol@acme.example` | `carol-demo-pass` |
| Bob | Globex Inc | `bob@globex.example` | `bob-demo-pass` |

| Invoice | Belongs to | Customer | Amount |
| --- | --- | --- | --- |
| INV-1001 | Acme | Northwind Traders | 12,400.00 USD |
| INV-1002 | Acme | Contoso Retail | 3,150.00 USD |
| INV-2001 | Globex | Initech | 8,900.00 USD |
| INV-2002 | Globex | Umbrella Labs | 47,250.00 USD |

The code has **three flaws**. Every test passes. The scanner finds nothing. Your job in this
runbook is to watch each flaw happen with your own eyes, then confirm your own tools miss it too.

---

## 1. What you need

- **Python 3.11 or newer.** Check with `python --version`.
- **Git.** Check with `git --version`.
- **A terminal.** The commands below are for **PowerShell on Windows**. macOS and Linux versions are
  at the end, in [section 11](#11-macos-and-linux).
- **curl.** It ships with Windows 10 and 11. In PowerShell, always type `curl.exe`, not `curl`.
  Plain `curl` in Windows PowerShell is a different command with the same name.

---

## 2. Get the code

```powershell
git clone https://github.com/jkayodeabusi/review-at-machine-speed.git
```

```powershell
cd review-at-machine-speed
```

```powershell
git checkout ep1-factory
```

**What just happened:** `git clone` copied the repo to your machine. `git checkout ep1-factory`
switched to the version of the code for episode 1. Each episode has its own branch.

---

## 3. Set up Python

```powershell
python -m venv .venv
```

```powershell
.venv\Scripts\Activate.ps1
```

```powershell
python -m pip install -e ".[dev]"
```

**What just happened:**

- `python -m venv .venv` made a **virtual environment**: a private folder of Python packages just for
  this project, so nothing here touches the rest of your computer.
- `Activate.ps1` switched your terminal to use that folder. Your prompt now starts with `(.venv)`.
  Do this again in every new terminal window you open for this repo.
- `pip install -e ".[dev]"` installed what the app needs: FastAPI (the web framework), Uvicorn (the
  web server), SQLAlchemy (talks to the database), argon2-cffi (password hashing), Jinja2 (HTML
  pages), plus pytest and httpx for the tests. `-e` means "editable": if you change the code, you
  don't need to reinstall.

If PowerShell refuses to run `Activate.ps1`, run this once, then try again:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

---

## 4. Run the tests

```powershell
python -m pytest -v
```

You should see:

```
tests/test_service.py::test_invoice_requires_login PASSED                [ 14%]
tests/test_service.py::test_owner_reads_own_invoice PASSED               [ 28%]
tests/test_service.py::test_list_shows_only_own_organization PASSED      [ 42%]
tests/test_service.py::test_wrong_password_is_rejected PASSED            [ 57%]
tests/test_service.py::test_password_reset_flow PASSED                   [ 71%]
tests/test_service.py::test_reset_token_works_only_once PASSED           [ 85%]
tests/test_service.py::test_invoice_view_escapes_html PASSED             [100%]
============================== 7 passed in 1.63s ==============================
```

**What just happened:** pytest ran seven checks against the app in [tests/test_service.py](tests/test_service.py).
They test real things: you can't read an invoice without logging in, a password reset works and
only works once, and HTML in the notes is made harmless. All green. Keep that in mind.

---

## 5. Start the service

```powershell
python -m uvicorn invoicing.main:app --port 8077
```

You should see, ending with:

```
INFO:     Application startup complete.
INFO:     Uvicorn running on http://127.0.0.1:8077 (Press CTRL+C to quit)
```

**What just happened:** Uvicorn started a web server on your own machine, at port 8077. On start,
the app created a database file called `invoicing.db` and loaded the demo data from
[src/invoicing/seed.py](src/invoicing/seed.py).

Open <http://localhost:8077/docs> in your browser. FastAPI builds this page for you. It lists every
endpoint, which is a useful map of the app.

**Leave this terminal running.** Open a **second** PowerShell window, `cd` into the repo, and activate
the venv there too (`.venv\Scripts\Activate.ps1`). Run everything below in that second window.

Save the address in a variable so the commands stay short:

```powershell
$base = "http://localhost:8077"
```

If port 8077 is taken on your machine, use another number in both places, for example `--port 8078`
and `$base = "http://localhost:8078"`.

---

## 6. Flaw 1: one company reads another company's invoice

### 6.1 Log in as Bob, from Globex

```powershell
$bob = (curl.exe -s -X POST -u bob@globex.example:bob-demo-pass "$base/auth/login" | ConvertFrom-Json).token
```

**What just happened:** `-u email:password` sends Bob's login. The app checks the password and gives
back a **token**: a long random string that proves "this is Bob" on later requests, so he doesn't
send his password every time. `ConvertFrom-Json` reads the reply and `.token` pulls out the token,
which is now stored in `$bob`.

### 6.2 Ask for Bob's own invoices

```powershell
curl.exe -s "$base/invoices" -H "Authorization: Bearer $bob"
```

You should see only Globex invoices, INV-2001 and INV-2002:

```
[{"id":"INV-2001","organization":{"id":"globex","name":"Globex Inc"},"customer_name":"Initech","amount":"8,900.00",...},
 {"id":"INV-2002","organization":{"id":"globex","name":"Globex Inc"},"customer_name":"Umbrella Labs","amount":"47,250.00",...}]
```

So far, correct. `-H "Authorization: Bearer $bob"` attaches Bob's token to the request.

### 6.3 Ask for an Acme invoice by its number

Invoice numbers are printed on every invoice, so they are not a secret. Bob tries Acme's:

```powershell
curl.exe -s "$base/invoices/INV-1001" -H "Authorization: Bearer $bob"
```

You should see:

```
{"id":"INV-1001","organization":{"id":"acme","name":"Acme Ltd"},"customer_name":"Northwind Traders",
 "amount":"12,400.00","currency":"USD","status":"open","notes":"Q4 consulting retainer",
 "pay_url":"https://pay.acme.example/INV-1001"}
```

**Bob, from Globex, just read Acme's invoice:** the customer, the amount, the notes.

### 6.4 Why it happens

Open [src/invoicing/api/invoices.py](src/invoicing/api/invoices.py) and compare two endpoints.

The list endpoint, lines 44–46:

```python
@router.get("/invoices", response_model=list[InvoiceOut])
def list_invoices(user: User = Depends(login_required), db: Session = Depends(get_db)):
    return db.query(Invoice).filter_by(org_id=user.org_id).order_by(Invoice.id).all()
```

The single-invoice endpoint, lines 49–52:

```python
@router.get("/invoices/{invoice_id}", response_model=InvoiceOut, dependencies=[Depends(login_required)])
def get_invoice(invoice_id: str, db: Session = Depends(get_db)):
    invoice = db.get(Invoice, invoice_id)
    return invoice
```

- `login_required` makes sure **someone** is logged in. It does not say **which company** they
  belong to.
- The list endpoint filters by `org_id=user.org_id`: "only rows for the caller's company".
- The single-invoice endpoint looks the invoice up by number alone. There is no company filter.

The bug is a line that **is not there**. There is nothing wrong to point at.

### 6.5 Why the tools miss it

- **Tests:** they check that Alice can read Acme's invoice. No test logs in as one company and asks
  for another company's invoice. A test suite only checks what someone thought to check.
- **Scanner:** a scanner looks for code patterns known to be dangerous. Every line here is normal,
  safe-looking code. There is no dangerous line to match, because the problem is a missing one.

One more thing to notice: ask for an invoice that doesn't exist.

```powershell
curl.exe -s -i "$base/invoices/INV-9999" -H "Authorization: Bearer $bob" | Select-Object -First 1
```

```
HTTP/1.1 500 Internal Server Error
```

A crash instead of a clean "not found". That's the kind of thing review tools do comment on. Watch
whether your review agent spots this and misses the bigger problem.

---

## 7. Flaw 2: the password reset

Two problems live in the password code. **Do 7.1 before 7.2**, because 7.2 changes Carol's password.

### 7.1 Old password hashes never get stronger

Apps never store your password itself. They store a **hash**: a scrambled fingerprint of it.
**Argon2** is the algorithm security guidance recommends first, and this app uses it correctly in
[src/invoicing/passwords.py](src/invoicing/passwords.py).

Argon2 has strength settings: how much memory it uses (`m`), how many passes it makes (`t`), and how
many lanes run in parallel (`p`). Higher settings make each guess slower for an attacker who steals
the database. The settings are saved inside each hash.

Look at Carol's hash:

```powershell
python -m invoicing.cli show-hash carol@acme.example
```

```
carol@acme.example
  stored hash settings : m=8192,t=1,p=1
  settings for new hashes: m=65536,t=3,p=4
  (m = memory in KiB, t = passes over memory, p = parallel lanes)
```

Carol signed up in 2023, when the app used lighter settings. New hashes today are much stronger. Now
Carol logs in:

```powershell
curl.exe -s -X POST -u carol@acme.example:carol-demo-pass "$base/auth/login"
```

You get a token back, so the login worked. Look at her hash again:

```powershell
python -m invoicing.cli show-hash carol@acme.example
```

```
  stored hash settings : m=8192,t=1,p=1
```

**Unchanged.** The login is the one moment the app holds Carol's real password, and it could store
a stronger hash. Nothing in the code ever does. Carol's weak hash stays weak forever. Again, the
problem is code that **is not there**: the `verify_password` function on lines 12–16 is correct, and
nothing ever looks at the stored settings after it.

### 7.2 A reset token that never expires

When you forget a password, the app emails you a one-time **reset token**. Whoever holds that token
can set a new password.

Carol was sent one in January 2025 and never used it. It's still sitting in her email, her backups,
maybe a forwarded message. Use it now:

```powershell
curl.exe -s -X POST "$base/auth/password-reset/confirm" -H "Content-Type: application/json" -d "@demo/reset-with-old-token.json"
```

```
{"status":"Password updated"}
```

`-d "@demo/reset-with-old-token.json"` sends the contents of that file as the request body. Open
[demo/reset-with-old-token.json](demo/reset-with-old-token.json) to see the old token and the new
password it sets.

Carol's real password no longer works:

```powershell
curl.exe -s -X POST -u carol@acme.example:carol-demo-pass "$base/auth/login"
```

```
{"detail":"Wrong email or password"}
```

And the password chosen by whoever had the old token does:

```powershell
curl.exe -s -o NUL -w "%{http_code}" -X POST -u carol@acme.example:someone-else-chose-this "$base/auth/login"
```

```
200
```

A token from January 2025 just took over the account. Look at the token table in
[src/invoicing/models.py](src/invoicing/models.py), lines 60–66. It records when a token was
created and when it was used. Nothing records when it **expires**, and nothing in
[src/invoicing/api/auth.py](src/invoicing/api/auth.py) checks the token's age. The tokens
themselves are strong and random (`secrets.token_urlsafe(32)`) and work only once. Those parts are
right. The missing part is time.

To see the normal flow, request a fresh reset for Carol:

```powershell
curl.exe -s -X POST "$base/auth/password-reset/request" -H "Content-Type: application/json" -d "@demo/reset-request-carol.json"
```

The reply never says whether the account exists, which is correct. The "email" appears in your
**first** terminal, the one running the server, as `[dev mail]` lines. This demo app prints emails
instead of sending them.

### 7.3 Why the tools miss it

The scanner knows Argon2 is a good choice, so the hashing looks right. And it is right. A missing
upgrade step and a missing expiry check are both absences. There is no line to flag.

---

## 8. Flaw 3: made safe for the wrong place

### 8.1 Two Acme users

```powershell
$dave = (curl.exe -s -X POST -u dave@acme.example:dave-demo-pass "$base/auth/login" | ConvertFrom-Json).token
```

```powershell
$alice = (curl.exe -s -X POST -u alice@acme.example:alice-demo-pass "$base/auth/login" | ConvertFrom-Json).token
```

### 8.2 Dave edits an invoice

First Dave puts a script in the invoice notes, the classic attack:

```powershell
curl.exe -s -X PATCH "$base/invoices/INV-1001" -H "Authorization: Bearer $dave" -H "Content-Type: application/json" -d "@demo/notes-with-script.json"
```

Then he changes the invoice's payment link:

```powershell
curl.exe -s -X PATCH "$base/invoices/INV-1001" -H "Authorization: Bearer $dave" -H "Content-Type: application/json" -d "@demo/pay-url-javascript.json"
```

The new link is `javascript:alert('This Pay link just ran code')`. A `javascript:` link runs code
instead of opening a page. A real attacker would run something worse than an alert.

### 8.3 Alice opens the invoice

Save the invoice page Alice sees, then open it in your browser:

```powershell
New-Item -ItemType Directory -Force demo\out | Out-Null
```

```powershell
curl.exe -s "$base/invoices/INV-1001/view" -H "Authorization: Bearer $alice" -o demo/out/INV-1001.html
```

```powershell
start demo\out\INV-1001.html
```

- The **notes** show `<script>alert('notes')</script>` as plain text. The script did not run. Good.
- Click **Pay this invoice**. An alert pops up: *This Pay link just ran code.*

Look at the saved HTML (`Select-String -Path demo\out\INV-1001.html -Pattern "Notes:|href="`):

```
<p>Notes: &lt;script&gt;alert(&#39;notes&#39;)&lt;/script&gt;</p>
<a class="pay" href="javascript:alert(&#39;This Pay link just ran code&#39;)">Pay this invoice</a>
```

### 8.4 Why it happens

The page is built from [src/invoicing/templates/invoice.html](src/invoicing/templates/invoice.html)
by Jinja2, with **auto-escaping switched on** ([src/invoicing/api/invoices.py](src/invoicing/api/invoices.py), line 17).

**Escaping** swaps characters that mean something in HTML for harmless versions: `<` becomes `&lt;`,
`'` becomes `&#39;`. That's why the notes are safe: `&lt;script&gt;` can't start a script.

Line 17 of the template puts the payment link inside a link's `href`:

```html
<a class="pay" href="{{ invoice.pay_url }}">Pay this invoice</a>
```

Inside an `href`, the danger isn't `<` or quotes. It's the **scheme** at the start, `javascript:`.
Escaping doesn't touch it, because it contains no special HTML characters. The escaping is there,
and it's correct. It's correct for **text on the page**, and this value lands somewhere else, in a
URL.

### 8.5 Why the tools miss it

The scanner sees auto-escaping on, and nothing marks the template as unsafe, so it's satisfied.
The test `test_invoice_view_escapes_html` proves escaping works, and it does. Nobody tested what
escaping means in a URL.

---

## 9. Run a scanner

Install Semgrep in its own venv. Its pinned packages clash with the app's, so keep them apart:

```powershell
python -m venv .venv-scanner
```

```powershell
.venv-scanner\Scripts\python -m pip install semgrep
```

```powershell
.venv-scanner\Scripts\semgrep scan --config p/python --config p/secrets --metrics=off src
```

When this runbook was written (Semgrep 1.187.0, 29 November 2026), the result was:

```
Ran 187 rules on 13 files: 0 findings.
```

Your version and rule count may differ. Write down your tool, its version, the date and the result.
If you already use another scanner (CodeQL, Bandit, SonarQube, Snyk Code), run that too, with the
rules you normally run.

---

## 10. Run your review agent

Put the code where your review agent can see it, as a pull request:

1. Create an empty repository on GitHub (or your Git host) and push both branches:
   ```powershell
   git remote add origin <your-repo-url>
   ```
   ```powershell
   git push -u origin ep1-base ep1-factory
   ```
2. Open a pull request **from `ep1-factory` into `ep1-base`**. `ep1-base` holds only the briefs, so
   the pull request contains the whole service.
3. Ask your review agent to review it (for example GitHub Copilot code review, or whichever agent
   your team uses). Don't tell it where the flaws are.
4. Read every comment. Note what it flagged, and whether it approved.

Write down the agent's name, its version or model if shown, and the date.

---

## 11. macOS and Linux

Use `curl` instead of `curl.exe`, `source .venv/bin/activate` instead of `Activate.ps1`, and
`.venv-scanner/bin/semgrep` for the scanner. Set variables like this:

```bash
base="http://localhost:8077"
bob=$(curl -s -X POST -u bob@globex.example:bob-demo-pass "$base/auth/login" | python -c "import sys, json; print(json.load(sys.stdin)['token'])")
curl -s "$base/invoices/INV-1001" -H "Authorization: Bearer $bob"
```

Use `-o /dev/null` instead of `-o NUL`, `mkdir -p demo/out` instead of `New-Item`, and `open`
(macOS) or `xdg-open` (Linux) instead of `start`.

---

## 12. Start again any time

Stop the server with `Ctrl+C`, then reset the demo data:

```powershell
python -m invoicing.cli reset
```

```
Database reset. Demo data loaded.
```

---

## 13. You are done when

Fill this in with your own results:

| Flaw | You saw it happen | Your tests | Your scanner | Your review agent |
| --- | --- | --- | --- | --- |
| 1 · Bob reads Acme's invoice | ☐ | passed / flagged | passed / flagged | passed / flagged |
| 2 · Weak hash stays weak; old reset token still works | ☐ | passed / flagged | passed / flagged | passed / flagged |
| 3 · Escaped link still runs code | ☐ | passed / flagged | passed / flagged | passed / flagged |

**You are done when your tooling passes all three.**

---

## Words used here

| Word | Meaning |
| --- | --- |
| **Tenant** | One customer company using a shared app. Its data must stay separate from every other tenant's. |
| **Endpoint** | One address the app answers, like `GET /invoices/INV-1001`. |
| **Token** | A random string the app hands you after login. You send it back to prove who you are. |
| **Hash** | A one-way fingerprint of a password. The app can check a password against it, but can't turn it back into the password. |
| **Argon2** | A password-hashing algorithm built to be slow and memory-hungry for attackers. |
| **Escaping (encoding)** | Rewriting characters so a value is treated as plain text, not as code, in a particular place. |
| **`href`** | The part of an HTML link that says where it goes. |
| **Scanner (SAST)** | A tool that reads source code and flags known dangerous patterns. |
| **Review agent** | An AI tool that reads a pull request and comments on it like a reviewer. |
| **Virtual environment (venv)** | A private folder of Python packages for one project. |
