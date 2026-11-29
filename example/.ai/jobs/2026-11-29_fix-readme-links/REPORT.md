# REPORT — Fix dead links in README

- Done by: coding agent | Status: DONE

## Result
Two links pointed to pages that moved. Updated both to their current URLs. No other text changed.

## Files changed
- README.md

## Evidence
| Criterion | What I ran / did | Real result (quote the output) |
|---|---|---|
| 0 dead links | `npx markdown-link-check README.md` | `12 links checked. 0 dead links.` |
| Only README changed | `git diff --name-only` | `README.md` |

- Could not check (and why): nothing

## Did it differently from the task? Why?
No.

## Questions or proposals
The CONTRIBUTING link in `docs/setup.md` is also dead. Not fixed (outside the allowed files) — proposed as a separate task.
