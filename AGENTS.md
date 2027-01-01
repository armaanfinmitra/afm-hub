# AGENTS.md - shared rules

Read this first, every session. It beats any habit.

## Five laws

1. **The hub is the truth.** If it is not in afm-hub, it did not happen. State, handoff and decisions live here, not in a chat window.
2. **Every change has an owner and a checker.** The one who wrote it is never the one who checks it. One of the other two parties checks.
3. **Evidence or nothing.** Every claim carries a link, a file path or a number. No invented figure, no "I think".
4. **A mistake is marked, not deleted.** Set the row to `DISPUTED`, write the reason in one line, fix it, re-check. The trail stays.
5. **No secrets, ever.** Public repo: no client name, phone, policy number, sheet ID, token or webhook.

7. **No party gives a final result alone.** Sarvam agent, Claude and GitHub are one junction: every task is solved by all three, and the result goes to Saikat only when all three have signed - BUILT (Sarvam agent), CHECKED (Claude), RECORDED (GitHub). Missing one sign means "not final yet". Rule and steps: `process/junction.md`.

## Roles

- **Sarvam agent** - executes: files, scripts, Google Sheets and Apps Script, cron, research, data, reports.
- **Claude** - reviews: second-checks numbers, copy and compliance, challenges a weak decision, writes long-form.
- **GitHub** - stores and versions: every change has a commit, so a wrong change can be traced and reverted.
- **Saikat** - the owner. Final yes on anything public. Gets a result only when the three signs are in.

## Handoff protocol

1. **Request** - add a row to `handoff/inbox.md`: ID, From, To, What, Evidence, Due, Status `open`.
2. **Claim** - the receiving party sets Status `claimed` and fills Owner.
3. **Do** - the work, with its result linked in Evidence.
4. **Check** - a party that is not the Owner reads `checks/qa-gates.md` and writes `passed` or `disputed`.
5. **Dispute** - Status `disputed` plus the reason in one line. The Owner fixes and the Checker re-checks. After two rounds, Saikat decides.
6. **Close** - Status `done`. If a rule changed, add a line to `decisions/log.md`.

## Needs the owner's yes before it goes out

A post, an email to a client, a site change, a form change, a payment, a repo push. Draft it, set Status `needs-owner-yes`, and wait. No auto-publish.

## Compliance gate (non-negotiable)

IRDAI / AMFI / RBI / TRAI / DPDP: no promise of returns or of approval, no invented number, consent line present, ARN and disclaimer footer on anything published.

## Update rule

Edit the file in place, change the date line at the top, and put one line in `decisions/log.md` only if a rule changed. Do not rewrite the whole file.