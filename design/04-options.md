# Phase: options

Read with `00-overview.md`.

**Build:**
- `.claude/skills/options/SKILL.md` (`argument-hint: "[run | simulate <role>]"`).
- `kit/market/fit.py` with `pytest` tests. It computes strict coverage and the simulation from `me/profile/skills.json`
  and the market database.
  - **Names:** each skill in `skills.json` with a `canonical` uses it. The rest are mapped in
    `me/career/skill-map.json`, `{"<his skill name>": ["<canonical>", ...]}`, which you propose and he corrects.
  - **Output:** compact tables only.

## Phase briefing
Tell him, in about 7 lines:
- **What:** together we list the roles he could realistically reach, now, in 3–6 months and in 12+ months. Each comes
  with how well he fits today, what blocks him, how long closing the gaps would take, the pay band and the demand
  trend. Recommended modern skills (including AI-related ones) are added where the data supports them.
- **Why:** the plan must aim at a target he chose with open eyes, plus a fallback.
- **What he does:** reads the options (about 1 hour), asks questions, and decides: target role(s) and fallback (D10),
  job-search timing (D11), and which modern skills go into the plan (D18).
- **What he gets:** `me/career/options.md` and his decision record.
- **Time and usage (estimates):** 1–2 sessions; about 150–300k tokens.
- **Next:** the detailed learning plan.

## Inputs
- From the profile:
  - `me/profile/skills.json`, `constraints.json`, `goals.md`, `summary.md`;
  - `settings.json` → `involvement`.
- From the market:
  - `me/market/report-*.md`, `salaries-*.md`, `factcheck-*.md` (only safe wording);
  - the database (via `fit.py`).
- Use the latest month's files.

## Three horizons
Build the candidate list from the market segments (archetype × seniority) plus what he named in `goals.md`.

| Horizon | Meaning | Suggested cut-off (show the numbers; he judges) |
|---|---|---|
| **Now** | He can apply today with a fair chance | strict coverage ≥ 25% in a segment with n ≥ 30, and seniority matching his years |
| **3–6 months** | Reachable by closing a few gaps at his weekly hours | coverage ≥ 25% after closing ≤ 3 gaps that fit his hours in 6 months |
| **12+ months** | A bigger move | e.g. SDET, QA lead, AI quality: more gaps, or thin data |

For each candidate position write one block in `options.md`:
- **Role and horizon**, and why it is in that horizon.
- **Fit now:** strict coverage % (n postings).
- **Top blockers:** his missing must-skills, ranked by frequency in that segment.
- **Hours to close:** an estimate per blocker (range, labelled "estimate"), and the total against his weekly hours.
- **Pay band:** median and p25–p75 with n and source; "thin" when n < 30.
- **Demand:** volume now, change since the previous run if known, and forecast support in safe wording only.
- **AI exposure:** `ai_practice` shares in the segment.
- **Involvement match:** see **Involvement vs role demands**.
- **Fits his goals and constraints?** Remote or office, domain, pay minimum, roles he said he'd hate.
- **Risks:** e.g. commercial-experience walls, saturated junior market, thin data.

## Fit: strict coverage
- Per segment, coverage is the share of postings in which **every** must-skill has his rating ≥ 2.
- **Matching rules** (`fit.py`):
  - his rating for a canonical is the highest rating among his skills mapped to it;
  - a canonical he never rated counts as 0;
  - an `evidenced: false` rating ≥ 2 counts as 1, and the table shows how many postings that decided;
  - an OR-entry (`"Selenium|Playwright"`) is met by either;
  - an unknown lower-case must-skill counts as missing unless `skill-map.json` maps one of his skills to it;
  - ratings are used as stored (recency was applied at the intake).
- Also show:
  - "one gap away": the share missing exactly one must-skill, with the most common single blockers;
  - seniority fit: `years_required` against `skills.json` → `experience_years`. Use `automation` years for
    automation, SDET and performance roles, `manual` years for manual roles, `lead` years for lead and manager roles,
    and `qa` years otherwise.
- Report strict numbers only. Never average across skills. Never compare segments with n < 30.

## Gaps and hours
- For each blocker, estimate the hours from his current rating to level 2 (working) and to level 3 (strong). Base the
  estimate on the skill's size and on what he already knows, and state it as a range.
- Mark which gaps the lab project can cover together: one project often closes several gaps at once.

## Salary band
- From `salaries-*.md`: the posting band per segment with n, and Djinni and DOU survey figures per experience band
  with the period and n.
- Show where the band sits against his minimum and target pay, if he shared them.
- Never use Djinni's tier estimate.

## Simulation
For his 2–4 strongest candidate positions, show coverage as gaps close. The order is **greedy**: at each step, add
the missing skill (set to level 2) that raises strict coverage most; ties go to the more frequent must-skill. "≤ 3
gaps" in the horizons means the first three steps of this order.
```
Segment: qa_automation · middle (n = 142)
  now                         18%
  + API automation            31%
  + CI/CD                     44%
  + Docker                    52%
```
These are cumulative and strict, computed by `fit.py simulate`, never estimated by hand.

## Recommended modern skills
After the market phase only. Build one ranked list from:
- the AI-era lens (evidence labels **strong / thin / forecast-only** from `03-market.md`);
- other skills rising in the report;
- safe forecast wording.

For each skill: why (the market number with n, and the forecast line), which candidate positions it helps, hours to a
useful level (estimate), the evidence label, and whether the lab project can carry it.

Examples of what may qualify: AI coding assistants used for testing, agentic test development, LLM evaluation,
quality gates for AI-generated code. Each qualifies only if the evidence supports it; say so when it doesn't.

He picks which skills enter the plan (**D18**).

## Involvement vs role demands
For each candidate position, list what its interviews and daily work typically demand, derived from the segment's
`hands_on_coding` shares, its responsibilities and typical interview formats. Examples:
- live coding or a take-home automation task → `write_code` / `write_tests`: `self`;
- framework design questions → `design`: `pair` or `self`;
- reviewing pull requests → `review_code`: `self`.

Compare this with his involvement profile (D15, first pass). Show each mismatch in one line with its consequence,
e.g. "SDET roles test live coding; your profile says `claude_reviewed` for write_code". He decides: adjust D15, or
accept the risk, or drop that target. Record any change to D15.

## Job-search timing
**D11** is his decision about his life. Present the options neutrally, without ranking them.
- **Search now, in parallel with learning:** income sooner; the weekly hours split between applications and study;
  early market feedback; the risk of rejections from target roles he is not ready for yet.
- **Learn first, search after the readiness gate:** a stronger position when he applies; needs runway; the gate
  criteria decide when.
- **Mixed:** e.g. apply now to roles in the "now" horizon (fallback), and to target roles once the gate is met.

Frame the consequences with his own numbers: runway months, minimum pay, coverage now, and how many postings in his
"now" segments appeared per month. Then ask, record his choice and his reason in his words, and state what it changes:
- whether the plan reserves weekly hours for the search;
- whether the funnel light is on;
- what the readiness gate gates.

## Decision record
Write `me/career/decision.md`:
```markdown
# Career decision · 2027-01-20
- Target: QA automation, middle (3–6 months) — coverage now 18% → 52% after 3 gaps (n = 142)
- Blockers to close: API automation, CI/CD, Docker
- Fallback: manual QA, middle (now) — coverage 41% (n = 96)
- Job-search timing (D11): <his choice> — why: "<his words>"
- Modern skills for the plan (D18): <list with evidence labels>
- Involvement changes (D15): <none / what changed>
- Revisit: at the first quarterly refresh, or earlier if the weekly lights stay red
```
List the blockers by name in `decision.md` (the greedy steps for the target). Mirror D10, D11 and D18 (and any D15
change) into `me/decisions.md`.

## Checkpoint
Ask: **"Which target and which fallback?"** Then settle D11 and D18 if they are still open. Record them, and commit
`me/` and `my-kit`.

## Done test
- `options.md` has at least one position per horizon, or says why a horizon is empty, each with n-backed numbers.
- The simulation tables come from `fit.py`; `uv run pytest` passes.
- `decision.md` exists; `decisions.md` has D10, D11 and D18.
- `phase.done` includes `options`. Suggest a fresh session for the plan.
