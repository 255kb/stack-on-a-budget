# Monitoring

<!-- TOC depthFrom:2 -->

- [12happy](#12happy)
- [Beamfar](#beamfar)
- [DMARCmetric](#dmarcmetric)
- [exit1.dev](#exit1dev)
- [Google Stackdriver](#google-stackdriver)
- [Healthchecks.io](#healthchecksio)
- [Heartbell](#heartbell)
- [Hollowbeat](#hollowbeat)
- [Honeybadger.io](#honeybadgerio)
- [Keptick](#keptick)
- [Librato](#librato)
- [Mailpassed](#mailpassed)
- [MonitorMonk](#monitormonk)
- [New Relic](#new-relic)
- [NoCert](#nocert)
- [OnlineOrNot](#onlineornot)
- [Sematext SPM](#sematext-spm)
- [SolidPing](#solidping)
- [Uptime Robot](#uptime-robot)
- [Upwatchly](#upwatchly)
- [PingPong](#pingpong)
- [QuickStatus.dev](#quickstatusdev)
- [Waitcher](#waitcher)
- [ZoneBI](#zonebi)

<!-- /TOC -->

## 12happy

[Product page](https://www.12hpy.com/?utm_source=stack-on-a-budget) - [Pricing page](https://www.12hpy.com/pricing?utm_source=stack-on-a-budget)

* *Free tier*: 50 monitors (HTTP, keyword, ping, TCP) checked every 5 minutes, alerts by email, Slack, Telegram and the iPhone/Android apps, 1 public status page, 3 months of history, 1 API key.
* *Pros*: By default, a failed check is re-checked from a second location before anyone is alerted. Public REST API and an open-source MCP server (works on the free plan). Free tools (website down checker, DNS propagation checker) without an account.
* *Limitations*: 5-minute check interval, 1 user, up to 10 alert channels, the status page uses a 12happy address and branding. SMS, webhooks, heartbeat (cron) monitors and maintenance windows are on paid plans.
* *Exceeding the free tier*: Adding monitors beyond 50 is refused until you upgrade.
* *Credit card required*: No.

## Beamfar

[Product page](https://beamfar.com/features) - [Pricing page](https://beamfar.com/pricing)

* *Free tier*: 1 website (its page, SSL certificate and DNS records) checked every 5 minutes from two regions in the EU, alerts by email and push notification, 1 public status page, 1 month of history, read-only REST API and MCP server (3,000 requests a month). No end date.
* *Pros*: An incident shows what changed just before it, for example a DNS record, the SSL certificate or a redirect. An outage has to be seen from more than one region before an alert is sent (or by one region several times, if no other can check). 30 free checks on the website work without an account.
* *Limitations*: One website and one user. Slack, webhook and other alert channels, checks of cron jobs and the daily security scan are on paid plans.
* *Exceeding the free tier*: A second website needs a paid plan. API requests above the limit get HTTP 429 until the next month.
* *Credit card required*: No.

## DMARCmetric

[Product page](https://dmarcmetric.com/?utm_source=stack-on-a-budget) - [Pricing page](https://dmarcmetric.com/pricing.html?utm_source=stack-on-a-budget)

* *Free tier*: 1 domain, 10,000 messages/month of DMARC aggregate reports, 30-day history, email alerts and digests (weekly by default).
* *Pros*: Shows which services send mail as your domain and whether each one passes SPF/DKIM alignment, plus a policy advisor that re-checks your live DMARC record. The DMARC/SPF/DKIM checkers and the DMARC XML report viewer work without an account.
* *Limitations*: Forensic (RUF) reports, MTA-STS/TLS-RPT checks and team members require a paid plan.
* *Exceeding the free tier*: Reports keep being collected (nothing is dropped); upgrading lifts the 10,000-message monthly limit. A second domain requires a paid plan.
* *Credit card required*: No.

## exit1.dev

[Product page](https://exit1.dev) - [Pricing page](https://exit1.dev/pricing)

* *Free tier*: 50 monitors checked every 5 minutes, 300 alert emails per month, 1 webhook, Slack, Discord and Microsoft Teams alerts, 1 public status page, 60 days of history, 1 API key.
* *Pros*: HTTP, TCP, UDP, WebSocket, ping and heartbeat (cron) checks plus SSL certificate expiry. A failed check is tested again from a second region (Frankfurt or Boston) before an alert is sent. The REST API and the MCP server work on the free plan, so a coding agent can create the monitors.
* *Limitations*: Only two check regions, and choosing between them is a paid feature. 1 user. The status page keeps the exit1.dev badge. DNS and domain expiry monitoring, maintenance mode and SMS are on paid plans.
* *Exceeding the free tier*: New monitors are refused above 50, existing ones keep running. New accounts start with 7 days of a paid plan and then move to the free one, without a charge.
* *Credit card required*: No.

## Google Stackdriver

[Pricing page](https://cloud.google.com/stackdriver/pricing)

* *Free tier*: 5 GB of logs with 7 day retention, read access API, basic email alerting
* *Pros*: Integrated monitoring, logging and diagnostics suite for applications running on Google Cloud Platform and Amazon Web Services.

## Healthchecks.io

[Product page](https://healthchecks.io)

* *Free tier*: monitor up to 20 jobs, invite two team members.
* *Pros*: Monitor cron jobs, background services, scheduled tasks. API access, many integrations, open-source (can be self-hosted).
* *Limitations*: no SMS notifications for the free tier, no SSO login options

## Heartbell

[Product page](https://heartbell.dev/?ref=stack-on-a-budget) - [Limits](https://heartbell.dev/AGENTS.md)

* *Free tier*: without signup, 10 heartbeat checks, 10 timers and 500 webhooks/day; after claiming the account (free), 20 checks, 20 timers with cron schedules and 1,000 webhooks/day kept 7 days.
* *Pros*: The first API or MCP call creates the account and returns a token, no signup form. Ping URLs are Healthchecks.io-compatible (`/start`, `/fail`, exit code), so existing cron and backup hooks work by changing the base URL. Alerts by Telegram, email or web push. Also has a webhook inbox and a "wait for a human approval" call for scripts and AI agents.
* *Limitations*: Unclaimed accounts are deleted after 14 days (extended while in use with an alert channel on). No SMS or Slack alerts. No SLA.
* *Exceeding the free tier*: API returns 402 `limit_reached`. Paid plans are not on sale yet.
* *Credit card required*: No.

## Hollowbeat

[Product page](https://hollowbeat.com) - [Pricing page](https://hollowbeat.com/pricing)

* *Free tier*: 10 watches for cron jobs and scheduled workflows (n8n, Make, Zapier). Email and Slack alerts for missed runs and reported failures, an empty-run check on 1 watch, with a recovery note when the job runs normally again. Setup snippets for n8n, Make, Zapier, cron, Python and Node.
* *Pros*: Each watch gets a unique URL that the job calls (GET or POST) when it finishes. One alert per incident, then one recovery note. New accounts get Pro free for 14 days without a card.
* *Limitations*: Free includes the empty-run check on 1 watch. Other outcome checks (low count, missing keyword or field, non-success status) and Telegram and webhook alerts require a paid plan.
* *Exceeding the free tier*: After the 14-day Pro trial, the account moves to Free without being charged. The oldest 10 active watches stay monitored and any others are paused, not deleted. More than 10 watches needs a paid plan (Pro is $19/month).
* *Credit card required*: No.

## Honeybadger.io

[Pricing page](https://www.honeybadger.io/plans/)

* *Free tier* tier: 1000 errors per month, unlimited projects.
* *Pros*: Full stack Exception monitoring, Uptime monitoring, and Check-in/Cron Monitoring
* *Limitations*: 3 users, 15 day data retention, 5 uptime checks and 5 check-ins per month. Integrates with: GitHub, GitLab, SMS, Email, Slack, and more
* *Exceeding the free tier*: Honeybadger continues to process up to 125% of the limit before stop processing data until the end of the month. Also sends email alerts.

## Keptick

[Product and pricing](https://keptick.aifirm.app/?utm_source=github&utm_medium=directory&utm_campaign=e08_stack_budget#pricing) - [Usage guide](https://keptick.aifirm.app/guide?utm_source=github&utm_medium=directory&utm_campaign=e08_stack_budget)

* *Free tier*: One workflow monitor, 500 outcome receipts per day, seven-day detailed history and opt-in email alerts. The first monitor stays available after the 14-day workspace trial.
* *Pros*: Accepts JSON receipts over HTTP and checks reported failures, output counts below a chosen minimum, and missing runs. Includes n8n outcome and error-workflow templates.
* *Limitations*: 30 receipts per monitor per minute; the dashboard shows up to 100 recent outcomes per monitor. Missing-run checks start about every five minutes and may take additional cycles; email adds delivery delay. Depends on the workflow reporting completed work accurately.
* *Exceeding the free tier*: Ingestion returns HTTP 429 when a receipt limit is reached. Additional monitors require a paid subscription after the trial. There are no automatic overage charges or automatic paid conversion.
* *Credit card required*: No.

## Librato

[Pricing page](https://www.librato.com/pricing)

* *Free tier*: (Developer plan) 100 metric streams at 60s resolution 1 day retention, 10 alerts, 1 dashboard.
* *Pros*: allows for submission of metrics from multiple sources, metrics can be submitted via an agent or directly to the API.

## Mailpassed

[Product page](https://mailpassed.com/monitor)

* *Free tier*: DMARC aggregate report monitoring for 1 domain, no message limit, private dashboard of the last 30 days. Reports are kept for about 13 months.
* *Pros*: Names well-known services that send as your domain, says what to change for each failing sender, and notices when the DNS record was added under the wrong name. JSON export and self-service deletion.
* *Limitations*: No email alerts yet: you open the dashboard yourself. No forensic (RUF) reports.
* *Exceeding the free tier*: A second domain needs the paid plan (5 domains). The free domain keeps working.
* *Credit card required*: No.

## MonitorMonk

[Product page](https://monitormonk.com/) - [Pricing page](https://monitormonk.com/#pricing)
- *Free tier*: Up to 10 websites or APIs (urls), 2 public status pages ("dashboards"), 1-minute check intervals.
- *Pros*: HTTPS, keyword, page speed and SSL certificate monitoring. Minimalist approach. Nice status pages. Quick setup.
- *Limitations*: Single user (no team members), no history.
- *Exceeding the free tier*: Not possible to exceed limits. You can upgarde for higher quotas though.
- *Credit card required*: No. The free plan is forever free.

## New Relic

[Pricing page](https://newrelic.com/pricing)

* *Free tier*: 100 GB/month, 1 free full access user, unlimited free basic users.
* *Pros*: Collect all your telemetry data (including logs) in one place to deliver full-stack observability and power AI-driven insights so you can confidently improve service reliability and accelerate time to market. Supports most popular back-end, front-end, infrastructure, and cloud frameworks and services.
* *Exceeding the free tier*: After exceeding the 100 GB/month you will see a paywall asking you to add a credit card. Data collection will continue and access to key pages to lower data ingest will still be available.

## NoCert

[Product page](https://nocert.io) - [Pricing page](https://nocert.io/pricing)

* *Free tier*: 50 active TLS certificates, 2 Sentinel agents, 1 user, 3 notification rules, email alerts and one Discord channel.
* *Pros*: Discovers public and internal certificates and tracks their expiry dates in one inventory.
* *Limitations*: Slack, Microsoft Teams and SSO require a paid plan.
* *Exceeding the free tier*: Adding resources pauses after seven days above 50 active certificates; existing monitoring and alerts continue. Excess agents pause after a 30-day grace period. No automatic paid upgrade.
* *Credit card required*: No.

## Sematext SPM

[Product page](https://sematext.com/spm) - [Pricing page](http://sematext.com/spm/#plans-and-pricing)

* *Free tier*: 30 minutes retention, 5 hosts, unlimited dashboards, unlimited users, 1 alert
* *Pros*: includes APM, infrastructure monitoring, and custom metrics, out of the box charts and filtering, REST API, correlation with logs, integration with Slack, HipChat, PagerDuty, OpsGenie, VictorOps, BigPanda, WebHooks, Nagios...

## SolidPing

[Product page](https://www.solidping.io) - [Pricing page](https://www.solidping.io/pricing)

* *Free tier*: 100 monitors, 10 check executions per minute, 5 team members, 1 private-location agent, status pages, on-call schedules and escalation
* *Pros*: Many check types (HTTP, TCP, ICMP, DNS, TLS expiry, databases, MQTT, SMTP, cron heartbeats, headless browser, custom JavaScript). Alerts via Slack, Discord, Teams, Telegram, ntfy, webhooks and more. Open source (AGPL-3.0) and self-hostable with the same features. Hosted in France (OVH).
* *Limitations*: Status pages keep the SolidPing badge, no custom status-page domain. SMS and voice alerts are not included in hosted plans.
* *Exceeding the free tier*: New monitors are refused once the limit is reached, existing ones keep running. Upgrade from the dashboard.
* *Credit card required*: No

## Uptime Robot

[Product page](http://uptimerobot.com/)

* *Free tier*: 50 websites/servers, 5 minutes intervals
* *Pros*: multiple check supported (HTTP, ping, port...), dashboard with statistics, supports alerts via multiple canals (e-mail, Twitter, Slack, HipChat, push, SMS, web-hook notifications...)
* *Limitations*: Monitoring location cannot be customized


## Upwatchly

[Product page](https://upwatchly.com/) - [Pricing page](https://upwatchly.com/pricing/)

* *Free tier*: 20 monitors, 20 cron healthchecks, one server and one public status page.
* *Pros*: Check scheduled jobs alongside HTTP and TCP endpoints. MCP access via OAuth is included.
* *Limitations*: One user, one monitoring region, five-minute minimum check interval and seven days of check history. REST API keys require a paid plan.
* *Exceeding the free tier*: When a trial ends, resources above the free limits are paused and check intervals may increase. Existing data is retained.

## OnlineOrNot

[Product page](http://onlineornot.com/) - [Pricing page](https://onlineornot.com/pricing)

- *Free tier*: Uptime Monitoring: 10 websites, 5 minute intervals, Page Speed Monitoring: 10 websites, 12 hour intervals
- *Pros*: Dashboard with uptime and page speed statistics, paid users are able to invite their whole team at no extra cost, supports alerts via multiple channels (e-mail, Slack)
- *Limitations*: Currently only supports HTTP/HTTPS monitoring, not possible to customise the monitoring location
- *Exceeding the free tier*: Not possible - users aren't able to add resources beyond the free limits.

## PingPong

[Product page](https://pingpong.one/) - [Pricing page](https://pingpong.one/pricing/)

* *Free tier*: Public, customizable status page with custom subdomain with SSL
* *Pros*: Includes unlimited components, incident reports and scheduled maintenance. With badges and integrations to showcase system status on users' website
* *Limitations*: No service monitoring, team members, subscribers, custom domain, only e-mail notifications, Slack manager, sync subscribers with customer service software like Intercom

## Phare

[Product page](https://phare.io) - [Pricing page](https://phare.io/pricing)

* *Free tier*: 100k monthly monitoring events, 30s intervals, unlimited users, unlimited projects, unlimited status pages
* *Pros*: Bootstrapped european company, 11 monitoring regions, no feature gating with affordable paid tier.
* *Limitations*: No IP filtering, TCP monitoring on ports 25, 465, 587 and 2525 is restricted.
* *Exceeding the free tier*: You will get alerted before consuming all your quota, an overage of 10% is allowed before locking your resources. 

## QuickStatus.dev

[Product page](https://quickstatus.dev/) - [Pricing page](https://quickstatus.dev/pricing/)

- *Free tier*: 10 checks (HTTP, DNS, TCP, heartbeat, MCP server, server agent) every 5 minutes from 1 region, 14 days of check results, 1 public status page with Slack subscribe, email and Telegram alerts (2 chats), REST API and MCP server
- *Pros*: a confirmed failure opens an incident on the status page and recovery resolves it, so the page updates without manual posts; checks can be created from a coding agent over MCP with one API key
- *Limitations*: 1 region and 5-minute interval on the free tier; Slack, Discord, PagerDuty and webhook alerts, private pages and custom domains are paid
- *Exceeding the free tier*: an 11th active check is refused with an error; existing checks keep running. Pause or delete a check, or upgrade
- *Credit card required*: No

## Waitcher

[Product page](https://waitcher.dev) - [Pricing page](https://waitcher.dev/pricing)

* *Free tier*: 10 monitors (website, certificate and heartbeat checks every 30 minutes), including 1 API or browser test monitor that runs every 2 hours or less often, 12 test runs a day, run reports kept for 7 days and run history for 14 days
* *Pros*: API and browser tests kept in your repository run as scheduled monitors, with screenshots, traces and logs for each run; monitors managed from a CLI or the web app; alerts by email, Slack or webhook
* *Limitations*: test monitors run at least 2 hours apart; free accounts share part of the hosted runner's daily capacity
* *Exceeding the free tier*: Not possible - monitors over the limit are refused, and test runs past the daily cap are skipped until midnight UTC
* *Credit card required*: No

## ZoneBI

[Pricing page](https://zonebi.com/en/?src=stackonabudget-en-01#pricing)

* *Free tier*: 3 domains with 290+ checks (domain expiry, DNS, SSL certificates, uptime, SPF/DKIM/DMARC, Spamhaus blocklists), alerts by email, browser notifications, Slack, Discord, Teams, Chatwork and Telegram, and 1 automated phone call per month. No time limit.
* *Pros*: explains each finding and how to fix it in plain words, shared status pages, monthly reports, DMARC aggregate reports, API, 10 languages.
* *Limitations*: 3 domains; SMS and LINE alerts are only on paid plans; phone calls are limited to 1 per month.
* *Exceeding the free tier*: more domains need a paid plan (from $12/month, excluding tax). Phone calls and SMS stop for the rest of the period once the plan's limit is reached; there are no overage charges.
* *Credit card required*: No
