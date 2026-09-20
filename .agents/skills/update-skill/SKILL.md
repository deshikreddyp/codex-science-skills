---
name: update-skill
description: Modify an existing codex-science-skills skill (csf-flow-postprocess, drug-transport-postprocess, paper-style-rewrite, slurm-job-submission, steady-streaming-postprocess, tex-notes, update-skill itself) or add a brand-new one, then commit and publish the change to the deshikreddyp/codex-science-skills GitHub repo. Use when the user says things like "update this skill", "add X to the skill", "fix the skill", "create a new skill and publish it", or otherwise wants a change to a skill under ~/.claude/skills or ~/.local/share/codex-science-skills saved back to GitHub.
---

# Update & Publish a Codex Science Skill

Edits belong in the canonical checkout, not the `~/.claude/skills` symlinks (those just point here).

- Checkout: `$HOME/.local/share/codex-science-skills`
- Skills live under `.agents/skills/<name>/`
- Remote: `origin` -> `https://github.com/deshikreddyp/codex-science-skills.git`, default branch `main`

## Workflow

1. **Locate and sync the checkout.**
   ```bash
   repo="$HOME/.local/share/codex-science-skills"
   [ -d "$repo/.git" ] || git clone https://github.com/deshikreddyp/codex-science-skills.git "$repo"
   cd "$repo" && git status --porcelain
   ```
   If there are pre-existing local changes unrelated to this task, stop and ask the user before touching anything (do not silently stash or discard work).
   Then `git pull --ff-only` to sync before editing. If the pull fails (diverged history), stop and ask the user how to reconcile — do not force anything.

2. **Identify the target.**
   - Editing an existing skill: open `.agents/skills/<name>/SKILL.md` plus any `references/`, `scripts/`, `assets/`, or `agents/` files it touches.
   - Adding a new skill: create `.agents/skills/<new-name>/` following the structure of an existing skill (`SKILL.md` frontmatter with `name` + `description`, plus `references/`/`scripts/`/`assets/` as needed). After creating it, symlink it in so it's usable immediately:
     ```bash
     ln -sfn "$repo/.agents/skills/<new-name>" "$HOME/.claude/skills/<new-name>"
     ```
   - Also update the skill list in `README.md` when adding or renaming a skill.

3. **Make the edit.** Keep the same conventions as the surrounding skill: concise imperative `SKILL.md` steps, scripts under `scripts/`, background material under `references/`. Don't add simulation results, proprietary data, generated figures, or credentials to the repo.

4. **Validate.**
   ```bash
   python "$repo/scripts/validate_skills.py"
   ```
   If the touched skill has its own tests (e.g. `scripts/test_*.py` inside that skill's folder), run those too.

5. **Show the diff and get confirmation before committing.**
   ```bash
   git -C "$repo" diff -- . ':!*.pyc'
   git -C "$repo" status --porcelain
   ```
   Summarize what changed in plain language. Confirm with the user that it matches what they wanted before staging/committing.

6. **Commit locally.**
   ```bash
   git -C "$repo" add <specific files>
   git -C "$repo" commit -m "<concise, why-focused message>"
   ```
   Never `git add -A`/`.` blindly — stage the specific files that changed.

7. **Publish — always ask first.** Committing locally is reversible; pushing to GitHub is not, and it's visible to anyone with repo access. Before running `git push`, explicitly ask the user to confirm (state the branch and a one-line summary of the commit(s) about to be pushed). Only push after a clear yes.
   ```bash
   git -C "$repo" push origin main
   ```
   If the user only wants the change committed locally for now, stop after step 6 and say so.

8. **Report back.** Give the commit hash/message and, if pushed, confirm it's live on GitHub. If validation failed at step 4, report the failure instead of pushing broken content.

## Notes

- If `git push` is rejected (remote has commits you don't have), run `git pull --ff-only` again and retry; if it still conflicts, stop and ask the user rather than force-pushing.
- Never use `git push --force` or rewrite history on `main` without the user explicitly asking for it.
- This skill is itself part of the repo (`.agents/skills/update-skill/`) — use the same workflow to modify it.
