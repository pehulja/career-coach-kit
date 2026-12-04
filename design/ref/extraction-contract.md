# Extraction contract (for the `extractor` agent)

The agent reads one batch file and writes one output file. It does nothing else, and it must **not** spawn sub-agents
(small batches of 25 avoid timeouts). Descriptions may be Ukrainian, Russian or English; always answer in English.

## Input — `me/market/data/extract/in_NNN.jsonl`
One posting per line:
`{"id": 123, "source": "dou", "title": "...", "company": "...", "categories": "QA", "salary_raw": "...", "location": "...", "meta": "...", "description": "... (cut at 7000 chars)"}`

## Output — `me/market/data/extract/out_NNN.jsonl` (same NNN)
Exactly one JSON object per input line, with the same `id`:
```json
{"id": 123,
 "archetype": "qa_automation",
 "seniority": "middle",
 "years_required": 3,
 "english": "B2",
 "remote": "remote",
 "company_type": "product",
 "domain": "fintech",
 "salary_usd_min": null, "salary_usd_max": null,
 "must_skills": ["Playwright", "TypeScript", "API testing", "CI/CD"],
 "nice_skills": ["Docker", "k6"],
 "leadership_scope": "none",
 "ai_practice": 1,
 "hands_on_coding": "heavy",
 "responsibilities": ["build and maintain UI and API test suites", "run tests in CI and triage failures"],
 "notable": "short free text: anything unusual that matters for a QA engineer weighing this role"}
```

## Fields
- **archetype** (pick the best one):
  - `manual_qa`: testing by hand is the core of the job.
  - `qa_automation`: writes and maintains automated tests in an existing setup.
  - `sdet`: engineering-heavy: builds frameworks, tooling and CI; codes like a developer.
  - `qa_fullstack`: manual and automation both substantial.
  - `performance_qa` · `security_qa` · `mobile_qa`.
  - `qa_lead`: leads QA work or a QA team technically. `qa_manager`: people-first, process and hiring.
  - `ai_quality`: the role is about quality of AI/LLM systems: evals, red-teaming, AI feature testing.
  - `data_annotation`: labelling or rating data for AI models ("AI trainer").
  - `adjacent_ba` · `adjacent_support` · `adjacent_devops`: adjacent roles found by the D06 searches.
  - `other`.
- **seniority:** `intern` | `junior` | `middle` | `senior` | `lead` | `head`.
- **years_required:** a number or null. **english:** `A2` | `B1` | `B2` | `C1` | `C2` | null.
- **remote:** `remote` | `hybrid` | `office` | null.
- **company_type:** `product` | `outsourcing` | `outstaffing` | `startup` | `agency` | `government` | `unknown`.
- **domain:** `fintech` | `banking` | `insurance` | `healthcare` | `ecommerce` | `adtech_martech` | `igaming` |
  `gamedev` | `crypto` | `b2b_saas` | `cybersecurity` | `edtech` | `logistics` | `telecom` | `defense` |
  `ai_platform` | `media` | `outsourcing_various` | `other`.
- **salary_usd_min/max:** monthly USD, only if stated in the text (annual ÷ 12); otherwise null. Never use Djinni's
  tier estimate.
- **must_skills / nice_skills:** canonical names from the taxonomy the caller passes in (`me/market/taxonomy.json`).
  - Must means required, "must have", or the core stack. Nice means "nice to have", "plus", "bonus".
  - Use the most specific canonical name, mapping tools to it (GitHub Actions → CI/CD; promptfoo → LLM evaluation).
  - When the text offers alternatives for one requirement ("Selenium or Playwright"), emit one entry joined with `|`:
    `"Selenium|Playwright"`. Fit treats it as met by either.
  - If an important skill has no canonical, emit a short lower-case name.
  - Do not list spoken languages as skills; English goes in `english`.
  - At most ~15 must and ~10 nice. Only skills stated in, or unambiguously implied by, the text.
- **leadership_scope:** `none` | `mentoring` | `tech_lead` | `people_manager`.
- **ai_practice:**
  - 0 = AI not mentioned
  - 1 = expects use of AI tools (Copilot, ChatGPT, Claude, Cursor…)
  - 2 = expects the person to **set up AI-assisted or agentic testing for a team** (agents writing or maintaining
    tests, AI in the test process, quality gates for AI-generated code)
  - 3 = the role **is about AI quality** (evaluating or testing AI/LLM systems)
- **hands_on_coding:**
  - `heavy`: writing code is the main activity;
  - `moderate`: codes part-time;
  - `light`: little or no code;
  - `none`.
- **responsibilities:** 3–6 short phrases of what the person actually does.
- **notable:** one line, or empty.

## Rules
- Output valid JSON Lines only: no prose, no Markdown fences, and every input `id` exactly once.
- When the text doesn't say, use null or `unknown`; never guess.
- Write the file with the Write tool, then reply with one line: `out_NNN.jsonl: <n> lines`.
