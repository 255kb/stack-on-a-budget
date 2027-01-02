# Misc

<!-- TOC depthFrom:2 -->

- [A7s Analytics (A7s.ai)](#a7s-analytics-a7sai)
- [AllRatesToday](#allratestoday)
- [Amazon VAT Auditor](#amazon-vat-auditor)
- [AnyHook](#anyhook)
- [APIVerve](#apiverve)
- [Argonaut](#argonaut)
- [Bitpont](#bitpont)
- [Carbium Quote API](#carbium-quote-api)
- [CryptoKeyhole](#cryptokeyhole)
- [Equibles](#equibles)
- [EU B2B Compliance API](#eu-b2b-compliance-api)
- [ExchangeRate-API](#exchangerate-api)
- [Fair Value Calculator](#fair-value-calculator)
- [Feedvote](#feedvote)
- [FingerprintJS Pro](#fingerprintjs-pro)
- [Free LLM API Hub](#free-llm-api-hub)
- [FTL](#ftl)
- [FXMacroData](#fxmacrodata)
- [Geocodio](#geocodio)
- [Ignav](#ignav)
- [InboxForms](#inboxforms)
- [Indexed](#indexed)
- [IndieAPIs](#indieapis)
- [ipapi.is](#ipapiis)
- [Kite](#kite)
- [Let's Encrypt](#lets-encrypt)
- [OddsSocket](#oddssocket)
- [OPUAS](#opuas)
- [ostr.io](#ostrio)
- [PinnFeed](#pinnfeed)
- [QRMint](#qrmint)
- [Rizamo](#rizamo)
- [Svix](#svix)
- [Taskade](#taskade)
- [Tivrin](#tivrin)

<!-- /TOC -->

## A7s Analytics (A7s.ai)

[Pricing & limits](https://a7s.ai/docs/plans-and-limits) - [MCP docs](https://a7s.ai/docs/mcp)

- _Free tier_: 5 sites, 100,000 human page views per month, 1 workspace seat, 30-day raw event retention (daily totals kept indefinitely), 100 MCP or HTTP Stats API queries per month, plus up to 1,000,000 AI/bot visits and 1,000,000 custom events per month (not billed against page views). No time limit.
- _Pros_: Lightweight `<2 KB` script (`a7s.js`) with optional first-party reverse-proxy setup, cookie-free tracking, AI crawler and referral visibility, read-only HTTP Stats API, and hosted Streamable HTTP MCP endpoint (`https://a7s.ai/mcp`) included on the free tier.
- _Limitations_: 1 seat and 30-day raw event retention on the free tier; native payment revenue attribution connectors (Stripe, Creem, Waffo, Dodo Payments), longer raw retention, and additional workspaces require a paid plan.
- _Exceeding the free tier_: Owners and admins receive emails at 80% and 100% of monthly page views; there are no automatic overage charges, and collection continues through a 7-day grace period before pausing new events until upgrade or the next UTC month (existing stats remain readable).
- _Credit card required_: No

## AllRatesToday

[Open API page](https://allratestoday.com/open-api/)

- _Free tier_: JSON exchange rates from the European Central Bank reference table (30 currencies, any of them as the base) without a key or account, for commercial use too
- _Pros_: CORS is enabled, so a static site can call it directly. Every response carries the date of the table. The latest tables of most covered central banks are available the same way
- _Limitations_: Updated once per working day, no real-time rates. A visible link back is required where the rates are shown on a public page. The separate free API key plan (real-time rates, 160+ currencies) is for non-commercial use only
- _Exceeding the free tier_: The documented limit is 1 request a minute per IP address, with a `429` and a `Retry-After` header above it. The table changes once a day, so responses can be cached for hours
- _Credit card required_: No

## Amazon VAT Auditor

[Product & pricing page](https://amazon-vat.metamirror.club/) - [Chrome Web Store](https://chromewebstore.google.com/detail/ligpmhcimochonjakjcbgohdoojckjgg) - [GitHub Release (v1.1.4)](https://github.com/ldc861117/amazon-vat-auditor-site/releases/tag/v1.1.4)

- _Free tier_: Unlimited offline browser preflight audit of EU/UK Amazon VAT Transaction Reports (AVTR) in local browser memory with zero-upload privacy, plus 105 open-source EU/UK VAT & customs compliance CLI audit kits in the v1.1.4 GitHub Release.
- _Pros_: 100% client-side execution (no seller data or API keys leave the browser), catches OSS/IOSS/FBA stock-transfer/UK-NI Windsor Lane discrepancies and negative-VAT invoice gaps before filing, and works offline without an account.
- _Limitations_: Automated PDF/CSV accountant-ready reconciliation exports and bulk multi-marketplace batch packs require the paid Pro tier.
- _Exceeding the free tier_: Free local preflight checks remain available indefinitely with no usage cutoff; upgrading to a paid license unlocks one-click export packs.
- _Credit card required_: No

## AnyHook

[Pricing page](https://anyhook.net/pricing)

- _Free tier_: 10,000 events/month, 1 app, events kept for 3 days
- _Pros_: Stores each incoming webhook, retries failed deliveries and replays past events; a CLI forwards webhooks to localhost, and there is an open source MCP server (Apache-2.0)
- _Limitations_: 1 app, 3 days of history and at most 1,000 events a day on the free plan; the hosted service itself is not open source
- _Exceeding the free tier_: Events past the monthly quota are held and can be replayed after upgrading; events past the daily cap are refused
- _Credit card required_: No

## APIVerve

[APIVerve](https://apiverve.com/?utm_source=stack-on-a-budget)

- _Free Tier_: 1,000 free tokens per month, a free mock endpoint, and a free JSON bin
- _Pros_: High quality curated APIs to help build your next project, 1 API Key gives you access to all APIs
- _Limitations_: Free tier has rate limits, and some API features are locked down on the free tier
- _Exceeding the free tier_: API calls return an error

## Argonaut

[Argonaut](https://argonaut.dev/?utm_source=stack-on-a-budget&utm_medium=rsrc)

- _Free Tier_: Unlimited apps and deployments for 5 environments and 2 users
- _Pros_: App deployment and infrastructure management in one place, bring your own cloud
- _Limitations_: Currently support only AWS
- _Exceeding the free tier_: Can continue using; our team will reach out

## Bitpont

[Free API limits](https://www.bitpont.com/developers/free-access/) - [SDK and agent downloads](https://www.bitpont.com/developers/sdk/)

- _Free tier_: Read public DeFi market data without an API key. The default allowance is 30 request units per minute per IP address.
- _Pros_: Use the server-side JavaScript SDK with TypeScript declarations or connect an agent over MCP. A batch can include up to six public resources.
- _Limitations_: Each batch item costs one unit. Shared limits of 300 units per minute and 10,000 per 24 hours per server process can run out first. Transactions can incur network and product fees.
- _Exceeding the free tier_: The API returns HTTP 429. Wait for the delay in `Retry-After` before retrying.
- _Credit card required_: No

## Carbium Quote API

[Plans and limits](https://carbium.sh/pricing.md) - [Quote API guide](https://carbium.sh/skill/quote.md)

- _Free tier_: Solana token swap quotes and token prices, 10 requests per second and 600 per minute with a free key, or 30 calls per minute per IP address without a key
- _Pros_: A swap call returns an unsigned transaction for your own wallet to sign. There are SDKs for TypeScript, Python, Rust and Go, a CLI and an MCP server.
- _Limitations_: Solana mainnet only. A free account has one key, needs the free Quote module added to it, and is for one person or one agent. Free keys on the same network share 20 requests per second. Solana RPC calls, such as sending the signed transaction, are not part of this free tier: they use a one-time credit grant, then a paid plan.
- _Exceeding the free tier_: The API returns HTTP 429. Wait for the delay in `Retry-After`, or move to a paid quote plan.
- _Credit card required_: No

## CryptoKeyhole

[Free API without a key](https://cryptokeyhole.com/data-access/#try) - [Plans and API calls](https://cryptokeyhole.com/data-access/#plans)

- _Free tier_: Crypto data as JSON or CSV without a key or account, commercial use included: daily, weekly, monthly and yearly prices for Bitcoin, Ethereum and many other coins, on-chain series such as active addresses and hash rate with their full history, and Bitcoin blocks, transactions and fee estimates. 1,200 requests per minute per IP address
- _Pros_: The on-chain data comes from full nodes the provider runs, each series names its source and method, and CORS is enabled, so a static site can call it directly. Same data through an MCP server
- _Limitations_: No hourly or minute data, and many of the indicators need a paid plan. Bitcoin addresses can't be looked up and transactions can't be sent. The data is CC BY 4.0, so a credit with a link is required where it is shown. Pass `start` to get a whole history, because some series return only the last year without it
- _Exceeding the free tier_: The API returns HTTP 429 until the minute is over; there are no overage charges. A chart above the free tier answers with the plan it needs instead of values
- _Credit card required_: No

## Equibles

[Pricing page](https://equibles.com/pricing)

- _Free tier_: 100 requests a day, shared between the hosted MCP server and the REST API. Covers SEC filings with full-text search, XBRL financial statements, earnings call transcripts, insider and congressional trades, 13F institutional holdings, ETF and fund holdings, and end-of-day stock prices. ChatGPT and Claude can connect over OAuth without an API key
- _Pros_: Filing data comes from SEC filings and company releases, and answers link back to the source document. The same data is reachable over MCP for AI assistants and over plain JSON REST with an API key; CORS is enabled
- _Limitations_: End-of-day prices only; option chains and delayed or real-time quotes need a paid plan. The daily counter resets at 00:00 UTC
- _Exceeding the free tier_: The REST API returns `429` and the MCP server replies that the daily cap is reached until the counter resets; there are no overage charges
- _Credit card required_: No

## EU B2B Compliance API

[Pricing & API reference](https://compliance.bltech.tech/pricing)

- _Free tier_: 12 requests/minute on deterministic endpoints (31 European VAT checksums, French SIREN/SIRET, IBAN, Belgian OGM, Swiss QRR, Factur-X / Peppol UBL / XRechnung 3.0 XML & PDF/A-3 validation, parsing, conversion, EPC069-12 SEPA QR, and ISO 20022 SEPA pain.001 / pain.008 up to 5 transactions/file) plus 25/day live-registry checks (INSEE SIRENE, EU VIES Art. 138, OpenPeppol Directory) with zero signup or API key required
- _Pros_: Runs over standard REST (OpenAPI 3.1) and Streamable HTTP MCP with CORS enabled, zero dependencies, SHA-256 receipts, and interactive web tools for testing without writing code
- _Limitations_: Free tier is capped at 5 items per batch, 5 transactions per SEPA XML file, 12 req/min, and 25 live-registry/composite calls per day per IP
- _Exceeding the free tier_: API returns HTTP 429 (rate limit) or HTTP 402 (daily/batch tier limit) with a structured JSON error; no automatic billing occurs unless you activate a paid Polar License Key
- _Credit card required_: No

## ExchangeRate-API

[Home page](https://www.exchangerate-api.com)

- _Free tier_: Free JSON currency conversion rate dataset
- _Pros_: No request limits, multiple data sources
- _Limitations_: Only updated every 24 hours

## Fair Value Calculator

[Developer page](https://fairvalue-calculator.com/developers)

- _Free tier_: No key, account or card for the data files: five daily-updated stock lists (undervalued stocks, overvalued stocks, value traps, largest companies, top 150 companies) as JSON and CSV under CC BY 4.0. The hosted MCP server for ChatGPT, Claude and other assistants works with a free account over OAuth, without an API key: 3 full fair-value verdicts and 30 quick snapshots a day, unlimited stock search, 5 comparisons or screens a day
- _Pros_: Covers 40,000+ listed stocks worldwide, recalculated daily from 26 valuation models; each verdict carries a fair-value range, a quality score and the 12-month trend. CORS is enabled on the JSON files, and the datasets are also archived on Zenodo with a DOI
- _Limitations_: Valuations, not market data: no price quotes or price history. The data files are fixed lists, not a per-ticker REST API; single-stock lookups go through the MCP server
- _Exceeding the free tier_: The MCP server answers with the status `free_daily_limit_reached` and no valuation until the counter resets at 00:00 UTC; a paid plan raises the limits. The data files have no daily quota, only a general rate limit
- _Credit card required_: No

## Feedvote

[Pricing](https://feedvote.app/pricing) - [Live board](https://feedvote.feedvote.app)

- _Free tier_: 1 public feedback board, roadmap, changelog, RSS feed, and 2-way Linear, Jira Cloud, and GitHub Issues sync. No time limit (includes the Powered by Feedvote badge).
- _Open source_: Free Business plan for 500+ star OSI open-source repos ([feedvote.app/open-source](https://feedvote.app/open-source)).
- _Exceeding the free tier_: Flat $49/month ($499/year) Business plan for unlimited boards, teammates, custom domains, and badge removal (starts with a 7-day Business trial, no credit card required).

## FileFeed

[Pricing page](https://www.filefeed.io/pricing)

- _Free tier_: 1 hosted SFTP login with its own private folder, 1 GB storage, 5 GB transfer/month, 1 pipeline that turns uploaded files into JSON. The REST API, the MCP server and the web file manager are included
- _Pros_: an SFTP endpoint for a client's files with no server to run; a signed webhook when a file arrives; share links and upload links for people who have no SFTP program; the free plan is not a trial
- _Limitations_: SFTP only (no FTP, FTPS or AS2); IP allow-lists are on paid plans; no dedicated IP address; a failed webhook call is not sent again; signup needs a company email address
- _Exceeding the free tier_: nothing is cut off; an email asks to remove files or to move to a paid plan ($29/month for 5 logins)
- _Credit card required_: No

## FingerprintJS Pro

[Pricing page](https://fingerprintjs.com/pricing/)

- _Free tier_: up to 1000 unique visitors per month
- _Pros_: identifies browser and hybrid mobile application users even when they purge data
- _Limitations_: the rate limit is reduced to 3 identifications per second
- _Exceeding the free tier_: the SDK returns an error

## Free LLM API Hub

[Website and API docs](https://freellmapihub.com)

- _Free tier_: the full dataset of free-tier and trial-credit LLM API offers from 60+ providers as a no-auth CORS JSON API, CSV, llms.txt and RSS feed (MIT-licensed data)
- _Pros_: every entry is dated and linked to the provider's own docs, compare pages per provider, changes published as RSS
- _Limitations_: it is a dataset, not an inference API; read-only
- _Exceeding the free tier_: no quota, the files are static
- _Credit card required_: No

## FTL

[Live app and API](https://ftl.holosol.xyz)

- _Free tier_: No API key, account, or card required for public Solana LP and token discovery REST endpoints (`/api/feed` live LP event firehose across 37 Solana DEXs, `/api/tokens/hot` trending token scores, and `/api/holdings/solana/<wallet>`)
- _Pros_: Plain JSON over HTTPS with CORS enabled, real-time Geyser-backed liquidity add/remove events across Meteora, Orca, Raydium, and PumpSwap, plus atomic LP zap transaction composition
- _Limitations_: Focused on Solana mainnet liquidity pools and DEX venues; rate limits apply to high-volume polling
- _Exceeding the free tier_: Standard rate limiting applies; dedicated high-throughput multi-chain RPC access is available pay-per-call via Holosol (`https://holosol.xyz`) with no monthly subscription
- _Credit card required_: No

## FXMacroData

[Free access docs](https://fxmacrodata.com/documentation/rate-limits?utm_source=github&utm_medium=referral&utm_campaign=stack-on-a-budget&utm_content=readme)

- _Free tier_: No key, account or card. USD macroeconomic releases (CPI, payrolls, GDP, policy rate and others) for the most recent 90 days, the USD release calendar, USD COT positioning, USD central bank press releases, and the indicator catalogue for all 22 covered currencies. Fair use of 100 requests a day
- _Pros_: Data comes straight from the official publishers (central banks and statistics agencies) and every release row carries its publication timestamp, which helps with point-in-time checks. Plain JSON over REST. A hosted MCP server is also available, and its USD release, calendar and catalogue tools work without a key too
- _Limitations_: Keyless releases become readable 15 minutes after publication. Other currencies, FX rates, commodities and history older than 90 days need a key. CORS is not enabled, so call it from a server
- _Exceeding the free tier_: Routes outside the free set return `401 api_key_required` with a subscribe link; a trial or paid key unlocks them
- _Credit card required_: No

## GeckoProxies IP API

[Tool page](https://geckoproxies.com/tools/what-is-my-ip)

- _Free tier_: `https://geckoproxies.com/api/ip` returns the caller's IP address, IP version and country as JSON, or only the IP with `?format=text`, without a key or account
- _Pros_: Shows which address a server, container or CI job goes out from, for example behind a proxy or a NAT
- _Limitations_: 120 requests a minute per IP address. Only looks up the caller's own address. No CORS headers, so call it from a server and not from a web page
- _Exceeding the free tier_: The API returns `429` with a `Retry-After` header
- _Credit card required_: No

## Geocodio

[Home page](https://www.geocod.io)

- _Free tier_: 2,500 lookups per day
- _Pros_: Forward and reverse geocoding, supports data appends such as Census data, congressional districts and timezones
- _Limitations_: Only covers US and Canada

## Health Vietnam

[GitHub & OpenAPI docs](https://github.com/healthvietnam/healthvietnam.com)

- _Free tier_: Unauthenticated Streamable HTTP MCP server (`/mcp`, 12 read-only tools), public [OpenAPI 3.1 spec](https://healthvietnam.com/openapi.json), 60 clinical calculators (60/60 via MCP & JSON API), 52 interactive health quiz methodologies, and 5 installable `SKILL.md` skills (8 live web languages, 15 directory languages)
- _Pros_: Zero-auth public health guides, validated clinical formulas (AHA PREVENT 2024, CKD-EPI 2021 eGFR, WHO Asia-Pacific BMI/TDEE, FIB-4, ADAG HbA1c, Sampson-NIH 2020 lipids), Vietnam medical facility & BHYT registry (134,700+ facilities), and healthcare salary benchmarks with no signup or API key required
- _Limitations_: Informational/educational scope only (non-diagnostic; do not send identifiable patient health information); fair-use daily limits (100 req/day residential IP, 20 req/day datacenter/VPN/proxy ASNs, 300 req/day /24 subnet; verified bots exempt) and automated clients must send a standard application `User-Agent` header
- _Exceeding the free tier_: Requests beyond daily fair-use caps return `HTTP 429` with a `retryAfter` window; commercial redistribution or dedicated SLA quotas require a separate commercial data license
- _Credit card required_: No

## Hookdeck

[Pricing page](https://hookdeck.com/pricing)

- _Free tier_: Up to 10,000 events/month, 3-day event retention, and up to 5 events/second per destination on the Event Gateway, plus free no-signup webhook testing on [Hookdeck Inspect](https://inspect.hookdeck.com)
- _Pros_: Queueing, automatic retries, filtering, payload inspection, event replay, open-source CLI (`hookdeck listen`) for local webhook forwarding, and a hosted MCP server
- _Limitations_: 3-day retention and 5 events/second per destination throughput on the free plan; inbound webhook/event gateway rather than general API hosting
- _Exceeding the free tier_: Paid plans start at $39/month with pay-as-you-go event tiers
- _Credit card required_: No

## Ignav

[Home page](https://ignav.com) - [Pricing](https://ignav.com/pricing) - [MCP docs](https://ignav.com/docs/mcp)

- _Free tier_: 1,000 one-time free successful API or MCP requests per account (shared pool across REST endpoints and hosted Streamable HTTP MCP, no expiration). Public browser Playground works with no signup.
- _Pros_: Self-serve flight prices API supporting one-way, round-trip, multi-city, and open-jaw searches, 31-day cheapest-date fare calendars (1 request covers up to 31 departure dates), IATA airport lookup, direct airline/booking-site checkout links, public OpenAPI spec, and hosted MCP server (`https://ignav.com/mcp`). Failed calls and empty booking-link lookups are not billed.
- _Limitations_: The 1,000 free requests are one-time per account rather than resetting monthly; returns live fares and checkout handoff links rather than issuing tickets.
- _Exceeding the free tier_: Requests pause with a `billing_required` error until you add a payment method—no automatic overage charges. Optional pay-as-you-go starts at $2.00 per 1,000 successful requests ($0 monthly minimum, configurable spend cap).
- _Credit card required_: No

## InboxForms

[Pricing page](https://inboxforms.com/pricing)

- _Free tier_: 300 form submissions/month across the account, unlimited forms and domains (fair use applies), 30 days of submission history. No time limit
- _Pros_: Works as the `action` of a plain HTML form, so a static site needs no server code or API key. Filtered spam does not count toward the quota, and a redirect to your own thank-you page, captcha support (Turnstile, reCAPTCHA, hCaptcha) and an MCP server are included in the free tier
- _Limitations_: 1 notification address per form, and InboxForms branding in the emails and on the default thank-you page. File attachments, webhooks and Google Sheets need a paid plan. Data is stored in the United States
- _Exceeding the free tier_: An email is sent at 80% and 100% of the quota. After that, new submissions are refused and not stored until the next calendar month or an upgrade
- _Credit card required_: No

## Indexed

[API docs](https://indexed.vc/docs/api)

- _Free tier_: An API key with no card required, 25 searches a day (company and investor search by name or website domain) and 25 credits a month for full company records with funding rounds and investors (3 credits each). `GET /api/v1/industries` needs no key
- _Pros_: Look up a company by website domain, one at a time or up to 100 per batch. Domains that are not in the database return a coverage status and cost nothing. OpenAPI 3.1 spec
- _Limitations_: Free keys cannot use bulk enrichment, webhooks or sorted listing. CORS is not enabled, so call it from a server
- _Exceeding the free tier_: Past 25 searches a day the API returns `429 SEARCH_QUOTA_EXCEEDED` until 00:00 UTC. When the monthly credits run out it returns `402 CREDIT_LIMIT_REACHED` with upgrade links, and paid plans raise both limits
- _Credit card required_: No

## IndieAPIs

[Pricing page](https://indieapis.com/pricing)

- _Free tier_: A free allowance per API, for example 500 football-data requests per month at 10 requests per minute. Exact allowances vary by endpoint, and some API trials are one-time.
- _Pros_: A single key for subscribed REST APIs and a browser playground to try requests against their documentation.
- _Limitations_: Each API has its own usage allowance and rate limit. Higher quotas and some features require a paid plan.
- _Exceeding the free tier_: The gateway returns HTTP `429` at the usage cap. There are no overage charges.
- _Credit card required_: No for free plans.

## ipapi.is

[Home page](https://ipapi.is/)

- _Free tier_: 1,000 API lookups per day
- _Pros_: The free tier includes full API output with all data types. The API is replicated on mutiple servers worldwide which results in a fast performance.
- _Limitations_: No limits
- _Exceeding the free tier_: need to pay if 1,000 free daily API lookups are exceeded

## Kite

[Kite](https://kite.new/pricing)

- _Free Tier_: Unlimited editors and viewers, 1 workspace with 3 files and 3 design systems, 100 agent actions a day
- _Pros_: UI design canvas that coding agents (Claude, ChatGPT, Cursor, Codex) edit through a hosted MCP server; frames copy out as HTML, React or Tailwind; no AI credits, the agent runs on your own plan
- _Limitations_: 3 files on the free plan; no version history
- _Exceeding the free tier_: Pro plan needed for more files or unlimited agent actions

## Let's Encrypt

[Home page](https://letsencrypt.org/)

- _Free tier_: provide SSL certificates for free
- _Pros_: free, support for wildcard certificates
- _Limitations_: certificates are valid for 90 days so automation is strongly recommended

## OddsSocket

[Free plan](https://oddssocket.com/free-odds-api/)

- _Free tier_: REST access to two bookmakers of your choice, up to 100 requests a day, with no card and no time limit
- _Pros_: current pre-match and live odds across bookmakers in 54 countries, JSON REST with public docs and an OpenAPI file, plus a remote MCP server for AI assistants
- _Limitations_: the Free plan covers two bookmakers over REST only and does not include WebSocket
- _Credit card required_: No

## OPUAS

[Football data API](https://opuas.kaimoweb.cloud?utm_source=github_stack_on_a_budget)

- _Free tier_: 1,000 API requests per day, no credit card; sample match and capabilities endpoints work with no key
- _Pros_: Live win-probability curves, shot-level xG with coordinates, pass networks and event timelines via REST and an open-source MCP server (`pip install opuas-mcp`, MIT)
- _Limitations_: Narrow coverage (about 10 competitions) and match data only - no odds/betting data; paid plans start at $29/month
- _Exceeding the free tier_: API returns an error once the daily quota is used up; no automatic charges
- _Credit card required_: No

## ostr.io

[Pricing page](https://ostr.io/info/pricing)

- _Free tier_: up to 240 prerenders, 400 monitoring checks, 800 web-analytics requests, 400 web-CRON requests
- _Pros_: simple and easy to use, "one click" setup for Monitoring and Domains Protection, Prerendering supports ES6 (ECMAScript 2015)
- _Limitations_: No limits
- _Exceeding the free tier_: need to pay, Domain Names Protections continues to work as it's free for all accounts on all plans

## PinnFeed

[Pricing page](https://pinnfeed.io/pricing?utm_source=stack-on-a-budget&utm_medium=referral&utm_campaign=directory-202612)

- _Free tier_: Pinnacle sports odds REST API with a 30-second delay, 2 sports of your choice, main markets, 1 request/s and 1,000 requests/day
- _Pros_: JSON REST with public docs and an OpenAPI 3.1 spec, prematch and live events, the same key works with its hosted MCP server for Claude, Cursor or ChatGPT, useful for odds-based side projects, models and bots
- _Limitations_: Pinnacle prices only (no other bookmakers), 30-second delay, 2 sports, main markets only, no WebSocket on the free plan (real-time REST and WebSocket are paid)
- _Exceeding the free tier_: API returns a 429 error until the daily quota resets at 00:00 UTC
- _Credit card required_: No

## QRMint

[Home page](https://qrmint.dev)

- _Free tier_: Free QR code generation API with no authentication required
- _Pros_: Generate QR codes for any content via a simple API call; supports multiple output formats; no API key or signup needed
- _Limitations_: Rate limited on the free tier
- _Credit card required_: No

## Rizamo

[Pricing page](https://rizamo.com/pricing/) - [API docs](https://docs.rizamo.com)

- _Free tier_: 2 connected social accounts, with unlimited posts, profiles, seats and agents. REST API and MCP server included.
- _Pros_: publishing, post results, comments and messages for several social networks in one API.
- _Limitations_: 600 API calls a minute, 120 of them writes. X posts, replies and reads are paid from a prepaid balance, also on the free plan.
- _Exceeding the free tier_: from the 3rd account, $4 per account a month, less from the 11th. The first 2 stay free.
- _Credit card required_: No

## Svix

[Pricing page](https://www.svix.com/pricing/)

- _Free tier_: 50,000 webhook messages/month, 7 day data retention, unlimited environments
- _Pros_: super easy to ship a reliable, scalable webhook service with automatic retries, HMAC signatures, etc.
- _Limitations_: rate limited to 10 messages/second
- _Exceeding the free tier_: need to pay but service will continue working and a sales rep will reach out

## Taskade

[Pricing page](https://www.taskade.com/pricing) - [API docs](https://docs.taskade.com)

- _Free tier_: 1 workspace for 2 users, 3 hosted apps with a database, 1 AI agent, 10 automation runs/month, 250 MB storage, 7 days of version history, REST API and hosted MCP server with 100 calls/day per user
- _Pros_: real-time collaborative projects and tasks, REST API with an OpenAPI spec, OAuth 2.0 and personal access tokens
- _Limitations_: no monthly AI credits (credits can be earned), no custom domains, signed webhooks need a paid plan
- _Exceeding the free tier_: API and MCP calls stop until the next day, more users, apps, automation runs or storage need a paid plan

## Tivrin

[Connector & MCP docs](https://tivrin.com/connector)

- _Free tier_: Unauthenticated Streamable HTTP MCP server (`/mcp/public`) and public [OpenAPI spec](https://tivrin.com/openapi.json) for live global job search, employer visa-sponsor checks, and stated-salary benchmarks across 500,000+ open roles, 34,000+ employers, and 28 global markets
- _Pros_: Zero-auth public MCP tools for Claude, ChatGPT, Cursor, Codex, and custom agents; structured JSON/REST endpoints and topic RSS/JSON feeds included
- _Limitations_: Write workflows, saved Career Vault autofill, and personalized resume-match tools require OAuth sign-in on `/mcp`; rate limited under public fair-use burst caps
- _Exceeding the free tier_: API bursts past the fair-use cap return HTTP 429; optional paid web plans and recruiter Autopilot quotas raise limits
- _Credit card required_: No

## Zumpo

[Account pricing and X usage](https://zumpo.io/pricing)

- _Free tier_: Connect two social accounts to the publishing API without a monthly account charge.
- _Pros_: Check delivery results for each destination and use the same idempotency key when retrying a request.
- _Limitations_: Each connected profile counts separately. Publishing to X with a live key draws from a prepaid balance even within the two-account tier.
- _Exceeding the free tier_: Start a monthly plan in the dashboard to connect a third account. The first two accounts remain free.
