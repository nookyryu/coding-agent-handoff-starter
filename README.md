# coding-agent-handoff-starter

**TASK.md and REPORT.md templates for handing work to coding agents — and checking the result.**

Works with any agent that reads Markdown instructions: Claude Code, OpenAI Codex, Cursor, Gemini CLI, Aider, Copilot agents.

The problem this solves: an agent says "done", but the tests never ran, it edited files it shouldn't have, or nobody can tell what was actually checked. Two small files fix most of that:

- **`TASK.md`** — what to achieve, why, hard limits, and *how the result will be checked*. Not step-by-step instructions.
- **`REPORT.md`** — what changed, and **evidence for every acceptance criterion**: the command that was run and its real output. No evidence, no "done".

## Quickstart (5 minutes)

1. Copy `templates/TASK.md` into your repo as `.ai/jobs/<date>_<short-name>/TASK.md`.
2. Fill in **Goal**, **Acceptance criteria** (written as `how to check ⇒ expected result`) and **Limits** (which files may change).
3. Tell your agent: *"Do the task in `.ai/jobs/<folder>/TASK.md`. When finished, write `REPORT.md` in the same folder using `templates/REPORT.md`."*
4. Review: re-run at least one check from the REPORT yourself and look at the diff. Trust, but verify.

See `example/` for a complete, small task and the report an agent wrote for it.

## Writing acceptance criteria that agents can't fake

| Weak | Checkable |
|---|---|
| "Fix the links" | `npx markdown-link-check README.md` ⇒ `0 dead links` |
| "Make tests pass" | `npm test` ⇒ all pass, **including a new test for the empty-email case** |
| "Don't break anything" | `git diff --name-only` ⇒ only files under `docs/` |

## Rules that make this work

1. **Evidence or it didn't happen.** If a check couldn't be run, the report says so and the status is `PARTLY DONE`.
2. **Limits are explicit.** Parallel agents never touch the same files.
3. **Risky steps stop at a person.** Publishing, deleting, deploying and spending are proposals in the report, not actions.

## Want the full setup?

This starter is the core of a larger system I use to run several agents across about a dozen projects: a constitution with three rule levels, review and self-improvement skills, a lessons file that turns repeated mistakes into rules, and an "owner queue" for unattended runs. That full kit is a paid product — **disclosure: I sell it** — [AI Company Kit on Payhip](https://payhip.com/b/j8u40). Everything in this repo is free to use under the MIT license.

---
*This repository was created with AI assistance.*
