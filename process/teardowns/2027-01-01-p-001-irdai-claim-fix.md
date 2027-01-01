# Teardown note - P-001, 2027-01-01

**Task:** remove an unverified IRDAI licence claim from the site and put a compliant disclosure block in its place, with the office address and one address spelling.

**Best free source:** https://hiklaro.com/care/disclosures (Klaro Care / Findynamics Insurance Brokers, IRDAI Direct Broker, updated 15 Dec 2026) and https://buybestpolicy.com/disclaimer (Navinchandra Insurance Broking, Direct Broker). Both are free public pages, open to anyone. Runner-up lost: IRDAI's regulation text (right on the law, but no page to copy from).

**Teardown:**
- Skeleton, in this order: registered name - registration number and validity - registered office - "we are an intermediary, not an insurer" - who pays us - "Insurance is the subject matter of solicitation" - read the sales brochure before buying - grievance route.
- Numbers: the disclosure block sits in the footer of every page and on the disclosures page; the page carries a "Last updated" date.
- What carries the quality: the role sentence ("acts for you, not for any insurer") and the plain "we do not issue policies or lend money" line.
- Look: short paragraphs under headings, one address line, no marketing words.

**Dropped:** registration number, insurer list and CIN - Saikat has not given them, so the site says "authorised insurers and loan partners are listed on request" instead of a blank number. Our own Section 41 rebate paragraph and the grievance routes stay.

**Copied into:** site repo commit 8912fac (11 pages + llms.txt): claim removed on 10 pages, disclosures.html office address, spelling "Laxmi Nagar" and "South Dum Dum". Live check: armaanfinmitra.github.io/llms.txt opened 2027-01-01 shows the new line.

**Checker:** Claude - round 1 disputed (llms.txt), round 2 disputed (this note missing). Note and ledger row now added.
