# Schemas for his data (`me/`)

All files are UTF-8. JSON files are pretty-printed with 2-space indentation; scripts read and write them with
`pathlib` and `json`. Keys are English, whatever D02 says; values may be in his document language.

## `me/settings.json`
```json
{
  "design_version": "0.1.0",
  "language": {"chat": "uk", "docs": "en"},
  "pages": "local",
  "backup": "none",
  "models": {"default": "sonnet", "extraction": "haiku", "heavy": "sonnet"},
  "plan_tier": "pro",
  "data_version": "1",
  "design_applied": {},
  "phase": {"current": "intake", "step": "sitting-2", "done": ["setup"]},
  "hours_per_week": null,
  "involvement": {
    "activities": {
      "write_code": "self", "write_tests": "self", "review_code": "pair", "design": "pair",
      "debug": "self", "setup_tools": "claude_reviewed", "write_docs": "pair"
    },
    "depth": {"test automation": "internals", "programming language": "practical", "CI/CD": "practical",
              "LLM evaluation": "concept"}
  }
}
```
- `language.*`: an ISO 639-1 code or a language name.
- `pages`: `local` | `publish`.
- `backup`: `none` | `remote`.
- `models.*`: `haiku` | `sonnet` | `opus`.
- `phase.current`: one of `setup`, `intake`, `market`, `options`, `plan`, `execution`.
- `phase.step`: a short free-form string naming where to resume, or `done`.
- `hours_per_week`: set in `plan` (D12).
- `involvement.activities.*`: `self` | `pair` | `claude_reviewed` | `skip`. Activities are fixed: `write_code`,
  `write_tests`, `review_code`, `design`, `debug`, `setup_tools`, `write_docs`.
- `involvement.depth`: free-form area names (his words), each `internals` | `practical` | `concept`.
- Any value not decided yet is `null` (e.g. `involvement` stays `null` until the intake).
- `plan_tier`: `pro` | `max5` | `max20` | `team` | `enterprise` | `other`.
- `hours_per_week`: the weekly **study** hours he decides in the plan (D12). His stated availability lives in
  `constraints.json` → `hours_per_week` (an object).
- `design_applied`: per design version, the CHANGELOG changes applied and skipped (`07-update.md`).
- `data_version`: the version of the `me/` file formats (starts at `"1"`); `/update-kit` migrations bump it.
- The values above are an example only, never defaults to suggest.

## `me/decisions.md`
Newest entry at the bottom. One entry per decision, method change or design change:
```markdown
### D11 — Job-search timing · 2027-01-12
- Decision: mixed — apply to manual/automation roles now, to SDET roles after the readiness gate
- Options shown: parallel now / after the gate / mixed
- Why (his words): "I need income by March, but I want to aim higher in summer"
- Affects: week plans (funnel light on), gate.md (gates SDET applications)
- Replaces: —
```
Method changes use `### M-<n> — <rule> · <date>`; design changes use `### X-<n> — <what> · <date>`, with the same
bullets. A reopened decision gets a new entry with `Replaces: <date of the old entry>`.

## `me/profile/constraints.json`
Everything except `hours_per_week` is optional. He shares what he chooses; never press for more.
```json
{
  "hours_per_week": {"typical": 15, "max": 25},
  "study_days": ["mon", "tue", "thu", "sat"],
  "budget_usd": {"courses_total": 150, "monthly": 20},
  "runway_months": 4,
  "pay": {"currency": "USD", "period": "month", "form": "fop", "last": null, "minimum_acceptable": null, "target": null},
  "location": {"country": "Ukraine", "city": null, "relocation": "no", "work_format": ["remote", "hybrid"]},
  "languages": {"english": "B2", "other": ["Ukrainian", "Russian"]},
  "health": null,
  "other": ["needs an employer that offers mobilization deferment"],
  "updated": "2027-01-05"
}
```

## `me/profile/skills.json`
```json
{
  "updated": "2027-01-05",
  "experience_years": {"qa": 6, "manual": 6, "automation": 2, "lead": 0},
  "skills": [
    {"name": "Playwright", "canonical": "Playwright", "category": "automation", "rating": 2, "evidenced": true,
     "evidence": ["2025: built a 60-test UI suite for a booking app; ran in CI daily"],
     "last_used": "2025-11", "note": "TypeScript flavour only", "source": "intake"}
  ]
}
```
- `rating`: 0–4 on the scale in `skill-rubric.md`, **his** rating (already lowered for skills unused 3+ years if he
  agreed). `evidenced`: true when at least one `evidence` line could be checked by a tutor. A rating ≥ 2 with
  `evidenced: false` is kept as he said it, and fit calculations count it as 1, showing that they did.
- `canonical`: the matching name in `me/market/taxonomy.json` when one exists (the intake records specific tools,
  e.g. "Playwright", not "UI automation framework"); otherwise `null`, mapped later in `me/career/skill-map.json`.
- `experience_years`: years of relevant work by kind (`qa`, `manual`, `automation`, `lead`), from G2; used for
  seniority fit.
- `category`: one of the categories in `skill-rubric.md` → starter list.
- `source`:
  - `intake` (self-rated with evidence);
  - `module:<id>` (raised by a passed module);
  - `evidence:<file>` (raised by an evidence file).
- Ratings rise only through `module:` or `evidence:` sources after the intake.

## `me/profile/intake-progress.json`
```json
{"sitting": 2, "sittings_done": [1], "cv_read": true, "groups_done": ["G1", "G2", "G3"],
 "current_group": "G4", "asked": ["Q4.1", "Q4.2"], "skipped": ["Q3.7"], "updated": "2027-01-06"}
```
Question and group ids come from `question-bank.md`. `skipped` holds questions he chose not to answer; respect that.
A question goes into `asked` only after its answer has been written to `interview.md` (and any rating to
`skills.json`), so a closed window never loses an answer.

## `me/profile/summary.md`
One page, in his document language, with these headings:
- Who I am
- What I can do (top skills with ratings)
- What I can't do yet
- Constraints
- Where I want to be (1 year, 3–5 years)
- What I think I missed
- How I learn (incl. the involvement profile)
- Open questions

He confirms it at the intake checkpoint.
