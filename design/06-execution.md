# Phase: execution

Read with `00-overview.md`. Open `ref/tracker-files.md` (file formats and commands) and `ref/working-agreement.md`
at the steps that name them.

**Build** (with `pytest` tests that use `KIT_ME_DIR` and `KIT_TODAY`):
- **`kit/track/session.py`:** the tracker, with every command in `ref/tracker-files.md`.
- **`kit/track/week.py`:** the lights and the plan shift.
- **Skills:**
  - `.claude/skills/study/SKILL.md` (`argument-hint: "[end | skip <reason> [note] | topic <text>]"`);
  - `.claude/skills/week/SKILL.md` (`argument-hint: "[plan | review]"`).
- **Agent** `.claude/agents/tutor.md` (`model:` from `models.default`; tools Read, Grep, Glob, Bash). Its protocol is
  under **Tutor and vivas**.
- **Working agreement:** adapt `ref/working-agreement.md` to his involvement profile and D17, show it to him, and
  save it as `me/progress/agreement.md` on his go. `CLAUDE.md` points to it.
- **Hook:** switch the SessionStart hook's args to `["run", "--quiet", "python", "-m", "kit.track.session", "status",
  "--brief"]`, which prints the map plus today's state in ≤ 15 lines.
- **Invocation:** below, `session.py <cmd>` and `week.py` are short for `uv run python -m kit.track.session <cmd>`
  and `uv run python -m kit.track.week`.
- **Page:** `build.py` gains a "This week" view on the plan page: lights, hours by route, modules due, gate status.

## Phase briefing
Tell him, in about 10 lines:
- **What:** the plan comes alive.
  - **Each day:** one `/study` session. The tutor knows the plan and proposes what to do; he says "go".
  - **Each week:** `/week plan` and `/week review`, with six status lights.
- **Why:** steady, honest practice with a tutor beats bursts. Missed days move the plan instead of breaking it.
- **What he does:** shows up, practises the way his involvement profile says, answers vivas without notes, logs
  skipped days, and tells Claude when something doesn't work.
- **What he gets:** modules passed with evidence, a growing lab project, rising ratings, and (if he searches) a
  tracked application funnel.
- **Usage (estimate):** 50–150k tokens per daily session on Sonnet.

**A sample day** (if he chose ~2 h):
```
/study → "Day 3 of week 5 · plan moved 0.5 weeks · gate projected Apr 26"
  warm-up quiz: 3 due topics, 8 min, no notes
  R2.3 · build (you write the tests, I review) · ~60 min — goal: criteria 1–2
  R4.1 · market (CV claims audit) · ~30 min
/study end → summary, mentor notes, commit
```
**A sample week:**
- first day `/week plan` (15 min);
- study on his D17 days;
- one viva when a module's criteria are all ticked;
- last day `/week review` (20 min): lights, hours, the shift if needed, and next week's focus.

## Daily: /study
**Start** (no argument):
1. `session.py status --brief`. If a session is unclosed, ask what happened and close it honestly with `log`.
2. `session.py plan today`: today's items from `week-plan.json`, each with its module stage (learn → do → own → pass)
   and the activity that stage implies. With no week plan for this week, say so in one line and offer `/week plan`,
   or fall back to the month's focus.
3. **Warm-up** (≤ 10 min, no notes): `quiz due`. Ask the due topics yourself, one at a time; grade 0–2 with a
   one-line correction; record `quiz done "<topic>" --ok|--fail`.
4. Read the last ~15 lines of `mentor-notes.md`.
5. Announce the day in ≤ 6 lines: plan shift and projected gate, today's items (module · activity · minutes), and
   the first proposal, e.g. "Now: R2.3 · build (you write, I review) · ~60 min — goal: criteria 1–2". Wait for "go".

**Run one activity** (repeat until today's time is used or he stops):
1. **Session type from the stage:**
   - learn → `learn`.
   - do → by the module's `activity`: `write_code`, `write_tests`, `setup_tools`, `debug` → `build`;
     `review_code` → `review`; `design` → `design`; `write_docs` → `build`. Career-route modules (CV, interviews,
     applications) always use `market`.
   - own → `own`; pass → `viva`.
   - A week-plan item `search` is a job-search block: type `market`, logged with `--route search`, no module
     commands.

   Then `session.py open --type <type> --module <id>`. The first time on a module, run `module start <id>`. Then
   `module show <id>`: that is the syllabus. Never load route JSON into the conversation.
2. Open each step with where we are: module, criteria proven, time against budget, and why it matters for his target.
3. Follow the activity's protocol. **Who types and how deep always comes from the module's `mode` and his
   involvement profile.**
   - **learn (Tutor):** take the 3–6 concepts the next criteria need. Ask before telling, one concept at a time,
     against his project. He explains each back. Use only the module's resources, within their scope. Output: his
     explain-back note in `me/progress/evidence/<route>/<id>-learn.md` plus 3–5 quiz topics (`quiz add`). When the
     concepts are covered: `module stage <id> do`.
   - **build (Pair):** a one-paragraph design first; he approves or changes it.
     - `self`: he writes; you review each diff and give hints only when asked.
     - `pair`: alternate; he drives the hard parts.
     - `claude_reviewed`: you write in small steps; after each diff he says what changed and why.

     As each criterion is proven: `module tick <id> <n> --evidence "<commit/file/report>"`. When the lab is done:
     `module stage <id> own`.
   - **own (Tutor/Examiner):** walk through what was built until he explains it without notes. Gaps become quiz
     topics. Then `module stage <id> pass`.
   - **review (Examiner):** a review drill on a real diff from the lab project, or a "seeded" one with planted
     defects for an exact catch rate. He writes his review first; then compare it with yours and score it.
   - **design (Examiner):** a timed test-strategy case (e.g. "test strategy for a payments feature"), 30–45 min,
     scored on a rubric agreed in the module.
   - **market (Mentor):** CV with claims discipline (every number must be evidenced), profiles, applications,
     interview prep, mock interviews, negotiation.
   - **viva (Examiner):** only when every criterion is ticked. Spawn `tutor` with the module id, and relay its
     questions and his answers verbatim, continuing the same agent with SendMessage for each answer. If continuing
     an agent isn't available, run the viva yourself under the same protocol. Record the result:
     `module viva <id> --score <n> --max <m>`.
     - Pass (≥ 80%): `module done <id> --evidence "<links>" --achievement "<number>"`. It refuses unless every
       criterion is ticked and the last viva passed; then `kr set <path> <value>`
       if the module feeds a key result; name the rating it unlocks.
     - Fail: back to `own` on the gaps.
4. Close the activity: `session.py log --route <R> --minutes <n> --module <id> --output "<one concrete output>"
   --explain "<what he can now explain>"`. Then run `plan today` again and propose the next activity in one line.

**`end`:**
1. Close any open activity.
2. Give a 3–5 line summary: passed, stages moved, criteria proven, tomorrow's first item.
3. Add 1–3 lines to `mentor-notes.md` if something notable happened.
4. Rewrite `STATE.md` (≤ 40 lines).
5. Commit `me/` ("Study <date>: <summary>"); push if D04 is "remote".

**`skip <reason> [note]`:** no questions, no lecture. Close any open activity honestly, run
`session.py skip <reason> --note "<note>"`, and confirm in one line that the week's target shrinks and the plan moves
at the weekly review.

**Feedback:** "too low-level", "I want to type it myself", "too fast" → propose the change (profile, pace,
explanation style), apply it on his go, and record it in mentor notes and, for D15, in `decisions.md`.

## Weekly: /week plan and review
**`/week plan`** (his first weekly day, ~15 min):
1. `session.py status`.
2. `week.py` (no save) → the lights, plus hours by route vs `capacity.json`.
3. `module list --month <current>`.
4. Propose the week as a table: day | module | minutes | goal (which criteria) | search block (if D11 includes
   searching). Rules:
   - his D17 days;
   - overdue core modules first;
   - 2–3 modules a day at most;
   - land within the route budgets and his hours.
5. On "go", save `me/progress/week-plan.json`.

**`/week review`** (his last weekly day, ~20 min):
1. `week.py --save`, which records the week in `weekly.jsonl`.
2. Show the lights as a table (signal | value | light | note) and say in one sentence what drives the worst one.
3. Show skipped days by reason and the suggested shift. On his go: `session.py shift --weeks <n> --reason "<why>"`.
4. **Two red weeks in a row** on any light → propose deferring the lagging route's stretch modules. If core work
   still slips, propose moving the gate by 4 weeks. **Two green weeks** → propose pulling the next core module
   forward. Edit routes, the gate or capacity only after his go, then lint and rebuild.
5. **Gate:** from the month before the projected gate date, score each criterion with its evidence:
   `gate set G<n> met|open --evidence "<file/commit>"`.
6. Topics: `topic list`. For each open `plan` topic, decide with him: add a module or hours (and say what moves), or
   park it.
7. Rebuild the plan page (`session.py dashboard`), open or publish it per D03, update `STATE.md`, and commit `me/`.
8. On the month's last review, also run the **Monthly retro**.

**Lights** (computed by `week.py`; thresholds can be changed per `00-overview.md` → How to change anything).
Definitions:
- **The week** is the plan week, `week_start` to `week_start` + 6 days; the daily `status` uses the same week so far.
- **Hours target:** `hours_per_week` × (planned study days not skipped ÷ planned study days, from D17). A skip on a
  non-study day changes nothing.
- **Effective due date** of a module: the last day of its `month` + total plan shift.
- **Pace:** passed modules ÷ modules whose effective due date ≤ today (core and stretch).
- **Overdue:** core modules past their effective due date and not passed; stretch modules are listed, not counted.
- **Funnel:** applications sent this week ÷ `capacity.json` → `applications_per_week`.
- `week.py --save` **replaces** this week's line in `weekly.jsonl` if one exists, so re-running never fakes a second
  red week.

| Light | Green | Amber | Red |
|---|---|---|---|
| Hours, last 7 days (declared skips shrink the target) | ≥ 75% of his weekly target | ≥ 50% | less |
| Module pace (passed / due by now) | ≥ 85% | ≥ 60% | less |
| Modules overdue (last planned month ended unpassed) | 0 | ≤ 2 | more |
| Quiz backlog (topics due) | ≤ 5 | ≤ 15 | more |
| Evidence files this month | ≥ 2 | 1 | 0 |
| Sessions closed, last 7 days | 100% | ≥ 80% | less |
| Applications vs weekly target (only if D11 includes searching) | ≥ 100% | ≥ 50% | less |

## Tutor and vivas
The `tutor` agent quizzes without notes.
- **Scope:**
  - a module id: ask its `self_check` questions, lightly rephrased, plus one on its lab or achievement number;
  - a diff, files or a topic;
  - `due`: the due quiz topics.
- **Protocol:**
  - One question per turn, then stop. Its reply is shown to him verbatim, so it **never** contains the answer, a
    hint or an answer key.
  - On the first turn it adds: "No notes. Answer in your own words; 'don't know' is a valid answer."
  - Grading: 0 = wrong or no idea; 1 = partly right, a key point missing; 2 = correct and he can say why.
  - After each answer: the grade, a correction of ≤ 25 words, then the next question.
  - Quiz queue: a concept graded 0–1 → `quiz add`; a due topic graded 2 → `quiz done --ok`, graded 0–1 →
    `quiz done --fail`.
  - It finishes with a score table and one result line, e.g. `viva R2.3: PASS 8/10 (missed: provider states)`.
    Pass is ≥ 80%.
- **Limits:** it changes nothing except through `session.py quiz`; Bash only for that and for read-only git.

## Deep-dive protocol
Any time he says "I feel weak in X" or "I read about Y — should we dig in?":
1. **Locate:** search `me/plan/generated/*.md` for the topic; `module show` the hits.
2. **Assess** in three lines: does it block today's module or the gate; its market value (from the report, with n);
   how soon the plan reaches it.
3. **Recommend one option**, with the trade-off in one line; he decides:
   - **now:** ≤ 30 min, only if it unblocks today;
   - **next:** park it on the module that covers it, which then goes deeper;
   - **plan:** not covered or too shallow: a module or hours, decided at the next weekly review;
   - **park:** low value now; revisit at the quarterly review.
4. **Record it:** `topic add "<topic>" --decision now|next|plan|park --module <id> --context "<trigger>"`.

Never jump off the plan silently, and never refuse curiosity: route it.

## Skipped days and plan shift
- Skip reasons: `time`, `tokens`, `health`, `rest`, `other`.
- A skip shrinks that week's hours **target for the light only** (see Lights), so a declared day off never turns
  the week red.
- **Shift math:**
  - At each weekly review, the week's shortfall = max(0, `hours_per_week` − study hours logged that week). This uses
    the unshrunk target, because missed days do move the plan. Search hours are excluded on both sides.
  - The shortfall is added to `carry_hours` in `plan-shift.json`.
  - Suggested shift = `carry_hours` ÷ `hours_per_week`, rounded **down** to 0.5 weeks. The remainder stays in
    `carry_hours`, so small slips add up instead of vanishing.
  - On his go, `shift --weeks N --reason R` records it and subtracts N × `hours_per_week` from `carry_hours`.
- **What moves:** route files are not rewritten. Effective due dates and the projected gate (`gate_planned` + total
  shift + `gate_moves`) are computed from the shifts. `status` shows "plan moved by N weeks; gate now <date>".
  Moving the gate by 4 weeks (two-red-weeks rule) is a `gate_moves` entry in `meta.json`, never a shift, so nothing
  is counted twice.
- **When usage is scarce:** Claude-free work (read resources via `module show`, write explain-back notes, draft
  applications); short quiz sessions; Sonnet only.
- **Priority when time is short:** job-search tasks if D11 says so; then core modules on the gate path; stretch last.

## Job-search tracking
Only if D11 includes searching.
- Applications go into `me/career/applications.jsonl` (`ref/tracker-files.md`) through `session.py apply add|update`.
- `apply funnel` shows how far applications got (`stage_reached`: sent → replied → screen → interview → offer) for
  the last 4 weeks and overall, with response rates and the top `reject_reason` values.
- **The weekly target** comes from the search key results or `capacity.json` → `search_per_week`. The funnel light
  uses it.
- **Mentor rules:**
  - every CV or profile claim must be backed by evidence or a passed module;
  - log each application's outcome after 7 days, including "no reply";
  - after 10 applications with no reply in a segment (the role's archetype × seniority, stored as `segment`), review
    the CV and the targeting with him.

## Monthly retro
At the month's last weekly review, ~45 min:
1. **Ratings** from evidence only: raise `skills.json` ratings from passed modules' `unlocks` and from files in
   `evidence/` (`source: module:<id>` or `evidence:<file>`).
2. `kr list` for the quarter: which key results are behind, and why.
3. Mentor notes summarised into 5 lines.
4. Plan adjustments agreed with him.
5. A paragraph in `STATE.md`.

## Quarterly re-plan and market refresh
1. **Score the OKRs:** 0.0–1.0 per key result, and the average.
2. **`/market refresh`:** new postings only, extraction, the report with "change since last run", salaries, and the
   leading indicators from the forecast brief.
3. **Gate status;** revisit options (`/options run`) if the market moved or the lights stayed red.
4. **`/plan replan`:** detail the next window; lint, links, review, build. He approves.

## Mentor notes
`me/progress/mentor-notes.md` (format in `ref/tracker-files.md`) records how he learns: strengths, recurring
misconceptions, explanations that worked, commitments, and feedback both ways.
- Read the last ~15 lines at every session start.
- Add 1–3 lines when something notable happens.
- Summarise at the monthly retro.

## Done test
The phase is ongoing; the **build** is done when:
- `uv run pytest` passes for `session.py` and `week.py` (status, open/log, quiz scheduling 1/3/10/30/90 days,
  module stages and ticks, skip and shift, plan today, topics, apply, lights thresholds), all on a temporary `me/`
  copy with `KIT_TODAY`;
- a dry run on a copy works: `/week plan` writes `week-plan.json`; `/study` proposes an activity from it; `log`
  closes it; `/study end` commits;
- the hook prints the brief status in ≤ 15 lines;
- `agreement.md` exists and he accepted it;
- `phase.current = "execution"` stays current from then on.

Tell him the daily habit: **open Claude Code in this folder and type `/study`.**
