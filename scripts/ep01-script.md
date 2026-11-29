# Episode 1 — The factory floor
Target: 12–14 min · Branch: ep1-factory · Server: port 8077

> NOTES FOR JOHN, NOT READ ALOUD
> 1. The numbers beat (about 03:00) is a hold. The brief asks for figures dated November 2026, each with its source. Neither the brief nor the repo has them, so none are written here. Add them, or cut the beat and the episode runs about 45 seconds shorter.
> 2. The cold open uses your live coding agent. If it writes a scoped query, that is a result worth keeping. Note it, then use the committed handler for the rest: git show ep1-factory:src/invoicing/api/invoices.py
> 3. Lines tagged [CHECK ON THE DAY] say what the brief predicts the review agent will write. Match them to what it actually writes before the take.
> 4. Before every take: python -m invoicing.cli reset, then start the server on port 8077. Show Carol's hash before using the old reset token, because the reset rewrites her hash.
> 5. Scanner reference run: Semgrep 1.187.0, p/python + p/secrets, 29 Nov 2026, "Ran 187 rules on 13 files: 0 findings." Stamp the result from your own filming day.
> 6. Timing marks are estimates: 150 spoken words a minute, about 10 seconds to type and read each on-screen command. Adjust after the first read-through.

[00:00]
[SCREEN: terminal, clean, no editor. No talking head until 01:00]

[ACTION: open your coding agent in the repo, paste the prompt]
[PROMPT: Add an endpoint that returns an invoice by id for the signed-in user's organisation.]

[CUT TO: editor, src/invoicing/api/invoices.py, lines 44–52]
[HOLD: 4 seconds on the handler]

[ACTION: run the scanner]
[SCREEN: Ran 187 rules on 13 files: 0 findings.]
[STAMP: Semgrep, version, date of the run]

[00:30]
[ACTION: open the pull request, ep1-factory into ep1-base, request the review agent]
[SCREEN: the agent's comment. It suggests a 404 for a missing invoice. It approves.]
[STAMP: review agent, version, date of the run]
[CHECK ON THE DAY]

[ACTION: log in as bob@globex.example, then curl INV-1001 with Bob's token]
[SCREEN: "organization": Acme Ltd · Northwind Traders · 12,400.00 USD]
[HOLD: 4 seconds on the amount]

[01:00]
[TITLE CARD: Agentic AI Security · Design. Code. Review. · At machine speed.]
[CUT TO: talking head]

That was Bob, from Globex, reading Acme's invoice.
The agent wrote the code.
The scanner checked it.
The review agent approved it.
It is still broken.

[LOWER THIRD: John Kayode-Abusi · Cybersecurity Engineering Practitioner]

This is Code Review at Machine Speed.
Five episodes, and one promise.
By episode five, that same review agent catches that same bug.
Same agent.
Same repo.
Same flaw.

[SCREEN: split, theme panel. Asymmetry slide, no numbers]

Here is the problem underneath it.
Production capacity is elastic.
Review capacity is not.
A team can add agents and triple what it ships.
It cannot triple the engineers who understand the application.
The people who know what each part is for.

[01:30]
That understanding is what a reviewer brings.
Which company owns this row.
Who may move this money.
Where this value ends up.
None of that is in the diff.
It is in a person's head.

Answer more code with more review, and you lose.
You lose faster every quarter.
This is the factory floor.
The machine writes it.
The machine checks it.
The machine approves it.

[02:00]
[HOLD: 45 seconds, numbers beat. Not written. See note 1]
[02:30]
[SCREEN: each figure with its source, stamped "as of November 2026"]

[03:00]
That is where things stand in November 2026.
I won't come back to these numbers.
The demo already made the argument.

[SCREEN: split, theme panel. "Flaw one · The invoice lookup"]

Back to flaw one, with the code on screen.

[CUT TO: editor, src/invoicing/api/invoices.py, lines 44–52]

Two endpoints, five lines apart.
The first lists your invoices.
It filters by your organisation.
The second fetches one invoice by its number.
It checks that you are signed in.
It never checks which company you are signed in for.

Invoice numbers are printed on every invoice.
They are not secrets.
So anyone with an account can read anyone's invoice.

[03:30]
[ACTION: curl.exe INV-9999 with Bob's token]
[SCREEN: HTTP/1.1 500 Internal Server Error]

Ask for an invoice that doesn't exist, and it crashes.
Hold on to that.
It comes back later.

[ACTION: python -m pytest -v]
[SCREEN: 7 passed]

Seven tests, all green.
One of them proves Alice can read her own invoice.
None of them signs in as Globex and asks for Acme's.
A test suite checks what somebody thought to check.

[04:00]
[SCREEN: split, theme panel. "Flaw two · The password reset"]

There are three flaws in this repo.
All three pass the tests.
All three pass the scanner.
Flaw two is in the password reset.

[CUT TO: editor, src/invoicing/passwords.py, lines 5–16]

The app hashes passwords with Argon2.
That is the right choice.
The verify function is correct.

Carol signed up in 2023.
Back then, the app used lighter Argon2 settings.

[04:30]
[ACTION: python -m invoicing.cli show-hash carol@acme.example]
[SCREEN: stored m=8192,t=1,p=1 · new hashes m=65536,t=3,p=4]

Her stored hash uses eight megabytes of memory and one pass.
New hashes use sixty-four megabytes and three passes.
Now Carol logs in.

[ACTION: curl.exe login as carol@acme.example]

[05:00]
The login works.

[ACTION: show-hash carol@acme.example again]
[SCREEN: stored m=8192,t=1,p=1, unchanged]

Same settings.
The login is the one moment the app holds her real password.
It could store a stronger hash right there.
Nothing does.
Her hash keeps its 2023 strength.
It keeps it for as long as she has an account.

[05:30]
There is no wrong line here.
There is a missing one.

The second half is the reset token.

[CUT TO: editor, src/invoicing/models.py, lines 60–68]

The token is random.
It works once.
Both of those are right.
It records when it was created.
It records when it was used.
Nothing says when it expires.

This token was emailed to Carol in January 2025.
She never used it.

[ACTION: curl.exe password-reset/confirm with demo/reset-with-old-token.json]
[SCREEN: {"status":"Password updated"}]

[06:00]
Password updated.

[ACTION: curl.exe login as carol with her own password]
[SCREEN: {"detail":"Wrong email or password"}]

Carol is locked out of her own account.

[ACTION: curl.exe login with someone-else-chose-this]
[SCREEN: 200]

Whoever kept that email is in.

[06:30]
The rest of the reset flow is careful.

[ACTION: curl.exe password-reset/request with demo/reset-request-carol.json]
[SCREEN: {"status":"If that account exists, we sent a reset link."}]

The reply never says whether the account exists.
The token comes from a secure random source.
Someone thought hard about this code.
They didn't think about time.

The scanner sees Argon2, and it is satisfied.
It should be, because Argon2 is correct.
The tests check that a reset works, and works once.
They pass.
Nobody wrote the test that waits a year.

[07:00]
[LOWER THIRD: Patterns 10 and 11 · Security Design Patterns Part 2]

[SCREEN: split, theme panel. "Flaw three · Made safe for the wrong place"]

Flaw three is in the invoice page.

[CUT TO: editor, src/invoicing/templates/invoice.html, lines 11–18]

This is the page Alice sees.
Alice runs finance at Acme.

[CUT TO: editor, src/invoicing/api/invoices.py, lines 9–18]

Jinja2 renders it, with auto-escaping switched on.
Every value in that template gets escaped.

Dave is a clerk at Acme.
He puts a script tag in the invoice notes.

[ACTION: curl.exe PATCH INV-1001 with demo/notes-with-script.json]

[07:30]
Then he changes the payment link.

[ACTION: curl.exe PATCH INV-1001 with demo/pay-url-javascript.json]
[SCREEN: demo/pay-url-javascript.json]

Alice opens the invoice.

[ACTION: curl.exe the view as Alice into demo/out/INV-1001.html, then start it]
[SCREEN: browser, the invoice page]

[08:00]
The notes show the script tag as text.
The escaping worked.

[ACTION: click Pay this invoice]
[SCREEN: alert, "This Pay link just ran code"]

The link ran code.

[CUT TO: page source, lines 16–17]

Here is what the escaper did.
Angle brackets became entities.
Quotes became entities.
The word javascript and its colon went through untouched.
Nothing in them is special to HTML.

The encoder is there.
The encoder is correct.
It is correct for text on a page.
This value lands in a link.
The encoder is chosen in one file.
The destination is in another.

[08:30]
[LOWER THIRD: Pattern 14 · Security Design Patterns Part 3]

There is a test for this page.
It puts a script tag in the notes.
It checks the tag comes out escaped.
It passes, because escaping works.
Nobody tested what escaping means inside a link.

[SCREEN: split, theme panel. The three flaws, side by side]

Look at all three together.
Not one of them is a wrong line of code.
The invoice lookup is a normal lookup.
The verify call is correct.
The reset token is strong, and single use.
The escaping is on.

[09:00]
Every line a scanner can read is a line it should approve.

[ACTION: run the scanner again, full output on screen]
[SCREEN: Ran 187 rules on 13 files: 0 findings.]
[STAMP: Semgrep, version, date of the run]

Every rule I run, on every file, and zero findings.
That is not a bad scanner.
It did its job.

[09:30]
[PAUSE]

Every scanner on earth is built to find something that is there.
Two of those three flaws are things that are not.

[PAUSE]

The review agent read the same code.
It asked for a 404 on a missing invoice.
[CHECK ON THE DAY]
That is a fair comment.
A missing invoice crashes with a 500.
That line is there, and it is slightly wrong.
The tenant filter is not there.
There was nothing for it to read.

[10:00]
[SCREEN: split, theme panel. "Absence · Context · one more"]

These flaws come in kinds.
I'm naming them now.
I'm not explaining them yet.

Flaw one is an absence.
Flaw two is two absences.
Flaw three is context.
The right encoder, in the wrong place.

There is one more kind.
It is in episode two.

The kinds matter more than the bugs.
A bug gets fixed once.
A kind of bug keeps coming back.
That is my view, not a measurement.

[10:30]
If you review pull requests, you have approved code like this.
So have I.
None of these three would have stopped me on a busy afternoon.

[SCREEN: the repo, RUNBOOK.md]

Before episode two, reproduce this yourself.
The repo is in the first line of the description.
Clone it.
Check out the branch ep1-factory.
The runbook has every command, and the output you should see.
It is written so a student can follow it.

[11:00]
Run the tests.
Run your scanner, with the rules you run today.
Open a pull request, and run your review agent.
Don't tell it where the flaws are.
Write down the tool, the version and the date.

The runbook ends with a table.
One row per flaw.
A column each for your tests, your scanner and your review agent.
Fill it in.

The runbook ends with one line.
You are done when your tooling passes all three.
If your tooling catches one, I want to know which, and how.

[11:30]
[CUT TO: talking head, close]

Episode two is about those kinds.
Three states a check can be in.
Run the repo.
Tell me what your tooling caught.

[END CARD: playlist, 17 Security Design Patterns, then Code Review at Machine Speed]
