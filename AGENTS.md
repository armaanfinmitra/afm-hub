# AGENTS.md - shared rules

Read this first, every session. It beats any habit.

## Laws

1. **The hub is the truth.** If it is not in afm-hub, it did not happen. State, handoff and decisions live here, not in a chat window.
2. **Every change has an owner and a checker.** The one who wrote it is never the one who checks it. One of the other two parties checks.
3. **Evidence or nothing.** Every claim carries a link, a file path or a number. No invented figure, no "I think".
4. **A mistake is marked, not deleted.** Set the row to `DISPUTED`, write the reason in one line, fix it, re-check. The trail stays.
5. **No secrets, ever.** Public repo: no client name, phone, policy number, sheet ID, token or webhook.
6. **Best first, then reverse-engineer.** Before any work starts, find the best free example of that exact work, take it apart, and copy its proven structure. Rule and steps: `process/reverse-engineer.md`. Note in `process/teardowns/`, row in `process/teardown-ledger.md`. No note, no `done`.

7. **No party gives a final result alone.** Sarvam agent, Claude and GitHub are one junction: every task is solved by all three, and the result goes to Saikat only when all three have signed - BUILT (Sarvam agent), CHECKED (Claude), RECORDED (GitHub). Missing one sign means "not final yet". Rule and steps: `process/junction.md`.
8. **One task, three hands, whichever door it comes through.** Saikat can give any task in any chat - to Sarvam agent, to Claude, or on GitHub. Whoever receives it opens the row in `handoff/inbox.md` and all three finish it together: BUILT (Sarvam agent), CHECKED (Claude), RECORDED (GitHub). When Saikat says "ja korar complete koro", that is the order to run the loop to the end: do not stop at a draft and do not hand him "not final yet". The three signs still decide when the result is final.

decisions/log.md — table er ekdom upore:
| 2027-01-02 | Law 8: any task Saikat gives, in any chat, is finished by all three together; "ja korar complete koro" means run the loop to the end | Saikat | his order, 2027-01-02 |

handoff/inbox.md — ## Open table e:
| H-002 | Saikat | Claude | Check Law 8 in AGENTS.md and process/junction.md - one task, three hands, whichever door it comes through | AGENTS.md Law 8, process/junction.md | 2027-01-03 | open | - | Claude | added by Sarvam 2027-01-02 |

process/teardown-ledger.md — table er sheshe:
| 2027-01-02 | Law 8: any task Saikat gives, in any chat, is finished by all three | same open AGENTS.md format as the Law 6 row | AGENTS.md Law 8, process/junction.md | Claude | open |

## Roles

- **Sarvam agent** - executes: files, scripts, Google Sheets and Apps Script, cron, research, data, reports.
- **Claude** - reviews: second-checks numbers, copy and compliance, challenges a weak decision, writes long-form.
- **GitHub** - stores and versions: every change has a commit, so a wrong change can be traced and reverted. Also holds the teardown ledger for Law 6.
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
