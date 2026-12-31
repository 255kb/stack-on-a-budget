# Website audit

<!-- TOC depthFrom:2 -->

- [Checkbot](#checkbot)
- [CiteReady](#citeready)
- [Growth Radar](#growth-radar)
- [QuantaScan](#quantascan)
- [QuorumProof Domain Security Audit](#quorumproof-domain-security-audit)
- [RatedWithAI](#ratedwithai)
- [Site Access Check](#site-access-check)
- [SearchVitals](#searchvitals)
- [Sumlator](#sumlator)
- [TagZ](#tagz)
- [Vaneform](#vaneform)
- [VibeShield](#vibeshield)
- [WebsiteReady](#websiteready)

<!-- /TOC -->

## Checkbot

[Pricing page](https://www.checkbot.io/#pricing)

* *Free tier*: Free tier for small websites (less than 250 URLs).
* *Pros*: Browser extension that tests if your website follows 50+ SEO, speed and security best practices. Check as many websites as you want as often as you want including localhost sites. Crawls your site testing multiple pages at once.

## CiteReady

[Pricing page](https://cite.shipbastion.com/#compare)

- *Free tier*: Unlimited single-URL AI search readiness (GEO) audits checking 10 AI crawlers (`OAI-SearchBot`, `GPTBot`, `PerplexityBot`, `ClaudeBot`, `Google-Extended`, `Applebot-Extended`, `Bytespider`, `Baiduspider`), `X-Robots-Tag` headers, Schema.org JSON-LD entity graph depth, and root `/llms.txt` compliance, plus free online `/generator`, `/robots-builder`, `/schema-builder`, live SVG score badges, and a zero-install MIT CLI (`curl -fsSL https://cite.shipbastion.com/cli.sh`). No account required.
- *Pros*: Instant 2-second live audit with dual-site side-by-side comparison (PK), browser-side `robots.txt` and Schema.org `@graph` builders, and a zero-dependency GitHub Action for CI checks.
- *Limitations*: Audits technical on-site AI crawlability, `/llms.txt`, and structured entity markup on demand (does not perform daily LLM prompt-polling subscriptions). Copy-paste 5-platform fix packs, 50-URL batch CSV scanning, and printable A4 PDF reports require a one-time paid unlock.
- *Exceeding the free tier*: Single-URL audits and interactive builders remain free; unlocking platform fix packs and 50-URL batch CSV is a one-time fee (no recurring subscription).
- *Credit card required*: No

## Growth Radar

[Pricing page](https://growthradar.app/pricing)

- *Free tier*: Audit any public URL for SEO, AI search visibility, speed and structured data, with a fix for every failing check. Coding agents can run the same audit through a remote MCP endpoint (`https://growthradar.app/api/mcp/free`). No account required.
- *Pros*: Every failing check comes with the steps to fix it, which you can copy straight into a coding agent.
- *Limitations*: Free use is rate-limited per address and per site, and an audit less than a day old is returned as it is. Ongoing tracking of your sites is a paid plan.
- *Exceeding the free tier*: The audit reports that the limit is reached and when to try again.
- *Credit card required*: No

## QuantaScan

[Product page](https://quantashield.org/quantascan/?utm_source=github&utm_medium=directory&utm_campaign=quantascan_launch)

- *Free tier*: A full external check of one domain per scan: certificate, TLS 1.0 to 1.3, HTTPS redirect and HSTS, hybrid post-quantum key exchange, SPF, DKIM, DMARC, MX, DNSSEC and CAA. Results have a share link for 30 days. No account required.
- *Pros*: Every finding is labeled Pass, Needs attention, Fail, Info, Inconclusive or Not assessed, with a fix written for non-specialists. A check that cannot finish is shown as inconclusive, not as a fail. The methodology page lists every check and its outcome rule.
- *Limitations*: 5 scans a minute and 20 a day per requester. Passive, external view on ports 443 and 80 only: no vulnerability scanning, no monitoring or alerts, no public API. DKIM is found only at the common selectors it tries.
- *Exceeding the free tier*: Further scans are refused with a message until the limit resets.
- *Credit card required*: No

## QuorumProof Domain Security Audit

[Product page](https://quorumproof.com/tools/domain-security-audit/)

- *Free tier*: Unlimited live DNS and email security posture checks per public domain covering DMARC, SPF, DNSSEC, CAA, and SMTP TLS-RPT records, plus standalone DMARC and SPF draft checkers and a read-only Streamable HTTP MCP endpoint (`https://quorumproof.com/mcp`). No account required.
- *Pros*: Inspects published TXT policies alongside local draft records before DNS publication, highlights missing enforcement and lookup limits clearly, and runs without signup.
- *Limitations*: Passive external DNS and policy lookup only; does not perform intrusive vulnerability scanning, authenticated crawling, or scheduled alert monitoring.
- *Exceeding the free tier*: `/api/public-domain-audit` allows 20 requests per minute per IP and returns HTTP 429 (`RATE_LIMIT_EXCEEDED`) until the 60-second window resets; browser-local DMARC/SPF draft checkers have no request cap.
- *Credit card required*: No

## RatedWithAI

[Pricing page](https://ratedwithai.com/#pricing)

* *Free tier*: Free website accessibility scan with WCAG 2.2 compliance scoring, issue detection, and remediation guidance. No account required.
* *Pros*: AI-powered accessibility checker that scans web pages for WCAG 2.1/2.2 violations across all levels (A, AA, AAA). Provides plain-language explanations and fix suggestions. Covers color contrast, alt text, heading structure, ARIA attributes, and more.
* *Limitations*: Free tier limited to single-page scans. Bulk scanning and monitoring require a paid plan.

## Site Access Check

[Pricing page](https://siteaccesscheck.com/en?ref=gh-stack-on-a-budget)

- *Free tier*: Automated WCAG 2.2 scan of any public page with axe-core in a real headless browser, returning the number of violations by severity (critical, serious, moderate, minor). No account needed. Also available to coding agents as a remote MCP server (`https://siteaccesscheck.com/mcp`, tools `scan_accessibility` and `get_scan_result`).
- *Pros*: Pages served behind a bot challenge or with an HTTP error are reported as blocked instead of returning a misleading clean result. Interface in 7 languages (EN, DE, FR, NL, IT, ES, SV).
- *Limitations*: The free result shows the counts per severity, not the failing elements. Scans run one at a time in a queue. The MCP endpoint allows 10 free scans per day per IP. Automated checks cover only part of the WCAG criteria.
- *Exceeding the free tier*: The per-element report with fixes is a one-time payment, weekly monitoring is a monthly subscription. The MCP endpoint returns a `free_daily_limit` error once the daily limit is reached.
- *Credit card required*: No

## SearchVitals

[Pricing page](https://searchvitals.com/#pricing)

* *Free tier*: Free diagnostics for Core Web Vitals (INP, LCP, CLS), robots.txt AI crawler access validator, llms.txt generator, and 5 continuous HTTP uptime monitoring checks (10-minute frequency). No account or credit card required for online diagnostic tools.
* *Pros*: Real-time field/lab performance diagnostics, simulated crawlers for AI bots (GPTBot, ClaudeBot, Perplexity), and instant actionable fix guidance.
* *Limitations*: Free uptime monitoring checks are limited to 5 endpoints at 10-minute intervals. 1-minute check frequencies and advanced alert channels require a paid subscription.
* *Credit card required*: No

## Sumlator

[Product page](https://sumlator.com/developers)

* *Free tier*: 100% free website and domain audit platform covering HTTP security headers (`A+` to `F`), TLS/HTTPS hygiene, SPF/DMARC/DNSSEC checks, detected technology stacks, `/llms.txt` AI-crawler readiness, and Common Crawl backlinks across 6.6M+ crawled websites and 19.39M+ ranked domains. Includes a zero-auth CORS JSON API, MIT CLI (`npx -y sumlator-cli` / Homebrew / Scoop), GitHub Action (`sumlator/sumlator-security-audit@v2`), and 20-tool remote MCP server (`https://sumlator.com/mcp`).
* *Pros*: Instant lookups with no account signup or API key required, plus embeddable SVG scorecards and 20 downloadable CC BY 4.0 Parquet/CSV benchmark datasets.
* *Limitations*: Passive external inspection only (does not run authenticated browser scans or intrusive vulnerability testing); public API endpoints enforce fair-use per-IP rate limits.
* *Exceeding the free tier*: Requests above the fair-use burst limit return HTTP 429 with retry headers; there are no paid tiers or paywalls.
* *Credit card required*: No

## TagZ

[Pricing page](https://tagz.site/pricing)

* *Free tier*: On-demand scan of any public website that reports which tracking tags fire (Google Analytics 4, Google Tag Manager, Google Ads, Meta Pixel and others), before and after the cookie banner is accepted. No signup and no card.
* *Pros*: Needs only the site address: no snippet to install and no access to the analytics accounts. Opens the page in a real browser, so consent-gated tags are checked too.
* *Limitations*: Free scans run only when you start one. Scheduled checks every 6 hours and email alerts when a tag stops are paid.
* *Exceeding the free tier*: Monitoring is a paid plan, from $9.95/month for one website.
* *Credit card required*: No

## Vaneform

[Pricing page](https://vaneform.com/)

* *Free tier*: Free website traffic lookup for any domain — estimated monthly visits, traffic sources, top countries, search keywords and similar sites. No signup required for basic lookups.
* *Pros*: Instant domain lookup without an account. Useful when auditing a site's traffic profile before SEO or launch decisions.

## VibeShield

[Pricing page](https://shipbastion.com/#pricing)

- *Free tier*: Unlimited read-only pre-launch security audits for any public URL (109+ checks covering 52 client-side JS secret patterns, 10 Mozilla Observatory security headers, TLS/HSTS, `.env`/`.git`/`.map` exposure, and read-only Supabase PostgREST RLS & public storage bucket checks), live SVG security badges (`/api/badge.svg`), and an MIT-licensed CLI (`curl -sSL https://shipbastion.com/cli.sh`). No account required.
- *Pros*: Instant passive inspection in under 2 seconds without installing an agent or granting repository access; targets Next.js, Supabase, Firebase, and AI-built web apps; includes browser-side Supabase RLS SQL and Next.js Nonce CSP generators.
- *Limitations*: Passive external inspection only (does not perform authenticated crawling, intrusive fuzzing, or private Git repository scanning). Copy-paste domain-tailored remediation patches, 50-URL batch CSV scanning, and executive PDF export require a one-time paid pass.
- *Exceeding the free tier*: Single-URL diagnostic audits remain free; unlocking copy-paste custom fix packs and batch CSV scanning is a one-time fee (no recurring subscription).
- *Credit card required*: No

## WebsiteReady

[Pricing page](https://websiteready.org/?utm_source=stack-on-a-budget&utm_medium=github_resource&utm_campaign=wr_backlink)

* *Free tier*: Free website launch-readiness checks for SEO basics, crawlability, sitemap, robots.txt, analytics signals, security headers, legal-page presence, broken links, and AI search readiness.
* *Pros*: No account required. Returns a launch recommendation with prioritized fixes, making it useful before shipping a new marketing site, AI tool, or side project.
