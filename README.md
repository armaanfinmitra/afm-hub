# afm-hub

The junction for Armaan FinMitra. Three parties work here on the same business, and each one can read and correct the other's work.

| Party | Job |
| --- | --- |
| Sarvam agent | builds, runs, automates, researches, reports |
| Claude | reviews, challenges, second-checks, writes long-form |
| GitHub (this repo) | the junction itself: state, handoff, decisions, checks |
| Saikat Das (owner) | final yes on anything that goes public |

## Read order (every session, every party)

1. `AGENTS.md` - the rules
2. `state/current.md` - what is true today
3. `handoff/inbox.md` - what is open, who owns it, who checks it
4. `decisions/log.md` - what is already decided; do not re-decide it
5. `checks/qa-gates.md` - the gates a checker runs
6. `process/reverse-engineer.md` - Law 6, the rule that starts every task
7. `process/junction.md` - Law 7, the three-way sign-off

## How a piece of work moves

request -> claim -> do -> check by someone else -> PASS or DISPUTED -> fix -> close

A mistake is marked `DISPUTED` with a one-line reason and stays in the log. Nothing is deleted.

## What is NOT here

Secrets. This repo is public: no client name, phone number, policy number, sheet ID, token or webhook. Say "the lead sheet", not its ID. Client data stays in the private sheet and in Zoho Bigin.

## Files

- `AGENTS.md` - shared rules, for every agent
- `CLAUDE.md` - entry point for Claude
- `state/current.md` - the dated snapshot of the business
- `handoff/inbox.md` + `handoff/TEMPLATE.md` - the work queue
- `decisions/log.md` - decisions and who decided them
- `checks/qa-gates.md` + `checks/banned-words.txt` - the checker's checklist
- `process/ownership.md` - who builds, who checks, where it is stored
- `process/reverse-engineer.md` - Law 6: find the best free example, tear it down, copy it
- `process/teardown-ledger.md` + `process/teardowns/` - one row and one note per task
- `process/junction.md` - Law 7: the three signs - BUILT, CHECKED, RECORDED
- `.github/workflows/hub-guard.yml` - automatic scan for secrets and banned wording

## Setup once


1. Create the repo `afm-hub` on GitHub as public.
2. Upload this folder (Add file -> Upload files, drag the whole folder).
3. Claude: connect the repo so it can read and commit.
4. Sarvam agent: in the GitHub App installation, tick afm-hub.
5. Write the first row in `handoff/inbox.md`.
