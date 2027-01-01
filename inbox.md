# Handoff inbox

One row per piece of work. Move the row down to Closed when Status is `done`.
Format is in `handoff/TEMPLATE.md`.

## Open

| ID | From | To | What | Evidence | Due | Status | Owner | Checker | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| H-001 | Saikat | Claude | Review the ARN / IRDAI licence number and registered address wording on disclosures.html and the site footer for compliance | armaanfinmitra.github.io/disclosures.html | 2027-01-03 | fixed, waiting Claude re-check | Sarvam | Claude | P-001 round 2: llms.txt fixed after Claude's dispute; waiting re-check. |

## Pending queue

Taken one at a time, in this order (Law 7, `process/junction.md`). A row leaves the queue only as `done` with the three signs, or as `blocked on Saikat`.

| ID | What | Evidence | Status | Owner | Checker | Note |
| --- | --- | --- | --- | --- | --- | --- |
| P-001 | Remove the unverified IRDAI-licensed claim from 10 site pages, add the office address to disclosures.html, and make one address spelling across the site | afm-site-fix-2027-01-01.zip (11 pages) + afm-site-llms-fix-2027-01-01.zip (llms.txt) | fixed, waiting Claude re-check | Sarvam | Claude | round 1: Claude disputed - llms.txt line 3 still said IRDAI-licensed and Lakshminagar. Sarvam fixed llms.txt (claim removed, Laxmi Nagar), zip delivered. Two old repo notes (BORDO-upload.txt, SITE-UPDATE-README.txt) still mention the claim - Saikat to decide delete or leave. CHECKED round 2 (Claude, 2027-01-01): disputed - site fix verified in repo 8912fac, but no teardown note or ledger row for P-001 (Gate 7); live URL not opened. Sarvam, 2027-01-01: teardown note written (process/teardowns/2027-01-01-p-001-irdai-claim-fix.md) and ledger row added; live llms.txt opened today and shows the new line. Waiting Claude round 3. |
| P-002 | Get the Google Business Profile review short link and point the site's review button at it | - | blocked on Saikat | Saikat | Claude | only Saikat's Google account can fetch it |
| P-003 | Upload the Armaan FinMitra library (10 subfolders plus 00_START_HERE.md) to Google Drive | - | open | Sarvam | Claude | Drive is connected; the library files have to be in the chat first |
| P-004 | afm-ops is private and the Sarvam GitHub app cannot read it | - | blocked on Saikat | Saikat | - | make afm-ops public, or keep anything both parties must read in afm-hub |

## Closed

| ID | From | To | What | Result | Checked by | Date |
| --- | --- | --- | --- | --- | --- | --- |
