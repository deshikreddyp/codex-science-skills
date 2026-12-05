---
name: initialize-workspace
description: Initialize or retrofit a lean, Git-first Codex workspace from a user-provided problem statement and optional local resources. Use when the user asks to start, bootstrap, initialize, or add a durable agent harness to a new, empty, or existing project. Create only the useful project guidance and state files; optimize for low recurring context cost. Do not use for ordinary feature work in an already configured workspace.
---

# Initialize Workspace

Turn the user's problem statement and optional resources into the smallest reliable Codex workspace. Perform the initialization; do not return a tutorial unless requested.

## Inputs

Accept:

- A problem statement, desired outcome, or project brief.
- Optional files, folders, URLs, requirements, examples, or other resources.
- Optional constraints such as stack, format, deadline, or required deliverables.

Infer low-risk details from available evidence. Ask only when a missing decision would materially change the initial structure or make an action unsafe. Do not require the user to understand workspace-harness terminology.

## Workflow

### 1. Inspect without modifying

- Determine the workspace root and whether Git is initialized.
- Inspect `git status` when available.
- Inventory relevant files, including hidden configuration and existing guidance.
- Identify authoritative inputs, likely deliverables, generated artifacts, and secrets or large files that must not be committed.
- Preserve all existing user work. Treat a nonempty or dirty workspace as user-owned.

For an empty workspace, treat the user's problem statement and supplied resources as the initial source of truth.

### 2. Establish Git safety

- Initialize Git before creating project files when no repository exists.
- Create or update `.gitignore` only from evidence about the project; do not add speculative stack-specific entries.
- Never configure a remote, push, publish, create a PR, or change branches unless explicitly requested.
- Never discard, rewrite, or silently include unrelated user files.
- In a new or clean workspace, make one coherent baseline commit after verification when Git identity and permissions allow it.
- In an existing dirty workspace, do not commit unrelated or previously untracked material. Leave the skill-created changes reviewable and report their status.

### 3. Derive the minimal harness

Create only files that solve a present need:

- `README.md`: create for a new project; summarize purpose, current state, and known setup or usage.
- `PROJECT_BRIEF.md`: create when the user's problem statement, scope, constraints, sources, and definition of done need a durable home. Keep it to roughly one page.
- `AGENTS.md`: create or improve for durable repository guidance. Keep it lean.
- `TODO.md`: create only when work spans multiple meaningful tasks or sessions.
- `MEMORY.md`: create only when durable decisions or facts cannot be inferred reliably from source, tests, configuration, or the project brief.
- `DIARY.md`: create only when the user needs concise handoff across conversations, devices, or collaborators.
- `docs/plans/`: create only when a current milestone is complex enough to require a separate execution plan.
- Artifact-specific provenance or build notes: create only when traceability or a nontrivial build justifies them.

Do not create auxiliary guides, duplicated summaries, placeholder directories, or empty state files.

### 4. Write a lean `AGENTS.md`

Target approximately 500–1,500 tokens and stay below that range when possible. Include only instructions likely to matter across many tasks:

- Project objective.
- Short repository map for non-obvious important paths.
- Source-of-truth hierarchy when multiple inputs exist.
- Exact setup, build, test, lint, render, or validation commands that are known to work.
- Project-specific constraints and prohibited actions.
- Required evidence for completion.
- Minimal rules for updating `TODO.md`, `MEMORY.md`, and `DIARY.md` if those files exist.

Do not include project history, completed-task logs, generic agent advice, speculative commands, detailed rare workflows, or content already clear from `README.md` or `PROJECT_BRIEF.md`.

Use nested `AGENTS.md` files only when a subtree has genuinely different commands or rules. Do not create them preemptively.

### 5. Keep state files economical

If `TODO.md` is justified, organize it around current work such as `Now`, `Next`, and `Blocked`. Give tasks observable completion conditions; omit a long completed-work archive.

If `MEMORY.md` is justified, record only:

- The current stable baseline.
- Durable decisions with brief rationale.
- Constraints future work must preserve.
- Material unresolved decisions.

Date the memory. Do not use it as a chronological log or duplicate Git history, TODO status, source text, or externally volatile facts.

If `DIARY.md` is justified, keep it as a compact conversation-level handoff log:

- Give each entry a date and the exact conversation or thread ID when the environment exposes one; never invent an ID.
- Add a one-sentence summary and no more than five bullets containing only durable decisions, source-status changes, unresolved blockers, or information needed to resume the work.
- Link to detailed notes, reviews, or artifacts instead of copying them into the diary.
- Do not use the diary as a transcript, task queue, completed-work log, or substitute for Git history.
- Keep the diary below roughly 1,500 words. When it approaches that size or accumulates about ten entries, intelligently consolidate the oldest entries into one short historical summary. Preserve their thread IDs, durable decisions, unresolved blockers, and useful links; remove superseded and repetitive detail.

### 6. Optimize recurring context cost

- Put only durable, frequently applicable guidance in `AGENTS.md`.
- Keep detailed sources in their original files and point to them by path.
- Keep milestone-specific reasoning in a task plan, not permanent guidance.
- Prefer exact routing information over copied content.
- Do not instruct future agents to read the entire repository or every reference before each task.
- Prefer deterministic tests, linters, schemas, hooks, and validation scripts over repeated prose rules when such automation already exists or is clearly warranted.
- Do not add skills, plugins, MCP servers, hooks, subagent configuration, or project-level Codex configuration unless the project currently requires them or the user requests them.

### 7. Verify the initialization

- Check that created files contain no template markers, invented commands, secrets, or contradictions.
- Confirm documented paths and commands against the workspace.
- Run the smallest safe relevant check when a working skeleton was created.
- Review `git diff` and `git status` for accidental or unrelated changes.
- Ensure the harness reflects the user's problem statement and supplied resources without pretending unresolved choices are settled.

### 8. Hand off concisely

Report:

- Files created or changed and why each exists.
- Git initialization and commit status.
- What was verified and what could not yet be verified.
- Any material unresolved decision.
- The single best next prompt or task.

Do not restate the contents of every created file.

## Completion Standard

Initialization is complete only when the workspace is protected by Git where possible, the minimum durable context exists, the guidance is internally consistent, and the user can begin the first substantive task without repeating the project foundation.
