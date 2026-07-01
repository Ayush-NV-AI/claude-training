# Safe-Prompting Card — keep this open the whole session

> The fast rules of the room. They apply here **and** on Monday, on your real work.
> This lab runs entirely in a **non-production sandbox** with **fictional, in-memory data**.

## ✅ Do

- **Work in the sandbox only.** The AtlasHR app is throwaway, in-memory, fictional. Nothing here is
  real or persisted.
- **Use fictional data.** The seed names (Ada Lovelace, Grace Hopper, …) are deliberate placeholders.
  Invent more if you need them.
- **Give Claude the real *code* as context** — that's the point of using Claude Code on a codebase.
  Code structure is fine; *data* is where the line is.
- **Read every diff before you accept it.** If you didn't read it, you didn't write it.
- **Keep laps small** — one or two rules at a time, run after each.
- **Scrub before you paste** any real-world log or stack trace later: remove names, emails, IDs, keys.

## 🚫 Don't

- **No client data. No PII.** No real customer/employee names, emails, phone numbers, addresses,
  national IDs, salaries, health data — never in a prompt.
- **No secrets.** No connection strings, API keys, tokens, passwords, certificates. (There are none in
  this app, and there should be none in your prompts.)
- **No real production schemas or code under restrictive licences** pasted wholesale. Design against
  *structure* and fictional data.
- **Don't route around your controls.** Claude sits **inside** peer review, branching, SAST/DAST and
  the pipeline — never instead of them.
- **Don't trust "it compiled" or "the tests Claude wrote pass"** as proof it's correct. You decide
  what correct means.

## The one-line test before you hit enter

> **"If this prompt leaked publicly, would anything in it embarrass me, my client, or a real person?"**
> If yes — don't send it. Rewrite with fictional, structural stand-ins.

## Why it matters (the number from Day 2)

A 2025 study across 100+ models found **45% of AI-generated code shipped with an OWASP Top-10
vulnerability.** Disciplined prompting and human review aren't overhead — they're what make
AI-assisted delivery safe.
