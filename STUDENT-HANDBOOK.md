# Student Handbook — Catch-up HandsOn Lab
### Using Claude Code in an existing codebase, end to end

**Course:** Claude AI Practical Training for ADM (Capgemini) · Level 1
**This session pulls together the practical core of your first three days:**
Day 1 **Vibe Coding (1.A)**, Day 2 **The AI-Native SDLC (1.B)**, Day 3 **Prompting for Developers (1.C)**.

> This is your **take-away**. It records *what we did and why*, step by step, so you can replay the
> same workflow on **your own codebase on Monday**. There's no answer key here — just the method.
> Keep it next to [`PROMPT-TOOLKIT.md`](PROMPT-TOOLKIT.md) and your filled-in
> [`WHERE-CLAUDE-FITS.md`](WHERE-CLAUDE-FITS.md).

---

## The big idea

On real ADM work you rarely start from an empty folder — you point Claude Code at **code that already
exists** and someone else wrote. So the whole session was one move, repeated:

> **Onboard → describe a small step → let Claude draft → run it → read the diff → correct → and at
> every phase, decide how much to let Claude drive.**

We added one feature — **Leave Request Submission & Approval** — to an existing **AtlasHR Leave API**
we'd never seen, and walked it through the full delivery lifecycle, tagging each phase
**AI-assist / human-only / hybrid** on a one-page map.

**The three habits to carry out the door:**
1. **Prompt with five ingredients** — Role · Context · Task · Constraints · Output format (1.C).
2. **Walk the lifecycle, tag each phase** — you stay in control where it matters (1.B).
3. **Run the loop in small laps and read every diff** — never ship code you didn't read (1.A).

---

## What we built (so the steps make sense)

An existing read-only API for employees and their annual leave. You could *view* leave requests but
**not create, approve or reject** them. We added exactly that, under these rules:

- The employee must exist (else **404**).
- Dates must be coherent — start ≤ end and not back-dated (else **400**).
- The days requested must fit the employee's **remaining balance** (else **409**).
- The dates must **not overlap** an existing pending/approved request (else **409**).
- New requests are **Pending**, then move **Pending → Approved / Rejected** (a non-pending one can't be
  approved/rejected — **409**).

---

## The steps we followed

### Step 0 — Set up and log in
Installed **Node + npm** (and **.NET 8** for the .NET track), installed **Claude Code**
(`npm install -g @anthropic-ai/claude-code`), applied the **Windows PATH fix**, and **logged in with
our Pro/Max Claude account**. We started `claude` *inside the project folder* so it works on that code.

> 🧠 **Takeaway:** open a **new terminal** after anything changes your PATH — that one habit fixes most
> "command not found" problems. You don't need an API key; Claude Code uses your subscription.

### Step 1 — Onboard: make Claude explain the codebase *(phase: Onboard · 1.C)*
Before touching anything, we asked Claude Code to **read the project and explain it** — what it does,
its building blocks, how the leave-balance maths works, and **what it can't do yet.** We optionally
saved that into a short `PROJECT-NOTES.md`.

> 🧠 **Takeaway:** give Claude the **real code** as context instead of describing it from memory —
> *context beats cleverness.* The prompt named a **Role** ("senior engineer joining"), the **Context**
> (this codebase), a numbered **Task**, a **Constraint** ("don't change code"), and an **Output
> format** (cited files). That's the five-ingredient prompt.
> *(In Level 2 these project notes grow into a proper `CLAUDE.md`.)*

### Step 2 — Requirements: make Claude ask, not assume *(phase: Requirements · 1.B + 1.C)*
We gave Claude **one sentence** of business intent and asked it, as a BA, to draft user stories,
**list edge cases**, and **ask us the open questions** — then **we set the scope** and the exact rules.

> 🧠 **Takeaway:** requirements are **human-owned**. Used the **step-back** pattern — widen to "what
> could go wrong?" before narrowing to a plan. Never let Claude invent your spec.

### Step 3 — Design & Data: options first, then shapes *(phase: Design / Data · 1.B + 1.C)*
We asked for **2–3 design options with trade-offs**, not an answer — then **chose one and wrote down
why.** Then we asked only for the **types/DTOs, method signatures, and a rule→status table** (the
contract) — no implementation yet.

> 🧠 **Takeaway:** architecture is **human-owned** — "Claude proposes, you dispose." Asking for a
> **structured output** (shapes + a rule/status table) makes the result reviewable at a glance. New
> work must **fit the existing code**, not bolt a parallel design on the side.

### Step 4 — Build: the loop, rule by rule *(phase: Build · 1.A)*
The heart of the session: the **describe → generate → run → correct** loop, in **small laps**.
- **Lap 1:** create endpoint + the first two rules (employee exists, dates coherent). Ran it.
- We hit a **"code exists but isn't wired up"** error (the new service/route wasn't registered/mounted)
  — **read the error, fixed it in one line.**
- **Lap 2:** balance rule + overlap rule. Ran each.
- **Lap 3:** approve / reject with the state-transition rule. Ran each, watched the balance change.

> 🧠 **Takeaway:** one or two rules per lap, **run after every lap**, and **read every diff** before
> accepting. When something breaks, paste the **exact** error back to Claude — that's the *correct*
> beat. "It compiled" is **not** "it's correct."

### Step 5 — Test: you pick the cases *(phase: Test · 1.C)*
We listed the **exact cases** we wanted — happy path, missing employee, bad dates, over-balance, the
**balance boundary**, **overlap**, zero balance, approve/reject transitions — and Claude wrote and ran
them in the existing test style. Failures went **straight back** into the loop until green.

> 🧠 **Takeaway:** **you** decide what "correct" means; precise constraints (the case list) give
> predictable output. Don't let the author grade its own homework.

### Step 6 — Review: Claude helps you read; you decide *(phase: Review · 1.C + 1.B)*
We had Claude write a **PR-style summary that flags its own risks**, then used the **self-critique**
pattern ("act as a strict reviewer who didn't write this — top 3 things to send back"). Then **we**
made the approve call and **risk-tiered** each finding.

> 🧠 **Takeaway:** the **approve decision is human-only.** Fluent code is the dangerous kind — it
> *reads* as right. Self-critique is a cheap, powerful second pair of eyes — but not the final one.

### Step 7 — Deploy & Operate: discuss and tag *(phases: Deploy / Operate · 1.B)*
No code — we just tagged them: Claude can **draft** pipeline YAML and release notes (assist), but a
human + the existing pipeline gate **press release**. For production incidents, Claude can **triage**
logs and stack traces (hybrid) — **after** PII and secrets are scrubbed.

> 🧠 **Takeaway:** Claude slots **inside** your existing controls (review, branching, SAST/DAST,
> pipelines) — never around them. That's the golden rule.

---

## The map you filled in

By the end, every phase on [`WHERE-CLAUDE-FITS.md`](WHERE-CLAUDE-FITS.md) had a tag and a one-line
"why". The pattern to notice: **the closer to typing code, the more Claude can drive; the closer to
deciding scope, architecture and "ship it", the more it stays human.** That map *is* the deliverable —
keep it as your personal reference for where Claude fits *your* work.

---

## The anti-patterns we deliberately avoided (Day 2)

- **Shipping unread code** — we read every diff.
- **Using Claude to skip review** — review stayed human; Claude only *helped us read*.
- **"It compiles" = "it's correct"** — we ran every lap and tested the edge cases.
- **Over-reliance** — we owned scope, design, the test cases, and the approve decision.

> The number worth remembering (Day 2): a 2025 study across 100+ models found **45% of AI-generated
> code shipped with an OWASP Top-10 vulnerability.** Discipline isn't overhead — it's what makes this
> safe.

---

## Do this on your own code next

1. `cd` into one of your **sandbox** repos (non-production, no client data) and run `claude`.
2. **Onboard:** "read this project and explain what it does, its building blocks, and its gaps."
3. Pick **one small, well-scoped change** and run the **lifecycle** on it: requirements → design →
   build (small laps) → test → review — tagging each phase.
4. Keep [`PROMPT-TOOLKIT.md`](PROMPT-TOOLKIT.md) open and steal the prompt shapes.
5. **Rules of the room still apply everywhere:** sandbox only · fictional data · **no PII, no secrets,
   no client data** · read every diff · your real reviews and gates stay in force
   (see [`SAFE-PROMPTING.md`](SAFE-PROMPTING.md)).

> **The skill underneath everything:** you're not asking a vending machine for code — you're steering a
> fast, fluent partner, and **staying in the loop at every phase.**
