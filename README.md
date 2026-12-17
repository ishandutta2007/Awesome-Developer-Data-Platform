<div align="center">

![Awesome Developer Data Platform Banner](assets/banner.svg)

<p>
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Developer-Data-Platform/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
  <img src="https://img.shields.io/badge/Updated-December%202026-blue?style=flat-square" alt="Updated December 2026"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

</div>

# 🚀 Awesome Developer Data Platform

**Curated List of Top SaaS/Cloud Developer Data Platforms & Open-Source GitHub Projects**  
*Focused on Backend-as-a-Service (BaaS), Instant GraphQL/REST APIs, Serverless & Distributed Databases, Realtime Sync & Edge Data Engines*

This repository tracks notable **SaaS/cloud platforms** and **open-source projects** for **Developer Data Platforms**. These integrated platforms unify transactional data storage, instant REST/GraphQL API generation, real-time WebSocket subscriptions, built-in authentication, row-level authorization, edge functions, vector search, and database branching—accelerating application development from prototype to global scale.

**Popular Ecosystems:** MongoDB Developer Data Platform, Supabase, Firebase, PlanetScale, Neon, CockroachDB, Couchbase Capella, Convex, Appwrite, Hasura, NocoDB, and PocketBase.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global Developer Data Platform, Cloud Database (DBaaS), and Backend-as-a-Service (BaaS) market is estimated at **$70B–$90B+ in 2026**, driven by AI-native application development, serverless architectures, and real-time data needs. The sector is **moderately fragmented** rather than winner-take-all: hyperscalers (Google Firebase, AWS, MongoDB Atlas) anchor broad enterprise adoption, while specialized challengers (Supabase, Neon, PlanetScale, Convex, CockroachDB) capture rapid market share across distinct developer workflows.

---

## ☁️ SaaS / Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Firebase (Google Cloud)](https://google.com)** | Comprehensive mobile and web app development platform featuring Cloud Firestore real-time NoSQL databases, Firebase Authentication, Cloud Functions, Hosting, and offline sync SDKs. | Blaze (Pay-as-you-go): $0 base + usage beyond free quota (e.g., Firestore reads/writes, Cloud Functions) | **Spark Plan (Free Forever):** 1 GiB Firestore storage, 50K reads/day, 20K writes/day, 20K deletes/day, 50K Auth MAUs, 2M Cloud Functions invocations/mo, 10 GiB/mo Hosting | ~$3T–$4T Market Cap (Alphabet Inc.); ~$471B TTM revenue |
| **[MongoDB Developer Data Platform (Atlas)](https://mongodb.com)** | Unified cloud developer data platform combining operational document storage, Atlas Search, Vector Search, Stream Processing, and multi-cloud global clusters in a single API. | Flex Tier: ~$0.011/hr (~$8–$30/mo max); Dedicated M10: ~$0.08/hr (~$56–$57/mo) | **M0 Free Cluster (Free Forever):** 512 MB storage, shared RAM/vCPU, 500 max connections, ~100 ops/sec, 10 GB in/out per week, pauses after 30 days of inactivity | ~$19B–$21B Market Cap; ~$2.46B annual revenue |
| **[Supabase](https://supabase.com)** | Cloud Postgres developer platform providing instant auto-generated REST and GraphQL APIs, built-in authentication, real-time database listeners, S3-compatible storage, pgvector, and Deno Edge Functions. | Pro Plan: $25/mo base (includes $10/mo compute credit) + usage overages | **Free Plan (Free Forever):** Up to 2 active projects, 500 MB DB/project, 50,000 MAUs, 1 GB file storage, 5 GB origin + 5 GB cached egress; pauses after 1 week of inactivity | ~$10.5B Valuation; ~$170M–$250M+ ARR |
| **[CockroachDB Cloud](https://cockroachlabs.com)** | Distributed, cloud-native SQL database delivering PostgreSQL wire compatibility, multi-region survivability, serializable ACID transactions, and automated horizontal scaling. | Basic: $0/mo + usage; Standard (Provisioned): $0.18/hr (2 vCPU) + storage | **Basic Free Allowance (Free Forever):** 50M Request Units (RUs) and 10 GiB storage/mo; **Free Trial:** 30-day trial with $400 in credits | ~$5B Valuation (Series F) |
| **[Couchbase Capella](https://couchbase.com)** | Fully managed cloud NoSQL database-as-a-service combining memory-first key-value caching, SQL++ querying, full-text/vector search, and offline-first mobile sync (App Services). | Basic / Developer Pro: Consumption-based per node-hour (tiered credits by cloud/region) | **Free Tier (Free Forever):** 1-node operational cluster (~8 GB RAM) with SQL++, Vector Search, and App Services; pauses if left inactive | ~$1.35B Market Cap (pre-take-private); ~$210M–$230M annual revenue (~$260M+ ARR) |
| **[Neon](https://neon.tech)** | Serverless Postgres platform separating storage and compute to deliver instant copy-on-write database branching, auto-scaling, scale-to-zero, and point-in-time recovery. | Launch Plan: $0/mo base; $0.106/CU-hr compute + $0.35/GB-mo storage (typical MVP ~$15–$20/mo) | **Free Plan (Free Forever):** 100 projects, 100 CU-hrs/mo per project, 1 GB storage/project, autoscale up to 2 CU (8 GB RAM), 10 branches/project, 5 GB transfer, scale-to-zero after 5 min | ~$1B Valuation (acquired by Databricks in May 2025) |
| **[Hasura DDN (Data Delivery Network)](https://hasura.io)** | Cloud-native federated GraphQL and API platform instantly connecting microservices, PostgreSQL, MongoDB, and warehouses into a unified, low-latency semantic data graph with fine-grained RBAC. | Base Plan: $5/active model/mo; Advanced: $30/active model/mo | **DDN Trial / Legacy v2 Free Tier:** DDN public free tier phased out in favor of tailored trials; legacy v2 Cloud Free Tier capped at 3M requests/mo and 100 MB–1 GB data passthrough | ~$1B Valuation (Series C) |
| **[PlanetScale](https://planetscale.com)** | Serverless MySQL and Postgres developer platform powered by Vitess offering isolated database branching, non-blocking zero-downtime schema migrations, and horizontal sharding. | PlanetScale Postgres: $5/mo (PS-5, 1/16 vCPU, 512 MB RAM); HA Postgres: $15/mo; Vitess: $39/mo | **No Free Tier:** Free tier retired; no time-bound free trial (self-serve entry starts at $5/mo with 10 GB storage and 100 GB egress) | ~$565M Valuation (Series C) |
| **[Convex](https://convex.dev)** | Reactive, TypeScript-first backend application platform featuring an ACID-compliant relational-document database, automatic real-time query subscriptions, scheduled jobs, and serverless functions. | Professional Plan: $25/developer/mo (up to 20 devs) | **Free Plan (Free Forever):** Up to 6 developers, 40 deployments, 0.5 GB DB storage, 1 GB/mo DB I/O, 1 MiB max document size | ~$128M+ Valuation (Series A; $110.5M total funding incl. $57M Series B) |
| **[Appwrite Cloud](https://appwrite.io)** | Managed all-in-one Backend-as-a-Service (BaaS) platform providing databases, multi-provider authentication, file storage, serverless functions, and real-time APIs for web and mobile apps. | Pro Plan: $25/mo base (includes $10/mo compute credit) | **Free Plan (Free Forever):** 2 projects/org, 75,500 MAUs, 500K reads / 250K writes, 2 GB storage, 5 GB bandwidth, 750K executions; pauses after 1 week of inactivity | ~$100M+ Valuation (est. post-Series A; $37M total funding) |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars (Descending)*

- **[Supabase](https://github.com/supabase/supabase)** [![GitHub Repo stars](https://img.shields.io/github/stars/supabase/supabase?style=social&color=white)](https://github.com/supabase/supabase/stargazers)  
  Complete open-source Backend-as-a-Service built around PostgreSQL, PostgREST, GoTrue auth, Realtime Elixir engine, Storage API, and Supabase Studio deployable via Docker or Kubernetes.

- **[NocoDB](https://github.com/nocodb/nocodb)** [![GitHub Repo stars](https://img.shields.io/github/stars/nocodb/nocodb?style=social&color=white)](https://github.com/nocodb/nocodb/stargazers)  
  Open-source Airtable alternative that turns any MySQL, PostgreSQL, SQL Server, SQLite, or MariaDB database into a smart spreadsheet and instant REST/API platform.

- **[PocketBase](https://github.com/pocketbase/pocketbase)** [![GitHub Repo stars](https://img.shields.io/github/stars/pocketbase/pocketbase?style=social&color=white)](https://github.com/pocketbase/pocketbase/stargazers)  
  Ultra-lightweight, single-file open-source backend written in Go featuring an embedded SQLite database (in WAL mode), real-time subscriptions, built-in user auth, file storage, and an admin dashboard.

- **[Appwrite](https://github.com/appwrite/appwrite)** [![GitHub Repo stars](https://img.shields.io/github/stars/appwrite/appwrite?style=social&color=white)](https://github.com/appwrite/appwrite/stargazers)  
  End-to-end open-source Backend-as-a-Service platform packaged as Docker microservices offering databases, OAuth/SSO authentication, blob storage, serverless runtimes, and real-time events.

- **[TiDB (PingCAP)](https://github.com/pingcap/tidb)** [![GitHub Repo stars](https://img.shields.io/github/stars/pingcap/tidb?style=social&color=white)](https://github.com/pingcap/tidb/stargazers)  
  Open-source, MySQL-compatible distributed HTAP database separating stateless SQL compute nodes from distributed transactional key-value storage (TiKV) and columnar analytics (TiFlash).

- **[Directus](https://github.com/directus/directus)** [![GitHub Repo stars](https://img.shields.io/github/stars/directus/directus?style=social&color=white)](https://github.com/directus/directus/stargazers)  
  Open-source real-time API and headless data platform that wraps any SQL database with instant REST/GraphQL endpoints, granular RBAC, webhooks, and a no-code data studio.

- **[SurrealDB](https://github.com/surrealdb/surrealdb)** [![GitHub Repo stars](https://img.shields.io/github/stars/surrealdb/surrealdb?style=social&color=white)](https://github.com/surrealdb/surrealdb/stargazers)  
  Modern, multi-model open-source cloud database written in Rust combining relational, document, graph, and vector querying with built-in WebSocket live queries and client-side permissions.

- **[CockroachDB](https://github.com/cockroachdb/cockroach)** [![GitHub Repo stars](https://img.shields.io/github/stars/cockroachdb/cockroach?style=social&color=white)](https://github.com/cockroachdb/cockroach/stargazers)  
  Distributed, resilient SQL database written in Go engineered for geo-distributed replication, survivable consensus (Raft), and horizontal scalability.

- **[Hasura GraphQL Engine](https://github.com/hasura/graphql-engine)** [![GitHub Repo stars](https://img.shields.io/github/stars/hasura/graphql-engine?style=social&color=white)](https://github.com/hasura/graphql-engine/stargazers)  
  High-performance open-source engine written in Haskell that instantly exposes real-time GraphQL and REST APIs with granular row/column-level permissions over PostgreSQL, MySQL, and SQL Server.

- **[PostgREST](https://github.com/PostgREST/postgrest)** [![GitHub Repo stars](https://img.shields.io/github/stars/PostgREST/postgrest?style=social&color=white)](https://github.com/PostgREST/postgrest/stargazers)  
  Standalone open-source web server that turns any PostgreSQL database directly into a fast, standards-compliant RESTful API using database schemas and roles for authorization.

- **[Neon (Open-Source Storage & Compute Engine)](https://github.com/neondatabase/neon)** [![GitHub Repo stars](https://img.shields.io/github/stars/neondatabase/neon?style=social&color=white)](https://github.com/neondatabase/neon/stargazers)  
  Open-source serverless PostgreSQL architecture written in Rust separating compute nodes from multi-tenant page servers and S3 object storage to enable instant copy-on-write branching.

- **[RxDB](https://github.com/pubkey/rxdb)** [![GitHub Repo stars](https://img.shields.io/github/stars/pubkey/rxdb?style=social&color=white)](https://github.com/pubkey/rxdb/stargazers)  
  Fast, local-first, reactive JavaScript/TypeScript NoSQL database for browsers, Electron, and React Native with bidirectional replication plugins for GraphQL, CouchDB, and Supabase.

- **[Teable](https://github.com/teableio/teable)** [![GitHub Repo stars](https://img.shields.io/github/stars/teableio/teable?style=social&color=white)](https://github.com/teableio/teable/stargazers)  
  Open-source, Postgres-powered no-code relational database and developer API platform supporting millions of rows with real-time collaboration.

- **[Vitess](https://github.com/vitessio/vitess)** [![GitHub Repo stars](https://img.shields.io/github/stars/vitessio/vitess?style=social&color=white)](https://github.com/vitessio/vitess/stargazers)  
  CNCF graduated open-source database clustering system for horizontal sharding of MySQL, powering PlanetScale and hyperscale cloud-native applications.

- **[Parse Server](https://github.com/parse-community/parse-server)** [![GitHub Repo stars](https://img.shields.io/github/stars/parse-community/parse-server?style=social&color=white)](https://github.com/parse-community/parse-server/stargazers)  
  Battle-tested open-source Backend-as-a-Service framework for Node.js/Express backed by MongoDB or PostgreSQL with push notifications, LiveQuery real-time sync, and ACLs.

- **[PouchDB](https://github.com/pouchdb/pouchdb)** [![GitHub Repo stars](https://img.shields.io/github/stars/pouchdb/pouchdb?style=social&color=white)](https://github.com/pouchdb/pouchdb/stargazers)  
  Open-source in-browser JavaScript database inspired by Apache CouchDB that stores data locally in IndexedDB and syncs automatically when online.

- **[libSQL (Turso)](https://github.com/tursodatabase/libsql)** [![GitHub Repo stars](https://img.shields.io/github/stars/tursodatabase/libsql?style=social&color=white)](https://github.com/tursodatabase/libsql/stargazers)  
  Open-source, open-contribution fork of SQLite created by Turso, adding HTTP/WebSocket access, embedded replicas, and edge-native replication.

- **[Gel (formerly EdgeDB)](https://github.com/geldata/gel)** [![GitHub Repo stars](https://img.shields.io/github/stars/geldata/gel?style=social&color=white)](https://github.com/geldata/gel/stargazers)  
  Open-source graph-relational database built on top of PostgreSQL, offering a strict schema, EdgeQL query language, and built-in migrations.

- **[Convex Backend (Open Source)](https://github.com/get-convex/convex-backend)** [![GitHub Repo stars](https://img.shields.io/github/stars/get-convex/convex-backend?style=social&color=white)](https://github.com/get-convex/convex-backend/stargazers)  
  Open-source self-hosted version of the Convex reactive database and serverless function runtime written in Rust, supporting end-to-end TypeScript reactivity and ACID transactions.

- **[FerretDB](https://github.com/FerretDB/FerretDB)** [![GitHub Repo stars](https://img.shields.io/github/stars/FerretDB/FerretDB?style=social&color=white)](https://github.com/FerretDB/FerretDB/stargazers)  
  Truly open-source (Apache 2.0) MongoDB-compatible document database proxy that translates MongoDB wire protocol queries into SQL on top of PostgreSQL and SQLite.

- **[YugabyteDB](https://github.com/yugabyte/yugabyte-db)** [![GitHub Repo stars](https://img.shields.io/github/stars/yugabyte/yugabyte-db?style=social&color=white)](https://github.com/yugabyte/yugabyte-db/stargazers)  
  High-performance, Apache 2.0-licensed distributed SQL database built on PostgreSQL query layer and RocksDB/Raft storage for cloud-native transactional applications.

- **[InstantDB](https://github.com/instantdb/instant)** [![GitHub Repo stars](https://img.shields.io/github/stars/instantdb/instant?style=social&color=white)](https://github.com/instantdb/instant/stargazers)  
  Open-source client-side Firebase alternative for modern web apps with optimistic updates, offline mode, and real-time relational queries.

- **[ElectricSQL](https://github.com/electric-sql/electric)** [![GitHub Repo stars](https://img.shields.io/github/stars/electric-sql/electric?style=social&color=white)](https://github.com/electric-sql/electric/stargazers)  
  Open-source Postgres sync engine enabling developers to stream subsets of PostgreSQL data ("Shapes") over HTTP directly into local-first web and mobile apps.

- **[Nhost](https://github.com/nhost/nhost)** [![GitHub Repo stars](https://img.shields.io/github/stars/nhost/nhost?style=social&color=white)](https://github.com/nhost/nhost/stargazers)  
  Open-source Firebase alternative built with PostgreSQL, Hasura GraphQL, authentication, file storage, and serverless functions with GitOps-driven configuration.

- **[Apache CouchDB](https://github.com/apache/couchdb)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/couchdb?style=social&color=white)](https://github.com/apache/couchdb/stargazers)  
  Pioneering open-source JSON document database built in Erlang featuring an HTTP/REST API, multi-master replication, and seamless offline sync with PouchDB.

- **[TrailBase](https://github.com/trailbaseio/trailbase)** [![GitHub Repo stars](https://img.shields.io/github/stars/trailbaseio/trailbase?style=social&color=white)](https://github.com/trailbaseio/trailbase/stargazers)  
  Blazing-fast, single-executable open-source application server written in Rust combining SQLite, V8/JS runtime, auth, and real-time APIs.

- **[Kuzzle](https://github.com/kuzzleio/kuzzle)** [![GitHub Repo stars](https://img.shields.io/github/stars/kuzzleio/kuzzle?style=social&color=white)](https://github.com/kuzzleio/kuzzle/stargazers)  
  Open-source backend platform offering real-time pub/sub, geofencing, authentication, and multi-protocol APIs (REST, WebSocket, MQTT) over Elasticsearch and Redis.

- **[WunderGraph Cosmo](https://github.com/wundergraph/cosmo)** [![GitHub Repo stars](https://img.shields.io/github/stars/wundergraph/cosmo?style=social&color=white)](https://github.com/wundergraph/cosmo/stargazers)  
  Open-source GraphQL Federation platform and API gateway uniting distributed databases and microservices into a single developer data graph.

---

## 🤝 How to Contribute

Contributions are welcome! Open a Pull Request to add or update entries. Please keep descriptions factual, include official links, and follow the existing formatting.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Developer-Data-Platform&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Developer-Data-Platform&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Developer Data Platform**! If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** and contribute new platforms or updates
- 📢 **Share** it with your team and developer community

[![Buy Me A Coffee / Sponsor](https://img.shields.io/badge/Sponsor-Buy%20Me%20a%20Coffee-ea4aaa?style=for-the-badge&logo=github-sponsors&logoColor=white)](https://github.com/sponsors/ishandutta2007)
