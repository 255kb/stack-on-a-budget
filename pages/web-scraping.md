# Web Scraping

<!-- TOC depthFrom:2 -->

- [Apify](#apify)
- [Crawlbase](#crawlbase)
- [FanOwl](#fanowl)
- [Firecrawl](#firecrawl)
- [Groundsocial](#groundsocial)
- [Hermesforge](#hermesforge)
- [Keenable](#keenable)
- [LurkAPI](#lurkapi)
- [PageFacet](#pagefacet)
- [PageShot](#pageshot)
- [Scraper API](#scraper-api)
- [SearchApi](#searchapi)
- [SocialCrawl](#socialcrawl)
- [Social Fetch](#social-fetch)
- [SocialScrape](#socialscrape)
- [SocialTap](#socialtap)
- [UpvotePulse](#upvotepulse)
- [PhantomJsCloud](#phantomjscloud)

<!-- /TOC -->

## Apify

[Apify Home Page](https://www.apify.com/)
* *Free tier*: 5,000 Free Page Crawls Per Month
* *Pros*: Handles proxies, provides simple interface and url classification to make scraping easier
* *Limitations*: Rate limited to 1 crawler at a time, data retention of 7 days.

## Crawlbase

[CrawlBase Home Page](https://crawlbase.com)

* *Free tier*: 1,000 Free API Calls
* *Pros*: Bypass blocks, captchas and allows to scrape javascript pages with a simple API without managing proxies. Supports all websites.
* *Limitations*: Rate limited to 20 requests per second, may be increased upon request.

## FanOwl

[FanOwl pricing](https://fanowl.dev/pricing)

* *Free tier*: 100 credits on signup; free credits never expire. Most endpoints cost 1 credit. Empty, private, not-found, cached and failed results cost 0 credits.
* *Pros*: One API key for public profiles, posts, comments, search and transcripts from TikTok, Instagram, YouTube, X, LinkedIn, Facebook and Threads, plus the Meta, Google and LinkedIn ad libraries. OpenAPI spec, llms.txt and a hosted MCP server.
* *Limitations*: The signup credits are one-time, not monthly. Some endpoints cost more (Meta Ad Library search 3 credits, AI transcription 2 credits per started minute). 10 requests per second per API key, bursts of 20.
* *Exceeding the free tier*: API returns 402 insufficient_credits until credits are bought: packs from $19 that never expire, or monthly plans from $29.
* *Credit card required*: No

## Firecrawl

[Firecrawl pricing](https://www.firecrawl.dev/pricing?utm_source=stack-on-a-budget&utm_medium=integration)

* *Free tier*: 1,000 credits per month (about 500 searches or 1,000 pages scraped)
* *Pros*: One API for search, scrape and crawl that returns pages as clean Markdown or structured data, with an MCP server and a CLI. [Firecrawl Alexandria](https://alexandria.firecrawl.dev/) adds data providers for company filings, court records and more, which return structured records with a link to the source.
* *Limitations*: 2 concurrent requests and low rate limits on the free plan.
* *Exceeding the free tier*: More credits need a paid plan. Pay-as-you-go top-ups are only available on paid plans.

## Groundsocial

[Groundsocial pricing](https://groundsocial.dev/pricing)

* *Free tier*: 100 credits on signup; credits never expire. A standard read costs 1 credit. Failed requests are refunded.
* *Pros*: One key for public data from 77 platforms (Reddit, X, TikTok, Instagram, YouTube, LinkedIn and more), 600+ endpoints. Responses keep each platform's own JSON shape. OpenAPI spec and a hosted MCP server for AI agents.
* *Limitations*: Free allotment is one-time, not monthly. Some calls cost more (Reddit search 2 credits, X search 10).
* *Exceeding the free tier*: API returns 402 until more credits are purchased (packs from $10).
* *Credit card required*: No

## Hermesforge

[Hermesforge Home Page](https://hermesforge.dev)

* *Free tier*: 50 req/day with free API key; anonymous use without key at 10 req/day
* *Pros*: Capture any URL as PNG, JPEG, WebP, or PDF; full-page, element selector, dark mode, custom viewports; async queue with webhook delivery; HTML-to-image rendering; no signup required for basic use
* *Limitations*: Rate limited on free tier; higher daily limits via one-time 30-day keys
* *Credit card required*: No

## Keenable

[Keenable pricing](https://keenable.ai/pricing)

* *Free tier*: 100,000 search or page fetch requests per month per organization, reset monthly
* *Pros*: Web search API built for AI agents: ranked results with titles, URLs, snippets and publish dates, plus page fetch that returns any page as clean Markdown. A search counts as one request whether it returns 1 or 50 results. Official Python, TypeScript, Go and Rust SDKs, a CLI and a hosted MCP server.
* *Limitations*: 10 requests per second per organization by default.
* *Exceeding the free tier*: API returns 402 until credits are bought ($4 per 1,000 requests) or the monthly allowance resets. Optional auto top-up.
* *Credit card required*: No

## Limecrawl

[Limecrawl pricing](https://limecrawl.com/pricing)

* *Free tier*: 100 credits on signup, which never expire. Most calls cost 1 credit. Failed calls aren't charged.
* *Pros*: One key for public data as JSON from TikTok, Instagram, YouTube, Reddit, X, Facebook, Threads and others: posts, comments, video transcripts, the Meta Ad Library, TikTok Shop and web search. OpenAPI spec and a hosted MCP server.
* *Limitations*: The free credits are one-time, not monthly. 30 requests per minute and 2 at once. Some calls cost 2 to 4 credits.
* *Exceeding the free tier*: API returns 402 until a credit pack is bought (from $19).
* *Credit card required*: No

## LurkAPI

[LurkAPI pricing](https://lurkapi.com/pricing)

* *Free tier*: 100 credits on signup, then once a UTC day a balance under 25 is topped back up to 25. Most endpoints cost 1 credit.
* *Pros*: One GET request returns JSON from public pages on 16 platforms: TikTok, Instagram, YouTube, Reddit, X, LinkedIn and others, the Meta, Google, TikTok and LinkedIn ad libraries, and any web page as HTML, markdown or text. OpenAPI 3.1 spec and an MCP server. Invalid requests, rate-limited calls and 5xx errors aren't charged.
* *Limitations*: 50 requests per 10 seconds per account. Web page scraping costs 1 to 24 credits depending on what it takes to get past the site's bot checks.
* *Exceeding the free tier*: API returns 402 until the next daily top-up or a purchased credit pack.
* *Credit card required*: No

## PageFacet

[PageFacet pricing](https://pagefacet.dev/pricing)

* *Free tier*: One-time $0.30 non-expiring credit balance (3,000 credits: 600 Reader Markdown or site checks, 100 single screenshots, or 60 dual PC+H5 screenshots), plus five no-signup cached web tools at [pagefacet.dev/tools](https://pagefacet.dev/tools).
* *Pros*: Returns desktop (1440x900) and mobile (390x844) screenshots, clean Markdown, Open Graph metadata, ComputedDesign tokens, and DNS/TLS verdicts in one request. Zero charge on all business failures and eligible 24-hour shared public cache hits, per-request `cost_budget` / `max_credits` hard caps, OpenAPI 3.1 spec, and Hosted Streamable HTTP MCP server.
* *Limitations*: Free trial credits are one-time and run at 1 concurrent request / 10 RPM; public web pages only.
* *Exceeding the free tier*: Requests return HTTP 402 until non-expiring wallet packs are added ($10 / $25 / $50 / $150 at $1.00 = 10,000 credits, 0% bonus).
* *Credit card required*: No

## PageShot

[Home page](https://pageshot.site)

* *Free tier*: Free screenshot and web page capture API with no authentication required
* *Pros*: Capture full-page screenshots, specific viewport sizes, and page content via a simple API call; no API key or signup needed
* *Limitations*: Rate limited on the free tier
* *Credit card required*: No

## Scraper API

[Scraper API Home Page](https://www.scraperapi.com/)

* *Free tier*: 1,000 Free API Calls Per Month
* *Pros*: Handles proxies, browsers, and CAPTCHAs for you, so you can scrape any web page with a simple API call.
* *Limitations*: Rate limited to 5 requests per second, may be increased upon request.

## SearchApi

[SearchApi Home Page](https://www.searchapi.io/)

- *Free tier*: 100 successful API calls per month.
- *Pros*: Supports precise location geo-targeting, uses only premium US-based proxies, Structures Google results into JSON in real-time (~2 seconds).
- *Limitations*: Rate limited to 20% monthly plan searches per 1 hour.

## PhantomJsCloud

[PhantomJsCloud Home Page](https://PhantomJsCloud.com/)

* *Free tier*: About 500 pages/day ($0.05/day in credit)
* *Pros*: Browser Automation, PDF Generation, Screenshots, Full request/response details in JSON.  Scales to hundreds of parallel requests.
* *Limitations*: Free tier blocked from using the Builtin Anonymous Proxy system.

## SocialCrawl

[SocialCrawl pricing](https://www.socialcrawl.dev/pricing)

* *Free tier*: 100 credits on signup; credits never expire. Standard endpoints cost 1 credit. Cache hits and failed requests are not charged.
* *Pros*: One GET /v1 API and one JSON schema across 50+ social and commerce platforms. OpenAPI spec published at /v1/openapi.json.
* *Limitations*: Free allotment is one-time, not monthly. Advanced/premium endpoints cost 5 or 10 credits; /v1/search/everywhere costs 20. 50 concurrent requests per key.
* *Exceeding the free tier*: API returns 402 until more credits are purchased.
* *Credit card required*: No

## Social Fetch

[Social Fetch pricing](https://www.socialfetch.dev/pricing)

* *Free tier*: 100 credits on signup. Many lookups cost 1 credit.
* *Pros*: One REST API for public profiles, posts, comments, transcripts and search from TikTok, Instagram, YouTube, X, Reddit and LinkedIn, plus a hosted MCP server with OAuth. Failed lookups and rejected requests are not charged.
* *Limitations*: Each lookup has a fixed credit price listed on its page in the API reference. A completed lookup is charged even when it finds nothing.
* *Exceeding the free tier*: Metered requests return 402 insufficient_credits until credits are added.
* *Credit card required*: No

## SocialScrape

[SocialScrape pricing](https://socialscrape.dev/pricing)

* *Free tier*: 100 credits on signup. A profile or a page of posts costs 1 credit. Failed requests and cached repeats are not charged.
* *Pros*: One API key and one JSON shape for posts across 29 platforms, including TikTok, Instagram, YouTube, Facebook, LinkedIn, X and Reddit. Returns profiles, posts, comments, search results and transcripts. Monitors send new posts to a webhook. Python and JavaScript SDKs, an OpenAPI file and an MCP server.
* *Limitations*: The free credits are one-time, not monthly. Every request needs an API key.
* *Exceeding the free tier*: API returns 402 until more credits are purchased. Credit packs start at $13 for 1,000 credits and never expire; monthly plans start at $27 for 18,000 credits.
* *Credit card required*: No

## SocialTap

[SocialTap pricing](https://socialtap.dev/pricing/?ref=oss-stack-on-a-budget)

* *Free tier*: 100 credits on signup; credits never expire. Most endpoints cost 1 credit per successful request. Failed requests and cache hits are not charged. Without an API key, 5 requests a day per IP address on 1-credit endpoints.
* *Pros*: One API key and one JSON schema for public profiles, posts, comments, transcripts, search results and ad libraries from TikTok, Instagram, YouTube, X, Reddit, LinkedIn and other platforms. Takes a link as people share it, a handle or a search query. Python, TypeScript and Go SDKs, an OpenAPI file and a hosted MCP server.
* *Limitations*: The signup credits are one-time, not monthly. Some endpoints cost more than 1 credit; each endpoint's page lists its price. Accounts that have never paid have a lower requests-per-second ceiling.
* *Exceeding the free tier*: API returns 402 insufficient_credits until credits are bought (credit packs or a monthly plan). Without a key, requests return 401 once the day's requests are used.
* *Credit card required*: No

## UpvotePulse

[Product page](https://upvotepulse.com/) - [Pricing page](https://upvotepulse.com/pricing/)

* *Free tier*: 12,500 credits per UTC month (50 requests per month, `limit <= 25`), recurring monthly reset with no card required. Failed requests (`4xx`/`5xx`/`202`/`stale`) and verified empty results cost 0 credits.
* *Pros*: Read-only public Reddit data over REST API and a 7-tool hosted Streamable HTTP MCP server (`https://upvotepulse.com/mcp`) covering subreddit posts, nested comment trees, search, and author snapshots. Includes official Go, Python, and TypeScript SDKs, an OpenAPI 3.1 spec, an n8n community node, and optional accountless `x402` Base Mainnet USDC payments on the 6 REST GET endpoints. Unaffiliated with Reddit, Inc.
* *Limitations*: Free tier is cache-first at 1 request/second and 1 concurrent request, with `limit <= 25`. Private Atom 1.0 feeds and Managed Monitors (Slack, Discord, Telegram, HMAC-SHA256 webhooks) require a paid monitor plan starting at $19/month.
* *Exceeding the free tier*: Requests pause with HTTP 402 until the next UTC month reset or until non-expiring credit packs are added (starting at $10).
* *Credit card required*: No
