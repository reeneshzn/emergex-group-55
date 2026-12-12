# EMERGEX — 5-minute demo runbook

For the presentation. Total running time of the three commands below is
**about three minutes**, which leaves you two minutes to talk. The running
is scenery; what you say over it is the presentation.

Do not run the full suite live. It takes eight to nine minutes and there is
nothing to say for most of it.

---

## Before you start — 2 minutes, do this while the previous person presents

1. Open **XAMPP Control Panel**, press **Start** on **Apache** and **MySQL**.
   Both must go green.

2. Open the site once in a browser so you know it works:
   `http://localhost/emergex-group-55/RichfieldAccommodationInterface/`

3. Open **PowerShell** and get ready — paste these two lines now, not during
   your slot:

```powershell
cd "C:\xampp\htdocs\emergex-group-55\tests"
.venv\Scripts\Activate.ps1
```

Your prompt should start with `(.venv)`. Leave the window open.

---

## The demo — three commands

### 1 · Prove the environment is live — about 20 seconds

```powershell
pytest suites/00-smoke
```

**Say while it runs:** "This runs first in every execution. It checks every
page responds, the database has the expected tables, and the seed data
loaded. Ten seconds, so if the environment is broken we know immediately
instead of after six minutes of misleading results."

**Expected:** `20 passed`

---

### 2 · Run three test layers — about 65 seconds

```powershell
pytest -m "logic or security or regression" -v
```

**Say while it runs:** "The test level is a marker on each test, not a
folder, so I can run any layer by name — and the tests come from several
different files. A security test that lives in the search file is still part
of the security layer."

"Logic is the cost calculator. Business rule BR-13 says a discount applies to
rent only, never to the deposit or the admin fee — so I read the deposit
under all three payment plans and require all three to be identical. That
holds whatever the rent is."

"Security posts directly to the server rather than driving the browser. That
matters: two of our seven defects were in dropdown fields, so no amount of
clicking could have reached them. Client-side validation is a usability
feature, never a security control, because the attacker chooses the client."

"Regression is the layer that earned itself. When we corrected the seven
defects, enforcing one rule turned thirty unrelated tests red within
minutes — one change, thirty reports, one cause."

**Point at the deselected count when it appears.** That is pytest selecting
by marker out of the full 230 executions.

---

### 3 · Watch it drive the browser — about 95 seconds

```powershell
pytest -m e2e --headed --slowmo 1000
```

A real Chrome window opens and drives itself. **This is the one they will
remember** — let it play and narrate:

"It filters the search, shortlists two rooms, carries them into the booking
form through the drawer, fills it in, submits, and reads the reference back.
Then it queries MySQL directly to confirm the request was stored with both
rooms linked to it — because a confirmation page would print the same words
whether or not the insert actually succeeded."

**Expected:** `5 passed`

---

## If you have a spare minute

Show the evidence rather than running more tests:

```powershell
start reports\TR-002\report.html
```

The archived run: **224 passed, 0 failed, 6 skipped in 7 minutes 48 seconds.**

And the written record of the run that found the defects:
`tests\TestCases\TR-001_results.md` — 50 passed, 7 failed, 3 blocked, each
failure mapped to DEF-01 through DEF-07.

---

## If something goes wrong

| Symptom | Cause | Do this |
| --- | --- | --- |
| Suite stops immediately saying the app is unreachable | Apache not started | Start it in XAMPP, run again |
| Integration tests skip | MySQL not started | Start it in XAMPP |
| `pytest` not recognised | Virtual environment not active | `.venv\Scripts\Activate.ps1` |
| Activate.ps1 blocked | PowerShell execution policy | `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` |
| A couple of tests time out | Slow network — the page loads fonts from Google | Say so, and move on. It is not the application. |

**Do not re-run a failing demo twice.** Switch to the archived TR-002 report
instead and say "here is the recorded run". It is stronger evidence anyway.

---

## Setting up on a different laptop

The defaults assume the project is at
`C:\xampp\htdocs\emergex-group-55`. If it lives somewhere else on that
machine, set these before running — no code changes needed:

```powershell
$env:RF_BASE_URL = "http://localhost/<your-path>/RichfieldAccommodationInterface"
$env:RF_APP_DIR  = "C:\<your-path>\RichfieldAccommodationInterface"
```

First time on a new machine:

```powershell
cd "<path>\tests"
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
playwright install chromium
```

`playwright install` downloads about 130 MB. **Do this the night before, not
on the day** — it needs a decent connection and it is the single most likely
thing to ruin a demo.

Then seed the data and check:

```powershell
C:\xampp\php\php.exe "..\RichfieldAccommodationInterface\database\seed.php"
pytest suites/00-smoke
```

If that gives `20 passed`, the machine is ready.
