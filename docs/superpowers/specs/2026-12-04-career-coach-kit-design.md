# Career Coach Kit — authoring spec

Date: 2026-12-04 · Status: draft for owner approval
This spec describes **what we deliver** (a design + prompts in a GitHub repo) and what each delivered file must contain.
We write no kit code: the friend's own Claude Code builds the kit on his machine from the delivered design.

## 1. Intent
A friend of the owner — a QA engineer (manual + automation) in the Ukrainian market — gets a reusable version of the
owner's learning-and-career framework: honest intake → market research → options → detailed learning plan → daily
tutoring and weekly tracking, all run by Claude Code on his machine with his own Claude account.
Why this shape: he must own and be able to change everything; his data must stay on his machine; the owner wants to
improve the design later and let him pull the improvements.

## 2. Goals, non-goals, anti-goals
**Goals**
- G1. Five capabilities: intake, market research (DOU + Djinni + salary surveys + forecasts with fact-check), options
  brainstorm, detailed plan (routes → modules, OKRs, hours, gate, visual page), execution (daily study, weekly review,
  tolerant tracking, deep-dive protocol).
- G2. Every situational choice is **his**, asked by his Claude with options and consequences, recorded and reopenable.
- G3. He can change anything at any time; the README and the built kit tell him how.
- G4. Affordable on a Claude Pro plan: work is staged, phases are built just in time, cheap models where quality allows.
- G5. Updatable: the owner pushes design changes; his Claude applies them to his built kit with his approval.
- G6. Works on Windows and macOS.

**Non-goals**: shipping code; a Claude Code plugin; hosting or a server; international sources beyond a few
terms-safe public feeds (optional, his choice; no LinkedIn/Indeed scraping); a recreation of the owner's personal plan.

**Anti-goals** (failure even if it "works")
- Optimistic numbers, or claims that don't survive a fact-check.
- The design deciding his situation for him (e.g. when the job search starts, who writes code).
- Any personal content of the owner leaking into the repo.
- Tooling so heavy that the build eats his weekly usage before the intake even starts.
- Depth silently thinned to keep a date.

## 3. Constraints
- **Privacy (hard):** nothing from the owner's CV, profile/, cv/, progress/ logs, income, employer or client names. The
  reference framework (the owner's private local repo) is read for **method only**; every
  example is synthetic and written fresh. A sanitized excerpt of the owner's plan needs the owner's explicit approval.
- His data (CV, ratings, pay, constraints, progress) stays in his `me/` folder; pages are local by default.
- Delivered files are in English; his conversation and document languages are his setup choices.
- Builder is his Claude (assume Sonnet-class, Pro plan): instructions must be explicit, sequenced and testable.
- Site facts (DOU, Djinni) are verified live at writing time and dated; they will drift, so scrapers must fail loudly.
- Requires a Claude Pro plan or higher (no Claude Code on the free plan), Git, and `uv` (installs Python itself).

## 4. Approaches considered
Delivery: a paste-in prompt alone (no persistent tooling, regenerated each run → inconsistent, token-heavy); a
template repo with code (the owner would implement — rejected: design + prompts only); a plugin (namespaced commands,
his edits overwritten on update, cannot ship CLAUDE.md or settings, data dir deleted on uninstall — rejected).
Chosen: **a GitHub repo with design + prompts**, in shape **A**:

| | A. One start prompt, phase-split design, built per phase (**chosen**) | B. One DESIGN.md, build all at setup | C. One self-contained prompt per phase |
|---|---|---|---|
| Value on day 1 | Yes (intake needs no code) | After days of building | Yes |
| Token profile | Spread over weeks | Heavy upfront | Spread |
| Tooling fits his choices | Yes, built after he decides | Often reworked | Yes |
| His effort | Paste once, then `/next` | Paste once | Must know which prompt next |
| Updates | One file per phase | One big file | Many duplicated rules |

## 5. Decisions made by the owner
1. Deliverable = design + prompts; implementation happens on his machine, his Claude treating the design as a draft.
2. His situation and goals are asked by his Claude; the design gives options and consequences, never the answer
   (including job-search timing vs learning).
3. Language: he chooses at setup (conversation; documents same or English).
4. Distribution: GitHub repo (private or public chosen at publish time); updates by `git pull` + update protocol.
5. Shape A.
6. **One release**: v0.1.0 ships all files (README, START-PROMPT, CHANGELOG, design/00–07, design/ref/) together,
   after a builder check of the whole set.
7. **Privacy block-list**: built only from the names (owner, employers, clients) in the owner's CV notes, plus the
   names the owner gave; stored outside the repo (`../career-coach-kit-denylist.txt`), never committed.
8. **Market research is full and detailed**: every posting is extracted and analysed — no sampling, no cap.
9. **Full guidance**: he knows nothing about the owner's method or skills. The kit explains itself before asking
   anything: what it is, what he will get, what is expected of him (time, honesty, decisions, practice), how each
   phase works and how daily and weekly work runs later. Every phase opens with a briefing and ends by saying what
   comes next; a plain-language glossary covers every method term; `/next` always shows where he is.

## 6. The deliverable
```
career-coach-kit/                 (GitHub; he clones it and works inside it)
  README.md                       ≤ 120 lines
  START-PROMPT.md                 ≤ 60 lines
  CHANGELOG.md                    design versions (semver); v0.1.0 at first release
  .gitignore                      me/, kit data dirs, .venv
  design/
    00-overview.md                ≈ 300 lines
    01-setup.md … 07-update.md    ≈ 300 lines each (soft cap)
    ref/                          reference material read only by the build step that needs it:
                                  question bank, rubric, QA taxonomy + aliases, archetypes, AI-for-QA catalogue,
                                  schemas, site facts, extraction contract, report outlines, example module
  docs/superpowers/specs/         this authoring spec (not read by his Claude; contains nothing personal)
```
Each `/next` reads `00` + one phase file, and opens a `ref/` file only at the step that uses it. Depth goes into
`ref/`, never cut to meet a cap.

### README.md (for him)
What the kit does in 6 lines; prerequisites with install commands for Windows and macOS (Claude Code native
installer, Git, uv; Pro plan or higher); clone; `claude` in the folder; paste `START-PROMPT.md`; what happens next
(phases, checkpoints, rough time per phase); **how to change anything** (ask Claude to change a rule/skill/script;
`me/decisions.md` to reopen a choice; where each thing lives); how updates work; privacy (what stays local, what a
publish would send); what to do when usage runs low.

### START-PROMPT.md (pasted once)
Tells his Claude: you are building and then running this kit with him; right after the language question, run the
**orientation** (`design/ref/orientation.md`) and answer his questions before any setup decision; read README, `design/00-overview.md` and
`design/01-setup.md` only; the design is a **draft** — adapt it with him, never silently; ask his decisions one at a time
in his chosen language (the very first question is the language); record decisions; build only what setup needs plus
the `/next` router; verify (self-test) before claiming done; record `design_version` in `me/settings.json`; end by
telling him what `/next` will do.

### design/00-overview.md
- Purpose, the user it serves, the phase flow and checkpoints.
- **Method defaults** (fixed but changeable, each with a one-line why): evidence-based ratings 0–4; realistic numbers
  with an adversarial fact-check; never report n < 30 comparisons; strict coverage over lenient averages; one
  long-running real project for labs; a module passes only with proof for every criterion + viva ≥ 80%; depth over speed
  (dates move, depth doesn't); tolerant tracking (skipped days move the plan, no blame); he thinks first (no answers
  before his attempt); propose → "go"; deep-dive protocol (now / next / plan / park); feedback both ways (mentor notes).
- **Decision register** — his decisions, each with options, consequences and the phase where it is asked:
  conversation/document language; pages local vs published; backup of `me/` (none / private remote); model policy by
  plan tier; target categories and adjacent roles to scan; international sources (yes/no); extraction model (Haiku/Sonnet;
  every posting is extracted either way); forecast depth (brief/full); target role(s) + fallback; **job-search timing** (parallel from now / after a
  gate / mixed); hours per week and horizon; detail window (how many weeks fully detailed); plan review depth (one
  reviewer / per-route); **involvement profile** (below); the lab project; daily/weekly rhythm.
- **Involvement profile** (his decision, owner requirement 2026-12-04): how hands-on and how low-level he wants to be.
  - *Per activity* — writing code, writing tests/automation, reviewing code, designing (test strategy, architecture,
    frameworks), debugging, setting up tools/CI/environments, writing docs/reports — he picks a mode: **he does it**
    (Claude coaches and reviews) · **pair** (alternate, he drives the hard parts) · **Claude does it, he reviews and
    explains it back** · **skip** (not a goal).
  - *Depth per topic area* — **internals** (how it works under the hood) · **practical** (use it well, know the
    trade-offs) · **concept** (explain it, recognise it, no hands-on).
  - First asked in the intake ("how you like to learn"), sharpened in options (what the target role's interviews and
    job demand — e.g. live coding, take-home tasks — with consequences shown), fixed per route in the plan (each
    module's lab and pass criteria are phrased for his mode), applied in every `/study` activity, and reopenable any
    time (`me/settings.json` → `involvement`); a change re-phrases the affected modules' labs at the next `/week`.
- **Kit architecture to build** (one folder): `CLAUDE.md`; `.claude/skills/` (`next`, `intake`, `market`, `options`,
  `plan`, `study`, `week`, `update-kit`); `.claude/agents/` (`tutor`, `extractor`, `route-writer`, `plan-reviewer`);
  `.claude/settings.json` (SessionStart hook in exec form, permission allowlist); `kit/` Python run with `uv`;
  `me/` = his data, a **separate nested git repo** (ignored by the outer repo) so design pulls never touch his data.
  His built kit files are committed on a local branch of the outer repo.
- **Phase contract**: each phase lists inputs (files), outputs (files with formats), checkpoint question, and "done"
  test. `me/` layout: `settings.json`, `decisions.md`, `profile/`, `market/`, `career/`, `plan/`, `progress/`.
- **Build rules**: just in time; cross-platform (pathlib, exec-form hooks, `uv run`); scripts print compact summaries
  (never dump JSON into context); tests with env overrides for paths and "today"; polite scraping; self-test per phase.
- **Token economy**: per-phase estimates (marked as estimates); fresh session per phase/day; read one design file;
  Haiku for extraction, Sonnet default, Opus only when he chooses; `/usage` check after each phase; staged runs.
- How he changes anything; how `/next` works; where the method came from (generic credit, no names).

### design/01-setup.md
Prerequisite checks (versions, Pro plan reminder); language question first; settings file schema; `me/` repo init
(+ optional private remote); pages policy; model policy; CLAUDE.md content (role: builder, then coach/tutor/mentor;
rules; pointers); the `/next` router (reads `settings.json` phase state → reads the next design file → settles that
phase's decisions → builds → runs → checkpoint → marks phase done); SessionStart hook (prints phase + today's state,
≤ 15 lines); self-test; done test.

### design/02-intake.md
Three sittings (≈ 30 min each), resumable; CV first (he drops CV files into `me/profile/cv/`; Claude pre-fills and asks
only what the CV can't answer). Question bank grouped: identity and history; skills and knowledge (QA manual,
automation, programming, tools, domains, soft skills, English); what he can and can't do; pay history and expectations;
constraints (hours, budget, runway, health, location, language, any constraint he chooses to share, e.g. relocation or
mobilization-deferment needs); goals and 3–5-year view; what he thinks he missed; how he learns, incl. a first **involvement profile** (per
activity: he does it / pair / Claude does it and he reviews / skip; depth per area: internals / practical / concept).
One question at a time;
honesty prompts; evidence prompts for every rating ("when did you last…, what was the result"). The 0–4 rubric with
level descriptors and what counts as evidence. A starter QA skill list (editable). Outputs: `interview.md`,
`skills.json` (schema), `constraints.json`, `goals.md`, `summary.md`, `involvement` in `settings.json`. Checkpoint: "Is this the truth?" — he corrects.

### design/03-market.md
Sources: DOU (QA category; load-more XHR with CSRF; detail pages), Djinni (`primary_keyword` "QA" = QA Manual,
"QA Automation"; `all_keywords` searches for adjacent roles; JSON-LD details; stop paging when the page title changes;
`estimatedSalary` is Djinni's tier band, not pay), DOU and Djinni salary statistics pages. Facts dated and verified
at writing time. Storage: SQLite schema. Two-tier analysis: (1) free keyword pass over all postings with an editable
QA taxonomy (canonical skills + aliases; "mentioned" not "required"); (2) **full** LLM extraction of **every** posting
(owner decision: no sample, no cap) by an `extractor` agent in batches of 25 (model by his plan tier — Haiku or Sonnet;
a Sonnet re-extraction of a random 5% reports field agreement) with a JSON contract (archetype, seniority, must/nice skills, years, English, remote, salary if stated, responsibilities,
AI-related practice, hands-on coding); agreement check between tiers. QA archetypes (manual, automation, SDET,
performance, security testing, mobile, lead/manager, AI/LLM quality & evaluation, adjacent: BA, support, DevOps, data
annotation/"AI trainer"). A **full, detailed** report, at the reference depth: volumes by source/category and change since the last
run; archetypes; seniority and years; must vs nice skills overall and per archetype × seniority; co-occurrence;
English, remote, company type, domain; salaries from postings (with n) beside survey medians; responsibilities
patterns; hands-on coding; sample postings per segment; adjacent roles with thin-evidence flags; an **AI-era lens**, below). Forecasts: a fixed source list + a 1–2 page "what this means for
QA in Ukraine", with a section on how AI changes QA work and hiring; fact-check pass on ~10 headline claims with verdicts.
**International (optional, his choice)**: only terms-safe public feeds, verified at writing time (e.g. HN "Who is
hiring" via the Algolia API, remote boards with public JSON/RSS), filtered to QA/AI-quality titles; expected volume is
small and said so; never LinkedIn/Indeed scraping.
**AI-era lens** (owner requirement 2026-12-04): the taxonomy has an AI-for-QA skill group seeded from a candidate
catalogue — agentic development for QA (coding agents writing and maintaining tests, reviewing AI-generated tests and
code, spec-driven testing), AI-assisted test design and exploratory testing, MCP-based tooling (e.g. browser automation
through agents), testing LLM/AI features (eval datasets, LLM-as-judge, non-determinism, prompt-injection and red-team
testing, guardrails), quality gates for AI-generated code, LLM observability, prompt engineering basics, data quality
for AI. The catalogue is a hypothesis, never a recommendation by itself: the extraction contract scores each posting's
AI practice (0 none · 1 expects AI tools · 2 sets up AI-assisted/agentic testing for a team · 3 the role is about AI
quality), and the report gives each catalogue skill its share of postings, n, by segment, plus forecast support. Breakage detection (0 results → stop and report). Done test.

### design/04-options.md
Positions in three horizons (now / 3–6 months / 12+ months): fit by strict coverage of must-skills from the market
data, gaps with hours to close, salary band with n and source, demand trend, risk. Simulation: coverage as gaps close.
Includes the job-search timing decision with its consequences, framed by his runway and goals, and a check of his
involvement profile against what each target role's interviews and daily work demand (gaps shown, he decides).
**Recommended modern skills** (only after the market phase): AI-era and other skills ranked by market evidence (share,
n, segment), forecast support and fit with his target, each labelled *evidence: strong / thin / forecast-only* with
hours to reach a useful level; he picks which enter the plan. Output:
`career/options.md`, `career/decision.md`. Checkpoint: he picks target(s) and fallback.

### design/05-plan.md
Route/module schema (generalized from the reference: levels, sub-skills, modules with concepts, scoped resources,
lab in the one project, pass criteria, measurable achievement, viva questions, unlocks, OKR link, core/stretch,
`mode` per module from his involvement profile — the lab and pass criteria are phrased for that mode); the AI-era
skills he picked are practised inside the same lab project (e.g. using a coding agent on his own test suite, adding an
eval suite to an LLM feature), not as a separate academic track — and his daily use of Claude Code in this kit counts
as evidence only where a module's criteria say so;
OKRs with numeric KRs; capacity (hours/week by route by month); readiness gate (criteria as evidence, re-check rule,
what it gates is his decision); rolling detail window. Generation: one `route-writer` per route (Sonnet), resource
URLs verified by a link checker (incl. soft-404), lint for depth/hours/refs, one `plan-reviewer` (or per-route, his
choice) adversarial pass. Generated docs + one local HTML page (views: overview, calendar, OKRs, per route). A
synthetic QA example module written fresh. Checkpoint: "plan approved".

### design/06-execution.md
Tracker files and commands (sessions, log, module stages learn → do → own → pass, criteria ticks, quiz queue with
spaced repetition, topics, week plan, skip/shift); `/study` daily protocol (status, plan today, warm-up quiz, propose →
go, activity protocols per mode — each activity follows his involvement profile: who types, who reviews, how deep —
log, end; "too low-level / not hands-on enough" feedback updates the profile on his go); `/week plan|review` (six lights incl. a job-search funnel light if he
searches; hours vs budget; shift; two-red-weeks rule; page rebuilt); `tutor` agent (viva, 0–2 grading, never reveals
answers first); deep-dive protocol; monthly retro; quarterly re-plan + market refresh; mentor notes; dashboard.

### design/07-update.md
`/update-kit`: `git fetch`; show CHANGELOG entries since `design_version`; for each change, propose the edit to his
built kit; apply on "go"; never touch `me/`; respect his local changes (show conflicts, he decides); bump
`design_version`.

## 7. What the reference framework contributes (method only)
Generic, rewritten: working agreement (modes, rules, rhythm); readiness-gate mechanics; route/module schema and lint
rules; the six lights; skip/shift tolerance; module stages; deep-dive protocol; tutor viva protocol; extraction contract
shape; DOU/Djinni site facts and data gotchas; generation process (writer + adversarial reviewer + lint + link check).
Never carried: profile/, cv/, progress/ content, roadmap and report content, design cases, names of people,
employers or clients, the owner's target role or thesis.

## 8. Verification (no implementation to test)
1. **Builder check** of the delivered design (whole set, before the one release): fresh Sonnet reviewers read
   START-PROMPT + 00 + each phase file (+ its ref files) as his Claude would and list what they could not build without
   guessing; gaps get fixed.
2. **Privacy check** before every commit: a local git pre-commit hook (not committed) greps staged files,
   case-insensitively, for every term in `../career-coach-kit-denylist.txt` and blocks the commit on a hit; the same
   check runs over the whole tree before the release push.
3. **Live facts**: DOU/Djinni endpoints and salary pages re-checked on the writing date.
4. **Optional spike** (owner decides later): a throwaway build of one phase (market) in a scratch folder to measure
   buildability and token cost.

## 9. Left to the builder (us, writing the files)
Exact wording; question bank and taxonomy contents; rubric descriptors; the synthetic example module; per-phase token
estimates (marked as estimates); report outlines.

## 10. Calls made after the builder check (owner may override)
- Soft line caps; depth lives in `design/ref/` files opened only by the step that needs them.
- This spec ships in the repo but is written to be safe if the repo goes public: no local paths, the friend unnamed,
  no situation details beyond his trade and market.
- International sources in v1: a short, terms-safe option in 03 (public feeds only), his yes/no.
