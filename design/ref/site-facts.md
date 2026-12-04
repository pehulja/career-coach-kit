# Site and tool facts

Every fact below was checked live on the date shown. Sites change without notice. If something no longer matches,
use the last section, **When this breaks**, and update this file in your kit (or report it to the kit's author).

## DOU — jobs.dou.ua (verified 2026-12-04)
- **Category list:** `https://jobs.dou.ua/vacancies/?category=QA`. The page heading shows the open count; it read
  "211 вакансій в категорії QA" on 2026-12-04. Other categories exist for adjacent roles, among them `Analyst`,
  `DevOps`, `Support`, `Security`, `AI/ML`, `Product Manager` and `Project Manager`.
- **First page:** 20 postings as `li.l-vacancy`. Inside each:
  - `a.vt` holds the title and the detail URL. The id is the number in `/vacancies/<id>/`.
  - `a.company` holds the company.
  - `.salary` and `.cities` appear only when published, so they are often missing.
- **More postings:** POST to `https://jobs.dou.ua/vacancies/xhr-load/?category=QA` with these form fields:
  - `csrfmiddlewaretoken`: read it from `CSRF_TOKEN = "..."` in the first page's HTML;
  - `count`: how many postings you already have.

  Send the headers `Referer: <first page URL>` and `X-Requested-With: XMLHttpRequest`. The JSON reply has `html`
  (40 more `li.l-vacancy`), `last` (true on the final batch) and `num`. Stop when `last` is true or a batch is empty.
- **Detail page:**
  - the description is `.b-typo.vacancy-section`;
  - the posting date is `.l-vacancy .date`;
  - `.l-vacancy .place` may be missing.

  Fetch details only for postings not already stored.
- **Salaries:** a salary in the list text such as `$2000–3000` is real. Most postings publish none.

## Djinni — djinni.co (verified 2026-12-04)
- **Keyword lists:** `https://djinni.co/jobs/?primary_keyword=<kw>&page=N`, about 15 postings per page as
  `[id^=job-item-]`.
  - `primary_keyword=QA` → page title "Jobs QA Manual".
  - `primary_keyword=QA Automation` → "Jobs QA Automation".
- **Free-text searches for adjacent roles:** `all_keywords=<term>`. Examples checked: `SDET` (3 postings on the check
  date), `LLM`. Expect small counts for AI-quality terms and report them as thin.
- **Paging trap:** past the last page Djinni silently drops the filter and serves the whole job feed. A filtered list's
  title is "Jobs QA Automation – Djinni"; past the end it becomes "Jobs at Djinni – Djinni". Stop paging when the page
  `<title>` differs from page 1's title, or when a page adds no new ids.
- **List item:**
  - the detail link is `a.job_item__header-link` and the title is `h2`;
  - an employer-published salary appears as text like `$5000-7000` or `to $20000`;
  - otherwise Djinni shows only a relative tier, which is **not** a salary.
- **Detail page:** schema.org `JobPosting` JSON-LD in `script[type="application/ld+json"]`, with:
  - `title`, `description`, `datePosted`, `validThrough`
  - `hiringOrganization`, `experienceRequirements.monthsOfExperience`
  - `applicantLocationRequirements`, `jobLocation`, `employmentType`, `category`, `industry`
  - sometimes `estimatedSalary`

  The HTML description is `.job-post__description`.
- **`estimatedSalary` is Djinni's band for the posting's tier, NOT the employer's salary.** Keep it as metadata and
  never report it as pay.

## Salary sources (verified 2026-12-04)
- **Most UA postings publish no salary,** so pay comes from surveys and postings' published numbers, always with the
  number of data points (n). Never compare groups with n < 30.
- **Djinni salary statistics** (`https://djinni.co/salaries/`): a filter form with `category`, `exp`,
  `english_level`, `region`, `work_format` and `employment`. Category values include `qa`, `qa_manual`,
  `qa_automation` and `qa_hardware`. The page has two sections:
  - `#jobs_salaries`: what employers offer;
  - `#candidates_salaries`: what candidates ask.

  Report both, labelled. Read it with WebFetch or by hand in the browser.
- **DOU salary statistics** (`https://jobs.dou.ua/salaries/`): DOU's survey, by position and experience, including QA
  positions. The page is rendered by JavaScript, so a plain HTTP request (and WebFetch) gets no numbers: read it in
  a real browser, or use DOU's latest published salary-report article covering QA (a static page). Record its
  survey period and n.

## International feeds (only if decision D07 is "yes"; verified 2026-12-04)
- **HN "Who is hiring":** `https://hn.algolia.com/api/v1/search_by_date?tags=story,author_whoishiring` lists the
  monthly threads; the latest checked was "Ask HN: Who is hiring? (December 2026)". The comments are the postings:
  fetch them with `https://hn.algolia.com/api/v1/items/<id>`. Mostly US product companies; filter for QA, SDET,
  test and AI-evaluation terms.
- **Remote OK:** `https://remoteok.com/api` (JSON). Its first element is a legal notice: link back to Remote OK and
  name it as the source, or access is suspended. Follow it in any report.
- **We Work Remotely:** public RSS feeds such as `https://weworkremotely.com/remote-jobs.rss`.
- **Never scrape LinkedIn, Indeed or Glassdoor.** Their terms forbid it, and logins put his own account at risk.
- Expect small QA volumes from these feeds and say so in the report.

## Claude Code (verified 2026-12-04 against code.claude.com/docs)
- **Plans and install:**
  - Claude Code needs a Pro plan or higher; the free plan has no Claude Code.
  - Install on Windows (PowerShell): `irm https://claude.ai/install.ps1 | iex`.
  - Install on macOS: `curl -fsSL https://claude.ai/install.sh | bash` (or `brew install --cask claude-code`).
  - Git for Windows is recommended. It provides Git Bash; without it, Claude Code uses PowerShell.
- **Project skills:** `.claude/skills/<name>/SKILL.md`, invoked as `/<name>`. Frontmatter fields: `description`,
  `argument-hint`, `model`, `allowed-tools`, `disable-model-invocation`, `context: fork`, `agent`.
- **Agents:** `.claude/agents/<name>.md`. The `model` field takes `sonnet`, `opus`, `haiku`, a full model id or
  `inherit`. Agents run with their own context; their usage still counts against his plan.
- **Hooks:** go in `.claude/settings.json`.
  - `SessionStart` output on exit 0 is added to Claude's context.
  - Use the **exec form** for Python, with no shell: `"command": "uv", "args": ["run", "kit/track/session.py",
    "status", "--brief"]`. The executable must be a real program, not a `.cmd` shim.
  - On Windows, the shell form uses Git Bash when installed, otherwise PowerShell.
- **Checking usage:** `/usage` shows plan usage bars and what used them.
- **Saving usage:**
  - start a fresh session per phase or day, and use `/clear` between unrelated tasks;
  - Haiku or Sonnet agents for bulk work;
  - keep `CLAUDE.md` short and put long instructions in skills.
- **Limits:** Pro and Max have a 5-hour usage window and weekly limits. The exact allowances are not published in the
  Claude Code docs, so read `/usage`.

## uv (verified 2026-12-04 against docs.astral.sh/uv)
- **Install on Windows (PowerShell):** `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`.
- **Install on macOS:** `curl -LsSf https://astral.sh/uv/install.sh | sh`.
- **Running code:** `uv run <script or module>` in a folder with `pyproject.toml`. It creates `.venv` next to the file,
  installs the dependencies, and downloads a suitable Python if none is found (set `requires-python = ">=3.11"`). He
  never activates a venv or installs Python by hand.

## When this breaks
| Symptom | Likely cause | What to do |
|---|---|---|
| A list returns 0 postings, or far fewer than the page heading says | Markup or class names changed | Stop. Open the page in the browser, compare it with the selectors above, update the scraper and this file, re-run |
| DOU `xhr-load` returns 403 or HTML instead of JSON | CSRF token or headers changed | Re-read the token from a fresh first page; check the headers; slow down |
| Djinni returns the same postings for every keyword | Filter parameter renamed | Check the URL the site builds when you filter in the browser |
| 429 or 503 errors | Too fast | Keep 1 request per second; after a 429/503 wait 30 s, then 60 s; resume later |
| Salary page shows no numbers | JavaScript rendering | Read it in a real browser, or use the static salary-report article; record the numbers with source, date and n |
| A source is gone or blocked | Site policy | Manual fallback: he pastes 20–40 posting texts into `me/market/data/manual/` and the same extraction runs on them; the report labels them as a manual sample |
