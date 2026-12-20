# Application performance monitoring

<!-- TOC depthFrom:2 -->

- [Agnost AI](#agnost-ai)
- [Datadog](#datadog)
- [DeadBro](#deadbro)
- [Elastic APM](#elastic-apm)
- [Lightstep](#lightstep)
- [New Relic](#new-relic)
- [Sentry](#sentry)

<!-- /TOC -->

## Agnost AI

[Pricing page](https://agnost.ai/pricing/)

* *Free tier*: 100,000 events/month, 3 patterns, 10,000 eval runs/month, 30-day data retention, 3 Auto Improve suggestions/month, LLM judge models included. New workspaces start with 14 days of Pro.
* *Pros*: Monitoring and evals for AI agents in production (chat agents, voice agents, copilots, MCP servers). Takes traces through its SDK or OpenTelemetry, checks every conversation against plain-English patterns with an LLM judge, alerts in Slack, email or webhooks, and can run evals as a GitHub Actions check on pull requests.
* *Exceeding the free tier*: Data keeps being received, but patterns and evals pause until the next month or until you upgrade. You are told in Slack and email.
* *Credit card required*: No

## Datadog

[Pricing page](https://www.datadoghq.com/pricing/)

* *Free tier*: Monitoring of 5 hosts with 1 day metric rentention.
* *Pros*: Offer dashboards and integrations with hundreds of apps and services.

## DeadBro

[Pricing page](https://www.deadbro.com/pricing)

* *Free tier*: 50,000 tracked requests and background jobs/month, 1 Rails app, 1 user, 7-day data retention, error tracking, N+1 query detection, 1 uptime check, email alerts.
* *Pros*: Ruby on Rails APM installed as a single gem (`dead_bro`). Shows request traces with SQL timings, slow endpoints, N+1 queries and errors in one dashboard. Hosted on EU servers.
* *Limitations*: Rails apps only. Sample rate capped at 25% on the free tier.
* *Exceeding the free tier*: The monthly allowance is spread evenly over the month. Once the daily share is used up, tracking pauses until the next day. You are never charged.
* *Credit card required*: No

## Elastic APM

[Pricing page](https://www.elastic.co/apm)

* *Free tier*: unlimited applications, 500K transactions/month, 24 hour data retention on metrics and errors, unlimited users.
* *Pros*: Monitor front-end and back-end JavaScript applications and most common frameworks: React, Angular 1 and 2 and Node.js. Also supports Django and Flask.
*Formerly Opbeat, acquired by Elastic*

## Lightstep

[Pricing page](https://lightstep.com/pricing)

* *Free tier*: explore all features, 28 day data retention, 4MB/minute trace data, 7500 monthly active time series, unlimited users.
* *Pros*: Unlimited infrastructure, application, runtime, cloud, third-party metrics ingestion.  Built-in integrations, dashboards, change intelligence, alerting, and real-time querying.

## New Relic

[Pricing page](https://newrelic.com/pricing)

* *Free tier*: 100 GB/month, 1 free full access user, unlimited free basic users.
* *Pros*: Collect all your telemetry data in one place to deliver full-stack observability and power AI-driven insights so you can confidently improve service reliability and accelerate time to market. Supports most popular back-end, front-end, infrastructure, and cloud frameworks and services.
* *Exceeding the free tier*: After exceeding the 100 GB/month you will see a paywall asking you to add a credit card. Data collection will continue and access to key pages to lower data ingest will still be available.

## Sentry

[Pricing page](https://sentry.io/pricing/)

* *Free tier*: 10,000 transactions/month, 30-day data retention.
* *Pros*: Sentry is [BSD-licensed open source](https://github.com/getsentry/sentry) and also comes with free tier for error monitoring and session replays.
* *Exceeding the free tier*: After exceeding 10,000 transactions/month, no new transactions will be ingested. The account remains free and existing performance data within the retention period is still available.
* *Limitations*: Limit 1 user
