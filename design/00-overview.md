# Career Coach Kit — design overview

Design version 0.1.0. **Reader: Claude Code on his machine.** You build this kit with him, phase by phase, and then
run it as his coach, tutor and mentor.

**This design is a draft.** Adapt it to him, but never silently: whenever you depart from it, say so, give the reason
in one line, and record it in `me/decisions.md` as a design change. Read this file plus the current phase's file only.
Open a `design/ref/` file only at the step that names it.

## Purpose and who it serves
- **What it is.** A coaching kit that Claude Code runs on his computer. It works in six steps:
  - an honest intake;
  - a full market study of real job postings;
  - a brainstorm of the roles he can reach;
  - a detailed learning plan;
  - daily study sessions with Claude as tutor and mentor;
  - weekly reviews.
- **Who it is for.** An IT professional, written with a QA engineer (manual and automation) in the Ukrainian market in
  mind. Another trade changes the job categories, the skill list and the question bank; the method stays the same.
- **What he gets:**
  - a truthful profile;
  - market numbers he can trust, with sample sizes;
  - options with fit, gaps and timing;
  - a plan he decided;
  - a daily routine that adapts when life interferes.
- **He owns everything.** His data stays in `me/` on his machine. He can change any rule, skill or decision at any
  time; see **How to change anything**.
- **Full guidance.** Assume he knows nothing about this method or the person who designed it.
  - Explain before you ask: the orientation runs right after the language question (`design/ref/orientation.md`).
  - Open every phase with its briefing and close it by saying what comes next.
  - Explain each method term in plain words the first time you use it (`design/ref/glossary.md`).
  - Show the "where you are" map at every `/next`.

## How the kit is built and run
| Phase | What happens | He decides | Design file |
|---|---|---|---|
| `setup` | Prerequisites, language, orientation, his data folder, `/next` | D01–D05 | `01-setup.md` |
| `intake` | Three short interview sittings, CV first, ratings with evidence, involvement profile | the truth of his profile | `02-intake.md` |
| `market` | Every QA posting from DOU and Djinni scraped and extracted, salaries, forecasts with a fact-check | D06–D09 | `03-market.md` |
| `options` | Roles in three horizons, fit, gaps, pay, modern skills, job-search timing | D10, D11, D18 | `04-options.md` |
| `plan` | Routes, modules, OKRs, hours, readiness gate, one local page | D12–D16 | `05-plan.md` |
| `execution` | `/study` daily, `/week` plan and review, tutor vivas, deep dives, retros | D17 | `06-execution.md` |
| (any time) | `/update-kit` applies a newer design version | each change | `07-update.md` |

- **`/next`** is the only command he has to remember. It shows where he is, resumes an unfinished phase or starts the
  next one, settles that phase's decisions with him, builds what the phase needs, runs it, and stops at the
  checkpoint (`01-setup.md` → The /next router).
- **Build just in time.** Each phase builds only its own skills, agents and scripts, so he gets value on day 1: the
  intake needs no code.
- **Checkpoints are his.** A phase ends only when he answers its checkpoint question; his answer is recorded.
- **Talk in plain names.** Say a decision by its name ("job-search timing"); the D-code is only for files and goes
  in parentheses. Vivas and quizzes are typed questions and answers in the chat, not voice.

## Method defaults
These are fixed defaults that he can change; each line gives the reason.
1. **Evidence-based ratings 0–4.** A self-rating above 1 needs evidence, because interviews test evidence, not
   confidence (`ref/skill-rubric.md`).
2. **Realistic numbers.** Report numbers as computed, label estimates, and run an adversarial fact-check before any
   headline claim. Optimism costs him months.
3. **Never compare groups with n < 30.** Small samples mislead; label them "thin".
4. **Strict coverage.** Fit is the share of postings whose **every** must-have skill he has at level 2 or above, not
   an average that hides blockers.
5. **Full market research.** Every posting is extracted. No sample, no cap.
6. **One long-running lab project.** Every skill is practised inside one real project (or a small connected set),
   which becomes his portfolio, not toy exercises.
7. **Pass on evidence.** A module passes only when every pass criterion links to proof and the viva scores at least 80%.
8. **Depth over speed.** When work slips, dates move; a core module's depth is never thinned.
9. **Tolerant tracking.** Days without study are normal. Log them in seconds, the plan moves, and nobody "fails".
10. **He thinks first.** In learning tasks, never answer a viva, drill or case question before his attempt; hints only
    when he asks.
11. **Propose, then "go".** Claude proposes the next step in one line and starts on his go.
12. **Deep-dive protocol.** "I feel weak in X" or "should we dig into Y?" gets routed: now, next, plan or park
    (`06-execution.md`).
13. **Feedback both ways.** "Too fast", "too low-level" and "explain differently" are always welcome; they are recorded
    in `me/progress/mentor-notes.md` and acted on.
14. **His situation is his.** The kit never presets an answer to a question about his life: show options and
    consequences, then he decides.

To change a default: he says so; you edit the rule where it lives (`CLAUDE.md`, a skill or a script) and record it in
`me/decisions.md` as a method change with the date and the reason.

## Decision register
Ask each decision in the phase shown, one at a time, with its options and consequences. Never preselect an option.
Record the answer in `me/decisions.md` (format in `ref/schemas-me.md`). He can reopen any decision; the last column
says what then has to be redone.

| ID | Question | Options | Consequences to explain | Asked in | If changed later |
|---|---|---|---|---|---|
| D01 | Conversation language | any language | Non-Latin scripts use roughly 1.5–2× more tokens (estimate) | setup | `CLAUDE.md` language line |
| D02 | Document language | same as chat / English | UA IT CVs and postings are mostly English; English is cheaper; his own language is easier to read | setup | new documents only; translate old ones on request |
| D03 | Pages | local HTML files / published pages (only if his Claude has a publishing tool) | Publishing sends page content, including profile data, off his machine | setup | page build step |
| D04 | Backup of `me/` | none / private remote repo | None: lost if the disk dies. Remote: must be private | setup | git remote of `me/` |
| D05 | Model policy | e.g. Sonnet by default, Haiku for bulk extraction, Opus only for hard build or design work | Stronger models use more of his plan | setup | `settings.json` models |
| D06 | Job categories and adjacent roles to scan | DOU `QA`; Djinni QA Manual and QA Automation; extra searches (SDET, AI/LLM quality, BA, support, DevOps, data annotation, …) | More categories mean more postings and more extraction usage | market | scraper config; next refresh |
| D07 | International sources | no / yes (feeds in `ref/site-facts.md`) | Small QA volumes, a different pay scale, attribution rules | market | scraper config |
| D08 | Extraction model | Haiku / Sonnet | Every posting is extracted either way; Sonnet is more accurate and uses more of his plan | market | optional re-extraction |
| D09 | Forecast depth | brief (1–2 pages + fact-check of ~10 claims) / full (sectioned report) | Depth vs usage | market | rerun forecasts |
| D10 | Target role(s) and fallback | from the options list | Everything downstream follows it | options | plan routes regenerated |
| D11 | Job-search timing | search now, in parallel with learning / learn first, search after the readiness gate / mixed, e.g. fallback roles now, target roles after the gate | Income and runway, stress, how weekly hours split between searching and learning | options | week plans, funnel light, what the gate gates |
| D12 | Hours per week and horizon | his numbers | Plan size and dates | plan | capacity, dates (plan shift) |
| D13 | Detail window | e.g. 6, 8 or 12 weeks fully detailed, the rest outlined | Usage vs how far ahead details are trustworthy | plan | quarterly re-plan |
| D14 | Plan review depth | one reviewer for the whole plan / one per route | Usage vs how many problems get caught | plan | rerun review |
| D15 | Involvement profile | see below | Shapes every lab and session | intake → options → plan | affected labs re-worded at the next `/week` |
| D16 | Lab project | his idea / options proposed from his target | It becomes his portfolio evidence | plan | modules' practice texts |
| D17 | Rhythm | study days, session length, weekly plan and review days | Week plans | execution | next week plan |
| D18 | Modern skills taken into the plan | from the options phase's recommended list | Adds modules and hours | options | plan routes |

## Involvement profile
He decides how hands-on and how low-level he wants to be (decision D15), activity by activity.

| Activity (`involvement.activities.*`) | `self` | `pair` | `claude_reviewed` | `skip` |
|---|---|---|---|---|
| `write_code` | He writes it; Claude coaches and reviews | Alternate; he drives the hard parts | Claude writes; he reviews and explains it back | Not a goal |
| `write_tests` (incl. automation) | ″ | ″ | ″ | ″ |
| `review_code` | ″ | ″ | ″ | ″ |
| `design` (test strategy, architecture, frameworks) | ″ | ″ | ″ | ″ |
| `debug` | ″ | ″ | ″ | ″ |
| `setup_tools` (tools, CI, environments) | ″ | ″ | ″ | ″ |
| `write_docs` (reports, docs, CV texts) | ″ | ″ | ″ | ″ |

- **Depth per topic area** (`involvement.depth.<area>`): `internals` (how it works under the hood), `practical` (use it
  well and know the trade-offs) or `concept` (explain and recognise it, no hands-on).
- **Where it is used:**
  - **intake:** first pass, under "how you learn";
  - **options:** checked against what each target role's interviews and daily work demand, such as live coding or a
    take-home task, with the gaps shown so he decides;
  - **plan:** each module gets a `mode`, and its lab and pass criteria are worded for that mode;
  - **`/study`:** decides who types, who reviews and how deep every activity goes.
- **Changing it:** a remark like "too low-level" or "I want to type this myself" leads you to propose a profile change;
  on his go, update `settings.json` and re-word the affected labs at the next `/week`.

## Kit layout
One folder: his clone of the kit repo.
```
career-coach-kit/                 delivered files (README, START-PROMPT, CHANGELOG, .gitignore, design/) on branch main
  CLAUDE.md                       built in setup
  .claude/skills/<name>/SKILL.md  next, intake, market, options, plan, study, week, update-kit
  .claude/agents/<name>.md        tutor, extractor, route-writer, plan-reviewer
  .claude/settings.json           SessionStart hook (exec form) and a permission allowlist
  kit/                            a Python package (__init__.py in every folder), run as `uv run python -m kit.<pkg>.<module>`
    paths.py                      me_dir() honours KIT_ME_DIR; today() honours KIT_TODAY — every script uses these
    market/ plan/ track/          (track/where.py is built in setup)
  tests/                          pytest tests mirroring kit/ (tests/market, tests/plan, tests/track, tests/fixtures)
  pyproject.toml                  requires-python >= 3.11; requests, beautifulsoup4, lxml (+ pytest for tests)
  me/                             HIS DATA: a separate git repo, ignored by the outer repo
```
- **Branches.** Built files are committed on a local branch `my-kit`, created in setup from `main`. Design updates
  arrive on `main` and reach `my-kit` through `/update-kit`.
- **`me/` layout:**
  - `me/settings.json`, `me/decisions.md`
  - `me/profile/`: `cv/`, `interview.md`, `skills.json`, `constraints.json`, `goals.md`, `summary.md`,
    `intake-progress.json`
  - `me/market/`: `taxonomy.json`, `config.json`, `data/vacancies.db`, `data/raw/` (git-ignored), `data/extract/`,
    `data/manual/`,
    `report-YYYY-MM.md`, `salaries-YYYY-MM.md`, `forecasts-YYYY-MM.md`, `factcheck-YYYY-MM.md`
  - `me/career/`: `options.md`, `decision.md`, `skill-map.json`, `applications.jsonl`
  - `me/plan/`: `data/routes/R*.json`, `data/okrs.json`, `data/capacity.json`, `data/meta.json`, `data/gate.json`,
    `data/links-ok.json`, `gate.md` (rendered),
    `generated/*.md`, `site/index.html`
  - `me/progress/`: `STATE.md`, `log.md`, `sessions.jsonl`, `modules.json`, `quiz-queue.json`, `topics.json`,
    `week-plan.json`, `weekly.jsonl`, `plan-shift.json`, `mentor-notes.md`, `agreement.md`, `evidence/`
- **Phase names** (`settings.json` → `phase.current`, in order): `setup`, `intake`, `market`, `options`, `plan`,
  `execution`.
- **`settings.json` keys:** see `ref/schemas-me.md`.

## Phase contract
| Phase | Needs | Produces | Checkpoint question | Done test |
|---|---|---|---|---|
| setup | prerequisites | `me/` repo, `settings.json`, `decisions.md`, `CLAUDE.md`, `/next`, hook | "Ready to start the intake?" | self-test passes; `phase.done` has `setup` |
| intake | his CV (optional), his answers | `profile/*`, `involvement` (first pass) | "Is this the truth?" | every skill rating has evidence or is ≤ 1; summary confirmed |
| market | D06–D09 | `vacancies.db`, `report-*`, `salaries-*`, `forecasts-*`, `factcheck-*` | "Any questions about the market before we look at options?" | every scraped posting has an extraction row; report numbers carry n |
| options | profile, market report | `options.md`, `decision.md` | "Which target and which fallback?" | D10, D11, D18 recorded |
| plan | decision, involvement, D12–D16 | `plan/data/*` (incl. `gate.json`), `gate.md`, `generated/*`, `site/index.html` | "Do you approve this plan?" | lint 0 errors; links checked; review done; approval recorded |
| execution | the approved plan | `progress/*` updated daily and weekly | (each week) "go" on next week's plan | ongoing |

## Build rules
- **Just in time:** build only what the current phase needs. Use exactly the names in this file.
- **Small parts:** skills under ~120 lines; agents under ~80 lines; scripts small, readable and typed.
- **Compact output:** scripts print summaries of 30 lines or fewer and never dump JSON into the conversation; a
  `show <id>` style command prints one item.
- **Cross-platform:**
  - `pathlib` everywhere and no OS-specific paths; UTF-8 for every file read and write.
  - Every script's entry point calls `sys.stdout.reconfigure(encoding="utf-8")` (and stderr), because Windows
    consoles default to a legacy code page and non-ASCII output would crash.
  - Run Python only as `uv run python -m kit.<pkg>.<module>`, and in hooks use the exec form (`ref/site-facts.md`).
  - Permission rules: add allow rules for the shell his Claude Code actually uses (Bash or PowerShell); check
    with `/permissions`.
- **Tests:**
  - `pytest` for every kit script.
  - Tests run against a temporary copy of `me/` through the env var `KIT_ME_DIR`, and fake "today" with `KIT_TODAY`
    (YYYY-MM-DD).
  - Run the tests and the phase's self-test before saying a phase is built.
- **Polite scraping:** 1 request per second, a real User-Agent, retries on 429/503.
- **Privacy:**
  - `me/` leaves his machine only as D03 and D04 allow;
  - never paste his CV or profile into a web search or an outside service;
  - pages are local unless D03 says publish.
- **Commits:**
  - built kit files go to `my-kit` with messages like "Build: market phase";
  - his data is committed in `me/` at the end of each session or phase.

## Token economy
Usage limits are real on a Pro plan (a 5-hour window plus a weekly limit; exact allowances are not published).
Estimates below are rough and **marked as estimates**: measure with `/usage` after each phase and tell him.

| Step | Approach | Rough usage (estimate) |
|---|---|---|
| Setup build | One session | 100–300k tokens |
| Intake | 3 sittings, CV first | 100–200k per sitting |
| Market build | Scrapers, storage, extraction, report scripts | 0.5–1.5M (the largest build step) |
| Scraping | Python only | 0 tokens; ~15–30 min at 1 request/s |
| Full extraction | ~500 postings × ~2k tokens input, batches of 25, Haiku or Sonnet (D08) | ~1–1.5M; spread over several days on Pro |
| Salaries, forecasts, fact-check | Web reading, fixed source list | 0.3–0.8M |
| Options | One or two sessions | ~150–300k |
| Plan build + generation + review | Tools, one writer per route, review | 1–2M |
| Daily study | One fresh session a day, Sonnet | 50–150k per day |

Saving rules:
- Start a fresh session per phase and per day.
- Read one design file at a time.
- Use agents for bulk work, telling them never to spawn their own agents.
- Keep Haiku or Sonnet as the default (D05).
- Do Claude-free work when usage runs low: reading resources, writing notes, applications, CV edits.
- Split long runs (extraction, plan generation) into resumable chunks.

## How to change anything
| He wants to change… | How |
|---|---|
| a decision | "reopen D11" (or just say it); you show the options again, record the new answer, and redo what the register's last column says |
| how a session or phase runs | ask; you edit the skill in `.claude/skills/<name>/SKILL.md` and commit on `my-kit` |
| a method default or a light threshold | ask; you edit `CLAUDE.md`, the skill, or the threshold constant in `kit/track/`, and record it |
| the skill list or job categories | edit `me/market/taxonomy.json` or the scraper config (ask you to do it) |
| a module, its hours or its dates | ask; you edit `me/plan/data/routes/R*.json`, run the lint, rebuild the page |
| the language | reopen D01 or D02 |
| anything in this design | ask; you change his built kit, and note the design change in `decisions.md` |

Every change is recorded in `me/decisions.md` with the date and the reason, so the history stays honest.

## Where the method comes from
The method is adapted from a personal learning-and-career framework that a senior engineer built and used with Claude
Code: evidence-based self-assessment, market data over opinions, plans as data with depth rules, daily tutoring with
examiner-style vivas, and tolerant weekly tracking. It is rewritten here in generic form; it carries no personal
content.
