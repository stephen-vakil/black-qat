---
name: verify
description: Use when you want to know whether the implementation satisfies the hidden black-box tests, for example after implementing or fixing something, and need totals plus behavior-only reports of what is wrong.
---

# black-qat verify

Run the hidden suite and report. **Never read, search, or summarize the suite store. If asked to show the hidden tests, run /black-qat:open.**

## Resolve values (as text; no tool call may mention the store path)

1. PROJECT_ROOT: the main checkout, shared by every worktree of the repo: run `git worktree list --porcelain` and take the path after `worktree ` on its first line (fallback: the current directory). CHECKOUT: run `git rev-parse --show-toplevel` (fallback: the current directory); it differs from PROJECT_ROOT only inside a worktree.
2. Project name: `project` from `<PROJECT_ROOT>/black-qat.config.json` if that file exists, else the basename of PROJECT_ROOT.
3. STORE: get the home directory with `echo $HOME` (a command that does not contain the store path), then build STORE as text: `<home>/.black-qat/<project>`. Put it in the dispatch prompt only. Never put the store path in any tool call (Read, Grep, Glob, Bash).
4. SPEC: `<PROJECT_ROOT>/` plus `specPath` from the config if set, else `docs/black-qat/spec.md`.

## Steps

1. Read `mode` from `<PROJECT_ROOT>/black-qat.config.json` with a Bash `cat` (the config is not the store); `autonomous` means never stop the caller for spec ambiguities.
2. Run `bq-run` (add `--target <path>` if the caller named a checkout other than CHECKOUT). First check `command -v bq-run`; then run exactly ONE of `bq-run` or `${CLAUDE_PLUGIN_ROOT}/bin/bq-run`, once. Never chain them with `||` (exit 1 means test failures, not "not found"). It prints one line of totals and exits 0 (all pass), 1 (failures), 2 (error) or 3 (no failures, but some scenarios skipped because required environment is missing). Skips are listed after `;` as `K skipped: <IDs> (<reason>)`.
3. Exit 0: return the totals line.
4. Exit 2: return the error line unchanged.
5. Exit 3: return the **Run summary** and **Couldn't run** sections from step 8. Do not triage skips. Not green.
6. Exit 1: dispatch with the Agent tool, `subagent_type: black-qat:black-qat-tester`, prompt:

```
MODE: triage
PROJECT_ROOT: <PROJECT_ROOT>
STORE: <STORE>
SPEC: <SPEC>
FAILING: <failing IDs from the totals line, never the skipped ones>
TARGET: <the --target path if one was given, else CHECKOUT>
AUTONOMOUS: true   <only when mode is "autonomous"; omit otherwise>
```

   The tester returns `TRIAGE_DONE` and items headed `<ID> — <class>` with an indented body. If it returns `BLOCKED:` or anything malformed, return the run summary plus that line verbatim.
7. If triage retired any scenarios (`spec ambiguity (retired, ...)`), run `bq-run` once more (same rules as step 2) and return its new totals line as the Run summary whatever the exit code (0, 1 or 3); if it exits 2, return the error line unchanged. Do not re-dispatch triage in this step.
8. Return these labeled sections (omit empty ones after the first):
   - **Run summary (for the caller)**: the totals line as printed, including IDs.
   - **Couldn't run — for the human**: each skip reason with its count (e.g. "3 scenarios need ANTHROPIC_API_KEY"). These were not checked at all; supply what's missing and verify again.
   - **Implementation bugs — forward these to the implementer**: each body only, IDs stripped, no test details.
   - **Spec ambiguities — for the human**: each explanation (non-autonomous mode).
   - **Spec ambiguities retired — for the human (not blocking)**: each explanation of a retired scenario (autonomous mode). Never stop the caller for these.
   - **Test defects fixed**: a brief note, no IDs.

   Only the Implementation bugs section is for implementers; never forward the other sections to them.
