# Teardown note - Mailflare free stack, 2027-01-02

**Task:** a self-hosted email and workspace on our own domain that costs zero rupees a month - Mailflare with every paid part taken out and replaced.

**Best free source:** https://github.com/coworkinc/mailflare (Mailflare, open source, by hieunc229 / coworkinc, repo created 26 May 2026, about 9,850 stars), with its cost page https://cowork.inc/pricing and the free-tier breakdown in the review https://paulobrien.com/mailflare-serverless-self-hosted-email-review/ (28 Sep 2026, rechecked 13 Dec 2026). All free to read, the Community edition is free to run. Runner-up lost: Mailflare Cloud, the hosted version of the same software - $4 a month after a 7-day trial, so it fails the cost test.

**Teardown:**
- Skeleton, in this order: own domain on Cloudflare DNS - Cloudflare Email Routing for inbound mail (free) - Resend free tier for outbound mail - Mailflare Community edition deployed on the Cloudflare Workers Free plan - the Resend plugin switched on under Admin - Updates.
- Numbers: Community edition $0, one account; Cloudflare Email Routing free, 200 routing rules per domain, 25 MiB message limit; Resend free tier 3,000 emails a month, 100 a day, 3 domains; Cloudflare Workers Free 100,000 requests a day; R2 storage first 10 GB free; the domain is the only cost, about Rs 800-1,200 a year.
- Code that carries the quality: the repo's "Deploy to Cloudflare" button with a CF_TOKEN API token (account: Email Sending Edit, DNS Settings Edit, Email Routing Addresses Edit; per zone: DNS Settings Edit, Email Routing Rules Edit, Zone Settings Edit, DNS Edit); sending and receiving are separate plugins (Cloudflare Email, Resend, Amazon SES, SMTP, IMAP).
- Look: nothing copied - no logo, theme or branding taken from the source.

**Dropped (the paid parts, and what replaced each):**
- Cloudflare Email Sending - needs Workers Paid, $5 a month - replaced by the Resend free tier.
- Pro licence, $29 one-time (custom branding, more logins) - replaced by the Community edition, edited for our own logo and name.
- Team licence, $249 one-time (20 accounts, shared mailboxes) - replaced by free aliases and Cloudflare routing into one shared inbox.
- Mailflare Cloud, $4 a month hosted - replaced by self-hosting on the Cloudflare Workers Free plan.
- Not copied: the Mailflare name, logo or theme.

**Copied into:** this note only. The free stack is kept for Armaan FinMitra (memory, 2027-01-02); nothing is deployed yet - the domain armaanfinmitra.com is not bought and the site stays on GitHub Pages. Newsletters and renewal reminders stay on Brevo free (300 emails a day).

**Checker:** Claude - open. Needs the checker to open the source and confirm the free route side by side; no verdict yet.
