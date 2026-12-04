# Updating the kit

Read with `00-overview.md` whenever he runs `/update-kit`, or when `/next` finds a phase file missing.

**Build:** `.claude/skills/update-kit/SKILL.md` (`argument-hint: "[check | apply]"`), the first time an update is
needed. It follows this file.

## Phase briefing
Tell him, in about 5 lines:
- **What:** the kit's author may publish improved design versions. This brings them into his kit.
- **Why:** fixes (for example a job site that changed its layout) and new features reach him without starting over.
- **What he does:** reads a short list of what changed and says "go" or "skip" per change.
- **What he gets:** an updated kit. His data and his own changes are kept.
- **Time and usage (estimates):** 10–30 min; small changes ~50–200k tokens.

## When to update
- He asks (`/update-kit check`).
- `/next` needs a phase file that isn't in his copy.
- A source breaks (`03-market.md` → When a source breaks) and he wants to see whether a fixed version exists.
- Optional: at each quarterly re-plan, run `/update-kit check`.

## /update-kit steps
1. **Check:**
   - commit or stash any uncommitted changes first, asking him (the outer repo and `me/`);
   - `git fetch origin` (`origin` is the repo he cloned the kit from);
   - read `CHANGELOG.md` from `origin/main` (`git show origin/main:CHANGELOG.md`);
   - compare its top version with `me/settings.json` → `design_version`.

   If they are equal, say "up to date" and stop.
2. **Show** the entries newer than `design_version`, plus any entries listed as skipped in `settings.json` →
   `design_applied` that he wants to reconsider, in his language. Each entry's "Kit impact" lines say what his
   built kit has to change.
3. **Bring in the design files:**
   - update `main` with `git switch main && git pull --ff-only`;
   - return to `my-kit` and merge it: `git switch my-kit && git merge main`.

   The delivered files (`README.md`, `START-PROMPT.md`, `CHANGELOG.md`, `design/`) now match the new version. Built
   files are untouched by the merge, because `main` never contains them.
4. **Apply each change to the built kit**, one at a time:
   - propose the edit to the skill, agent, script or test the entry names, and show the diff;
   - on "go", apply it and run `uv run pytest`; on "skip", record why in `decisions.md`;
   - after each change, record it in `settings.json` → `design_applied`
     (`{"0.2.0": {"applied": ["…"], "skipped": ["…"]}}`), so an interrupted update resumes without
     re-offering what is done.
5. **Data changes** (an entry says "Data migration"):
   - commit `me/` first, which is the backup (if D04 is "none", say that this backup sits on the same disk, and
     offer to copy `me/` elsewhere first);
   - show what the migration changes, and run it on "go";
   - verify the result: the scripts still read the files, and the tests pass. Then bump `data_version`;
   - if the verification fails, offer to roll back with `git -C me reset --hard <pre-migration commit>`, on his go.
     Git-ignored files such as `market/data/raw/` are not covered; migrations never touch them.
6. **Finish:**
   - set `design_version` to the new version;
   - record "Design update to x.y.z" in `decisions.md`, with the changes applied and skipped;
   - commit `my-kit` ("Update kit to x.y.z") and `me/`;
   - tag the built state: `git tag kit-built-x.y.z`. Setup and each phase build also create such a tag, so "files he
     changed" is always `git diff kit-built-<last> -- .claude kit CLAUDE.md`.

## Your local changes
- **Built files** (skills, agents, scripts, `CLAUDE.md`) are his. Find his own changes with the diff against the
  last `kit-built-*` tag. When an update touches a file he changed, show his version, the update's intent and a
  proposed merge. He decides: keep his, take the update, or merge.
- **Delivered files on `main`:** if he edited a design file and the merge in step 3 conflicts, show both sides and the
  CHANGELOG reason; he decides. Never force-overwrite.
- His earlier design changes (`X-<n>` entries in `decisions.md`) are listed before applying, so nothing he chose is
  lost silently.

## Never touched: me/
- `me/` is his data and a separate git repo. Updates never edit, move or delete anything in it, except:
  - `settings.json` → `design_version`, `design_applied` and `data_version`;
  - a migration he approved in step 5.
- Never push `me/` anywhere except his own remote (D04).

## Done test
- `design_version` matches the top CHANGELOG entry.
- Every new entry was applied or skipped with a reason in `decisions.md`.
- `uv run pytest` passes.
- `git status` is clean in the outer repo and in `me/`.
