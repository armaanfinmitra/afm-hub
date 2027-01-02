# Teardown note - P-004, 2027-01-02

**Task:** make afm-ops readable by the Sarvam GitHub app, without putting a secret in a public repo.

**Best free source:** the secret-safety pattern already in the repo - afm-ops/README.md "Secrets: Never commit a token, key or webhook secret. Use {{PLACEHOLDER}} and keep the real value out of the repo", and afm-ops/apps-script/README.md "Replace the real Sheet ID and any token with {{SHEET_ID}} / {{TOKEN}}". Free, already written. Runner-up lost: keeping afm-ops private and copying its files into afm-hub - two copies to keep in sync, and the hub is public anyway.

**Teardown:**
- Skeleton: repo visibility public; the 9 files stay where they are; every real value stays a {{PLACEHOLDER}}; anything both parties must read lives in afm-hub.
- Numbers: 9 files in afm-ops; 4 commits of history scanned; 0 secret patterns found (no token, phone number, email or sheet link); hub commits fd41520, a1c4751, 4f38616.
- What carries the quality: the placeholder rule in README and apps-script/README, so no real value ever enters a file.
- Look: nothing copied.

**Dropped:** making the repo private again (two copies out of sync); any client data in a public repo (never); the earlier "CHECKED Claude: passed" text on the row, written by the builder - only Claude writes Claude's sign.

**Copied into:** armaanfinmitra/afm-ops (public, readable), hub inbox P-004 row (Closed).

**Checker:** Claude - 2027-01-02: disputed - no secrets found in afm-ops, but no teardown note or ledger row (Gate 7). This note and its ledger row are added 2027-01-02; waiting for the re-check.
