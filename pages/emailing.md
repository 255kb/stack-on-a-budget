# Emailing

<!-- TOC depthFrom:2 -->

- [AliasMail](#aliasmail)
- [anon.li](#anonli)
- [Elastic Email](#elastic-email)
- [Emaillabs](#emaillabs)
- [FairValid](#fairvalid)
- [InboxShield](#inboxshield)
- [Mailway](#mailway)
- [Parsio Email Parser](#parsio-email-parser)
- [Postmark](#postmark)
- [Resend](#resend)
- [SendGrid](#sendgrid)
- [SparkPost](#sparkpost)
- [Mailazy](#mailazy)
- [Mailtrap](#mailtrap)

<!-- /TOC -->

## AliasMail

[Product page](https://aliasmail.space/)

* *Free tier*: Permanent email forwarding aliases, disposable inboxes, real-time webhooks, No credit card required
* *Pros*: Zero-log privacy forwarding, custom alias handles, HMAC-SHA256 signed webhooks for instant delivery
* *Limitations*: Free tier includes standard rate limits and community support
* *Exceeding the free tier*: Generous free limits, optional paid plans available for custom domains
* *Credit card required*: No

## anon.li

[Pricing page](https://anon.li/pricing)

* *Free tier*: 10 email aliases (including 1 custom alias), 1 recipient, replies through the alias, PGP-encrypted forwarding, 500 API requests/month
* *Pros*: open source (AGPL-3.0), REST API and `anonli` CLI to create and manage aliases, removal of known tracking pixels from forwarded mail
* *Limitations*: 1 recipient address on the free plan
* *Exceeding the free tier*: a paid plan is needed (Plus: $5.79/month billed yearly or $6.99/month)

## Elastic Email

[Pricing page](https://elasticemail.com/email-api-pricing)

* *Free tier*: 100 emails/day
* *Pros*: powerful insights, HTTP API, 24/7 support
* *Exceeding the free tier*: billing starts, no service interruptions

## Emaillabs

[Pricing page](https://emaillabs.io/en/pricing/)

* *Free tier*: 300 emails/day
* *Pros*: SMTP or REST, API for logs and analytics
* *Exceeding the free tier*: billing starts, no service interruptions

## FairValid

[Pricing page](https://fairvalid.com/en/pricing) · [API reference](https://fairvalid.com/en/help/api)

* *Free tier*: 300 credits each month, shared between email verification and FairMatch work-email discovery. A valid or invalid verification result uses 1 credit; a newly delivered verified FairMatch work email uses 4 credits.
* *Pros*: Server API for verification jobs and results, idempotent retries, and signed completion events. Test keys support reserved example addresses without using live credits.
* *Limitations*: Unknown and catch-all results are inconclusive and have zero net credit cost. Monthly free credits do not roll over; API scopes, key spending caps, workspace access and processing limits still apply.
* *Exceeding the free tier*: More live work requires available workspace credits. The free allowance refreshes monthly; optional paid credit packs are available.

## InboxShield

[Pricing page](https://inbox.shipbastion.com/#pricing)

- *Free tier*: Unlimited read-only email deliverability and DNS authentication audits for any sending domain (recursive SPF 10-lookup tree & online [SPF Flattener](https://inbox.shipbastion.com/spf-flattener), 24-selector DKIM, strict RFC 7489 DMARC linter & policy simulator, MTA-STS, TLS-RPT, DANE, BIMI, and 5 DNSBL blacklists), live SVG badges (`/api/badge.svg`), free MTA-STS/TLS-RPT/BIMI & DMARC rollout generators, and an MIT-licensed CLI (`zColdWater/inboxshield-cli`). No account required.
- *Pros*: Instant 6-phase DNS verification in under 3 seconds without DNS delegation, CNAME lock-in, or mailbox OAuth access; catches RFC 7208 `>10` SPF PermErrors and Google/Yahoo bulk-sender compliance gaps before campaigns hit spam.
- *Limitations*: On-demand DNS diagnostic and remediation workbench (does not operate a hosted 24/7 inbound DMARC XML report mailbox). Unmasked domain-tailored copy-paste DNS fix records for 5 registrars, 50-domain batch CSV scanning, and printable A4 PDF reports require a one-time paid pass.
- *Exceeding the free tier*: Single-domain live diagnostics, SPF flattening, and CLI checks remain free; unlocking copy-paste remediation records and batch CSV export is a one-time fee (no recurring subscription).
- *Credit card required*: No

## Mailway

[Pricing page](https://mailway.net/pricing)

- *Free tier*: 1,000 emails/month (max 100/day), 250 MB/month, 1 project, 1 sender domain, emails kept for 30 days
- *Pros*: you can look up a recipient and open the exact email your app sent, attachments included. Works over SMTP or an HTTP API, and there's a sandbox for test emails
- *Limitations*: it sends through your own email provider (SendGrid, Amazon SES, Postmark...) or SMTP server, so you need an account there. 1 provider on the free plan
- *Exceeding the free tier*: sending returns an error until the daily or monthly limit resets, no overage billing
- *Credit card required*: No

## Parsio Email Parser

[Product page](https://parsio.io)

* *Free tier*: Completely free
* *Pros*: Easy to use: Forward emails, extract data, send to your app (via webhooks)
* *Exceeding the free tier*: For the moment completely free but they may add pricing plans later

## Postmark

[Pricing page](https://postmarkapp.com/pricing)

* *Free tier*: 100 emails/month
* *Pros*: pre-built client libraries (Python, Php, Node.js...), SMTP or REST, webhooks, No credit card required
* *Exceeding the free tier*: billing starts, no service interruptions

## Resend

[Pricing page](https://resend.com/pricing)

* *Free tier*: 3,000 transactional emails/month (max 100/day), 3 custom domains, 1 webhook endpoint, 30-day log retention, 1,000 marketing contacts
* *Pros*: developer-first REST API and SMTP, official SDKs for major languages, React Email templates, webhooks for delivery events
* *Limitations*: 100 emails/day cap on the free plan, no dedicated IP, marketing email is metered separately by contacts
* *Exceeding the free tier*: sending stops with a usage-limit error (HTTP 429), no overage billing on the free plan; upgrading to Pro removes the daily cap
* *Credit card required*: No

## SendGrid

[Pricing page](https://sendgrid.com/pricing/)

* *Free tier*: 100 emails/day
* *Pros*: Available API, SMTP relay and webhooks
* *Limitations*: No email validation, no dedicated IP

## SparkPost

[Pricing page](https://www.sparkpost.com/pricing/)

* *Free tier*: 500 emails/month, 100 emails/day test accounts
* *Pros*: pre-built client libraries (Python, Php, Node.js...), SMTP or REST, real-time data with webhooks
* *Exceeding the free tier*: sending stops, user must add a credit card / upgrade plan

## Mailazy

[Pricing page](https://mailazy.com/pricing.html)

* *Free tier*: 10000 emails/month, 350 emails/day sending limit, get upto 50,000 email/month in beta program
* *Pros*: Integrate either with SMTP or REST Email API, real-time analytics and logs, No credit card required
* *Exceeding the free tier*: sending stops, upgrade plan

## Mailtrap

[Pricing page](https://mailtrap.io/pricing/)

* *Free tier*: 4,000 emails/month, 150 emails/day via Email API and SMTP. Email Marketing: 500 contacts, 1,500 emails/month. Email Sandbox: 50 test emails/month, 1 sandbox, 10 stored emails
* *Pros*: Full Email API and SMTP sending platform with sandbox testing, delivery analytics, and contact management. No credit card required
* *Exceeding the free tier*: Sending stops, upgrade plan required
