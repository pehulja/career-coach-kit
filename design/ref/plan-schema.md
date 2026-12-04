# Plan schema and lint rules

A route file is a **detailed learning plan**, not a summary. Every full module must be teachable from the file
alone: a tutor reading it knows what to explain, what the lab is, how to check it, and what counts as done.

## `me/plan/data/routes/R<n>.json`
```json
{
  "id": "R2", "name": "API and contract testing", "tab": "API",
  "short": "one line",
  "why": "2–4 sentences: why this route matters for his target, with numbers from the market report",
  "evidence": ["'API testing' required in 58% of qa_automation·middle postings (n = 142) — report-2027-01 §5"],
  "now": 1,
  "targets": {"2027-03": 2, "2027-06": 3},
  "levels": [
    {"level": 1, "can": "observable can-do statement"}, {"level": 2, "can": "..."},
    {"level": 3, "can": "..."}, {"level": 4, "can": "..."}
  ],
  "subskills": [
    {"name": "Contract testing", "now": 0, "targets": {"2027-03": 2},
     "l2": "what level 2 looks like for this sub-skill", "l3": "what level 3 looks like"}
  ],
  "phases": [
    {"when": "Feb 2027", "title": "phase goal in one line",
     "modules": [
       {"id": "R2.3", "title": "...", "detail": "full", "priority": "core",
        "month": "2027-02", "weeks": "W1–W2", "hours": 10,
        "activity": "write_tests", "mode": "self",
        "concepts": ["8–15 specific concepts"],
        "resources": [{"name": "exact page or chapter", "url": "https://...", "note": "free · 40 min · sections X–Y only"}],
        "practice": "the lab task in the lab project, worded for the mode",
        "acceptance": ["3–6 checkable criteria"],
        "deliverable": "file, feature or document produced",
        "achievement": "measurable result with a number and a unit",
        "self_check": ["3–5 viva questions he must answer without notes"],
        "area": "test automation",
        "unlocks": [{"skill": "Contract testing", "level": 2}],
        "okr": "2027-Q1/O2/KR1"}
     ]}
  ],
  "projects": ["P1"]
}
```
- **Outline modules** need only `id`, `title`, `detail: "outline"`, `month`, `hours`, `priority` and a one-line
  `practice` that says why.
- **Field values:**
  - `priority`: `core` | `stretch`.
  - `activity`: one of the seven involvement activities.
  - `mode`: `self` | `pair` | `claude_reviewed`.
- **Levels:** 1 aware · 2 working · 3 strong · 4 expert (`skill-rubric.md`).
- `unlocks[].skill` is a taxonomy canonical, the same name as `skills.json` → `canonical`. The monthly retro raises
  that skill to that level when the module passes. Sub-skill names are for display only.
- `weeks` is informational: W1 is days 1–7 of the month, and so on. Scheduling uses `month`.
- `area` is optional: a key of `involvement.depth`.

## `me/plan/data/okrs.json`
```json
{"quarters": [{"id": "2027-Q1", "period": "Jan–Mar 2027", "theme": "one line",
  "objectives": [{"id": "O2", "route": "R2", "title": "...",
    "key_results": [{"id": "KR1", "text": "...", "metric": "contract tests in CI", "baseline": 0, "target": 25,
                     "unit": "tests", "due": "2027-03-15", "measured_by": "CI run report", "current": 0,
                     "score": null, "fed_by": "modules"}]}]}]}
```
Key-result path format: `2027-Q1/O2/KR1`. `fed_by`: `modules` | `search`. `score`: 0.0–1.0, set at quarter end.

## `me/plan/data/capacity.json`
`{"total_per_week": 15, "search_per_week": 4, "applications_per_week": 5, "routes": {"R1": {"2027-01": 6, "2027-02": 6}, "R2": {"2027-01": 3, "2027-02": 5}}}`
Values are hours per **week**, except `applications_per_week`, a count used by the funnel light. `search_per_week`
is separate from the career route's module hours (CV and interview modules); it covers the applications themselves.

## `me/plan/data/meta.json`
`{"start": "2027-01-06", "horizon_end": "2027-12-31", "detail_window_weeks": 8, "detail_window_end": "2027-03-03",
"gate_planned": "2027-04-12", "gate_moves": [{"date": "2027-03-01", "weeks": 4, "reason": "two red weeks"}],
"projects": [{"id": "P1", "name": "...", "repo": "<path or URL>", "what": "one line", "stack": ["..."]}]}`

## `me/plan/data/gate.json` (rendered to `me/plan/gate.md` by `build.py`)
```json
{"gates": "switch from fallback to target-role applications", "rule": "n-1 of n", "recheck_weeks": 4,
 "criteria": [{"id": "G1", "text": "≥ 80 UI + API tests green in CI, 0 flaky in 10 runs",
   "modules": ["R1.4", "R1.9", "R2.3"], "krs": ["2027-Q1/O1/KR2"], "status": "open", "evidence": null, "checked": null}]}
```
- `status`: `open` | `met`.
- Projected gate date = `gate_planned` + total plan shift (`plan-shift.json`) + the sum of `gate_moves`. Each part
  is counted once.

## Lint rules (`kit/plan/lint.py`)
**Errors** (block the build):
- a full module has fewer than 6 concepts;
- a full module has no resources;
- a full module has fewer than 3 or more than 6 acceptance criteria;
- an achievement contains no number;
- a full module has fewer than 3 or more than 5 self-check questions;
- planned hours of a route in a month exceed that month's budget × 4.3;
- a module's route has no budget for the module's month;
- for any month, the sum of route budgets plus `search_per_week` exceeds `total_per_week`;
- a required field is missing (route: `id`, `name`, `why`, `levels`, `phases`; full module: every field in the
  example except `okr`);
- `month` is not in YYYY-MM form;
- a module id is duplicated;
- route levels are not exactly 1–4;
- a full module's `mode` or `activity` is not an allowed value.

**Warnings** (review with him):
- a full module has fewer than 8 concepts;
- a resource has an empty `note`, or a note without a time estimate;
- a resource URL is not https;
- a route uses under 60% of its budget in a month;
- an `okr` reference is not found in `okrs.json`, or a key result with `fed_by: modules` is fed by no module;
- a route has fewer than 2 market-evidence lines.
