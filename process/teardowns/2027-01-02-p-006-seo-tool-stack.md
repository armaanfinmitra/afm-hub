# Teardown note - P-006, 2027-01-02

**Task:** check the 10 free SEO tools from Neil Patel's "$0 SEO Team" against armaanfinmitra.github.io, and set up the ones that are missing.

**Best free source:** Neil Patel's "$0 SEO Team" infographic (sent by Saikat, 2 Jan 2027) - 10 jobs, 10 free tools in three groups (Research, Visibility, Website) plus one Results Analyst row. Runner-up lost: a paid SEO suite - the site has 17 pages and 13 impressions a month, so the free stack covers the job. Setup steps checked against Microsoft Learn "Setup Clarity" and the Bing Webmaster Tools "import from Google Search Console" help.

**Teardown:**
- Skeleton: 10 jobs -> 10 free tools; the same mapping, each marked LIVE, READY (no signup) or TODO.
- Numbers (checked 2 Jan 2027): 17 pages; sitemap.xml 17 URLs, submitted 29 Dec 2026 09:47 UTC, Search Console pending, Bing Success 0 errors 0 warnings; December 2026 = 0 clicks, 13 impressions (query rows sum), best position 8.5; GA4 G-3XEH3ZEG7V on 14 of 17 pages; JSON-LD on 17 of 17 (FAQPage 10, Service 9, BreadcrumbList 15, InsuranceAgency 9, ItemList 1); Lighthouse mobile performance 99, SEO 100 (site-health, 1 Jan 2027); Bing Site Scan 20 pages, 0 errors, 0 warnings.
- Done on 2 Jan 2027: Microsoft Clarity tracking code on 17 of 17 pages (project 102o706kpbp, site commit 6d783fc, Pages build 11:22 UTC); IndexNow key file 401f53416cb34c2aaed1b29ca74b686d.txt at the site root (commit 03bcb8f); 17 URLs submitted in Bing URL Submission.
- What carries the quality: one row per job with the one free tool that does it, and each setup step written to be finished in one sitting.
- Look: one self-contained HTML page, phone-readable, with the paste-ready snippet.

**Dropped:** the "no spend needed" line for Keyword Planner - Google's own Help page asks for billing details before keyword ideas load, so the pack says so. The live PageSpeed Insights run - the API returned 429 (shared quota), so the pack points to pagespeed.web.dev and the 1 Jan 2027 Lighthouse figure.

**Copied into:** afm-seo-tools-setup.html (delivered to Saikat 2 Jan 2027), hub inbox P-006 row.

**Checker:** Claude - waiting.
