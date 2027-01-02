# Static app hosting

<!-- TOC depthfrom:2 -->

- [Static app hosting](#static-app-hosting)
  - [AWS S3](#aws-s3)
  - [Birta](#birta)
  - [BrewPage](#brewpage)
  - [Cloudflare Pages](#cloudflare-pages)
  - [Convika](#convika)
  - [deed.page](#deedpage)
  - [Firebase hosting](#firebase-hosting)
  - [flypod](#flypod)
  - [GeminiLaunch](#geminilaunch)
  - [GitHub Pages](#github-pages)
  - [GitLab Pages](#gitlab-pages)
  - [Kiwifold](#kiwifold)
  - [Livops](#livops)
  - [Netlify](#netlify)
  - [Pagehaus](#pagehaus)
  - [Reliant](#reliant)
  - [Render](#render)
  - [Catalyst Slate](#catalyst-slate)
  - [Shipvela](#shipvela)
  - [Sobolak Hosting](#sobolak-hosting)
  - [Statpio](#statpio)
  - [Surge](#surge)
  - [Tinyworks](#tinyworks)
  - [Vercel](#vercel)

<!-- /TOC -->

## AWS S3

[Pricing page](https://aws.amazon.com/s3/pricing/)

* *Free tier*: 5 GB of storage, 20000 GET requests, 2000 PUT requests, 15 GB data transfer per month
* *Pros*: ACL policies, Custom rules and MIME types, Supports expiration, Multiple regions world-wide
* *Limitations*: Free only for 12 months

## Birta

[HTML to website](https://birta.dev/tools/html-to-website) / [Pricing](https://birta.dev/#pricing)

* *Free tier*: 20 projects, 25 MB per published version, HTTPS address per project, custom domain, form submissions, version history with rollback, visitor stats, up to 3 collaborators
* *Pros*: Paste HTML or drop an .html file and get a link that opens for 24 hours with no account; keep it in an account and it becomes a site at a permanent address. Multi-file sites publish as a folder from an account or from an AI agent over MCP; reviewers leave remarks right on the page
* *Limitations*: Static files only (no server code); a small Birta mark on free sites; the no-account link expires after 24 hours and is closed to search engines
* *Exceeding the free tier*: A new project or a version over 25 MB is refused; live sites keep working; nothing is charged
* *Credit card required*: No

## BrewPage

[Product page](https://brewpage.app) / [API docs](https://brewpage.app/api)

* *Free tier*: HTML and Markdown pages up to 5 MB, multi-file static sites up to 20 MB (300 files, 5 MB per file), files up to 5 MB (video 20 MB), JSON documents and key-value values up to 1 MB, automatic HTTPS link for every publication, 5 custom domains with a free account
* *Pros*: Publish with one HTTP POST (no signup, no API key), the returned owner token updates the content at the same URL, optional password protection, unlisted links or a public gallery, MCP server (13 tools, remote or npm `brewpage-mcp`) for AI agents, GitHub Action, OpenAPI contract
* *Limitations*: Every publication expires (default 15 days, maximum 30 days, 90 days with a free account) and is then deleted; server code is limited to one JavaScript file (`lambda.js`) per page or site and needs a free account, PHP and other runtimes are not available; custom domains need a free account; per-IP rate limits with no published figure
* *Exceeding the free tier*: The API returns an error (`400` naming the limit, `413` for a request over 25 MiB, `429` with `Retry-After`); nothing is charged
* *Credit card required*: No (no account needed either)

## Cloudflare Pages

[pricing page](https://pages.cloudflare.com)

* *Free tier*: Unlimited sites, Unlimited requests, Unlimited bandwidth, 1 concurrent build, 500 builds per month

## Convika

[Pricing page](https://convika.com/pricing/) / [Docs](https://convika.com/docs/)

* *Free tier*: 10 live pages (10 total including drafts), 10,000 page views per month, 3 custom domains with automatic HTTPS, 10 tracked links per page, 90 days of visitor analytics, HTML uploads up to 10 MB per page. View and export 200 form entries and receive up to 50 individual email notifications per UTC month across all forms.
* *Pros*: Upload an .html file, a folder or a .zip in the browser; forms that store entries (CSV/JSON export) and visitor analytics are built in; commercial use is allowed on the free plan
* *Limitations*: Free pages are public and display a Convika bar. Sending HTML code directly through MCP has a separate 2 MB limit per page.
* *Exceeding the free tier*: At 10,000 page views, editing and analytics pause. Pages stop serving 7 days later until the next UTC month or an upgrade. There is no automatic charge. After the first 200 form entries, each form can store up to 1,000 more per month, visible after upgrading.
* *Credit card required*: No

## deed.page

[Pricing page](https://deed.page/pricing) / [API docs](https://deed.page/docs)

* *Free tier*: 25 sites, 25 MB per site, 60 publishes per hour, last 10 versions kept per site, 1 custom domain, 1 webhook, automatic HTTPS on `<slug>.deed.page`
* *Pros*: Publish a single HTML file or a tarball of prebuilt files with one HTTP PUT (no CLI, no git, no build step), you choose the subdomain, the first publish returns a token that updates the same URL later, version history with rollback, remote MCP server for AI coding agents, cookieless per-site analytics
* *Limitations*: Static files only (no server-side code or databases), one request body is capped at 4 MB (larger sites use a manifest upload), no password protection on the free tier, no dashboard (API and MCP only), a lost token can only be recovered if a recovery email was attached
* *Exceeding the free tier*: The API returns an error (`403 quota_sites`, `413 quota_bytes` or `429 rate_limited`) and existing sites stay online; nothing is charged automatically
* *Credit card required*: No (no account or email needed either)

## Firebase hosting

[Pricing page](https://firebase.google.com/pricing/)

* *Free tier*: 1GB storage, 10GB/month transfer, Custom domain and HTTPS
* *Pros*: Includes CDN, Automatic HTTPS, Deployment versioning, URL rewriting (useful for HTML5 history API), Possible to define headers, Free web.app domain

## flypod

[Pricing page](https://flypod.dev/pricing) / [Docs](https://docs.flypod.dev)

* *Free tier*: 300 deploys a month, 250 MB of storage, no limit on the number of sites, 5,000 requests a day per site, last 5 versions per site kept for 7 days, automatic HTTPS on `<site-id>.flypod.page`
* *Pros*: `npx flypod ./dist` publishes a folder or a single HTML file with no account or config, and a small site is live in about a second; deploying again updates the same URL, with rollback; Markdown files are rendered into pages; `--json` output, an HTTP API and a remote MCP server for AI coding agents
* *Limitations*: Static files only (no server-side code, database or build step), 10 MB and 200 files per deploy, a site deployed without an account expires after 14 days, a free account keeps a site for 6 months after its last deploy, custom domains and password protection are paid
* *Exceeding the free tier*: New deploys are refused with an error (`quota_exceeded`) until the monthly reset and existing sites stay online; a site past its daily request cap shows a notice until midnight UTC; nothing is charged automatically
* *Credit card required*: No (no account needed to deploy)

## GeminiLaunch

[Pricing page](https://www.geminilaunch.com/pricing)

* *Free tier*: 3 static sites, 5 MB per site, automatic HTTPS on a GeminiLaunch subdomain, 20 publishes a day from AI assistants over MCP
* *Pros*: Paste HTML or a single React file, or upload a folder or a ZIP; no Git or CLI needed
* *Limitations*: Static files only (no server code or database); a small badge on free sites; free sites can be edited only in the first 30 minutes after publishing; custom domains, password protection and analytics are paid
* *Exceeding the free tier*: A new site or an upload over 5 MB is refused; live sites stay online; nothing is charged
* *Credit card required*: No

## GitHub Pages

[Product page](https://pages.github.com/) / [More info](https://help.github.com/articles/what-is-github-pages/)

* *Free tier*: 1GB storage, 100GB bandwidth or 100K requests/month, 10 builds per hour
* *Pros*: Deploy with git, Provide automatic page generator, Automatic HTTPS
* *Limitations*: Only with GitHub

## GitLab Pages

[Product page](https://pages.gitlab.io/) / [More info](https://about.gitlab.com/2016/04/07/gitlab-pages-setup/)

* *Free tier*: Completely free for cloud hosted, self hosted version of Gitlab available
* *Pros*: Use any static website generator, Custom domains
* *Limitations*: Only works with GitLab, No automatic HTTPS

## Kiwifold

[Pricing page](https://kiwifold.com/price)

* *Free tier*: 5 projects, 500 MB of storage, custom domains, automatic HTTPS
* *Pros*: Upload a folder, a ZIP or a single file and get a link, no Git needed; password protection, visitor stats and the last 10 versions are included; no ads or badge
* *Limitations*: Static files only (no PHP or databases); free links are closed to search engines, a custom domain is not
* *Exceeding the free tier*: A new project or upload over the limit is refused; live sites stay online; nothing is charged
* *Credit card required*: No

## Livops

[Pricing page](https://livops.dev/en/docs/pricing)

* *Free tier*: 30 static sites, custom domains with automatic HTTPS, 3 team members, 2 concurrent builds, 30 builds a day and 40 a month, 100 form submissions a month, 7 days of visitor analytics, and one 500 MB PostgreSQL database plus one 1 GB object storage bucket per team
* *Pros*: Point it at a GitHub repository and it reads the repository to work out the framework and the install, build and start commands; every push to the chosen branch deploys. The commands can be overridden from a `livops.json` file in the repository. The same account also runs Telegram bots, workers, cron jobs and server apps once a project outgrows a static site, and there is a remote MCP server so a coding agent can deploy and inspect projects.
* *Limitations*: Credits for the paid side are bought in Uzbek so'm through Payme or Click only. There is no free trial for paid projects: a Telegram bot is 19 credits a month and a server app 39 (1 credit is 1,000 so'm), though an account that has never paid gets one 15-minute run of its first paid app. Interface in Uzbek, Russian and English.
* *Exceeding the free tier*: Builds past the monthly allowance cost 1 credit each and form submissions 100 per credit. With no credits left those stop with an "Out of credits" message, and the static sites and the rest of the free tier keep working.
* *Credit card required*: No

## Netlify

[Pricing page](https://www.netlify.com/pricing/)

* *Free tier*: Unlimited sites, Custom domain, Automatic HTTPS
* *Pros*: Deployment with git, Custom redirect rules, Webhooks and Notifications for integration with third party services, Form handling, User authentication handling, CMS

## Pagehaus

[Product page](https://pagehaus.app) / [Pricing](https://pagehaus.app/pricing)

* *Free tier*: 1 site at yourname.pagehaus.site with HTTPS, 250 MB storage, 20 GB of traffic a month, 50 contact form messages a month, 7 days of version history, cookie-free visitor stats
* *Pros*: Upload files, folders or a zip in the browser, over SFTP, with a command-line tool or a GitHub Action, or from Claude and ChatGPT over MCP; Server Side Includes for shared headers and footers; contact forms with no code; a Markdown blog with RSS; `_redirects` rules
* *Limitations*: Static files only (no server code); custom domains on paid plans (from $4/month); 25 MB per file; links on free sites are nofollow
* *Exceeding the free tier*: Uploads are refused when storage is full; sites keep running past the traffic allowance, with emails at 80% and 100%, and are paused only at three times the limit; nothing is charged
* *Credit card required*: No

## Reliant

[Pricing page](https://reliantlabs.io/pricing) / [Hosting docs](https://docs.reliantlabs.io/hosting/overview)

* *Free tier*: Any number of static sites in one organization per person (each environment is its own site), 1 GiB storage per site and 10 GiB in total, 10 GiB traffic per month, served through a CDN with HTTPS
* *Pros*: Deployed with the open-source forge CLI (`npx @reliantlabs/forge env deploy prod`), which adopts an existing Vite app or Next.js static export in place; a site can also be deployed with no account (`--claimable`), which returns a URL and a claim link
* *Limitations*: Static exports only on the free tier (backends and managed Postgres need billing); sites in a person's other organizations are queued until billing is set up; a deploy made without an account goes offline after 72 hours unless it is claimed
* *Exceeding the free tier*: Past 10 GiB of traffic the site answers 429 until the month rolls over; a release too large for the storage cap is held with a message
* *Credit card required*: No

## Render

[Pricing page](https://render.com/pricing)

* *Free tier*: 100GB outbound bandwidth per month (unlimited inbound)
* *Pros*: Includes CDN, Deploy with git, Custom domains, Automatic HTTPS
* *Limitations*: Free tier does not allow GitHub actions to track deployments. You can use [this tool](https://github.com/marketplace/actions/render-github-action) instead.

## Catalyst Slate

[Product & Pricing page](https://catalyst.zoho.com/slate/index.html?src=header)

* *Free tier*: 500 MB CDN storage, 300,000 requests, 100,000 ISR reads, 50,000 ISR writes, 25,000 GB-seconds function invocations, 72,000 GB-seconds build compute free per month
* *Pros*: No Credit card required to get started, Pay-as-you-go after free tier limit, Supports all major JS frameworks(React, Next.JS, Vue, Angular, and more), Git-based auto deploys from GitHub, GitLab, and Bitbucket, Automatic SSL provisioning and managed CDN, Rollback to any previous deployment, Instant live previews with code change.
* *Limitations*: Three preview deployments per app.

## Shipvela

[Product and pricing page](https://shipvela.com/#pricing) / [Deployment documentation](https://shipvela.com/docs)

* *Free tier*: 3 projects and 20 publishes per month, custom domains and managed HTTPS
* *Pros*: GitHub repository imports, CLI publishing of prebuilt static files, deployment history and build logs
* *Limitations*: Hobby supports static websites and React/Vite output; server-rendered Next.js requires a paid plan. CLI uploads are limited to 50 MB and 5,000 files. General backend servers and databases are not provisioned.
* *Exceeding the free tier*: New publishing is blocked until the monthly allowance resets or the account upgrades; no automatic overage charges
* *Credit card required*: No

## Sobolak Hosting

[Pricing page](https://sobolak.org) / [Status](https://sobolak.org/status)

* *Free tier*: 1 website, 5 GB storage, HTTPS, a name.sobolak.site address
* *Pros*: Upload files or a whole folder in the browser; uploaded files are checked for malware and scams; runs on the host's own hardware in North America
* *Limitations*: Static websites only on the free plan; WordPress and custom domains need a paid plan; one free plan per person; small independent host with no uptime guarantee, so keep your own copy of your files
* *Exceeding the free tier*: Uploads that don't fit in the 5 GB are refused; nothing is charged
* *Credit card required*: No

## Statpio

[Product page](https://statpio.com) / [Pricing](https://statpio.com/pricing)

* *Free tier*: 1 website at yourname.onstatpio.com with HTTPS and no end date, 250 MB storage, 250 contact form messages a month with an inbox and email alerts, visitor stats for the last 30 days, password protection, 5 saved versions
* *Pros*: Drop a zip, a folder or one HTML file in the browser, or publish from Claude, ChatGPT and Cursor over MCP or with `npx statpio deploy`; contact forms work without code; `_redirects` and `_headers` files are read
* *Limitations*: Static files only (no server code); custom domains, GitHub deploys and the blog are on paid plans (from $9/month); 25 MB per upload; a small badge on free websites, which search engines don't list
* *Exceeding the free tier*: Messages over the limit are kept locked for 90 days and open when you upgrade; a second website needs a paid plan; nothing is charged
* *Credit card required*: No

## Surge

[Pricing page](http://surge.sh/pricing)

* *Free tier*: Unlimited deployments, Unlimited bandwidth, Automatic HTTPS
* *Pros*: Deploy from CLI, Custom 404 pages
* *Limitations*: No custom redirects in free tier, No custom domain in free tier

## Tinyworks

[Product page](https://tinyworks.io/host-html-file/) / [Pricing](https://tinyworks.io/pricing/)

* *Free tier*: 1 live site or PDF up to 5 MB at yourname.tinyworks.host with HTTPS and no end date, 25 contact form messages a month with an inbox, visitor stats for the last 24 hours, 3 saved versions
* *Pros*: Upload an HTML file, a zip or a PDF in the browser, or publish from Claude and ChatGPT over MCP; private preview before you publish; a PDF opens as pages or as a flipbook, and its QR code stays the same when you replace the file
* *Limitations*: Static files only (no server code); a small Tinyworks badge on free sites; custom domains on paid plans (from $9/month)
* *Exceeding the free tier*: A site over 5 MB is live for 7 days and then pauses with its files saved; nothing is charged
* *Credit card required*: No

## Vercel

[Pricing Page](https://vercel.com/pricing)

* *Free tier*: Unlimited websites, Automatic HTTPS, Deployment with git, Analytics for 1 project, [sponsorship](https://vercel.com/support/articles/can-vercel-sponsor-my-open-source-project) for open source projects
* *Pros*: Various starter templates, DNS management, Edge CDN, first-class support for Next.js
* *Limitations*: Free tier does not allow commercial usage

## Zonu Builder

[Product page](https://nic.zonu.org/)

* *Free tier*: 3 hosted sites with unlimited pages, 20 core blocks, 4 themes, and 50 MB storage on `builtwith.zonu.org` or your own domain; also includes 3 free subdomains (4+ chars, 12-month renewal) on `zonu.org`, `lo.mk`, `0484848.xyz`, and `4242000.xyz` with PowerDNS, NS records, DDNS, REST API, and automated TLS
* *Pros*: Custom domains included on the free tier, built-in DNS/DDNS and one-click DNS presets (GitHub Pages, Vercel, Netlify, Render), automated DNS-01 TLS certificates downloadable via API, no phone or KYC verification
* *Limitations*: Visual static/block sites only (no server-side runtime); 12-month manual renewal on the free tier; optional custom-domain mail (`roxm.top`) and extra blocks/themes require the paid plan
* *Exceeding the free tier*: Creation of additional sites or domains is blocked with an error until upgraded to Premium ($3/month or $18/year for 10 domains, 50 sites, 42 blocks, 14 themes, and 17 DNS record types)
* *Credit card required*: No
