# Database hosting

<!-- TOC depthFrom:2 -->

- [Aiven MySQL/PostgreSQL/Redis](#aiven)
- [AWS DynamoDB](#aws-dynamodb)
- [Cloudant CouchDB](#cloudant-couchdb)
- [CockroachDB](#cockroachdb)
- [DataStax Astra Cassandra](#datastax-astra-cassandra)
- [Dydra](#dydra)
- [ElephantSQL](#elephantsql)
- [Fauna](#fauna)
- [Firebase database](#firebase-database)
- [Fly Postgres](#fly-postgres)
- [Google Cloud Datastore](#google-cloud-datastore)
- [InfluxDB Cloud](#influxdb-cloud)
- [Layerbase](#layerbase)
- [MongoDB Atlas](#mongodb-atlas)
- [Neon](#neon)
- [Nile](#nile)
- [OpenShift MongoDB](#openshift-mongodb)
- [Oracle Cloud Free Tier](#oracle-cloud-free-tier)
- [Prisma Postgres](#prisma-postgres)
- [Railway](#railway)
- [Redis Cloud](#redis-cloud)
- [Supabase Postgres](#supabase-postgres)
- [Turso](#turso)
- [Ulabase](#ulabase)

<!-- /TOC -->

## aiven
[Product page](https://aiven.io/free-mysql-database)
* *Free tier*: 1 VM, 1 CPU, 1 GB RAm, 5 GB storage for PostgreSQL and MySQL, one free PostgreSQL, one free MySQL, and one free Redis
* *Pros:* Dedicated VM, no credit card required, Performance graphs, Data encrypted on disk and network, Backups for disaster recovery, One-click version upgrade, certifications like SOC2, ISO27001, PCI-DSS and GDPR
* *Limitations*: For PostgreSQL: no connection pooling, Support only through the Aiven Community Forum, Only a limited number of DigitalOcean regions, Not covered under Aiven's 99.99% SLA

## AWS DynamoDB

[Pricing page](https://aws.amazon.com/dynamodb/pricing/)

- *Free tier*: 25 GB of Storage, 25 Units of Write Capacity, 25 Units of Read Capacity
- *Pros*: A NoSQL database with both document and key-value store models, replicated with high availability.  The free tier is enough to handle up to 200M requests per month.
- *Limitations*: One unit of read/write capacity handles one request per second (or two requests per second in the case of eventually consistent reads). Has both strongly consistent and eventually consistent reads.

## Cloudant CouchDB

[Pricing page](https://www.ibm.com/cloud/cloudant/pricing)

* *Free tier*: 1$/GB per month, $0.015$/100 "heavy" requests, $0.015/500 "light" requests,  first $50 per month free
* *Pros*: Full CouchDB hosting. Can host also static sites and javascript applications
* *Limitations*: Account on shared multitenant instance
* *Exceeding the free tier*: Credit card needed after first 30 days to charge exceeding usage

## CockroachDB

[Pricing page](https://www.cockroachlabs.com/pricing/)

* *Free tier*: 10GB storage with 50M Request Units per month.
* *Pros*: PostgreSQL compatible. Multiple cloud hosts and regions to choose from. Distributed, resilient database hosting. Free hourly backups. Open-source and self hostable. No credit card required to get started.
* *Limitations*: Credit card required to set up multiple clusters.
* *Exceeding the free tier*: $0.50/GB over 10GB limit, $0.20 per additional 1M Request Units.

## DataStax Astra Cassandra
[Product page](https://www.datastax.com/products/datastax-astra)

* *Free tier*: 25$ per month for free, serverless databases. Up to 30 million reads, 4.5 million writes, 40GB in total.
* *Pros*: Unlimited number of databases, Grafana-based health monitor, multiple providers (GCP, Azure, AWS)
* *Limitations*: Does not support VPC peering, multi-region databases, materialized views, or logged batches

## Dydra

[Product page](https://dydra.com)

* *Free tier*: Simple graph storage with unlimited repositories (public and private)
* *Pros*: Repositories support [SPARQL Query](http://www.w3.org/TR/sparql11-protocol/#query-operation), [SPARQL Update](http://www.w3.org/TR/sparql11-protocol/#update-operation) and [SPARQL Graph protocol](http://www.w3.org/TR/sparql11-http-rdf-update/) and [query federation](http://docs.dydra.com/federation). There is also a simple Web interface for querying datasets, a Web API and a Command-line interface
* *Limitations*: Invite Only.

## ElephantSQL

[Product page](https://www.elephantsql.com/)

* *Free tier*: 20MB storage, 5 simultaneous connections
* *Pros*: SQL web browser for simple database inspection, secure connection over SSL, full automatic backups
* *Limitations*: No SLA no in-memory cache, shared server

## Fauna

[Product page](https://fauna.com/)

* *Free tier*: 100k read ops, 100k write ops, 500k compute ops, 100MB storage
* *Pros*: Serverless with global replication and ACID transactions. Native GraphQL support, ABAC security model and support for relational, document, graph, and time-series patterns.
* *Limitations*: No team management or preview sandbox on free tier.
* *Exceeding the free tier*: Hard limits enforced on free tier. Subscription plans offer metered overages.

## Firebase database

[Pricing page](https://firebase.google.com/pricing/)

* *Free tier*: 1GB storage, 10GB/month transfer, 100 simultaneous connections
* *Pros*: really fast can be used for real time pub/sub, libraries for multiple platforms, designed to be used directly from frontend (with security rules), integrates with Firebase Authentication
* *Limitations*: no backups, limited queries, complicated security rules (read the manual!)

## Fly Postgres

[Pricing page](https://fly.io/pricing)

* *Free tier*: $5 of usage per month, enough for one Developer Managed Postgres database ($4/month, shared CPU, 256 MB RAM, starts at 1 GB storage)
* *Pros*: primary and standby replica, daily backups, runs next to your app on the same private network. [Also see](app-hosting.md#fly) for app hosting.
* *Limitations*: 5 GB storage max, 20 connections, no connection pooling or point-in-time recovery. Pauses when idle and the first connection takes around 10 to 25 seconds
* *Exceeding the free tier*: the database keeps running and the account moves to the usage-billed Developer plan. An email is sent when $1 or less is left
* *Credit card required*: Yes

## Google Cloud Datastore

[Product page](https://cloud.google.com/datastore/)

* *Free tier*: 1GB storage/day, 50K reads/day, 20K writes/day, 20K deletes/day
* *Pros*: dashboard, clients available in multiple languages, fully managed (sharding and replication), ACID transactions
* *Limitations*: complex requests needs specific indexes (read the manual)

## InfluxDB Cloud

[Product page](https://www.influxdata.com/products/influxdb-cloud/)

* *Free tier*: Writes: 5MB every 5 minutes, Tasks & Queries: 300MB every 5 minutes, Storage: 30 days of retention, Cardinality: Up to 10,000 series, Alerting: 2 alert checks and 2 notification rules, You can create up to: 5 dashboards, 5 tasks, 2 databases to store your time series data
* *Pros*: purpose-built time series database, pre-built UI and dashboarding tools, background processing and monitoring agent

## Layerbase

[Pricing page](https://layerbase.com/pricing)

* *Free tier*: 2 databases, 5 GB storage, 20 concurrent connections, choice of 8 engines (PostgreSQL, MariaDB, SQLite, libSQL, DuckDB, Redis, Valkey, TypeDB)
* *Pros*: several database engines under one account, database branching, migration guides from Neon, Supabase, PlanetScale and Upstash
* *Limitations*: free databases sleep when idle and wake on connect; archived after 14 days hibernated (7 days if never used), with data preserved
* *Exceeding the free tier*: upgrade to a paid plan (from $5/month)
* *Credit card required*: No

## MongoDB Atlas

[Pricing page](https://www.mongodb.com/cloud/atlas/pricing)

* *Free tier*: Start with a free 3-node replica set and 512 MB of storage / Shared RAM.
* *Pros*: Fast, secure, and highly available MongoDB service for any scale.

## Neon

[Pricing page](https://neon.com/pricing)

* *Free tier*: 100 projects, 1 GB storage per project (20 GB total), 100 CU-hours of compute per project per month, 10 branches per project, 5 GB egress per project per month.
* *Pros*: Serverless Postgres with branching, autoscaling up to 2 CU (8 GB RAM) and scale to zero. Includes a 6-hour instant restore window.
* *Limitations*: Compute suspends after 5 minutes of inactivity, which cannot be disabled on the free plan. Community support only.
* *Exceeding the free tier*: Compute is suspended until the next billing period when CU-hours or egress run out. Writes are blocked above 1 GB per project or 20 GB in total. Data is not deleted.
* *Credit card required*: No

## Nile

[Pricing page](https://www.thenile.dev/pricing)

* *Free tier*: 1 GB storage, 50 million query tokens per month of serverless compute, unlimited databases and tenant DBs, up to 500 connections with connection pooling, 1 branch.
* *Pros*: Serverless Postgres built for multi-tenant SaaS and AI applications, with native tenant isolation, vector embeddings (`pg_vector`), integrated auth (users, tenants, social login), zero cold starts, and no pausing/sleeping of databases due to inactivity. Can also run locally via Docker.
* *Limitations*: Limited to 1 region and 1 branch. Backups, workspace sharing, and SLA are not included on the free tier.
* *Exceeding the free tier*: $1.50 per additional GB of storage, $0.06 per million additional query tokens.
* *Credit card required*: No

## OpenShift MongoDB

[Product Page](https://developers.openshift.com/databases/mongodb.html)

* *Free tier*: 1Gb storage
* *Pros*: Easy to deploy
* *Limitations*: Only support mongodb 2.4

## Oracle Cloud

[Product Page](https://www.oracle.com/cloud/free/#always-free)

* *Free tier*: 2 Autonomous Database instances with 1 OCPU and 20GB storage each
* *Pros*: Flexible workload tuning
* *Limitations*: Maximum of 20 simultaneous database sessions

## Prisma Postgres

[Pricing page](https://www.prisma.io/pricing)

* *Free tier*: 2 GB storage, 200k operations per month, 50 databases.
* *Pros*: Managed PostgreSQL 17 on unikernels and bare metal, with zero cold starts and a built-in connection pool. Works with any Postgres client or ORM. Unlimited data transfer. `npx create-db` creates a database without an account; it is deleted after 72 hours unless you claim it with a free account.
* *Limitations*: No daily backups on the free plan. Point-in-time recovery covers the last 12 hours.
* *Credit card required*: No

## Railway

[Pricing page](https://railway.app/pricing)

* *Free tier*: 1GB memory per container, shared CPU, 1GB disk usage (10GB hard limit), 100GB outbound traffic (unlimited inbound). [Read more](https://railway.app/legal/fair-use)
* *Pros*: Allows hosting multiple databases (PostgreSQL, MySQL, Redis, MongoDB) and you can have your app and database on the same platform and run both of them for free. [Also see](app-hosting.md#railway) for app hosting.
* *Limitations*: 3 projects, 2 plugins per project, 2 environments per project, 3 live deploys per environment.

## Redis Cloud

[Pricing page](https://redis.io/pricing/)

* *Free tier*: 30MB, 30 connections
* *Pros*: managed, possibility to choose cloud provider (AWS, Azure, GCE, IBM Softlayer) and availability zones

## Supabase Postgres

[Pricing Page](https://supabase.io/pricing)

* *Free tier*: 500Mb storage, 100 simultaneous connections
* *Pros*: Open source, built in realtime capabilities and auth, 40+ extensions and pgbouncer preinstalled
* *Limitations*: Paused after 1 week of inactivity
* *Exceeding the free tier*: There are no overage charges. Team will reach out asking user to upgrade to a higher plan if limits are exceeded.

## Turso

[Pricing page](https://turso.tech/pricing)

* *Free tier*: 100 databases, 5 GB storage, 500 million rows read and 10 million rows written per month, 3 GB syncs per month, 1-day point-in-time restore
* *Pros*: hosted SQLite (libSQL) with many small databases, embedded replicas for local-first apps, SQL over HTTP, works from any runtime
* *Limitations*: SQLite dialect only, 1-day restore window on the free plan, rows read counts every row scanned, so unindexed queries consume quota fast
* *Exceeding the free tier*: databases are blocked when any single limit is exceeded, no overage billing on the free plan; upgrading to a paid plan is required to continue
* *Credit card required*: No

## Ulabase

[Pricing page](https://ulabase.com/pricing)

* *Free tier*: one MongoDB database with 20 collections and 500 MB, 150 API requests a minute, files up to 2 MB, semantic search on 2,000 chunks, 50 emails a day
* *Pros*: managed [RESTHeart](https://github.com/SoftInstigate/restheart): REST, GraphQL, WebSocket and MCP APIs on MongoDB, with user sign-up, login and permissions; the API is the same on every plan
* *Limitations*: a Free service with no requests for 40 days is deactivated, and its data is kept for 30 days
* *Exceeding the free tier*: requests over the limit get a 429 and the API stays online; with the storage full, writes that add data get a 507 while reads and deletes keep working; usage is never charged
* *Credit card required*: No
