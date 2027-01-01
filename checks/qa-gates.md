# QA gates - what a checker runs

A checker is always a party that is not the Owner of the row.
Verdict is one of: `passed`, or `disputed` with one line of reason.

## Gate 1 - Facts

- Every number has a source: a sheet row, a file path or a link.
- A claim about the live site is checked on the live site today.
- No figure is invented, rounded up, or carried from an old snapshot.

## Gate 2 - Compliance (IRDAI / AMFI / RBI / TRAI / DPDP)

- No banned wording: run `checks/banned-words.txt`.
- No promise about a claim, a loan sanction or a return.
- Consent line present; ARN and disclaimer footer on anything published.
- Client data is not in a public file.

## Gate 3 - Site

- The URL returns 200; the change is live; the sitemap still lists the page.
- The Google Form questions were not renamed.

## Gate 4 - Act video

- The sync check reports out of sync 0 / N.
- Own logo and the website shown; the section text is word for word.

## Gate 5 - Secrets

- No phone number, account number, sheet ID, token or webhook in the diff.
- `.github/workflows/hub-guard.yml` runs the same scan on every push and fails the run if it finds one.

## Gate 6 - Not a re-decision

- `decisions/log.md` has no line that already settles this.
- If it does and you disagree, bring new evidence; do not just redo it.

## Gate 7 - Best-first (Law 6)

- The row has a teardown note in `process/teardowns/` and a row in `process/teardown-ledger.md`.
- The best source is free, real and linked; the checker can open it.
- Ours is at least as good as that source, side by side.
- Nothing was copied that we have no right to: client data, a logo, a trademark, a paid asset.

## Gate 8 - Three-way sign-off (Law 7)

- The row carries all three signs: BUILT (Sarvam agent), CHECKED (Claude), RECORDED (commit in afm-hub).
- The checker is not the builder.
- A row presented as final without all three signs is sent back, not passed.
