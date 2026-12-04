# Phase: market

Read with `00-overview.md`. Open the ref files only at the steps that name them:
- `ref/site-facts.md` (sources)
- `ref/qa-taxonomy.md` (skills)
- `ref/extraction-contract.md` (extraction)
- `ref/market-report-outline.md` (report, forecasts, fact-check)

**Build** (this phase is the biggest build step; build in this order, with tests, before running anything):
- **Skill** `.claude/skills/market/SKILL.md`, argument hint `[run | refresh | report | status]`. `refresh` re-runs
  later months and processes only new postings.
- **Agent** `.claude/agents/extractor.md`, with `model:` from `settings.json` → `models.extraction`. Its body is
  `ref/extraction-contract.md` in short form.
- **Code in `kit/market/`:**
  - `common.py`: polite HTTP and salary-text parsing
  - `dou.py`, `djinni.py`; `intl.py` only if D07 is yes
  - `db.py`: the schema below
  - `taxonomy.py`: loads `me/market/taxonomy.json`
  - `keywords.py`: the keyword pass
  - `extract.py`: `export`, `load`, `unknown`, `agree`
  - `report.py`: numbers into Markdown tables
- **Tests:** `pytest` tests per module, run on saved HTML fixtures with no network. The first network step is a
  fixture fetch: one list page and one detail page per source, saved under `tests/fixtures/` (job postings only,
  no personal data). Write the parser tests against them, then build the scrapers.
- **Dependencies:** add `requests`, `beautifulsoup4` and `lxml` to `pyproject.toml`.

## Phase briefing
Tell him, in about 8 lines:
- **What:** a full study of the current QA job market in Ukraine. Every posting on DOU and Djinni in his categories
  is collected and read, and each one is turned into structured facts: job type, level, skills, pay where stated,
  AI-related practice. Pay surveys and public forecasts are added, and the forecasts are fact-checked.
- **Why:** options and the plan must rest on what employers actually ask for now, not on opinions. Every number comes
  with its sample size.
- **What he does:**
  - three or four decisions (D06–D09);
  - waiting while scripts run (no input needed);
  - about an hour reading the report and asking questions.
- **What he gets:** a detailed market report, a salary summary, a forecast brief and its fact-check.
- **Time and usage (estimates):**
  - building: 1–2 sessions;
  - scraping: ~15–30 min of waiting;
  - extraction: ~1–1.5M tokens for ~500 postings, often spread over 2–4 days on Pro;
  - forecasts: 0.3–0.8M.
- **Next:** the options brainstorm.

## Decisions
Ask one at a time, with consequences, from `00-overview.md` → Decision register:
- **D06 — categories.** Show the defaults from **Sources** and ask what to add or drop.
  - Typical additions: `all_keywords` searches on Djinni (SDET, "AI QA", "LLM evaluation", "test lead") and DOU
    categories for adjacent roles (`Analyst`, `Support`, `DevOps`).
  - More categories mean more postings and more extraction usage.
- **D07 — international sources** (yes/no).
- **D08 — extraction model** (Haiku or Sonnet). Every posting is extracted either way.
- **D09 — forecast depth** (brief or full).

Record each in `decisions.md`, and mirror the category list into `me/market/config.json`:
`{"dou": [...], "djinni": {"<name>": {"primary_keyword" | "all_keywords": "..."}}, "intl": false}`.

## Sources
Facts, selectors and endpoints are in `ref/site-facts.md`; follow them exactly.
- **DOU:** category `QA`, plus the adjacent categories from D06.
- **Djinni:**
  - `primary_keyword`: `QA` (QA Manual) and `QA Automation`;
  - `all_keywords` searches from D06.
- **Salary surveys:** Djinni salary statistics and DOU salary statistics (see **Salaries**).
- **International:** only if D07 is yes (see **International**).

## Scraping rules
- Fetch list pages for every configured category; fetch detail pages **only for postings not already stored**.
- Store the category or query that found each posting in `categories` (comma-joined; one posting can be found by
  several queries).
- 1 request per second, a real browser User-Agent, retries: after a 429/503 wait 30 s, then 60 s, and stop after three
  failures. Print progress every 25 postings.
- Write a `snapshots` row per category per run: run id, source, category, time, count.
- **Duplicates across sites:** after scraping, mark a Djinni posting as `dup_of` a DOU posting when both have the same
  normalised company and title within 30 days. Reports count each job once.
- Raw HTML may be saved under `me/market/data/raw/` (git-ignored) for debugging.
- **Stop conditions:** a DOU category returning fewer than half the count its page heading shows; a Djinni query
  whose page 1 has 0 items; any source returning 0 postings. On any of these → stop and follow **When a source
  breaks**.
- **Duplicate rule:** normalise company and title (lower-case; drop punctuation, seniority words and the words
  "remote", "вакансія"). Duplicates are **not** extracted and count once in reports.

## Storage
SQLite at `me/market/data/vacancies.db`:
```sql
CREATE TABLE vacancies (id INTEGER PRIMARY KEY, source TEXT, source_id TEXT, url TEXT, title TEXT, company TEXT,
  categories TEXT, salary_raw TEXT, salary_min INTEGER, salary_max INTEGER, location TEXT, meta TEXT,
  description TEXT, posted_at TEXT, first_seen TEXT, last_seen TEXT, dup_of INTEGER, UNIQUE(source, source_id));
CREATE TABLE extractions (vacancy_id INTEGER PRIMARY KEY REFERENCES vacancies(id), archetype TEXT, seniority TEXT,
  years_required REAL, english TEXT, remote TEXT, company_type TEXT, domain TEXT, salary_usd_min INTEGER,
  salary_usd_max INTEGER, ai_practice INTEGER, hands_on_coding TEXT, leadership_scope TEXT, responsibilities TEXT,
  must_skills TEXT, nice_skills TEXT, notable TEXT, model TEXT, extractor_version TEXT, extracted_at TEXT);
CREATE TABLE vacancy_skills (vacancy_id INTEGER, skill TEXT, required INTEGER, source TEXT);  -- source: llm | keyword
CREATE TABLE snapshots (run_id TEXT, source TEXT, category TEXT, scraped_at TEXT, count INTEGER);
```
- `meta` is JSON: list-page metadata, Djinni JSON-LD extras, and Djinni's tier estimate under `djinni_estimate`, which
  is **never** used as pay.
- `last_seen` is updated on every run, so a refresh can tell which postings closed.

## Keyword pass
- Seed `me/market/taxonomy.json` from `ref/qa-taxonomy.md`: `{"<canonical>": {"category": "...", "aliases": [...]}}`.
  He may edit it at any time.
- Match canonical names and aliases case-insensitively in title and description, with token boundaries meaning "not
  a letter or digit" on either side, so `C#`, `.NET` and `CI/CD` match. Cyrillic aliases match each word as a
  prefix (stems), so inflected forms match too. Store hits in `vacancy_skills` with `source = keyword`,
  `required = NULL`.
- This pass is free (no tokens). It gives "mentioned in X% of postings" for every skill. It cannot tell must from
  nice; the extraction does that.

## Full extraction
Full means every posting with a description longer than 50 characters is extracted. No sample, no cap.
1. **Export:** `uv run python -m kit.market.extract export --batch-size 25` writes
   `me/market/data/extract/in_NNN.jsonl`. Descriptions are cut at 7,000 characters.
   - A posting is exported when it has **no `extractions` row**.
   - Before writing, export deletes every `in_` file whose `out_` is missing or incomplete. Complete means a valid
     line for every input id; their postings are simply exported again.
   - New batch numbers continue after the highest existing NNN.
   So a re-run after any interruption resumes exactly.
2. **Dispatch:**
   - one `extractor` agent per batch file, 3–5 agents at a time;
   - tell each agent its input and output paths and that it must **not** spawn agents;
   - after each wave, ask him to look at `/usage` (only he can see it) and say whether to continue. If he says stop,
     continue another day; nothing is lost.
3. **Load:** `extract load` validates every output line against `ref/extraction-contract.md`:
   - enums are checked;
   - skills are normalised through the taxonomy;
   - unknown skills are kept lower-case.

   Then it upserts `extractions` and `vacancy_skills` (`source = llm`). Invalid lines are listed and not stored, so
   their postings have no `extractions` row and go into the next export.
4. **Unknown skills:** `extract unknown` lists them with counts. With him, add the frequent ones to `taxonomy.json` as
   new canonicals or aliases.
5. **Quality check, `extract agree`:**
   - A random 5% of postings (at least 20) are re-extracted by a fresh `extractor` run with the other model (Sonnet
     if D08 was Haiku; a second Sonnet run if D08 was Sonnet, which measures consistency).
   - Results go into a table `extractions_check` (same columns), never into `extractions`. The main extraction
     always stands.
   - Report agreement for archetype, seniority, `ai_practice`, and must-skill overlap (Jaccard).
   - Also report how far the keyword and extraction skill sets overlap.
   - If archetype or `ai_practice` agreement is below 80%, review that field's wording in the contract with him and
     re-extract the affected postings (delete their `extractions` rows, then export again).
   - Put the agreement numbers in the report.

## Salaries
Write `me/market/salaries-YYYY-MM.md`:
- **From postings:** published USD monthly salaries only, by archetype × seniority, with n, median and range.
  - Use `salary_usd_*` from the extraction first, and the scraper's parsed `salary_min/max` only when the extraction
    has none.
  - A posting's value is the midpoint of min and max. One-sided ranges ("to $X", "from $X") are counted and
    listed separately, not put into medians.
  - Non-USD amounts are noted, not converted.
  - Groups with n < 30 are shown as "thin" and never compared.
- **Djinni statistics** (`ref/site-facts.md`): for `qa_manual`, `qa_automation` and `qa`, by experience. Record what
  employers offer and what candidates ask separately, with the period and n.
- **DOU survey:** QA positions by experience, with the period and n. The salary page is rendered by JavaScript:
  read it in a real browser (he opens it and reads the numbers to you, or use a browser tool if this session has
  one), or use DOU's latest salary-report article, which is a static page that WebFetch can read.
- **Read-out:** where postings, offers and asks agree or differ, and what that means for him (his constraints'
  minimum and target pay, if he shared them).

## International (optional)
Only if D07 is yes:
- Use only the feeds in `ref/site-facts.md` (HN "Who is hiring", Remote OK with attribution, We Work Remotely RSS).
- Keep postings whose titles match QA, test, SDET, quality or eval terms.
- Store them with their own `source` and extract them the same way, but report them in a separate section and never
  mix them into the UA numbers.
- Say plainly that volumes are small and pay scales differ.
- Never scrape LinkedIn, Indeed or Glassdoor.

## AI-era lens
The AI-for-QA group in `ref/qa-taxonomy.md` is a **hypothesis list**, not a recommendation. Measure it:
- `ai_practice` distribution (0–3) by archetype × seniority, with n.
- For each AI-for-QA skill: share of postings mentioning it (keyword pass) and share requiring it (extraction), overall
  and per archetype, with n.
- 10–20 verbatim responsibility lines from postings with `ai_practice` ≥ 2, so he sees what employers mean.
- Change since the previous run, from a refresh onwards.
- Each AI skill gets an evidence label for the options phase. A "relevant segment" is an archetype × seniority
  segment of his candidate roles, and n is the number of postings in that segment:
  - **strong:** required in ≥ 10% of postings in at least one relevant segment with n ≥ 30;
  - **thin:** mentioned, but every relevant segment has n < 30 or a share < 10%;
  - **forecast-only:** absent from postings but supported by fact-checked forecasts.

## Forecasts
Depth per D09; sources and format in `ref/market-report-outline.md`.
- One research pass with WebSearch/WebFetch, on Sonnet, using the fixed source list first.
- Every claim gets a source link, a date, and who said it (a vendor survey is labelled as a vendor survey).
- It must include **how AI changes QA work and hiring** (which tasks shrink, which grow, which new roles appear), and
  what this means for QA in Ukraine.
- Write `me/market/forecasts-YYYY-MM.md`.

## Fact-check
A separate pass, in a fresh session or by an agent that did not write the forecasts:
1. Pick the ~10 headline claims from the forecast brief and the report's top summary.
2. For each claim, open the original source. Do not rely on secondary quotes.
3. Give a verdict: **confirmed** / **partly** / **wrong** / **unverifiable**, with safe wording.
4. Write `me/market/factcheck-YYYY-MM.md` (table format in `ref/market-report-outline.md`).

Only the safe wording may be used in options, the plan and his CV.

## When a source breaks
Follow `ref/site-facts.md` → When this breaks.
- Stop that source and report what still works.
- Never fill gaps with guesses.
- The manual fallback: he pastes 20–40 posting texts into `me/market/data/manual/*.txt`; they are stored as
  `source = manual`, extracted the same way, and labelled as a manual sample in the report.
- Record the breakage in `decisions.md` as a design change if you changed a scraper.

## Outputs
| File | Content |
|---|---|
| `me/market/data/vacancies.db` | All postings, extractions, skills and snapshots |
| `me/market/report-YYYY-MM.md` | The full report (`ref/market-report-outline.md`), with a 10-bullet summary at the top |
| `me/market/salaries-YYYY-MM.md` | Salary read-out with n |
| `me/market/forecasts-YYYY-MM.md` | The forecast brief |
| `me/market/factcheck-YYYY-MM.md` | Verdicts and safe wording |
| `me/market/taxonomy.json`, `config.json` | His editable taxonomy and categories |

## Checkpoint
1. Walk him through the 10-bullet summary, then the sections he cares about.
2. Ask: **"Any questions about the market before we look at options?"**
3. Answer them from the data, with n. Record "Market reviewed" in `decisions.md`, and commit `me/` and `my-kit`.

## Done test
- Every non-duplicate posting with a description longer than 50 characters has an `extractions` row (`extract
  export` finds nothing left).
- `snapshots` has one row per configured category.
- Every number in the report carries n, and no comparison uses n < 30.
- The agreement numbers from `extract agree` are in the report.
- `factcheck-YYYY-MM.md` exists, with a verdict for each headline claim.
- `uv run pytest` passes.
- `phase.done` includes `market`.
