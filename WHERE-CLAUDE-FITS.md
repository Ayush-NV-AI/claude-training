# Where Claude Fits — your one-page map  ⭐

> **This is the headline deliverable.** Fill in **one row per phase, live**, as you finish each
> checkpoint — don't back-fill from memory at the end.
>
> For each phase pick a **tag** and write a one-line note in each column. Tags:
> **🟢 AI-assist** (Claude can mostly drive) · **🔴 Human-only** (you must own this) ·
> **🟡 Hybrid** (you and Claude together, you decide).

| Phase | Tag (🟢/🔴/🟡) | What Claude did | What **you** owned | The boundary you *felt* |
|---|---|---|---|---|
| **Onboard** (read the existing code) | | | | |
| **Requirements** (stories + edge cases) | | | | |
| **Design** (the approach) | | | | |
| **Data** (types / DTOs / contract) | | | | |
| **Build** (the rules & endpoints) | | | | |
| **Test** (choose the cases) | | | | |
| **Review** (read the diff, decide) | | | | |
| **Deploy** (release) | | | | |
| **Operate** (triage in prod) | | | | |

---

### After you fill it in — look at the shape

- Which phases came out 🟢 **AI-assist**? Which stayed 🔴 **human-only**?
- Did the through-line hold: **the closer to typing code, the more Claude can drive; the closer to
  deciding scope, architecture, and "ship it", the more it stays human?**
- Which single row's **boundary** surprised you most? Be ready to share that one.

> Keep this map. It's not a classroom exercise you throw away — it's your personal reference for where
> Claude fits **your** team's delivery cycle. Refine it as you learn.

---

#### A worked hint (peek only if stuck — your wording should be your own)

<details>
<summary>show a sample tag for one row</summary>

**Build** → 🟢 **AI-assist** · *"Claude wrote each rule slice and the endpoint"* · *"I set the lap size,
ran every slice, read every diff, and fixed the unregistered-service wiring myself"* · *"the boundary:
it was happy to write the whole feature in one go — keeping laps small was my call, not its."*

</details>
