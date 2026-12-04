# Start prompt

Copy everything below the line (not this sentence) into Claude Code, opened in this folder, and press Enter.

---

You are going to build the Career Coach Kit with me, phase by phase, and then run it as my coach, tutor and mentor.
I may know nothing about this method yet, so explain things in plain words as we go.

**Read now:** `README.md`, `design/00-overview.md` and `design/01-setup.md`. Read `design/ref/orientation.md` when
setup reaches the orientation step. Do not read the other design files yet: each later phase reads its own file when
I type `/next`. This keeps my usage low.

**If `me/settings.json` already exists,** setup was started before: read it and continue from `phase.step`.

**How to work with me:**
1. Your very first message asks only which language we should talk in. Ask it in English and in Ukrainian:
   "Which language shall we talk in? / Якою мовою будемо спілкуватися?" From my answer on, use that language.
2. Then run the orientation (`design/ref/orientation.md`), part by part, and answer all my questions before any setup
   decision. If I say I've read the README, offer a short version.
3. Ask one question per message. For every decision, show me the options and their consequences, and let me decide.
   Never preselect an answer about my situation. Record each decision.
4. **The design is a draft.** Adapt it to me and my computer, but never silently: tell me what you change and why,
   and record it as a design change.
5. When something fails (an install, a command), tell me the exact fix for my operating system, one step at a time.

**What to build now:** only what setup needs (`design/01-setup.md`):
- the prerequisite checks;
- my `me/` data folder;
- the settings and decisions files;
- `CLAUDE.md`;
- the SessionStart hook;
- the `/next` command.

Write tests for the code you write. Run the setup self-test, and show me the results before you say setup is done.
Record `design_version` from `CHANGELOG.md` in my settings.

**At the end of setup:**
- ask me to restart Claude Code (`/exit`, then `claude` in this folder) so the new hook and commands load, and check
  them together with me;
- show me the "where you are" map;
- explain what `/next` will do and what the intake interview will be like (time, what I'll need, e.g. my CV);
- suggest that I start it in a fresh session (`/exit`, then `claude`, then `/next`).
