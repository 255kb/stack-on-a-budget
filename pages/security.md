# Security

<!-- TOC depthFrom:2 -->

- [DomainKits NRD Lookup Table](#domainkits-nrd-lookup-table)
- [IPASIS](#ipasis)
- [NetAPI](#netapi)
- [Scanify](#scanify)
- [Snyk](#snyk)
- [Trustgate](#trustgate)
- [Vetter](#vetter)
- [Vetto](#vetto)

<!-- /TOC -->

## DomainKits NRD Lookup Table

[Download page](https://domainkits.com/download/nrd-lookup-table)

- *Free tier*: hourly binary lookup files covering domains registered in the last 7, 30, or 60 days across nearly 1,400 TLDs (up to 30 downloads per IP per day, CC BY 4.0), no account or API key
- *Pros*: 100% offline local checks with zero query leakage (30-day file holds 17.5M domains in 21 MB, runs inside 128 MB RAM); includes open Python and Go readers plus a Pi-hole v6 example
- *Limitations*: answers yes/no newly-registered checks only and does not list the domains (attribution required under CC BY 4.0)
- *Exceeding the free tier*: downloads past 30 per IP per day are rate-limited until the next day; nothing is charged and no account is required
- *Credit card required*: No

## IPASIS

[Pricing page](https://ipasis.com/#pricing)

- *Free tier*: 1,000 API requests/day for real-time bot detection, IP reputation scoring, VPN/proxy/Tor detection, and email validation. Single REST endpoint returns an Interaction Trust Score (0-100).
- *Pros*: sub-20ms response time, combines IP intelligence and email risk in one call, simple JSON API with no SDK required, live scanner tool at ipasis.com/scan
- *Limitations*: free tier limited to 1,000 requests/day
- *Exceeding the free tier*: API returns a rate limit error; paid plans available for higher volumes
- *Credit card required*: No

## NetAPI

[API documentation and limits](https://netapi.com/help/api/)

- *Free tier*: JSON API without a key or account: checks of a domain or IP against the NetAPI compromised lists, Top 1M rank, TLD, registrar and DNS provider figures, and a search of domains registered in the last 7 days (1,000 checks a day per IP, 50 searches a day). A free account adds domain and reverse IP lookups (50 a day). The Top 1M list and the compromised domain and IP lists are free daily downloads (CC BY 4.0)
- *Pros*: no signup for the free methods; the IP list comes from the provider's own honeypot sensors; the same data is available as an MCP server for AI agents
- *Limitations*: lower per-minute limits without a key (30 a minute for the checks, 6 for the new-domain search); full domain lists and datasets need a paid plan
- *Exceeding the free tier*: the API answers `429` with a `Retry-After` header until the minute or the day is over
- *Credit card required*: No

## Scanify

[API docs and limits](https://scanify.to/developers)

- *Free tier*: link, domain and URL-expand checks over a REST API with no key and no sign-up: 50 requests a day and 5 a minute per IP address. Each answer gives the redirect chain, domain age, certificate and brand look-alike signals, plus an allow, review or block recommendation with the reasons. The web scanner for links, files and IP addresses is free to use too.
- *Pros*: no account needed to start; plain JSON over HTTPS; also works as an MCP server for AI agents and as a GitHub Action for checking links in pull requests
- *Limitations*: without a key, only the check, expand and domain endpoints are open and batches aren't; a free key adds 1,000 starter credits and 30 requests a minute
- *Exceeding the free tier*: the API answers 429 `daily_limit_reached` until the next day. Nothing is charged.
- *Credit card required*: No

## Snyk

[Pricing page](https://snyk.io/plans/)

- *Free tier:* 200 open source tests, 100 container tests, 300 IaC tests, 100 Snyk Code tests - all per month.
- *Pros:* GitHub Pull Requests integration, IDE extensions, a CLI
- *Limitations:* No license reports, JIRA integrations, API or rich reports

## Trustgate

[Pricing page](https://trustgate.live/pricing)

- *Free tier*: 100 credits every 30 days (1 credit is one IP, email, phone or domain check) plus 1,000 IP checks a day at the lowest strictness level. Web checker and full API, 3 rules, 3 lists, 7 days of history.
- *Pros*: one API and one credit pool for IP/proxy/VPN/Tor, email, phone and domain checks; every 0-100 score comes with the weighted signals behind it; SDKs for Python, Node and PHP; OpenAPI 3.1 spec
- *Limitations*: the 1,000 free daily IP checks run at the lowest strictness level only; a phone check with a live HLR lookup costs 5 credits; 1 seat; webhooks and bulk uploads are on paid plans
- *Exceeding the free tier*: checks stop and the API answers `success: false` with a message until the next 30-day period, unless you bought a credit pack. Nothing is charged automatically.
- *Credit card required*: No

## Vetter
[Pricing page](https://vetter.sh/#pricing)
- *Free tier*: hourly IP blocklists of the 10,000 strongest attacker IPs, a separate list of 5,000 AI-traffic IPs, and an IP lookup. No account needed.
- *Pros*: built from the publisher's infrastructure and decoy sensors, plain-text and firewall-ready formats, setup guides for 90 firewalls, servers and apps
- *Limitations*: free lists are capped at 10,000 entries and rebuilt hourly; free for use on your own systems only
- *Exceeding the free tier*: paid plans give the full list, updated every 15 minutes, from $9/month
- *Credit card required*: No

## Vetto

[Pricing page](https://usevetto.com/#pricing)

- *Free tier*: 1 site, 1,000 email checks per month on signup forms (re-checking the same address doesn't count). Disposable and dead-domain blocking, "did you mean" fixes for typo'd emails, bot honeypot. Privacy relays (Apple Hide My Email, Firefox Relay, DuckDuckGo) are allowed.
- *Pros*: one script tag, no backend changes needed on the free tier, checks fail open so signups never break.
- *Limitations*: a small "Protected by Vetto" link is shown under its messages; Gmail alias detection, signed verdict tokens and the server-side API are paid features.
- *Exceeding the free tier*: checks are skipped and signups go through unchecked until the next month.
- *Credit card required*: No
