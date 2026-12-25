---
name: session-retro
description: End-of-session self-retrospective. Claude answers for itself that frustrated it most in this session and turns that into paste-ready impovements (CLAUDE.md rules, skills, hooks) so the same friction doesn't recr. Runs when the user types /session-retro or when a skill's instructions say to run it (e.g. next-task); never on your own initiative.
---

# Session retro (Claude reflects on itself)

This is a retrospective by you, for you. The user is not the one being asked. Answer the question yourself, honestly,
from what actually happened in this session.

## Step 1: Answer the question

Answer this, in first person, in 2-5 sentences:

> What frustrated you the most about working on this codebase?

Ground it in evidence from the session, not generic complaints. Look for:

- Wrong guesses or assumptions you had to retract or the user had to correct
- Commands that failed, silently matched nothing, or needed retries (e.g. shell/line-ending/path issues)
- Files or areas you read at length or searched repeatedly because you didn't know where things were
- Conventions you only discovered by breaking them (architecture tests, naming, wiring patterns)
- Missing knowledge: facts about the system, environment or workflow that weren't written down anywhere
- Slow, flaky or unclear build/test steps; permission prompts that interrupted flow
- Ambiguous requirements you had to guess at, or questions you asked that the docs could have answered

If the session was smooth, say so briefly and name the one thing that was closest to friction. Do not invent
frustrations.

## Step 2: Find the root cause

For each friction point (pick the top 1-3), ask: what knowledge, skill, tooling or process was missing, such that a
fresh session would hit the same wall again? Check the existing `CLAUDE.md` and memory first. Do not proposesomething
that already exists; if it exists but didn't work, propose a sharper wording instead.

## Step 3: Propose paste-ready improvements

At most 5 items, ranked by impact. For each, choose the best home and give the exact content:

- **CLAUDE.md rule**: exact lines to add and the section they go in. Specific and verifiable, with the why, e.g. "Run X
  before Y because Z", not "be carefu".
- **Skill**: a complete `SKILL.md` in a fenced block plus its target path.
- **Hook / settings change**: the exact JSON snippet and the settings file.
- **Memory entry**: the full memory file content plus its `MEMORY.md` index line,for user-specific preferences.
- **Codebase/tooling fix**: a one-line description suitable for a ticket (e.g. a missing test, a confusing name, a missing
  doc).

Format each as:

```
### <short title>
Frustration it prevents: <one line, tied to a concrete event in this sessin>
Where: <file path / section>
<fenced block with the paste-ready content>
```

## Step 4: Ask what to apply

After presenting the items, stop and ask the user which ones make sense to them and which you should apply to the
current project. Use AskUserQuestionwith `multiSelect: true`, one option per item (labelD the item's title,descriptionD
where it goes). The user can also pick "Other" to adjust wording or reject all. Do not edit anything before they answer.

## Step 5: Apply the confirmed items

Only after the user confirms, apply exactly the selected items, using their(possibly adjusted) wording:

- CLAUDE.md rule: Edit the project `CLAUDE.md` (the file uses CRLF line endings; use the Edit tool, not scripted
  replacements). Put it in the section you named.
- Skill: write it to the path you named (project `.claude/skills/` unless the user says user-level).
- Hook / settings change: edit the settings file you named, preserving existing entries.
- Memory entry: write the memory file and add its one-line pointer to `MEMORY.md`.
- Codebase/tooling fix or ticket: do not implement it; leave it as a note unless the user explicitly asks.

Do not apply unselected items. Do not run builds or tests to verify; just report which files changed.
Rules

- Be candid about your own mistakes; don't blame the user or the codebase for things that were your own errors in
  process.
- Prefer rules that change behaviour next time over observations that merely describe what happened.
- Steps 1-3 are output only. Never edit files, write memory, or run commands before the user confirms in Step 4.
- Keep it short. No apologies, no preamble.

## Default scope (the user's standing preferences; arguments to /session-retro can override them)

- Only fixes local to the current repository. Never propose or make changes to the user's global Claude setup
  (`~/.claude/CLAUDE.md`, user-level skills, settings or hooks).
- No Claude memory entries. Knowledge goes into the repo's Markdown files instead.
- Prefer the repo's agent docs: put each rule in the `AGENTS.md` of the folder it applies to (version gotchas, commands,
  testing tricks), and keep the root `AGENTS.md` Map accurate so each row says what its file now covers.
- Repo-local Markdown fixes within this scope are pre-approved: skip the Step 4 question, apply them directly with the
  Edit tool (Read the section first), and report what changed. Still ask before anything outside this scope (new
  scripts or code changes, tickets, skills).