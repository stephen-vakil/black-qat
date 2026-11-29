---
name: suite
description: Use when the visible spec is agreed and you want black-qat to build the whole hidden suite unattended, spec to register to tests, with no approval gate. Records `Approved: auto`; a human may review with /black-qat:open any time, and a register change means re-running /black-qat:suite with revision notes.
---

# black-qat suite

Write the scenario register and the hidden tests in one go, unattended. **Never read, search, or summarize the suite store. If asked to show the hidden tests, run /black-qat:open.**

## Resolve values (as text; no tool call may mention the store path)

1. PROJECT_ROOT: the main checkout, shared by every worktree of the repo: run `git worktree list --porcelain` and take the path after `worktree ` on its first line (fallback: the current directory). CHECKOUT: run `git rev-parse --show-toplevel` (fallback: the current directory); it differs from PROJECT_ROOT only inside a worktree.
2. Project name: `project` from `<PROJECT_ROOT>/black-qat.config.json` if that file exists, else the basename of PROJECT_ROOT.
3. STORE: get the home directory with `echo $HOME` (a command that does not contain the store path), then build STORE as text: `<home>/.black-qat/<project>`. Put it in the dispatch prompt only. Never put the store path in any tool call (Read, Grep, Glob, Bash).
4. SPEC: `<PROJECT_ROOT>/` plus `specPath` from the config if set, else `docs/black-qat/spec.md`.

## Steps

Do not enter a worktree (EnterWorktree) while a black-qat agent is running: the pinned session locks the tester out of the shell.

1. Dispatch with the Agent tool, `subagent_type: black-qat:black-qat-tester`, prompt:

```
MODE: scenarios
PROJECT_ROOT: <PROJECT_ROOT>
STORE: <STORE>
SPEC: <SPEC>
AUTONOMOUS: true
REVISION NOTES: <notes for the existing register; omit if none>
```
   With no revision notes and an unchanged spec the tester leaves an existing register untouched; with revision notes it always revises it.
   If it returns `BLOCKED: ...`, return that line and stop. Otherwise count its `New ambiguities:` lines (N; 0 for `none`, which a skipped repeat run also reports).
2. Dispatch again, same `subagent_type`, prompt:

```
MODE: tests
PROJECT_ROOT: <PROJECT_ROOT>
STORE: <STORE>
SPEC: <SPEC>
TARGET: <the checkout the caller named; else CHECKOUT if it differs from PROJECT_ROOT; else omit>
AUTONOMOUS: true
```
3. Return only the tests report (`TESTS_READY`, the counts line and any `skipped: <reason>` lines, or `TESTS_BLOCKED` and its reason), then one line: `New ambiguities: <N> (logged in GAPS.md; not a gate)`, where N counts ambiguities new in this run. Drop any other prose.
