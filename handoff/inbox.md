# Handoff inbox

One row per piece of work. Move the row down to Closed when Status is `done`.
Format is in `handoff/TEMPLATE.md`.

## Open

| ID | From | To | What | Evidence | Due | Status | Owner | Checker | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| H-002 | Saikat | Claude | Check Law 8 in AGENTS.md and process/junction.md - one task, three hands, whichever door it comes through | AGENTS.md Law 8, process/junction.md | 2027-01-03 | open | - | Claude | added by Sarvam 2027-01-02 |

## Pending queue

Taken one at a time, in this order (Law 7, `process/junction.md`). A row leaves the queue only as `done` with the three signs, or as `blocked on Saikat`.

| ID | What | Evidence | Status | Owner | Checker | Note |
| --- | --- | --- | --- | --- | --- | --- |
| P-005 | Build the free Mailflare email stack on our own domain: Community edition on Cloudflare Workers Free, Cloudflare Email Routing inbound, Resend free tier outbound | process/teardowns/2027-01-02-mailflare-free-stack.md, ledger row 2027-01-02 | blocked on Saikat | Sarvam | Claude | needs the domain bought and its DNS on Cloudflare; nothing deployed |

| P-006 | The 10 free SEO tools from Neil Patel's "$0 SEO Team" checked against the site, and a setup pack for the ones missing | process/teardowns/2027-01-02-p-006-seo-tool-stack.md, ledger row 2027-01-02, afm-seo-tools-setup.html | disputed, round 2 fix added, re-check pending | Sarvam | Claude | BUILT 2027-01-02: Clarity live on 17 of 17 pages (site commit 6d783fc), Bing Webmaster Tools verified with sitemap Success (17 URLs) and Site Scan 0 errors, IndexNow key file 401f53416cb34c2aaed1b29ca74b686d.txt live, 17 URLs submitted. Keyword Planner not set up (needs Google Ads billing) - Bing Keyword Research covers it. Round 2 fix 2027-01-02: data-clarity-mask="true" on the helper panel and log in 13 pages (site ae41f6c), privacy.html wording updated; re-check pending |

## Closed

| ID | From | To | What | Result | Checked by | Date |
| --- | --- | --- | --- | --- | --- | --- |
| P-001 | Saikat | Sarvam | Remove the unverified IRDAI claim from 10 site pages, add the office address to disclosures.html, one address spelling | Site repo 8912fac: claim gone from 11 pages + llms.txt, office address on disclosures.html, "Laxmi Nagar" everywhere; teardown note and ledger row in place. Three signs: BUILT Sarvam, CHECKED Claude, RECORDED afm-hub. Claude round 3 verdict: passed - live llms.txt and disclosures.html show the fix, repo 8912fac clean of the claim, teardown source hiklaro.com/care/disclosures opened (buybestpolicy.com/disclaimer showed no disclaimer text). | Claude | 2027-01-01 |
| H-001 | Saikat | Claude | Review the ARN / IRDAI licence number and registered address wording for compliance | Closed by P-001: claim removed, office address added to disclosures.html. Licence number, insurer list and agent code still with Saikat. | Claude | 2027-01-01 |
| P-002 | Saikat | Sarvam | Get the Google Business Profile review short link and point the site's review button at it | Short link https://g.page/r/CX6wBfkwa_4EEBM/review; index.html line 1191 e Leave a review button ekhon oi link e jay (site repo commit d293339, Pages build built 2027-01-02), purono writereview placeid link bad. BUILT Sarvam, RECORDED afm-hub; CHECKED Claude (2027-01-02): passed (round 2). | Claude | 2027-01-02 |
| P-003 | Saikat | Sarvam | Upload the Armaan FinMitra library (10 subfolders plus 00_START_HERE.md) to Google Drive | Done in Drive: folder "Armaan FinMitra" holds 00_START_HERE.md, Chat_Record_Step_by_Step.docx and 10 subfolders with 72 files (01 8, 02 10, 03 8, 04 4, 05 15, 06 2, 07 3, 08 2, 09 17, 10 3), created 2026-12-30. BUILT Sarvam, RECORDED afm-hub; CHECKED Claude (2027-01-02): passed (round 2) - 72 files in 10 subfolders and owner-only main folder verified in Drive, teardown note and ledger row in place, Drive folder link removed from this row. | Claude | 2027-01-02 |
| P-004 | Saikat | Sarvam | afm-ops is private and the Sarvam GitHub app cannot read it | Resolved: afm-ops is public (checked 2027-01-02) and readable - 9 files, placeholders only, no token or secret in it; shared files stay in afm-hub. BUILT Sarvam; CHECKED Claude (2027-01-02): disputed - no secrets found in afm-ops, but no teardown note or ledger row (Gate 7). | Claude | 2027-01-02 |
