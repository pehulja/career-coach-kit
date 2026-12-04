# Phase: plan

Read with `00-overview.md`. Open `ref/plan-schema.md` and `ref/example-module.md` at the steps that name them.

**Build** (with `pytest` tests):
- **Skill:** `.claude/skills/plan/SKILL.md` (`argument-hint: "[run | check | build | replan]"`).
- **Agents** (`model:` from `models.default`):
  - `.claude/agents/route-writer.md`: writes one route file;
  - `.claude/agents/plan-reviewer.md`: the adversarial review.
- **Code in `kit/plan/`:**
  - `lint.py`: the rules in `ref/plan-schema.md`; it exits non-zero on errors.
  - `check_links.py`: checks every resource URL.
    - It flags a URL as broken on 404/410/5xx.
    - It flags a **soft-404** on a 200 page whose title or heading says "not found" / "404" / "page doesn't
      exist", or that redirects to the site's home page.
    - 401/403/429, timeouts and pages that need JavaScript are reported as **unverified**, not broken. Open those
      by hand or with WebFetch, and list the confirmed ones in `me/plan/data/links-ok.json` with the date.
  - `build.py`: writes `me/plan/generated/*.md` and the page `me/plan/site/index.html`.

## Phase briefing
Tell him, in about 8 lines:
- **What:** turn his decision into a detailed plan. A few **routes** (learning tracks), each made of **modules**.
  Every module has:
  - the concepts to understand;
  - scoped resources (which chapter, which lesson);
  - a practice task (lab) in his one real project;
  - pass criteria, a measurable result, and viva questions.

  Plus quarterly goals with numbers (OKRs), a weekly hours budget, and a **readiness gate**.
- **Why:** a plan as data lets the tutor run each day from it, track it honestly, and move dates instead of cutting
  depth.
- **What he does:** decides hours, the detail window, the review depth and the lab project (D12–D16); reviews the
  skeleton, then the full plan; approves it.
- **What he gets:** the plan files, a readable plan page in his browser, and a readiness gate he understands.
- **Time and usage (estimates):** 1–2 sessions of his review time; about 1–2M tokens, spread over 2–3 days on Pro.
- **Next:** daily study begins.

## Decisions
One at a time, with consequences (`00-overview.md` → Decision register):
- **D12** hours per week and horizon. Check them against `constraints.json` and D11: if he searches, reserve weekly
  hours for the search.
- **D13** detail window.
- **D14** review depth.
- **D16** the lab project (see below).
- **D18** confirm the modern skills from options.
- **D15** confirm or adjust the involvement profile per route.

Record each one and set `settings.json` → `hours_per_week`.

## Routes and modules
- **Routes:** usually 3–5, derived from `me/career/decision.md`. Typical routes:
  - the target role's core stack;
  - supporting engineering (API, CI, data);
  - the modern skills he chose (D18);
  - career and job search: CV with claims discipline, applications, interviews, negotiation; always present if D11
    includes searching;
  - foundations, if blockers demand it.

  Route ids are `R1`…`Rn`.
- **Concept-depth areas and skipped activities:** an area at `concept` depth gets modules whose practice is an
  explain-back note, or a review of a worked example in the lab project, and whose achievement is still a number
  (e.g. "viva 9/10; one-page note"). An activity he set to `skip` gets no modules unless he agreed otherwise in
  options. Each full module may name its depth `area` (a key of `involvement.depth`).
- **Modules** are ordered in time. Each takes 1–4 sessions and **6–15 hours**. A module inside the detail window is
  `detail: "full"` and meets every lint rule. Later modules are `detail: "outline"`: id, title, month, hours and why.
- **Practice is always in the lab project.** Acceptance criteria are checkable by the tutor; the achievement carries
  a number; resources are real, current, free where possible, and scoped (which sections, how long). A paid resource
  is marked "paid".
- **Core / stretch:** core modules are needed for the target or the gate; stretch modules move first when weeks go red.
- Open `ref/example-module.md` before writing the first module. It shows the depth expected.

## Modes per module
- Each full module names its main `activity` (one of the seven) and its `mode` (`self`, `pair` or
  `claude_reviewed`), taken from his involvement profile. If a role demand overrides the profile and he agreed in
  options, follow that agreement.
- Word the lab and the criteria for the mode:
  - **`self`:** "You write the contract tests for the orders API; Claude reviews your diff." The criteria prove his
    work, e.g. "your tests, your commit".
  - **`pair`:** "You design the test layout and write the first two tests; Claude writes the rest from your design;
    you review."
  - **`claude_reviewed`:** "Claude writes the CI job; you review it line by line and explain it back." The criteria
    prove understanding, e.g. "explain each step without notes".
- Depth (`internals` / `practical` / `concept`) sets how deep the concepts list goes.

## The lab project
**D16.** Every module's practice happens in one long-running project, which becomes his portfolio. Propose 2–3
options shaped by his target and interests. Examples:
- a test automation framework, UI + API + CI, for an open-source web app he runs locally in Docker;
- an API test suite with contract tests for a public demo API;
- for AI-quality targets: a small LLM-powered feature, built with Claude, plus its eval suite and red-team tests.

**Requirements:**
- no employer or client code;
- runs on his machine;
- can be public on GitHub if he wants;
- grows module by module.

Record the project in `me/plan/data/meta.json` → `projects` (`ref/plan-schema.md`).

## OKRs
`me/plan/data/okrs.json`:
- One quarter at a time, plus a rough next quarter.
- Objectives per route; 2–4 key results each. Every key result has a metric, baseline, target, unit, due date, how it
  is measured, and `current`.
- If D11 includes searching, add job-search key results: applications per week, response rate, interviews. Mark them
  `"fed_by": "search"`: they are fed by the weekly search blocks, not by a module, and the lint knows that.
- Each key result is fed by at least one module (`okr` field).
- Score at quarter end, 0.0–1.0 per key result; 0.7 on average is a good quarter.

## Capacity
`me/plan/data/capacity.json`: hours per week per route, by month.
- The total stays within D12, minus the reserved search hours.
- Planned module hours in a month must fit the route's budget × 4.3 weeks.
- In a month with a new job starting, keep core hours at ~70% of the budget or less.

## Readiness gate
Write `me/plan/data/gate.json` (format in `ref/plan-schema.md`); `build.py` renders it into `me/plan/gate.md`:
- **Criteria:** 4–6, each **evidence, not hours**. Examples:
  - "Lab suite: ≥ 80 UI + API tests green in CI, 0 flaky in 10 runs";
  - "≥ 6 STAR stories scored ≥ 1.5/2 in mock interviews";
  - "CV claims audit: 0 unverified numbers".

  Each criterion names the modules and key results that feed it.
- **Rule:** the gate is met at ≥ (n − 1) of n criteria.
- **What it gates** follows his D11 choice:
  - after the gate: the start of the search;
  - mixed: the switch from fallback roles to target roles;
  - parallel now: applications to the target roles, while fallback applications run from the start. If he names
    another step, use his.
- **Dates:** a planned check date from the capacity plan, plus re-checks every 4 weeks.
- **Rules:**
  - two red weeks in a row → defer stretch modules first, then move the gate by 4 weeks;
  - two green weeks in a row → pull the next core module forward;
  - never thin a core module to keep a date.

## Rolling detail window
- Only the next D13 weeks are fully detailed. `meta.json` → `detail_window_end` stores the window's last day.
  Membership is by `month`: a module is inside the window when its month starts on or before that day.
- When 2 weeks of the window remain, or at each quarterly re-plan, detail the next window from the outline. Use his
  progress, mentor notes, the latest market refresh and any `plan` topics from the deep-dive protocol. Run lint, the
  link check and a review.
- `/plan replan` does this.

## Generation
1. **Skeleton**, written by you with him; cheap:
   - the routes with their why and market evidence lines;
   - `capacity.json`, `meta.json`, the OKR objectives;
   - the full outline of modules (titles, months, hours), and the gate criteria.

   He approves the skeleton before any detail is written.
2. **Route writers:**
   - one `route-writer` agent per route, in sequence or 2–3 in parallel as usage allows;
   - input: `ref/plan-schema.md`, `ref/example-module.md`, `me/profile/summary.md`, `me/career/decision.md` and
     `options.md` (blockers, hours, lab-coverable gaps), the involvement profile, the route's skeleton, and the market
     report sections relevant to that route;
   - each writes `me/plan/data/routes/R<n>.json` with full modules for the window, opening each resource URL before
     using it;
   - agents never spawn agents.
3. **Links:** `uv run python -m kit.plan.check_links`; fix every broken or soft-404 URL.
4. **Lint:** `uv run python -m kit.plan.lint` until it reports 0 errors; review the warnings with him.
5. **Review (D14):** `plan-reviewer`, one for the whole plan or one per route. Its inputs: the route files,
   `okrs.json`, `capacity.json`, `gate.json`, `options.md`, `decision.md`, the involvement profile and the market
   report. The reviewer **edits nothing**; you apply the fixes he approves. It checks:
   - hours are realistic for him;
   - each resource is real, current and scoped;
   - every criterion is checkable;
   - every achievement has a number;
   - modes match the involvement profile;
   - every blocker from options is covered;
   - the D18 skills are present;
   - the gate is measurable;
   - market evidence lines quote the report correctly;
   - nothing is filler;
   - the lab tasks build one coherent project.
6. **Build:** `uv run python -m kit.plan.build` → `me/plan/generated/R*.md`, `okrs.md`, `calendar.md`, and the page.
   Never hand-edit the generated files; edit the JSON and rebuild.

## Pages
`me/plan/site/index.html` is **one self-contained file**: no external requests, with the data embedded as JSON.
- **Views** (tabs or anchors):
  - **overview:** routes, the gate and its status, this month's modules, key results;
  - **calendar:** modules by month against capacity;
  - **OKRs:** with current values;
  - one view per route, with each module's full detail and status.
- **Open it** with `start` (Windows) or `open` (macOS).
- **Publish** only if D03 says so.
- In execution, `/week` rebuilds it with module status and key-result values.

## Checkpoint: plan approved
1. Open the page with him; walk through the overview, this month and the gate.
2. Ask: **"Do you approve this plan? What would you change?"**
3. Apply changes, re-run lint and build, and ask again.
4. Record "Plan approved" with the date in `decisions.md`. Commit `me/` and `my-kit`.

## Done test
- `lint` reports 0 errors.
- `check_links` reports 0 broken and 0 soft-404; every unverified URL is in `links-ok.json` or replaced.
- The reviewer's findings are each fixed or ruled out with his agreement.
- `build` produces the page, and it opens.
- `gate.json` and the rendered `gate.md` exist, with 4–6 evidence criteria.
- `uv run pytest` passes.
- The approval is recorded, and `phase.done` includes `plan`.
