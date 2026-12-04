# Career Coach Kit — Design Files Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Write the v0.1.0 kit deliverable — README, START-PROMPT, CHANGELOG, `design/00–07`, `design/ref/*` — from
which the friend's own Claude Code builds and runs the career coach kit on his machine.

**Architecture:** Documentation only, no kit code. `00-overview.md` is the hub: method defaults, decision register,
kit layout, shared names. Each phase file (`01`–`07`) gives inputs, decisions, what to build, how to run it, the
checkpoint and a done test. Depth that would bloat a phase file goes into `design/ref/`, opened only by the step
that needs it.

**Tech Stack:** Markdown and JSON examples. The kit his Claude will build: Claude Code skills, agents and a hook;
Python ≥ 3.11 run with `uv`; SQLite; one self-contained HTML page per view.

**Spec:** `docs/superpowers/specs/2026-12-04-career-coach-kit-design.md`. Read it before any task. The method source
(read-only, method only) is the owner's reference framework; never copy its personal content.

## Global Constraints
- English in every delivered file. His conversation language is decision D01 and is never assumed.
- No kit code in delivered files. Allowed: JSON or Markdown schema examples, one-line shell commands, and SQL table
  definitions as schema.
- Soft cap of about 300 lines per `design/0*.md` file. Depth moves to `design/ref/`; it is never cut to meet a cap.
- Privacy: nothing from the owner's CV, profile, progress logs, income, employers or clients. Every example is
  synthetic. The local pre-commit hook (Task 0) blocks the block-list terms.
- Situational choices are his. Each one appears in the decision register with options and consequences, never with
  a preset answer. Method defaults are stated as defaults he can change.
- Market research is full: every posting is extracted. No sample, no cap.
- Facts about sites, Claude Code and `uv` are dated "verified 2026-12-DD" and come from a live check in Task 1.
- Realistic numbers. Every estimate is labelled as an estimate.
- Full guidance: assume he knows nothing about the method or the owner's skills. The orientation runs before any
  decision; every phase file `01`–`07` starts with `## Phase briefing`; method terms are explained in plain words
  on first use and in `ref/glossary.md`; `/next` always shows where he is.
- Windows and macOS: commands are given for both wherever they differ.

## Shared names (every task uses exactly these)
- **Phases** (`settings.json → phase.current`, in order): `setup`, `intake`, `market`, `options`, `plan`, `execution`.
- **Skills** (`.claude/skills/<name>/SKILL.md`): `next`, `intake`, `market`, `options`, `plan`, `study`, `week`, `update-kit`.
- **Agents** (`.claude/agents/<name>.md`): `tutor`, `extractor`, `route-writer`, `plan-reviewer`.
- **Kit code** (built by his Claude): `kit/market/`, `kit/plan/`, `kit/track/`, `pyproject.toml`.
- **His data** (`me/`, a separate nested git repo that the outer `.gitignore` excludes):
  - `me/settings.json`, `me/decisions.md`
  - `me/profile/`: `cv/`, `interview.md`, `skills.json`, `constraints.json`, `goals.md`, `summary.md`, `intake-progress.json`
  - `me/market/`: `taxonomy.json`, `data/vacancies.db`, `data/raw/` (ignored), `data/extract/`,
    `report-YYYY-MM.md`, `salaries-YYYY-MM.md`, `forecasts-YYYY-MM.md`, `factcheck-YYYY-MM.md`
  - `me/career/`: `options.md`, `decision.md`, `applications.jsonl`
  - `me/plan/`: `data/routes/R*.json`, `data/okrs.json`, `data/capacity.json`, `data/meta.json`, `gate.md`,
    `generated/*.md`, `site/index.html`
  - `me/progress/`: `STATE.md`, `log.md`, `sessions.jsonl`, `modules.json`, `quiz-queue.json`, `topics.json`,
    `week-plan.json`, `weekly.jsonl`, `plan-shift.json`, `mentor-notes.md`, `evidence/`
- **settings.json keys**: `design_version`, `language.chat`, `language.docs`, `pages` (`local`|`publish`),
  `backup` (`none`|`remote`), `models.default`, `models.extraction`, `models.heavy`, `phase.current`,
  `phase.done[]`, `hours_per_week`, `involvement.activities.<activity>` (one of `self`|`pair`|`claude_reviewed`|`skip`),
  `involvement.depth.<area>` (one of `internals`|`practical`|`concept`).
  Activities: `write_code`, `write_tests`, `review_code`, `design`, `debug`, `setup_tools`, `write_docs`.
- **Decision register IDs** (each entry: id · question · options · consequences · phase asked · artifacts affected
  if changed later):
  - D01 chat language · D02 docs language · D03 pages local/publish · D04 `me/` backup · D05 model policy
  - D06 target categories and adjacent roles to scan · D07 international sources · D08 extraction model
  - D09 forecast depth · D10 target role(s) and fallback · D11 job-search timing · D12 hours per week and horizon
  - D13 detail window · D14 plan review depth · D15 involvement profile · D16 lab project · D17 rhythm
  - D18 modern skills taken into the plan
- **Pinned method values**:
  - Rating scale 0–4: 0 none · 1 aware · 2 working (with help) · 3 strong (independent, interview-defensible) ·
    4 expert (sets standards). A rating above 1 needs evidence.
  - Viva: 3–5 questions, each graded 0–2; pass at 80% or more.
  - Quiz intervals 1, 3, 10, 30, 90 days; a fail goes back to 1 day.
  - Module stages: learn → do → own → pass.
  - Deep-dive outcomes: now (≤ 30 min, only if it unblocks today) · next · plan · park.
  - Skip reasons: time, tokens, health, rest, other.
  - Lights:
    - hours: green ≥ 75%, amber ≥ 50% of his weekly target (declared skips shrink the target)
    - milestone pace: green ≥ 85%, amber ≥ 60%
    - modules overdue: green 0, amber ≤ 2
    - quiz backlog: green ≤ 5, amber ≤ 15
    - evidence this month: green ≥ 2, amber 1
    - sessions closed: green 100%, amber ≥ 80%
    - optional funnel light: applications ≥ 100% of his weekly target green, ≥ 50% amber
  - Two red weeks → defer stretch modules first, then move the gate by 4 weeks. Two green weeks → pull the next core
    module forward. Never thin a core module.
  - Lint:
    - errors: concepts < 6; no resources; acceptance outside 3–6; an achievement without a number; self-check
      outside 3–5; planned hours in a month > budget × 4.3
    - warnings: concepts < 8; a resource without a scope note; < 60% of the budget used
  - Market rules: never compare salaries with n < 30; report strict coverage; batches of 25; truncate descriptions at
    7,000 characters; 1 request per second with retries on 429/503; zero results → stop and report.
  - Extraction AI-practice score 0–3: 0 none · 1 expects AI tools · 2 sets up AI-assisted or agentic testing for a
    team · 3 the role is about AI quality.

## Review Focus
1. **Usage limit hit mid-phase.** Phases resume from `phase.current` and per-phase progress files. Pinned in Task 3
   (`/next` resume) and Task 5 (extraction resumes by batch).
2. **A site changes its layout.** A scraper returns 0 or malformed results → stop with a clear message and offer a
   manual fallback. Pinned in Task 5 (`ref/site-facts.md` + `03` breakage section).
3. **He changes a decision later** (for example D15 or D10). The register lists the affected artifacts and the
   regeneration step. Pinned in Task 2 (register column) and Task 8 (`/week` re-phrases labs).
4. **Windows without Git Bash, or `python` not on PATH.** Setup uses `uv` only and checks each prerequisite with the
   exact fix. Pinned in Task 3.
5. **Update conflicts with his local edits.** `/update-kit` shows the conflict and he decides; `me/` is never
   touched. Pinned in Task 9.

---

### Task 0: Repo, ignore rules, privacy hook

**Files:**
- Create: `.gitignore`
- Create (local, not committed): `.git/hooks/pre-commit`

**Interfaces:**
- Consumes: `../career-coach-kit-denylist.txt` (42 terms, one per line).
- Produces: a hook that blocks any commit whose staged text contains a term (case-insensitive). The message names
  the file and line but never prints the term.

- [ ] **Step 1:** `git init -b main`. `.gitignore`: `me/`, `.venv/`, `__pycache__/`, `*.db`, `data/raw/`,
  `.claude/settings.local.json`.
- [ ] **Step 2:** Write the hook: a POSIX sh script that runs `python` with an inline script, reads the block-list
  from `../career-coach-kit-denylist.txt` relative to the repo root, scans `git diff --cached --name-only` files,
  and exits 1 on a hit.
- [ ] **Step 3: Test that the hook blocks.** Write the block-list's line 1 into `tmp-probe.md` with a script (never
  echo it), `git add tmp-probe.md`, `git commit -m probe`. Expected: commit rejected and the message shows
  `tmp-probe.md:1`. Then `git rm --cached tmp-probe.md` and delete the file.
- [ ] **Step 4:** Commit `.gitignore`, the spec and this plan: `git commit -m "Add authoring spec and plan"`.
  Expected: the hook passes.

### Task 1: Live fact check → `design/ref/site-facts.md`

**Files:** Create `design/ref/site-facts.md`.

**Interfaces:** Produces the dated facts that Tasks 3, 5 and 10 cite: site endpoints and behaviours, salary pages,
international feeds, Claude Code facts, and `uv` install commands.

- [ ] **Step 1: Verify the job sites** with polite single requests (1 request/s, a real User-Agent) and record what
  was observed:
  - **DOU:** the `QA` category list URL; the `xhr-load/` POST with `csrfmiddlewaretoken` and `count`; the
    `last` flag; detail selectors (description, date, place); open count on the check date.
  - **Djinni:** `primary_keyword=QA` (page title "QA Manual"); `primary_keyword=QA Automation`;
    `all_keywords=<term>` for adjacent searches; about 15 items per page; past the last page the filter is dropped,
    so stop when the page `<title>` changes; JSON-LD `JobPosting` fields; `estimatedSalary` is Djinni's tier band,
    not pay; only listing text like `$5000-7000` is real.
- [ ] **Step 2: Verify the salary sources.** What `jobs.dou.ua/salaries/` and `djinni.co/salaries/` expose for QA
  positions (filters, periods, medians, n), and how to read them (WebFetch or a manual export).
- [ ] **Step 3: Verify the international feeds** (D07):
  - the HN "Who is hiring" Algolia API query;
  - remote boards with public JSON or RSS, checking each one's terms;
  - LinkedIn and Indeed listed as never scraped.
- [ ] **Step 4: Verify Claude Code and `uv` facts** through Context7 and the docs:
  - Claude Code:
    - project skills path and frontmatter (`description`, `argument-hint`, `model`, `allowed-tools`,
      `disable-model-invocation`);
    - agent frontmatter `model` values;
    - SessionStart hook in exec form (`command` + `args`) and its Windows note;
    - `/usage`;
    - install commands (Windows `irm https://claude.ai/install.ps1 | iex`, macOS `curl -fsSL https://claude.ai/install.sh | bash`);
    - the free plan has no Claude Code.
  - `uv`: install commands for both OSes; `uv run` with `pyproject.toml`.
- [ ] **Step 5:** Write `site-facts.md`. Every fact carries "verified 2026-12-DD"; add a "When this breaks" section
  with symptoms and the manual fallback.
- [ ] **Step 6:** Commit: `git add design/ref/site-facts.md && git commit -m "Add verified site and tool facts"`.

### Task 2: `design/00-overview.md` + `ref/working-agreement.md` + `ref/orientation.md` + `ref/glossary.md`

**Files:** Create all four.

**Interfaces:** Produces the hub every other file links to. It must contain the Shared names section verbatim in
content: phases, skills, agents, kit code layout, `me/` layout, settings keys, D01–D18.

- [ ] **Step 1:** Write `00-overview.md` with these H2 headings, in order:
  - `Purpose and who it serves`
  - `How the kit is built and run` (the phase flow, `/next`, checkpoints)
  - `Method defaults` (each with a one-line why and "how to change it")
  - `Decision register` (table D01–D18 with every column listed in Shared names)
  - `Involvement profile` (activities × modes, depth per area, where it is used)
  - `Kit layout` (outer repo, local branch `my-kit`, `me/` nested repo)
  - `Phase contract` (per phase: inputs, outputs, checkpoint, done test — one table)
  - `Build rules`
  - `Token economy` (per-phase estimates marked as estimates, including the full extraction at about 500 postings ×
    about 2k tokens; `/usage` after each phase)
  - `How to change anything`
  - `Where the method comes from` (generic, no names)
- [ ] **Step 2:** Write `ref/working-agreement.md`, rewritten generically: roles; five modes (tutor, pair, examiner,
  coach, mentor) keyed to his involvement profile; the rules of engagement; the rhythm table (daily, weekly Monday
  and Sunday, monthly, quarterly, gate checks); mentor notes; skipped days; what to do when things go wrong.
- [ ] **Step 2b:** Write `ref/orientation.md`: the script his Claude follows right after the language question,
  in short turns, pausing for his questions:
  1. what the kit is (a coaching method run by Claude on his machine; his data stays local);
  2. what he will get, phase by phase (the actual outputs);
  3. what is expected of him (honest answers with evidence, a decision at each checkpoint, regular practice, time
     per phase, usage limits);
  4. the journey map (setup → intake → market → options → plan → execution) with rough durations, as estimates;
  5. how it works later (one daily session, weekly plan and review, missed days move the plan, he can change
     anything);
  6. Claude's roles (tutor, pair, examiner, coach, mentor) in plain words;
  7. "Any questions before we start?" — answered before setup continues.
  Also define the `/next` "where you are" map: ≤ 8 lines showing the phases as done/current/next, the current
  step, and what is expected of him now.
- [ ] **Step 2c:** Write `ref/glossary.md`: plain-language entries for route, module, stage, lab project, pass
  criteria, evidence, viva, quiz queue, deep-dive, OKR and key result, capacity, readiness gate, lights, plan shift,
  core and stretch, involvement profile, archetype, strict coverage, n.
- [ ] **Step 3: Verify.** `grep -c '^## ' design/00-overview.md` → 11. `grep -E 'D1[0-8]|D0[1-9]'` finds all 18
  IDs. `wc -l` is about 300.
- [ ] **Step 4:** Commit.

### Task 3: `design/01-setup.md` + START-PROMPT contract + `design/ref/schemas-me.md`

**Files:** Create `design/01-setup.md` and `design/ref/schemas-me.md`.

**Interfaces:**
- Consumes: Shared names; `site-facts.md` (install facts).
- Produces:
  - the `/next` contract: read `settings.json` → resume `phase.current`, or start the next phase → read `00` + that
    phase file → settle the phase's decisions → build → run → checkpoint → append to `phase.done` and commit `me/`;
  - JSON schemas with examples for `settings.json`, `decisions.md` entry format, `constraints.json`, `skills.json`,
    `intake-progress.json`.

- [ ] **Step 1:** Write `01-setup.md` with these H2 headings:
  - `Phase briefing` (what it is, why, what he does, what he gets, time and usage estimate, what comes next)
  - `Prerequisites check` (each check with its exact fix for Windows and macOS, `uv`-only Python)
  - `First question: language` (D01, D02)
  - `Orientation` (runs `ref/orientation.md`)
  - `Settings and decisions`
  - `Create me/` (nested git, optional private remote D04, the `my-kit` branch)
  - `Pages policy` (D03)
  - `Model policy` (D05, by plan tier)
  - `CLAUDE.md to build` (role, rules, pointers — under 60 lines)
  - `The /next router`
  - `SessionStart hook` (exec form, ≤ 15 lines of output)
  - `Self-test`
  - `Done test`
- [ ] **Step 2:** Write `schemas-me.md`.
- [ ] **Step 3: Verify.** 13 H2 headings; the hook example uses `command` + `args`; no `.venv/Scripts` path anywhere
  (`grep -r 'Scripts/python' design/` → no output).
- [ ] **Step 4:** Commit.

### Task 4: `design/02-intake.md` + `ref/question-bank.md` + `ref/skill-rubric.md`

**Files:** Create all three.

**Interfaces:** Produces `profile/*` formats (from `schemas-me.md`) and `involvement` (first pass). Consumed by
Tasks 6 and 7.

- [ ] **Step 1:** `02-intake.md` H2 headings:
  - `Phase briefing` (what it is, why, what he does, what he gets, time and usage estimate, what comes next)
  - `Three sittings` (about 30 min each, resumable through `intake-progress.json`)
  - `CV first`
  - `Asking well` (one question at a time, honesty and evidence prompts)
  - `Ratings`
  - `Involvement profile — first pass`
  - `Outputs`
  - `Checkpoint: is this the truth?`
  - `Done test`
- [ ] **Step 2:** `question-bank.md`: groups and questions, with the evidence prompt for each:
  - identity and history; skills and knowledge (manual QA, automation, programming, tools, domains, soft skills,
    English); can and can't do; pay history and expectations;
  - constraints (hours, budget, runway, health, location, language, optional relocation or mobilization-deferment
    needs);
  - goals and the 3–5-year view; what he missed; how he learns.
- [ ] **Step 3:** `skill-rubric.md`: the 0–4 scale from Pinned values, what counts as evidence per level, and a
  starter QA skill list (about 40 skills across manual, automation, programming, API, performance, mobile, CI/CD,
  data/SQL, AI-for-QA, soft skills), marked as editable.
- [ ] **Step 4: Verify.** Headings present; the rubric matches Pinned values word for word.
- [ ] **Step 5:** Commit.

### Task 5: `design/03-market.md` + `ref/qa-taxonomy.md` + `ref/extraction-contract.md` + `ref/market-report-outline.md`

**Files:** Create all four.

**Interfaces:**
- Consumes: `site-facts.md`.
- Produces: `me/market/taxonomy.json` seed format (canonical → category, aliases); the SQLite tables `vacancies`,
  `extractions`, `vacancy_skills`, `snapshots` (columns as in the spec's data model, plus `ai_practice` and
  `hands_on_coding`); the extraction JSON contract; the report outline. Consumed by Task 6.

- [ ] **Step 1:** `03-market.md` H2 headings:
  - `Phase briefing` (what it is, why, what he does, what he gets, time and usage estimate, what comes next)
  - `Decisions` (D06–D09)
  - `Sources`
  - `Scraping rules`
  - `Storage`
  - `Keyword pass`
  - `Full extraction` (every posting; batches of 25; resumable by batch; Sonnet re-extracts a random 5% and the
    agreement is reported)
  - `Salaries`
  - `International (optional)`
  - `AI-era lens`
  - `Forecasts`
  - `Fact-check`
  - `When a source breaks`
  - `Outputs`
  - `Checkpoint`
  - `Done test`
- [ ] **Step 2:** `qa-taxonomy.md`: canonical QA skills with aliases (testing types, automation tools, languages,
  API and contract testing, performance, mobile, CI/CD, data/SQL, process, soft skills) plus the AI-for-QA group:
  - agentic development for QA
  - AI-assisted test design and exploratory testing
  - MCP-based tooling
  - LLM feature testing (evals, LLM-as-judge, non-determinism, prompt injection and red-teaming, guardrails)
  - quality gates for AI-generated code
  - LLM observability, prompt basics, data quality for AI
- [ ] **Step 3:** `extraction-contract.md`:
  - input and output file shapes;
  - fields:
    - archetype (manual, automation, SDET, performance, security testing, mobile, lead/manager, AI/LLM quality,
      adjacent: BA, support, DevOps, data annotation)
    - seniority, years, English, remote, company type, domain, salary only when stated
    - must/nice skills (canonical), responsibilities 3–6
    - AI-practice 0–3, hands-on coding
  - a rule against spawning sub-agents.
- [ ] **Step 4:** `market-report-outline.md`:
  - the report sections at reference depth (spec §6, 03);
  - the forecast source list and the 1–2 page "QA in Ukraine" format with an AI section;
  - the fact-check verdict table (claim · source · verdict · safe wording).
- [ ] **Step 5: Verify.** Headings present; `grep -n -i 'sample' design/03-market.md` shows no sampling of
  postings; every AI-practice level 0–3 matches Pinned values.
- [ ] **Step 6:** Commit.

### Task 6: `design/04-options.md`

**Files:** Create `design/04-options.md`.

**Interfaces:**
- Consumes: the `skills.json` and market report formats.
- Produces: the `career/options.md` and `career/decision.md` formats (decision record: target, fallback, D11 timing
  with its reason, D18 skills chosen).

- [ ] **Step 1:** H2 headings:
  - `Phase briefing` (what it is, why, what he does, what he gets, time and usage estimate, what comes next)
  - `Inputs`
  - `Three horizons` (now / 3–6 months / 12+ months)
  - `Fit: strict coverage` (formula: share of a segment's postings whose every must-skill he rates ≥ 2; n shown)
  - `Gaps and hours`
  - `Salary band` (survey medians and postings with n; n < 30 → "thin")
  - `Simulation` (coverage as each gap closes)
  - `Recommended modern skills` (evidence labels strong / thin / forecast-only)
  - `Involvement vs role demands`
  - `Job-search timing` (D11 options and consequences framed by his runway — no default)
  - `Decision record`
  - `Checkpoint`
  - `Done test`
- [ ] **Step 2: Verify.** Headings present; D11 lists at least three options and none is marked as the default.
- [ ] **Step 3:** Commit.

### Task 7: `design/05-plan.md` + `ref/plan-schema.md` + `ref/example-module.md`

**Files:** Create all three.

**Interfaces:**
- Consumes: `decision.md`; involvement.
- Produces: the route and module JSON schema (fields from the reference schema plus `mode` and `priority`); the
  `okrs.json`, `capacity.json`, `meta.json` and `gate.md` formats; the lint rules from Pinned values. Consumed by
  Task 8.

- [ ] **Step 1:** `05-plan.md` H2 headings:
  - `Phase briefing` (what it is, why, what he does, what he gets, time and usage estimate, what comes next)
  - `Decisions` (D12–D16, D18)
  - `Routes and modules`
  - `Modes per module`
  - `The lab project`
  - `OKRs`
  - `Capacity`
  - `Readiness gate` (criteria as evidence; what it gates is his decision)
  - `Rolling detail window`
  - `Generation` (one `route-writer` per route; link check including soft-404; lint; `plan-reviewer`)
  - `Pages`
  - `Checkpoint: plan approved`
  - `Done test`
- [ ] **Step 2:** `plan-schema.md`: the full JSON example with each field's rule; lint errors and warnings verbatim
  from Pinned values.
- [ ] **Step 3:** `example-module.md`: one synthetic QA module (for example "API tests with contract checks in the
  lab project"). It must pass the lint by eye: 8+ concepts, scoped resources with real URLs checked live, 3–6
  acceptance criteria, an achievement with a number, 3–5 viva questions, `mode` set.
- [ ] **Step 4: Verify.** Headings present; the example's counts meet the lint; its URLs return 200 (curl `-I`).
- [ ] **Step 5:** Commit.

### Task 8: `design/06-execution.md` + `ref/tracker-files.md`

**Files:** Create both.

**Interfaces:**
- Consumes: the plan schema and `me/progress/` names.
- Produces: tracker file formats and the command surface his Claude builds in `kit/track/`:
  `status`, `open`, `log`, `quiz add|due|done`, `module next|list|show|start|stage|tick|done|reset`, `kr list|set`,
  `skip`, `shift`, `plan today`, `topic add|list`, `week [--save]`, `dashboard`.

- [ ] **Step 1:** `06-execution.md` H2 headings:
  - `Phase briefing` (what it is, why, what he does, what he gets, time and usage estimate, what comes next; plus a sample day and a sample week from his side)
  - `Daily: /study` (start, warm-up, propose → go, per-activity protocols driven by involvement, log, end)
  - `Weekly: /week plan and review` (six lights + optional funnel; hours vs budget; shift; two-red / two-green rules;
    page rebuilt)
  - `Tutor and vivas`
  - `Deep-dive protocol`
  - `Skipped days and plan shift`
  - `Job-search tracking` (only if D11 includes searching)
  - `Monthly retro`
  - `Quarterly re-plan and market refresh`
  - `Mentor notes`
  - `Done test`
- [ ] **Step 2:** `tracker-files.md`: each `me/progress/` file's format with an example, plus env overrides for
  tests (progress dir, today).
- [ ] **Step 3: Verify.** Headings present; light thresholds match Pinned values.
- [ ] **Step 4:** Commit.

### Task 9: `design/07-update.md` + `CHANGELOG.md`

**Files:** Create both.

- [ ] **Step 1:** `07-update.md` H2 headings:
  - `Phase briefing` (what it is, why, what he does, what he gets, time and usage estimate, what comes next)
  - `When to update`
  - `/update-kit steps` (fetch → CHANGELOG since `design_version` → propose an edit per change → apply on go →
    bump `design_version`)
  - `Your local changes` (show conflicts, he decides)
  - `Never touched: me/`
  - `Done test`
- [ ] **Step 2:** `CHANGELOG.md`: `## 0.1.0 — 2026-12-DD`, first release, with the list of files.
- [ ] **Step 3:** Commit.

### Task 10: `README.md` + `START-PROMPT.md`

**Files:** Create both.

- [ ] **Step 1:** `README.md` (≤ 150 lines), written for someone who has never seen the method:
  - what it is
  - what you will get
  - what is expected of you
  - the journey map with rough times (estimates) and how it works later
  - prerequisites with both OS commands (from `site-facts.md`)
  - clone, `claude`, paste START-PROMPT
  - phases with rough time (estimates)
  - how to change anything
  - updates
  - privacy
  - running low on usage
- [ ] **Step 2:** `START-PROMPT.md` (≤ 60 lines): the spec §6 contract — read only README, `00`, `01` and
  `ref/orientation.md`; run the orientation right after the language question; the design
  is a draft, adapt it with him and never silently; ask the language first; one question at a time; build setup and
  `/next`; self-test; record `design_version`; end by explaining `/next`.
- [ ] **Step 3: Verify.** `wc -l` within the caps; START-PROMPT names no `design/` file except `00`, `01` and
  `ref/orientation.md`; every `design/0[1-7]*.md` has `## Phase briefing`
  (`grep -L '^## Phase briefing' design/0*.md` → only `00-overview.md`).
- [ ] **Step 4:** Commit.

### Task 11: Builder check of the whole set

- [ ] **Step 1:** Dispatch five fresh Sonnet reviewers in parallel. (a)–(d) act as "his Claude, Pro plan,
  Windows"; (e) acts as **the friend**, a QA engineer who has never seen this method:
  - (a) START-PROMPT, README, `00`, `01`, `schemas-me`
  - (b) `02`, `03` + their `ref/` files
  - (c) `04`, `05` + their `ref/` files
  - (d) `06`, `07` + `tracker-files`, `working-agreement`
  - (e) README, START-PROMPT, `ref/orientation.md`, `ref/glossary.md` and every `Phase briefing`

  (a)–(d) report only what they could not build without guessing, ranked. (e) reports anything he would not
  understand, or would not know he must do.
- [ ] **Step 2:** Fix every gap in the owning file. Owner-only questions go to the owner in one message.
- [ ] **Step 3: Cross-file consistency.** Grep each Shared name across `design/` (skill and agent names, settings
  keys, D-IDs, `me/` paths) and fix any mismatch.
- [ ] **Step 4:** Commit: `git commit -m "Fix builder-check gaps"`.

### Task 12: Release

- [ ] **Step 1:** Full-tree privacy scan with the block-list → `hits 0` (prints file:line and term index only).
- [ ] **Step 2:** `wc -l design/*.md` and report any file over 300 lines with the reason. `git tag v0.1.0`.
- [ ] **Step 3:** Hand over to the owner: the file list, the line counts, and the GitHub step (create the repo,
  private or public; `git remote add origin …; git push -u origin main --tags`). Push only on the owner's request.
