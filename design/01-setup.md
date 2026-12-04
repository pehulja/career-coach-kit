# Phase: setup

Read with `00-overview.md`. You are starting from an empty clone: only README, START-PROMPT, CHANGELOG, `.gitignore`
and `design/` exist. Talk to him in his language from the first question on.

**Order of setup** (the sections below follow it):
1. language (D01, D02), held in the conversation until `me/` exists;
2. orientation;
3. prerequisites (if an install needs a terminal restart, he re-pastes START-PROMPT; the language question comes
   again, which is cheap);
4. create `me/`, `settings.json`, `decisions.md` (record D01, D02);
5. backup (D04), pages (D03), models (D05), each written the moment he decides;
6. `CLAUDE.md`, `kit/paths.py`, `kit/track/where.py`, the hook, `/next`, `/update-kit`;
7. self-test;
8. restart (`/exit`, then `claude`) so the new hook and skills load; verify;
9. checkpoint, then mark the phase done.

**Resume rule:** if `me/settings.json` already exists when setup starts, read it and continue from `phase.step`.
Do not start over.

## Phase briefing
Tell him, in about 6 lines and in plain words:
- **What:** we install and test the kit, and save his first choices.
- **Why:** everything later builds on this. His data folder, his language and his choices are set once and can be
  changed any time.
- **What he does:**
  - answers about 5 questions;
  - maybe installs one or two free tools (copy-paste commands);
  - listens to a 10–15 minute orientation.
- **What he gets:**
  - a working kit with his own private data folder (`me/`);
  - one command to remember: `/next`.
- **Time and usage (estimates):** about 30–45 minutes; about 100–300k tokens.
- **Next:** the intake interview.

## Prerequisites check
Run each check yourself with the Bash tool. When one fails, show him the exact fix for his OS; he copies it into a
terminal and tells you when it's done.

| Check | Command | Fix — Windows (PowerShell) | Fix — macOS (Terminal) |
|---|---|---|---|
| Claude plan | ask once (it is also the context for D05); values `pro`, `max5`, `max20`, `team`, `enterprise`, `other` | Pro or higher is required (the free plan has no Claude Code) | same |
| Git | `git --version` | install Git for Windows (git-scm.com), then reopen the terminal and Claude Code | `xcode-select --install` or `brew install git` |
| uv | `uv --version` | `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 \| iex"`, then reopen the terminal | `curl -LsSf https://astral.sh/uv/install.sh \| sh` |
| Python (through uv) | `uv run --python 3.12 python --version` | uv downloads Python itself; nothing to install | same |
| Git identity | `git config user.name` and `git config user.email` | `git config --global user.name "<name>"` and the same for `user.email` | same |
| Network to the job sites | a short `uv run --with requests python -c …` that GETs `https://djinni.co/jobs/` and `https://jobs.dou.ua/vacancies/` with a browser User-Agent; pass = HTTP 200 for both | check VPN, proxy or firewall; retry later | same |

- Never install Python by hand and never use a system `python`: every script runs as `uv run …`.
- Without Git Bash on Windows, Claude Code uses PowerShell. Keep every command you give him valid in both shells
  (`uv`, `git` and plain arguments).
- Facts and install commands come from `ref/site-facts.md`.

## First question: language
1. **D01:** "Which language shall we talk in?" Mention in one line that Ukrainian and other non-Latin scripts use
   roughly 1.5–2× more of his plan than English (estimate).
2. **D02:** "Should documents (profile, reports, plan) be in that language, or in English?" Mention that UA IT CVs and
   job postings are mostly English, and English documents are cheaper to work with.
3. From here on, speak his D01 language and write documents in D02. Record both once `me/` exists.

## Orientation
Run `design/ref/orientation.md` now, part by part, pausing for questions. Do not continue setup until he says he has
no more questions.

## Settings and decisions
- Create `me/settings.json` with every key from `ref/schemas-me.md`: `phase.current = "setup"`, `phase.done = []`,
  `phase.step = "settings"`, `design_version` from the top `## x.y.z` entry of `CHANGELOG.md`, and `null` for
  every value not decided yet (never a guessed value).
- Create `me/decisions.md` and record D01 and D02 in the entry format from `ref/schemas-me.md`.
- From now on, every decision goes into `decisions.md` the moment he makes it, and `settings.json` mirrors the values
  scripts need.

## Create me/
1. `me/` holds all his data. It is a **separate git repo** inside the kit folder; the delivered `.gitignore` already
   excludes it from the outer repo. Create the folders from `00-overview.md` → Kit layout, write `me/.gitignore`
   (`market/data/raw/`, `*.tmp`), then run `git init` inside `me/` and make the first commit ("Start my career kit").
2. In the outer repo, create the local branch for built files: `git switch -c my-kit`. All built files are committed
   there.
3. **D04 — backup.**
   - Options:
     - none (data only on this computer);
     - a **private** remote repo (e.g. a private GitHub repo he creates).
   - Consequences: with none, a dead disk loses everything; a remote must be private, because `me/` will hold his CV,
     pay and ratings.
   - If he picks a remote: he creates the private repo, you add it with `git -C me remote add origin <url>`, and push
     after each phase.

## Pages policy
**D03.** First check whether this session has a tool that publishes pages (an artifacts or publishing tool).
- If it doesn't, explain that pages will be local HTML files he opens in a browser, and record "local".
- If it does, offer both options. Publishing sends the page content, including profile data, off his machine; a local
  file never leaves it. Record his choice.

To open a local page: `start <file>` on Windows, `open <file>` on macOS.

## Model policy
**D05.** Ask which plan he has (Pro, Max or another). Offer options with consequences; never preselect.
- **Lean:**
  - `models.default = sonnet`, `models.extraction = haiku`, `models.heavy = sonnet`;
  - the cheapest option, suits Pro.
- **Balanced:**
  - `default = sonnet`, `extraction = haiku`, `heavy = opus` (for hard build and design sessions only);
  - suits Max.
- **Quality:**
  - `default = sonnet`, `extraction = sonnet`, `heavy = opus`;
  - more accurate extraction, and it uses noticeably more of his plan.

The market phase asks D08 (extraction model) again with the real posting count in front of him; it starts from the
value chosen here.

Explain that `/model` switches the session model and `/usage` shows what is left. Record D05; agents created later get
their `model:` field from these values.

## CLAUDE.md to build
Write `CLAUDE.md` at the repo root, under 60 lines, in English (it is for you). It must say:
- **Role:** you build this kit with him phase by phase (`design/`), then act as his coach, tutor and mentor
  (`design/ref/working-agreement.md`, adopted in `execution`).
- **Language:** talk in his D01 language; write documents in D02.
- **Start of every session:** read `me/settings.json`; if a phase is in progress, offer `/next`; in execution, offer
  `/study`.
- **Method defaults:** a pointer to `design/00-overview.md` → Method defaults; his changes to them are listed in
  `me/decisions.md`.
- **His decisions:** never preset an answer to a question about his situation. Options and consequences first, then
  he decides; record it.
- **Involvement profile:** follow `me/settings.json` → `involvement` in every activity.
- **Privacy:** `me/` stays local except as D03 and D04 allow; never paste his data into web searches.
- **Names:** use only the names in `design/00-overview.md` → Kit layout.
- **Changes:** when he asks to change anything, edit it, commit it on `my-kit` (or in `me/` for data), and record it in
  `me/decisions.md`.
- **Usage:** a fresh session per day or phase; `/usage` after each phase; agents never spawn agents.

## The /next router
Also build `.claude/skills/update-kit/SKILL.md`: a thin skill that follows `design/07-update.md` when run.

Build `.claude/skills/next/SKILL.md` (frontmatter: `description`, and `argument-hint: "[status | reopen Dxx]"`).
Behaviour:
1. Read `me/settings.json`.
2. Show the "where you are" map (`ref/orientation.md`, last section).
3. **`/next status`:** show the map and stop.
4. **`/next reopen Dxx`:**
   - show that decision's options and consequences again (from `design/00-overview.md` → Decision register) and its
     current value;
   - record the new answer;
   - list and, on his go, redo what the register's "If changed later" column names.
5. **No argument:**
   - If `phase.step` is not `done`, **resume** that phase at `phase.step`.
   - Otherwise take the next phase in the order `setup, intake, market, options, plan, execution`.
   - If its design file is missing, say so and suggest `/update-kit`.
6. Read `design/00-overview.md` and that phase's file (`design/0N-*.md`) only.
7. Give the phase briefing, settle the phase's decisions one at a time, then build what the phase lists, with tests.
8. Run the phase. After each sub-step, write `phase.step` so an interrupted run (usage limit, closed window) resumes
   exactly there.
9. Ask the checkpoint question, record the answer, append the phase to `phase.done`, set `phase.step = "done"`.
10. Commit `me/` ("Phase <name> done") and `my-kit` ("Build: <name> phase"); push `me/` if D04 is "remote".
11. Say what comes next and suggest starting it in a fresh session.

## SessionStart hook
- Build `kit/paths.py` and `kit/track/where.py`. `uv run python -m kit.track.where` prints a compact English map from
  `me/settings.json` in at most 8 lines, using ASCII marks: phases as `[x]` done, `[>]` current, `[ ]` next; then
  `phase.step`. It prints nothing when `me/settings.json` is missing. `/next` shows the full map in his language,
  adding "expected from you" and "next decision" from the phase file.
- Register it in `.claude/settings.json` in **exec form**: `command` plus `args`, with no shell.
- Add a starting permission allowlist so routine commands don't prompt him each time. He can see and change it.

```json
{
  "hooks": {
    "SessionStart": [
      {"hooks": [{"type": "command", "command": "uv", "args": ["run", "--quiet", "python", "-m", "kit.track.where"], "timeout": 30}]}
    ]
  },
  "permissions": {
    "allow": ["Bash(uv run:*)", "Bash(git status:*)", "Bash(git diff:*)", "Bash(git log:*)",
              "Bash(git add:*)", "Bash(git commit:*)", "Bash(git -C me:*)"]
  }
}
```
- Create `pyproject.toml` with `requires-python = ">=3.11"`; dependencies are added phase by phase (`requests`,
  `beautifulsoup4`, `lxml` in market; `pytest` as a dev dependency).
- In execution, the hook command becomes the tracker's brief status plus the map (`06-execution.md`).

## Self-test
Run all of these and show him a short pass/fail list:
1. `me/settings.json` parses and has every key from `ref/schemas-me.md`.
2. `me/` is a git repo with at least one commit; `git check-ignore me` in the outer repo confirms that `me/` is ignored.
3. The outer repo is on branch `my-kit`.
4. `uv run python -m kit.track.where` prints the map in ≤ 8 lines; `uv run pytest` passes. Tests cover: the map with
   `KIT_ME_DIR` pointing at a temporary folder, and no output when settings are missing.
5. `decisions.md` has D01–D05.
6. **After the restart** (`/exit`, then `claude`): the hook's map appears at session start, and `/next status`
   works. If the hook shows nothing, check `.claude/settings.json` and the command with him.

## Done test
- The self-test passes, including step 6 after the restart.
- `phase.done` contains `setup`, and `phase.step = "done"`.
- He answered the checkpoint "Ready to start the intake?". If yes, suggest a fresh session, then `/next`.
