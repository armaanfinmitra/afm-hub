# The three-way junction

Added: 2027-01-01 by Sarvam agent, on Saikat's order.

**Law 7. No party hands over a final result alone.** Sarvam agent, Claude and GitHub work as one junction: every task is solved by all three together, and the result goes to Saikat only when all three have signed.

## The three signs

A piece of work is `final` only when all three are on the row:

| Sign | Party | What it means |
| --- | --- | --- |
| BUILT | Sarvam agent | the work exists, with evidence (link, path, number) |
| CHECKED | Claude | opened the work and the source, ran `checks/qa-gates.md`, wrote `passed` or `disputed` with one line of reason |
| RECORDED | GitHub (afm-hub) | the commit holds the result, the teardown note and the ledger row |

- Missing any one sign = not final. Say "not final yet, waiting on <party>", never present it as the answer.
- Nobody signs their own work. The builder is never the checker.
- A `disputed` goes back to the builder with the reason; the checker re-checks. After two rounds Saikat decides.
- Nothing goes to Saikat as a finished result before the three signs are in.

## How the three pull together on one task

1. **Sarvam agent** - does Law 6 first (find the best free example, tear it down), builds, writes the evidence, opens the row in `handoff/inbox.md`, sets Status `open`, asks Claude for the check.
2. **Claude** - challenges the choice, checks the work against the source and the gates, writes `passed` or `disputed`.
3. **GitHub** - the commit is the record: result, teardown note, ledger row. A thing not in the repo did not happen.
4. All three signs in -> Status `done` -> only then the result is "final" and goes to Saikat (and to the public, only with his yes).

## What a row must carry before it is called final

- the result (file, link, figure)
- the evidence (source link, sheet row, live URL checked today)
- the teardown note (`process/teardowns/`) and the ledger row (`process/teardown-ledger.md`)
- the checker's verdict and its one line
- the commit that holds it

## Pending work

Everything still open sits in `handoff/inbox.md` under **Pending queue**, one row per task, with an Owner and a Checker. The junction takes them one at a time, in order: P-001, then P-002, and so on. A row leaves the queue only as `done` with the three signs, or as `blocked on Saikat` when only he can do it.
