# Career Coach Kit

A personal career coach that runs in **Claude Code** on your own computer, with your own Claude account. It helps you
see where you stand, what the job market really asks for, which roles you can reach and when, and then guides you
through a learning plan day by day, as tutor, coach and mentor.

It was written with a QA engineer (manual and automation) in the Ukrainian IT market in mind, but you can adapt it.
You don't need to know anything about the method: Claude explains everything as you go. Unfamiliar words are
explained in [`design/ref/glossary.md`](design/ref/glossary.md).

## What you will get
- **A truthful profile:** your skills rated 0–4 with evidence, your constraints and goals, how you like to learn.
- **A full market study:** every current QA posting on DOU and Djinni, read and analysed:
  - skills in demand, levels, English, remote work;
  - pay with sample sizes;
  - AI-related trends;
  - public forecasts that have been fact-checked.
- **Your options:** roles you could reach now, in 3–6 months and in 12+ months. For each: how well you fit, what's
  missing, how long it would take, the pay band and the demand. Recommended modern skills, including AI-related ones,
  are shown only where the data supports them.
- **A detailed learning plan:** learning tracks made of modules, each with:
  - concepts and precisely scoped resources;
  - practice in one real project (the "lab project"), which becomes your portfolio, public on GitHub only if you
    want;
  - pass criteria and a short check without notes (a "viva": typed questions and answers in the chat);
  - weekly hours, goals with numbers, and a "readiness gate" (a short list of proofs that you're ready for your
    next career step, which you define);
  - a page to view it all in your browser.
- **Daily coaching:** a study session with Claude as your tutor, weekly reviews with simple status lights, and a plan
  that moves when life gets in the way.

## What is expected of you
- **Honesty.** The kit is only as good as your answers, including what you can't do yet. Your answers are saved
  only in files on your computer (see **Privacy**).
- **Decisions.** Each step ends with a question only you can answer. Claude shows the options and their consequences,
  and never decides for you.
- **Practice.** Learning is by doing, in the way you choose: write code yourself, pair with Claude, or review what
  Claude writes, at the depth you want.
- **Some time.** Rough estimates:
  - setup ~30–45 min;
  - interview 3 × ~30 min;
  - market study: mostly waiting, plus ~1 h of reading;
  - options ~1 h;
  - plan review 1–2 h;
  - then the study rhythm you choose, e.g. 1–2 hours on 4–5 days a week (you decide).

  Because the heavy steps are spread over several days on a Pro plan, expect roughly **2–3 weeks from setup to your
  first study day** (estimate).

## The journey
```
setup → intake → market → options → plan → execution (daily /study, weekly /week)
```
- You only need one command to move forward: **`/next`**. It shows where you are, continues where you stopped, and
  starts the next step.
- Once your plan is approved, two more commands run your days and weeks: **`/study`** and **`/week`**.

## How it works later
- **Every day:** open Claude Code in this folder and type `/study`. The tutor proposes the first activity in one line;
  you say "go". `/study end` closes the day.
- **Every week:** `/week plan` at the start, `/week review` at the end.
- **Missed a day?** `/study skip` logs it in seconds. The plan shifts at the weekly review, and nobody "fails".
- **Curious about something?** Say "I feel weak in X" or "should we dig into Y?". You'll get a clear answer: now,
  later in the plan, added to the plan, or parked.

## Before you start
You need:
- a **Claude Pro plan or higher** (the free plan doesn't include Claude Code);
- permission to install software on your computer.

Install three free tools.

| Tool | Windows (PowerShell) | macOS (Terminal) |
|---|---|---|
| Claude Code | `irm https://claude.ai/install.ps1 \| iex` | `curl -fsSL https://claude.ai/install.sh \| bash` |
| Git | download from git-scm.com and install | `xcode-select --install` |
| uv (runs the Python parts; installs Python for you) | `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 \| iex"` | `curl -LsSf https://astral.sh/uv/install.sh \| sh` |

Close and reopen the terminal after installing. If anything fails, Claude will help you fix it during setup.

**Claude asks permission before it runs commands on your computer.** Read each prompt and allow what you understand.
During setup it creates a small "hook" (a script that shows where you are each time Claude Code starts), Python
scripts that run locally, and a short list of routine commands you allow.

## Start
1. Get the kit: `git clone https://github.com/pehulja/career-coach-kit.git`
2. Open it: `cd career-coach-kit`, then `claude`. Log in when asked.
3. Open `START-PROMPT.md`, copy everything in it, paste it into Claude Code and press Enter.

Claude asks which language you want to use, explains the whole kit, answers your questions, and then sets everything
up with you. When it suggests a **fresh session**, type `/exit`, then run `claude` again in this folder. Nothing is
lost; everything is saved in files.

## How to change anything
Everything is yours. Just tell Claude what you want changed. Examples:
- "Reopen the decision about job-search timing" → it shows the options again and redoes what depends on it.
- "Sessions are too low-level for me" or "I want to type the code myself" → it adjusts how sessions run.
- "Add Playwright for Python to the skill list" → it edits your skill list.
- "Move this module to next month" or "make the weekly target 12 hours" → it edits your plan and rebuilds the page.

Every change is recorded with its reason in `me/decisions.md`.

## Updates
Improvements are published to the repository you cloned. Type `/update-kit check` to see what's new. Each change is
applied only after your "go". If you changed a kit file yourself, Claude shows both versions and you decide. Your
data is never touched.

## Privacy
- **Your data stays local:** CV, ratings, pay and progress live in the `me/` folder on your computer.
- **The `me/` folder is never part of the kit repository.** It is its own private git repo. A backup to a
  **private** remote (e.g. a private GitHub repo) protects months of work against a dead disk; Claude offers to set
  it up, and you decide.
- **Pages are local files by default.** Publishing one would send its content off your machine, and Claude asks first.
- **What does leave your computer:** what Claude Code sends to Anthropic to do its work, i.e. your conversation and
  the files it reads, including your CV. Check your privacy settings in your Claude account (claude.ai → Settings →
  Privacy) to decide whether your chats may be used to improve the models.
- **Never paste employer or client code, or confidential documents** (NDA material) into the kit. Use your own lab
  project instead.
- **Job sites:** the market scripts read public DOU and Djinni job pages from your computer, slowly (one page per
  second), like a patient browser. They never log in.

## Usage and cost
- Claude Code needs a paid Claude plan; see the current prices at claude.com/pricing.
- Each plan has usage limits: a 5-hour window and a weekly limit. Type `/usage` to see where you are.
- **Pro is enough** when the heavy steps (the market study and plan generation) are spread over a few days; a Max
  plan makes them faster.
- Claude uses the Sonnet model by default and suggests a stronger model only for hard work; setup lets you choose.
- **Calibrate early:** check `/usage` before and after your first interview sitting, and you'll know what a typical
  session costs you.

## Running low on usage
The heavy steps can be resumed at any time: a usage limit never loses work. When limits run out, you can still read
the module's resources, write notes, or work on applications without Claude. At your next session, tell Claude what
you did and for how long, and it logs it.

## Where the method comes from
The kit is adapted from a personal learning-and-career framework that an engineer built and used with Claude Code:
evidence over confidence, market data over opinions, practice in one real project, honest weekly tracking. It has been
rewritten in generic form for anyone in IT.
