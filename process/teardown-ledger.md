# Teardown ledger

One row per piece of work. The rule is in `process/reverse-engineer.md`.
A row of `handoff/inbox.md` cannot go to `done` without its ledger row.

| Date | Task | Best free source | Copied into | Checker | Verdict |
| --- | --- | --- | --- | --- | --- |
| 2027-01-01 | A shared rulebook rule that every agent obeys | agents.md (open AGENTS.md format, 60k+ projects) | process/reverse-engineer.md | Claude | open |
| 2027-01-01 | P-001: IRDAI claim removed, office address added, one address spelling | hiklaro.com/care/disclosures and buybestpolicy.com/disclaimer | site repo 8912fac (11 pages + llms.txt) | Claude | passed (round 3) |
| 2027-01-02 | Mailflare free stack: paid parts removed, zero-rupee email on own domain | github.com/coworkinc/mailflare + cowork.inc/pricing + paulobrien.com review | process/teardowns/2027-01-02-mailflare-free-stack.md (plan only, not deployed) | Claude | open |
| 2027-01-02 | P-002: site's Leave a review button points at the Google Business Profile review short link | Google Business Profile 'Ask for reviews' short link g.page/r/CX6wBfkwa_4EEBM/review | site repo d293339, index.html line 1191 | Claude | passed (round 2) |
| 2027-01-02 | P-003: Armaan FinMitra library uploaded to Google Drive (10 subfolders plus 00_START_HERE.md, 72 files) | Google Drive free folder layout from the library pack (00_START_HERE.md + 10 numbered subfolders) | Google Drive folder 'Armaan FinMitra' (owner-only) | Claude | passed (round 2) |
| 2027-01-02 | P-004: afm-ops made public and readable, secrets kept as placeholders | afm-ops README secrets rule ({{PLACEHOLDER}}) + GitHub repo visibility | armaanfinmitra/afm-ops (public) | Claude | disputed (round 1: no teardown note) - note added, re-check pending |
| 2027-01-02 | Law 8: any task Saikat gives, in any chat, is finished by all three | same open AGENTS.md format as the Law 6 row | AGENTS.md Law 8, process/junction.md | Claude | open |
| 2027-01-02 | P-006: the 10 free SEO tools checked against the site, setup pack for the missing three | Neil Patel "$0 SEO Team" infographic + Microsoft Learn Clarity setup + Bing Webmaster Tools GSC-import help | afm-seo-tools-setup.html, handoff P-006 | Claude | disputed (round 1) - Gate 2 (DPDP): Clarity session recording runs on the site but live privacy.html names only Google Analytics, with no Clarity disclosure. Fix 2027-01-02: privacy.html now has a Website analytics and cookies section naming Google Analytics 4 and Microsoft Clarity (masking, cookies, opt-out); re-check pending; round 2 fix 2027-01-02: data-clarity-mask="true" on the helper panel and log in 13 pages (site ae41f6c), privacy.html wording updated; re-check pending |
