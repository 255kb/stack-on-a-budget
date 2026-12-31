# App hosting

<!-- TOC depthFrom:2 -->

- [Alwaysdata](#alwaysdata)
- [AWS EC2](#aws-ec2)
- [Azure App Service](#azure-app-service)
- [blitz.cloud](#blitzcloud)
- [Faable](#faable)
- [Fly](#fly)
- [GearHost](#gearhost)
- [Google App Engine](#google-app-engine)
- [Google Compute Engine](#google-compute-engine)
- [IBM Cloud](#ibm-cloud)
- [Koyeb](#koyeb)
- [MoorHost](#moorhost)
- [Netlify](#netlify)
- [OpenShift](#openshift)
- [Oracle](#oracle)
- [PC Place](#pc-place)
- [Prisma Compute](#prisma-compute)
- [Qoddi](#qoddi)
- [Render](#render)
- [Simafri](#simafri)
- [The Vibe Hosting](#the-vibe-hosting)
- [Vercel](#vercel)
- [ZepRun](#zeprun)

<!-- /TOC -->

## Alwaysdata

[Pricing page](https://alwaysdata.com/)

* *Free tier*: up to 100MB overall
* *Pros*: Unlimited sites and applications (are supported Node.js, Python, PHP, Ruby, Elixir, Java, Deno and .NET), full SSL support, create schedules tasks, automatic backups each day with a retention of 30 days, domain administration with unlimited domains and emails

## AWS EC2

[Product page](https://aws.amazon.com/free/)

* *Free tier*: 750 hours/month of t2.micro instances
* *Limitations*: Expires 12 months after sign-up
* *Credit card required*: Yes, [you must add a valid [credit card, debit card, or another payment method](https://repost.aws/knowledge-center/free-tier-payment-method))

## Azure App Service

[Pricing page](https://azure.microsoft.com/en-us/pricing/details/app-service/)

* *Free tier*: 10 applications, 1 shared core, 1GB RAM and 1GB storage per application
* *Pros*: Supports .NET, easy publishing directly from Git/GitHub/Bitbucket
* *Limitations*: Cumulative limit for CPU (60 minutes allowed every 24 hours), No uptime SLA, No custom domain, No SSL
* *Credit card required*: Yes, you must add a [credit or debit card](https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/change-credit-card)

## blitz.cloud

[Pricing page](https://blitz.cloud/pricing/)

* *Free tier*: 5 apps, 512MB RAM pool, 10GB storage, 1 managed database (PostgreSQL, MariaDB or Redis) with nightly backups kept 7 days
* *Pros*: deploy your own code from GitHub, GitLab, Codeberg, Gitea or Forgejo with a build on every push, or a public Docker image, or a one-click open-source app; data centres in the EU
* *Limitations*: free apps sleep after 30 minutes without visitors (wake in about 10 seconds) and pause after 7 days without one; one database on the free plan
* *Credit card required*: No

## Faable

[Pricing page](https://faable.com/docs/deploy/pricing)

* *Free tier*: 1 instance per project with 0.5 CPU / 1 GB RAM, 10 GB bandwidth, 10 successful deployments per day, build artifacts up to 512 MB, automatic SSL and a WAF, plus OAuth 2.0 / OIDC authentication
* *Pros*: framework auto-detection for Node.js and Python (no Dockerfile or CI config), push-to-deploy from GitHub, all infrastructure in the EU
* *Limitations*: free apps sleep after 2 hours without traffic and cold start on the next request; Docker and Dockerfile builds need a paid plan
* *Exceeding the free tier*: extra deployments are not dropped — the build completes and the release waits, going live at 00:00 UTC when the counter resets; builds over 512 MB stop with an `artifact_too_large` error
* *Credit card required*: No

## Fly

[Pricing page](https://fly.io/pricing)

* *Free tier*: $5 of usage per month, up to 3 Machines and 3 Sprites, shared IPv4 and unlimited Anycast IPv6 for every app
* *Limitations*: 1 user, community support only, no partner databases or extensions
* *Exceeding the free tier*: apps keep running and the account moves to the usage-billed Developer plan. An email is sent when $1 or less is left
* *Credit card required*: Yes

## GearHost

[Pricing page](https://www.gearhost.com/pricing)

* *Free tier*: 1 shared node and 1 worker at max, 100MB storage, 1GB bandwidth/month, Custom domains
* *Pros*: Supports .NET (4.6), PHP (5.3-5.5) and Node.js apps, MSSQL and MySQL databases, Easy publishing over FTP, WebDeploy or directly from Git/GitHub/Bitbucket
* *Limitations*: Cumulative limits for CPU (60 minutes allowed every 24 hours) and RAM (256MB allocated every hour), 1GB bandwidth allowd every 24 hours, [250 concurrent connections](https://www.gearhost.com/documentation/difference-free-standard-reserved-plans), No SSL support, only 32bits processes
* *Exceeding the free tier*: If CPU usage, RAM usage or bandwidth consumed reaches the limit within its timefame, the application goes offline until the counter resets


## Google App Engine

[Product page](https://cloud.google.com/appengine)

* *Free tier*: 28 instance hours/day, 1GB outbound bandwidth/day, 1GB inbound bandwidth/day, 5GB Cloud storage, Shared memcache, 1000 search operations per day, 10MB search indexing, 100 emails per day
* *Pros*: Managed, Autoscaling, Works well with other Google Cloud features (load balancing, datastores, etc.), Multiple languages supported
* *Limitations*: Free tier only applies to a standard environment which supports Python, Java, PHP and Go
* *Credit card required*: Yes, you must have a [valid payment method](https://cloud.google.com/appengine/docs/standard/payment-instrument), even for the free tier

## Google Compute Engine

[Product page](https://cloud.google.com/compute/)

* *Free tier*: 1 f1-micro instance per month (US regions only), 30GB-months HDD, 5GB-months snapshot, 1GB network egress from North America to all region destinations per month (excluding China and Australia)
* *Pros*: Works well with other Google Cloud features (load balancing, datastores, etc.)
* *Limitations*: Limited to US region only for now
* *Credit card required*: Yes, you must provide a [credit card or other payment method](https://cloud.google.com/free/docs/free-cloud-features), even for a free trial

## IBM Cloud

[Pricing page](https://cloud.ibm.com/pricing/)

* *Free tier*: 512MB/month
* *Pros*: Can deploy multiple smaller instance for free for a total of 512MB (4x128MB, 2x256MB...), Supports multiple languages (Java, JS, Go, PHP, Python Ruby), Supports containers

## Koyeb

[Pricing page](https://www.koyeb.com/pricing)

* *Free tier*: 2 nano services, 1vCPU per service, 256MB of RAM per service, 2.5GB SSD per service, 100GB outbound bandwidth (unlimited inbound)
* *Pros*:  Native autoscaling, Intuitive web interface and CLI, Deploy with Git, Edge CDN, Cron background tasks, Good observability, Supports containers
* *Limitations*: Custom domains not supported yet, Websockets not supported yet, No uptime SLA on free tier.

## MoorHost

[Pricing page](https://moorhost.com/pricing)

* *Free tier*: $5 of usage per month ($10 in each of the first two months), 2 projects with 5 services each (web services, workers, PostgreSQL, Redis-compatible store, buckets), up to 1 vCPU and 512MB of RAM per service, 1GB disk, 2 custom domains per web service
* *Pros*: Deploy with Git, a Docker image or a ZIP file, Automatic HTTPS, Databases run next to the app on a private network, Can be managed from an AI assistant through an MCP server
* *Limitations*: Web services sleep after 15 minutes without traffic, One region (Frankfurt)
* *Exceeding the free tier*: projects are paused with their data kept, and start again when the next month begins
* *Credit card required*: No

## Netlify

[Pricing page](https://www.netlify.com/pricing/)

* *Free tier*: 100GB bandwidth per month, 1 concurrent build, 300 build minutes/month, 125000 serverless function invocations per month, 100 form submissions per month, 1000 active Identity users per month, 2500 large media transformations per month
* *Pros*: Deploy with Git, Edge CDN
* *Limitations*: No site analytics on free tier
* *Credit card required*: No

## OpenShift

[Pricing page](https://www.openshift.com/pricing/index.html)

* *Free tier*: 1 project, 2GB memory, 2GB storage, no custom domain
* *Pros*: Gears can be used to deploy apps in a lot of languages and/or databases, Many deployment templates are provided
* *Limitations*: Deployment requires installation of OpenShift app, Idle apps take longer to load (>30s)

## Oracle

[Pricing page](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier.htm)

* *Free tier*: 2 Compute(AMD) Micro instances (1/8th OCPU, 1GB memory each), Ampere A1 Compute(Arm) instances (4 OCPUs and 24GB of memory that you can allocate flexibly), 20TB outbound bandwidth (unlimited inbound) [Read more](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm)
* *Pros*: Free forever virtual machines
* *Limitations*: OS selection restricted to Oracle Enterprise Linux, CentOS and Ubuntu

## PC Place

[Free tier page](https://pc.place/free?utm_source=stack-on-a-budget&utm_medium=listing)

* *Free tier*: one Linux VM per person with 1 GB RAM, 10 GB disk and 100 running hours a month; root, SSH, Docker, a browser desktop and an HTTPS address for each web port
* *Pros*: a full VM rather than a container; asleep it keeps its memory and uses no hours; works with the E2B, Daytona, Vercel Sandbox and Modal SDKs
* *Limitations*: sleeps after 15 idle minutes and wakes on SSH, an API call or a web request; shared CPU and a slower network than paid VMs; shared IPv4, no IPv6; port 25 closed; GitHub account must be 30+ days old; deleted after 30 days unused
* *Exceeding the free tier*: the VM sleeps until the 1st of next month, or adding a card makes it a regular 1 GB VM ($2/month at most)
* *Credit card required*: No

## Prisma Compute

[Pricing page](https://www.prisma.io/pricing)

* *Free tier*: 1M requests, 360 GB-hours of memory, 4 active vCPU-hours and 10 GB outbound bandwidth per month
* *Pros*: Part of the Prisma developer platform: hosts TypeScript apps (Node.js, Bun, Next.js) next to a [Prisma Postgres](https://www.prisma.io/postgres) database in the same project, deploy from the CLI or on git push, each feature branch can get a preview with its own database, idle apps scale to zero
* *Limitations*: No WebSocket servers, cron jobs or persistent filesystem, each service runs in one region, a request must start responding within 60 seconds
* *Exceeding the free tier*: No usage billing on the free plan, so nothing is charged; to go past the limits you move to a paid plan (from $10/month plus usage)
* *Credit card required*: No

## Qoddi

[Pricing page](https://qoddi.com/#pricing)

* *Free tier*: 512MB RAM, 1 vCPU
* *Pros*: Always online, Unlimited build minutes
* *Limitations*: No uptime SLA on free tier

## Render

[Pricing page](https://render.com/pricing)

* *Free tier*: 100GB outbound bandwidth per month (unlimited inbound)
* *Pros*: Includes CDN, Deploy with git, Custom domains, Automatic HTTPS
* *Limitations*: Free tier does not allow tracking deployments from Github. You can use [this tool](https://github.com/marketplace/actions/render-github-action) instead if you prefer
* *Credit card required*: No

## Simafri

[Product page](https://www.simafri.com/en/free-vps/)

* *Free tier*: 1 VPS per domain name: 0.5 vCPU, 512 MB RAM + 1 GB swap, 5 GB NVMe, root SSH, Docker, public IPv6; websites served over IPv4 on HTTP and HTTPS
* *Pros*: No sleep and no end date; Docker and Docker Compose run in the container; coding agents can apply through an MCP server
* *Limitations*: Waiting list, new places every day; domain proven by a TXT record; the home page must link to Simafri and to a free Markleex page (rel="sponsored"), or the VPS is suspended after 7 days; outbound port 25 closed; speed capped at 2 MB/s
* *Exceeding the free tier*: CPU, RAM and disk are hard limits; the server keeps running within them
* *Credit card required*: No

## The Vibe Hosting

[Pricing page](https://thevibehosting.com/pricing)

* *Free tier*: $0.90 of credit every month without signup (servers up to 256 MB RAM that sleep when idle, 2 per network); $2.25 every month with a verified phone, enough to keep a 512 MB server running 24/7 (up to 2 GB RAM per server, unlimited servers, custom domains). CPU is not billed.
* *Pros*: Each server is a full root Ubuntu machine in a gVisor sandbox with its own HTTPS subdomain, created with a single HTTP call (`POST /create`) and no account setup. Designed so AI coding agents (Claude Code, Cursor, Codex) can create servers and deploy on their own via a published SKILL.md. Sleeping servers keep their files and wake on the next HTTP request or SSH connection.
* *Limitations*: Without a verified phone, servers sleep when idle. Max 4 GB RAM per server, no GPUs. Service is in beta, no uptime SLA.
* *Exceeding the free tier*: Usage is paid from prepaid credit (RAM $0.005/GB-hour while awake, egress $0.10/GB, disk $0.25/GB-month). If credit runs out, servers are paused after a short grace period until credit is added.
* *Credit card required*: No

## Vercel

[Pricing page](https://vercel.com/pricing)

* *Free tier*: 100GB bandwidth per month, 100GB-Hours serverless function execution, 1000 image optimizations, Unlimited serverless function invocations, 100000 edge function invocations, 6000 build minutes/month, 1 concurrent build, 50 domains per project, 3 projects per git repository, 100 deployments per day, 12 serverless functions written in Node.js, Go, Python and Ruby
* *Pros*:  Deploy with git, Edge CDN, Preview deployments, Next.js API endpoints are converted to serverless functions automatically. [Also see](static-app-hosting.md#vercel) for static hosting
* *Limitations*: No uptime SLA on free tier, Free tier does not allow commercial usage, observability is limited, Free tier has limited analytics
* *Credit card required*: No

## ZepRun

[Pricing page](https://zeprun.dev/pricing/)

* *Free tier*: 1 app with 0.5 vCPU, 512 MB RAM and 2 GB persistent storage, 30 GB of traffic per month, custom domain with HTTPS, PostgreSQL, MySQL or Redis next to the app (shares the same RAM and storage)
* *Pros*: runs any Dockerfile from GitHub or a ZIP file, any public Docker image, or a ready-made open source app; AI coding agents can deploy through an MCP server; servers are in the EU
* *Limitations*: the app sleeps after 60 minutes without requests and wakes on the next one, so background jobs do not run while it sleeps; no backups; outbound connections only to websites, APIs and mail providers; meant for non-critical projects
* *Exceeding the free tier*: CPU, RAM and storage are hard limits; for traffic an email is sent at 80% and 100%, and nothing is charged
* *Credit card required*: No
