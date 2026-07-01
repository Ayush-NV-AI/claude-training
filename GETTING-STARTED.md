# Getting Started — set up your machine (do this first)

> Catch-up HandsOn lab. Do this **before** the session starts. Budget ~15–20 minutes.
> Works on **Windows** and **macOS** — commands are given for both.
>
> **The Day-1 lesson:** we lost time to install **and login**. This guide is written so that doesn't
> happen again. Follow it top to bottom and **open a NEW terminal after anything that changes your
> PATH** — that one habit fixes 90% of "command not found" problems.

You need, depending on your track:

| You picked… | You need |
|---|---|
| **.NET track** | .NET 8 SDK · Claude Code (logged in) |
| **JavaScript track** | Node.js + npm · Claude Code (logged in) |

Everyone needs **Claude Code**, and Claude Code is installed **with npm** — so **even .NET people need
Node** to install it. Do Step 1 either way.

---

## 1. Install Node.js + npm  (everyone — it's how Claude Code installs)

**What is npm?** It's Node's **package manager** — the tool that installs and runs command-line
JavaScript tools. It's roughly what **NuGet** is to .NET. You don't install npm on its own; it comes
**bundled inside Node.js**, so installing Node gives you both `node` and `npm`.

**Windows** — in PowerShell:
```powershell
winget install OpenJS.NodeJS.LTS
```
…or download the **LTS** installer and click through it: https://nodejs.org/en/download

**macOS** — in Terminal (with Homebrew):
```bash
brew install node
```
…or download the **LTS** installer: https://nodejs.org/en/download

**Check it worked — in a NEW terminal:**
```bash
node --version      # expect v18.x or newer
npm --version       # expect 9.x or newer
```
Two version numbers = success ✅. (If you see "command not found", **close the terminal and open a
fresh one** — the installer updated your PATH and the old window hasn't noticed.)

---

## 2. Install the .NET 8 SDK  (.NET track only)

**Windows** — in PowerShell:
```powershell
winget install Microsoft.DotNet.SDK.8
```
…or the installer: https://dotnet.microsoft.com/download/dotnet/8.0

**macOS** — download the **.pkg** (Arm64 for Apple-Silicon, x64 for Intel):
https://dotnet.microsoft.com/download/dotnet/8.0

**Check it worked — in a NEW terminal:**
```bash
dotnet --version    # expect 8.x.xxx
```

---

## 3. Install Claude Code  (everyone)

Now that you have npm, it's **one command, the same on every OS**:

```bash
npm install -g @anthropic-ai/claude-code
```

`-g` means "install globally" so you can run `claude` from any folder. Let it finish.

### 3a. Windows only — make the `claude` command findable (the fix from Day 1)

On Windows, after the install above, typing `claude` often gives **"command not found"**. That's
because the folder npm installs global tools into isn't on your **PATH** yet. Fix it once:

**Step 1 — find the folder npm uses:**
```powershell
npm config get prefix
```
It prints a path, usually like `C:\Users\<you>\AppData\Roaming\npm`.

**Step 2 — add that folder to your user PATH.** Easiest is this PowerShell one-liner (it reads the
prefix and appends it to your *user* PATH permanently):
```powershell
$prefix = npm config get prefix
[Environment]::SetEnvironmentVariable("Path", [Environment]::GetEnvironmentVariable("Path","User") + ";$prefix", "User")
```
> Prefer clicking? Search **"Edit environment variables for your account"** → select **Path** →
> **Edit** → **New** → paste the folder from Step 1 → **OK**.

**Step 3 — open a BRAND-NEW terminal.** PATH changes only apply to terminals opened *after* the change.
**This is the step everyone forgets — and it's the one that actually makes it work.**

**macOS:** no PATH step needed — the npm global folder is already on your PATH. Move on.

### 3b. Verify
```bash
claude --version
```
A version number means you're ready to log in.

---

## 4. Log in to Claude Code  (everyone — this is the Day-1 blocker; let's beat it)

1. Start it:
   ```bash
   claude
   ```
2. Your **browser opens** a Claude login page.
   *(If it doesn't open, press the **`c`** key in the terminal to copy the link, then paste it into a
   browser.)*
3. **Log in with the Claude.ai account that has your Pro or Max subscription.** Claude Code then uses
   that subscription automatically — **you do NOT need an API key for this lab.**
4. You'll land at a prompt where you can type to Claude.

**If login goes wrong (the exact Day-1 symptoms):**
- **Wrong account / it's asking for an API key:** type `/logout`, then `/login`, and pick the **Pro or
  Max** account.
- **It keeps demanding an API key:** you probably have an `ANTHROPIC_API_KEY` set in your environment.
  Open a **clean terminal** (or `unset ANTHROPIC_API_KEY` on macOS / clear it in Windows env vars) and
  run `claude` again.
- **Browser never opens:** press **`c`** to copy the link, paste it into your browser manually.

---

## 5. Open Claude Code in your track folder

Claude Code works on whatever folder you start it from, so go into **your track first**. Run
these from inside the `HandsOn/` folder your trainer gave you (replace the leading path if you
unzipped it elsewhere):

**.NET track:**
```bash
cd HandsOn/dotnet/existing-app
claude
```
**JavaScript track:**
```bash
cd HandsOn/javascript/existing-app
claude
```

> Your trainer may have already scaffolded the app from `build.md`. If the `existing-app/` folder is
> empty, run `claude` one level up (`HandsOn/dotnet` or `HandsOn/javascript`) and ask:
> *"read ../build.md and scaffold the lab exactly as described, then tell me how to run it."*

**Run the app you inherited:**
- **.NET:** `dotnet run --project src/AtlasHr.Api` → open `http://localhost:5080/swagger`
- **JavaScript:** `npm install && npm start` → open `http://localhost:5080/api/employees`
  (and the read-only page at `http://localhost:5080/`)

You should see a list of fictional employees with their leave balances — and **no way to create,
approve or reject** a request. Adding that is the session. ✅

---

✅ **Ready when:** your stack's version check passes, `claude` opens and you're logged in, and the app
serves a list of employees. **Now follow your trainer — or open
[STUDENT-HANDBOOK.md](STUDENT-HANDBOOK.md) to follow the steps yourself.**
