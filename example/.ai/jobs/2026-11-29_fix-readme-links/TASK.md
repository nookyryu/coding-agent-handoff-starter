# TASK — Fix dead links in README

- Job id: 2026-11-29_fix-readme-links | Assigned to: coding agent

## Goal
New contributors land on README.md first. Two links there return 404, which makes the project look abandoned. Fix them without changing anything else.

## Acceptance criteria
- [ ] `npx markdown-link-check README.md` ⇒ `0 dead links`
- [ ] `git diff --name-only` ⇒ only `README.md`

## Limits
- Files you may change: `README.md`
- Do not: rewrite sections, add badges, change wording beyond the broken links.

## When finished
Write `REPORT.md` in this folder.
