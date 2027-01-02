# Handoff inbox

One row per piece of work. Move the row down to Closed when Status is `done`.
Format is in `handoff/TEMPLATE.md`.

## Open

| ID | From | To | What | Evidence | Due | Status | Owner | Checker | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

## Pending queue

Taken one at a time, in this order (Law 7, `process/junction.md`). A row leaves the queue only as `done` with the three signs, or as `blocked on Saikat`.

| ID | What | Evidence | Status | Owner | Checker | Note |
| --- | --- | --- | --- | --- | --- | --- |
| P-003 | Upload the Armaan FinMitra library (10 subfolders plus 00_START_HERE.md) to Google Drive | - | open | Sarvam | Claude | Drive is connected; the library files have to be in the chat first |
| P-005 | Build the free Mailflare email stack on our own domain: Community edition on Cloudflare Workers Free, Cloudflare Email Routing inbound, Resend free tier outbound | process/teardowns/2027-01-02-mailflare-free-stack.md, ledger row 2027-01-02 | blocked on Saikat | Sarvam | Claude | needs the domain bought and its DNS on Cloudflare; nothing deployed |
| P-004 | afm-ops is private and the Sarvam GitHub app cannot read it | - | blocked on Saikat | Saikat | - | make afm-ops public, or keep anything both parties must read in afm-hub |

## Closed

| ID | From | To | What | Result | Checked by | Date |
| --- | --- | --- | --- | --- | --- | --- |
| P-001 | Saikat | Sarvam | Remove the unverified IRDAI claim from 10 site pages, add the office address to disclosures.html, one address spelling | Site repo 8912fac: claim gone from 11 pages + llms.txt, office address on disclosures.html, "Laxmi Nagar" everywhere; teardown note and ledger row in place. Three signs: BUILT Sarvam, CHECKED Claude, RECORDED afm-hub. Claude round 3 verdict: passed - live llms.txt and disclosures.html show the fix, repo 8912fac clean of the claim, teardown source hiklaro.com/care/disclosures opened (buybestpolicy.com/disclaimer showed no disclaimer text). | Claude | 2027-01-01 |
| H-001 | Saikat | Claude | Review the ARN / IRDAI licence number and registered address wording for compliance | Closed by P-001: claim removed, office address added to disclosures.html. Licence number, insurer list and agent code still with Saikat. | Claude | 2027-01-01 |
| P-002 | Saikat | Sarvam | Get the Google Business Profile review short link and point the site's review button at it | Short link https://g.page/r/CX6wBfkwa_4EEBM/review; index.html line 1191 e Leave a review button ekhon oi link e jay (site repo commit d293339, Pages build built 2027-01-02), purono writereview placeid link bad. BUILT Sarvam, RECORDED afm-hub; CHECKED Claude (2027-01-02): passed (round 2). | Claude | 2027-01-02 |
