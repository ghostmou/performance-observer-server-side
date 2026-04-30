# The Server-Side Performance Checklist

> **Companion goody for the talk**
> *Why the heck everything is so slow if my server is so expensive?*
> by Mou (Alfonso Moure) · bigmomo

---

## What this is

A practical, layered checklist to find and fix the **server-side** reasons why a request is slow — the part most performance talks skip because they stop at Lighthouse and Web Vitals.

It mirrors the structure of the talk: **seven layers** that a single HTTP request actually crosses, from the user's browser down to the metal.

> ### 📋 Operational view — Google Sheets companion
>
> This document is the **reference** (the *why*). For the **operational view** — tracking what you've checked, what's green, who owns the next step — use the companion Sheets:
>
> **[→ Open the Server-Side Performance Checklist Sheets](https://docs.google.com/spreadsheets/d/11Ye2Npj00Mvw-a0n0CJyQ-s4-YeXH1b1J9T5Y_civac/edit?usp=sharing)**
>
> 1. **`File → Make a copy`** to your Drive.
> 2. Edit your copy freely.
> 3. The Sheets has 3 tabs: `Read me`, `Checklist` (96 items, filterable by layer/mode/status), and `Dashboard` (auto-calculated counts and % complete per layer).
>
> The Sheets and this markdown are kept in sync: same 7 layers, same Do/Ask/Demand structure, same items.

It's also a **method**, not a list of tips. Every layer is organised the same way:

- **DO** — what *you* can verify today, with the access you already have.
- **ASK** — what to ask your dev team, your platform team, or your provider's account team.
- **DEMAND** — what to put in a contract, an SLA, or a monthly report — the things that won't change unless you make them non-negotiable.

> Always start at **DO**. Escalate to **ASK** only when DO doesn't answer. Escalate to **DEMAND** only when ASK doesn't answer. You'll be surprised how many DEMAND items get resolved before they leave DO.

---

## How to use this checklist

There are three ways to read this document, depending on what you need right now.

### 1. Triage mode (a request is slow, you have minutes)

Go in this order, top to bottom: **L2 (edge) → L4 (logic) → L5 (memory) → L6 (database)**. That's the 80/20 of real-world incidents. Skip L1 (it's not server-side) and skip L7 (you can't fix the metal in minutes).

For each layer, scan the **DO** column and tick what's green. The first amber/red is your suspect.

### 2. Audit mode (you have hours or a sprint)

Walk every layer top to bottom, end to end. Fill the table for each layer. Anything in **DEMAND** that is missing is a contract / process gap to escalate to leadership or to your provider.

### 3. Procurement / RFP mode (you're choosing or renegotiating a provider)

Read only the **DEMAND** columns. Each one is a question your provider should be able to answer in writing.

---

## The 7 layers (map of the territory)

A single HTTP request crosses every one of these, in this order.

| #   | Layer        | Name                              | What lives here                                              | The lesson                                                  |
| --- | ------------ | --------------------------------- | ------------------------------------------------------------ | ----------------------------------------------------------- |
| 1   | **Surface**  | The User Interface (the browser)  | HTML parser, JS runtime, render pipeline, BFCache, Web Vitals | Where every other talk stops. We start here and keep going. |
| 2   | **Edge**     | The Global Edge (the CDN)         | POPs, edge cache, edge compute, HTTP/3 termination           | If the cache hits here, your server never wakes up.         |
| 3   | **Gateway**  | The Gateway (the load balancer)   | TLS, WAF, rate limiter, API gateway, mesh ingress            | The tax you pay before your app even starts.                |
| 4   | **Logic**    | The Logic (the application server) | OS, runtime, framework, middleware, GC                       | Where the work either happens fast or doesn't.              |
|     | *Inflection* |                                   |                                                              | *Above: decline the work. Below: the work happens.*         |
| 5   | **Memory**   | The Memory (the data store)       | In-process cache, Redis/Memcached, OS page cache             | The cheapest read is the read you don't make.               |
| 6   | **Storage**  | The Deep Storage (the database)   | Parser, planner, executor, indexes, buffer pool, WAL         | When you must run a query, make it cheap.                   |
| 7   | **Metal**    | The Bare Metal (the infrastructure) | CPU, memory, storage, NIC, hypervisor                        | The metal pays the bill. Rarely the latency.                |

---

## The 90% rule

> **90% of slow servers are one of three things:**
> **a missing cache layer (L5), an unbounded database query (L6), or the wrong geography (L2).**

That's the headline. The remaining 10% is everything else combined.

It's not a published number. It's the pattern that emerges from years of audits across very different stacks. Treat it as a **prior**: when you start an incident, bet on those three first. You'll be right far more often than the more exotic alternatives.

A 30-second decision tree:

1. **Is your cache hit ratio published per route?** If no — you don't have a missing cache *problem*; you have an **absence of cache** problem. Start there.
2. **Is your TTFB drifting up over months at flat traffic?** Likely an unbounded query. Find it with the slow query log + `EXPLAIN ANALYZE`.
3. **Is your TTFB by country spread by 200ms+?** You've got a geography problem at the edge. Either origin shield, multi-region origin, or a CDN that actually has POPs where your users are.

Everything else in this checklist is here to handle the other 10% — and to **prove** which of the three you're facing without guessing.

---

## TTFB primer (the metric that governs everything below the front-end)

**TTFB (Time to First Byte)** = the time from when the browser sends the request to when the *first byte of the response* arrives.

It includes everything in this checklist before L1 starts rendering: DNS, TCP, TLS, edge routing, cache decisions, gateway processing, app server work, cache or DB reads, response composition, and the network back.

Two things to know:

- **TTFB is in CrUX** (Chrome User Experience Report) — but it's not officially a Core Web Vital. Google still uses it as a signal of a healthy server. So do crawlers.
- **Lab vs. field**: Lighthouse / PSI on your laptop is *lab*. Real users on the internet are *field* (CrUX). They disagree often. **Trust field for triage; use lab to reproduce.**

If you take only one TTFB instrument away from this document, take this:

```bash
# Quick geographic spread check (run from 3+ countries via a remote shell or a free VPN)
curl -o /dev/null -sw "TTFB: %{time_starttransfer}s · Total: %{time_total}s · IP: %{remote_ip}\n" https://yourdomain.com/
```

If TTFB spreads more than ~300ms across geographies, you have an L2 (edge / geography) problem before anything else.

---

## Triage primer (Do / Ask / Demand)

The method runs throughout this document. Three tiers of friction.

| Mode       | What it means                                                                                                                | Cost   | Time to answer       |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------- | ------ | -------------------- |
| **DO**     | What you verify yourself with the access you already have. No tickets, no meetings, no money.                                | Low    | Minutes / hours      |
| **ASK**    | A specific question to your dev team, platform team, or provider's account team. Costs their time, not a contract change.   | Medium | Days                 |
| **DEMAND** | What you put in a contract, an SLA, a monthly report, or a renewal negotiation. Blocks the failure mode from coming back.   | High   | Weeks / quarters     |

**One rule**: never escalate before exhausting the previous tier. The number of DEMAND items that resolve themselves at DO is embarrassing.

---

# The Layers

## Layer 1 — The Surface (the browser)

The browser receives bytes, parses HTML, runs JavaScript, paints. This is where Web Vitals (LCP, CLS, INP) live and where almost every other performance talk stops. We mention it for one reason: **TTFB lives in CrUX** and crawlers see the same metric humans do. Two audiences, one signal.

> **Two audiences. Same metric.**
> Humans care about TTFB because the page feels slow. Googlebot cares because TTFB is a crawling cost signal. Every fix below this line serves both.

### What's inside the box

- HTML parser
- JavaScript runtime (V8, JavaScriptCore, SpiderMonkey)
- Render pipeline (paint, composite, layout)
- Browser cache (HTTP cache, BFCache)
- Service Worker
- The two audiences: a human eye and a crawler

### Triage

| 🟢 DO                                                            | 🟡 ASK                                                       | 🔴 DEMAND                                                       |
| --------------------------------------------------------------- | ----------------------------------------------------------- | --------------------------------------------------------------- |
| Read **CrUX** TTFB p75 mobile (not desktop, not your laptop).   | Are we serving Googlebot the same payload we serve humans? | **Real-User Monitoring (RUM)** in production, not just synthetic. |
| Run Lighthouse / PSI but **trust the field column**, not lab.   | Is BFCache hit rate visible anywhere?                      | Web Vitals reporting **monthly**, segmented by country and device. |
| Verify Web Vitals are reported **per route**, not just home.    | Is a Service Worker in use? For what?                       | Crawl budget impact reported alongside Web Vitals.              |

### Free win

> **BFCache.** Don't break it. No `unload` event listeners. No `Cache-Control: no-store` on HTML. Free instant back/forward navigation for repeat visitors.

### Going deeper

- **103 Early Hints** ship preload/preconnect to the client while origin composes the response. The benefit shows up here, but the lever is in L3.
- **Prefetch on hover** (or `<link rel="prefetch">`) starts navigation before the click.
- **Service Worker** for offline / repeat visits — used carefully, with versioning, it's gold; used carelessly, it's a debugging nightmare.

---

## Layer 2 — The Global Edge (the CDN)

The request leaves the user's machine and lands on the **POP** (Point of Presence) of the CDN nearest to them. If the cache hits, your server never wakes up. If it misses, the CDN proxies the request to origin. **Geography is a TTFB factor before any of your code runs.**

### What's inside the box

- POP (Point of Presence) nearest the user
- Routing (Anycast, geoDNS)
- Edge cache (rules, TTL, vary headers)
- Edge compute (Cloudflare Workers, Akamai EdgeWorkers, Fastly Compute@Edge, Lambda@Edge)
- HTTP/3 / QUIC termination (usually here)
- Origin shield (single-tier-cache topology)

### Triage

| 🟢 DO                                                                                          | 🟡 ASK                                                                                 | 🔴 DEMAND                                                                          |
| --------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `curl -I` from 3 geographies. Compare TTFB. **>300ms spread = geography problem.**            | Is HTTP/3 / QUIC enabled on the edge?                                                  | **Cache hit ratio** in monthly report, **per route** (not just global).           |
| Read `cf-cache-status` / `x-cache` / `cache-status` (RFC 9211) on your top 10 URLs.           | Brotli at compression level 6–8? (Defaults are usually 4.)                            | **Region SLA** for your priority geographies (especially LATAM, APAC, AFR).        |
| TTFB by country in **CrUX BigQuery export** (free, monthly).                                   | Is `stale-while-revalidate` active on cacheable assets?                                | Edge compute available on plan (and documented).                                   |
| GSC Crawl Stats: requests/day vs avg response time (the SEO view of the edge).                 | Are any routes accidentally **bypassing** cache (cookies, headers, query explosion)?  | HTTP/3 negotiation rate **by user-agent** (proves real adoption, not vendor claims). |
| Check that your asset URLs **actually go through the CDN**. (Sometimes they don't — and nobody notices.) | Cache key design — are we colliding?                                                   |                                                                                    |

### Free win

> **Aggressive cacheability with SWR.** `Cache-Control: max-age=60, stale-while-revalidate=600` on e-commerce homepage HTML usually moves hit ratio from ~30% to 90%+. The next slow customer is reading from RAM at the edge.

### Going deeper

- **Origin shield** (single-tier-cache topology) prevents thundering-herd at origin after invalidations.
- **Routing**: most "slow in country X" issues are not cache misses — they're routing misses. Anycast helps; **verify it actually works** in country X.
- **HTTP/3 paradox** (recent reports): adoption is *dropping* and throughput on fast fibre can be **−45%** in some configurations. Enable it, but **measure** real throughput, don't assume win. References at the end.
- **The classic mistake**: serving as dynamic what is actually static (any URL the marketing team owns is suspect; check the cache headers).

---

## Layer 3 — The Gateway (the load balancer)

The request leaves the edge and **lands on your perimeter** — the first machine inside your data centre or VPC. **Before your application sees the request**, several things happen in sequence: TLS handshake, WAF inspection, rate limiting, load-balancer routing, possibly authentication.

Each of these adds latency. Almost none of them are individually measured.

### What's inside the box

- **Load balancer** (ALB, NLB, nginx, HAProxy, Envoy)
- **TLS terminator** (L4 vs L7 termination)
- **WAF** (Web Application Firewall) — a category of products, often invisible TTFB tax
- **Rate limiter**
- **API gateway** (Kong, Tyk, AWS API Gateway, Apigee)
- **Authentication proxy** (oauth2-proxy, Pomerium)
- **Service mesh ingress** (Istio gateway, Linkerd) if running k8s

### The WAF inside the WAF

A WAF is **not a single black box**. It's a stack of layers, each with its own latency budget.

| WAF component           | Typical p95 latency cost | Notes                                                       |
| ----------------------- | ------------------------ | ----------------------------------------------------------- |
| Signature-based rules   | ~1–5 ms                  | Cheap. Run by default.                                      |
| Behavior-based rules    | ~5–15 ms                 | Pattern-matching on request shape.                          |
| Bot detection           | ~10–30 ms (+ challenges) | Can issue interactive challenges that **break TTFB completely**. |
| ML-based scoring        | ~10–50 ms                | Rarely benchmarked against real traffic.                    |
| Custom managed rule sets | Varies                  | Managed sets usually have published budgets; ad-hoc rules don't. |

**The classic auditing finding**: a SIEM-grade WAF doing 50 ms p95 in front of a CMS that serves in 80 ms. **The WAF is now 40% of TTFB**, and nobody has ever measured it.

### Triage

| 🟢 DO                                                                                          | 🟡 ASK                                                                                          | 🔴 DEMAND                                                                                              |
| --------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| **SSL Labs scan** (ssllabs.com): protocol, ciphers, session resumption.                       | Is HTTP/3 actually negotiated? (Adoption may be falling — verify, don't assume.)                | **Quarterly WAF audit** with latency cost per rule category.                                          |
| Browser DevTools waterfall: SSL phase >100 ms = problem.                                       | TLS 1.3 forced? Session resumption configured? **0-RTT** where it's safe?                       | **Gateway p95 latency** in monthly report (overhead **of the gateway**, separated from origin).        |
| Compare request size vs response body — large delta = framework/proxy overhead.                | Early Hints (status 103) enabled at the gateway?                                                 | Emergency bypass configurable (one switch to disable WAF heavy inspection in an incident).             |
| Reach the IP behind your DNS — is it really behind the LB or a single origin?                  | WAF: **how much p95 latency does each rule category cost?** Almost nobody has measured this.    | Latency budget contractually guaranteed for each gateway component.                                    |
|                                                                                               | Rate limiter: sliding window or fixed? Memory-backed?                                            |                                                                                                       |
|                                                                                               | Is there a "warm path" for known traffic that skips heavy WAF inspection?                       |                                                                                                       |

### Free win

> **TLS 1.3 + session resumption + 0-RTT** (where safe) saves at least one RTT on every new connection. Free latency, no vendor lock-in.

### Going deeper

- **Early Hints (103)** at the gateway is a low-hanging fruit that nobody enables.
- **Connection pool gateway → origin** (keep-alive on the upstream side).
- **Managed rule sets vs ad-hoc rules**: managed sets usually publish a latency budget; the custom rules someone wrote two years ago don't. Audit them.

---

## Layer 4 — The Logic (the application server)

The request lands on your application. The framework routes it. The middleware runs in order. Your code executes. The runtime interprets or JIT-compiles. The response is composed. **This is where runtime and framework choice start to bite.**

### What's inside the box

- Operating system (Linux kernel, scheduler, file descriptors, syscalls)
- Runtime (PHP-FPM, Node.js, Python WSGI/ASGI, JVM, Go runtime, .NET CLR, Ruby MRI)
- Framework (Laravel, Express, Django, Spring, Rails, Rocket, Gin, etc.)
- Middleware chain (auth, logging, tracing, rate limit, CORS, body parsing, session, …)
- Service-to-service calls (microservices: every internal hop is a hidden TTFB tax)
- Background workers (queues, scheduled jobs)
- Garbage Collector (JVM, V8, .NET, Python — defaults are rarely optimal at scale)

### Triage

| 🟢 DO                                                                                                                 | 🟡 ASK                                                                                          | 🔴 DEMAND                                                              |
| -------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `top` / `htop` on the app server. **CPU p95, not avg. Memory p95.**                                                  | Is APM active? (Datadog, New Relic, Sentry, Grafana Cloud, OpenTelemetry stack)                | **A trace producible in <5 minutes** for any slow request.            |
| **Inventory the middleware on the hot path** — list, by name, every function that runs before the route handler.    | SSR vs ISR/static — are we re-rendering on every request what could be cached?                  | **Quarterly middleware audit.**                                       |
| **Filter APM by Googlebot UA** — what TTFB are crawlers getting?                                                     | Sync external API in the request path? (One slow upstream = your TTFB.)                          | **Runtime upgrade cadence** documented (max 1 LTS behind).             |
| **Runtime version**: `php -v`, `python --version`, `node -v`. Compare against current LTS.                            | Cold start budget per endpoint? (Especially serverless.)                                          | **Cold-start p95** reporting monthly.                                  |
| Top 5 endpoints by p95 TTFB. Top 5 by total time consumed.                                                            | Are we on LTS? When is the next upgrade?                                                         | **GC tuning** reviewed at least annually.                              |
|                                                                                                                      | GC tuning reviewed in the last year? (JVM, V8, .NET defaults are rarely correct at scale.)        |                                                                       |

### Free win

> **Upgrade your runtime.** Almost always the highest-ROI move in the entire stack.
> *PHP 7 → PHP 8: typically 2–3× throughput.*
> *Python 3.10 → 3.11: ~25% speedup, free.*
> *Node 16 → 22: substantial gains in async-heavy workloads.*
> *Java 8 → 21: night and day (ZGC, Project Loom, JIT improvements).*

### Going deeper

- **Middleware on the hot path** is where small bills add up. Each one runs on every request. Audit and prune.
- **Async + cached fallback** for synchronous external calls in the hot path.
- **SSR → ISR / SSG** wherever possible.
- **Connection pooling** to downstream services (avoid TCP setup per request).
- **Worker process model tuning**: PHP-FPM children, gunicorn workers, Node cluster size, JVM thread pool. Defaults are rarely correct at production load.

---

## Inflection point

> **Above this line, you can decline the work.**
> **Below this line, the work happens — it just happens fast or slow.**

Layers 1 to 4 are where a request can still be **avoided**: cache hit at the edge, route to another origin, runtime so fast the problem disappears, middleware that short-circuits.

Layers 5 to 7 are where the work **has to happen**. RAM is read. Disk is read. Bytes traverse the memory bus. You no longer choose *if* it happens; you choose *how fast*. The lever shifts from software to hardware.

Below the line, the most cost-effective intervention is usually **not** more capacity. It's smarter access patterns and the right shape of hardware for the workload.

---

## Layer 5 — The Memory (the data store)

Your application asks for data. **The first place it looks: RAM.** In-process memory (heap, hash maps, language-level caches). Out-of-process but in RAM (Redis, Memcached, KeyDB, DragonflyDB). The OS page cache (the kernel's own cache of recently-read disk pages). **If the answer is here, the request never reaches the database.**

### What's inside the box

- In-process cache (heap, language `dict`, LRU caches like `functools.lru_cache` in Python or Caffeine in JVM)
- Out-of-process cache (Redis, Memcached, KeyDB, DragonflyDB)
- OS page cache (the kernel's map of recent disk pages — an intermediate layer few people look at)
- Connection pools (to the caches and to the DBs — they live in RAM)
- Memory allocator (jemalloc, glibc malloc — affects fragmentation)
- Eviction policies (LRU, LFU, ARC, TinyLFU)

### Triage

| 🟢 DO                                                                                              | 🟡 ASK                                                                                         | 🔴 DEMAND                                                          |
| ------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| **Cache hit ratio per instance.** If <80%, you don't have a cache *problem*; you have an **absence of cache**. | Cache invalidation strategy: write-through, write-behind, TTL, manual?                         | **Cache hit ratio monthly, per critical route.**                   |
| Memory utilization p95 vs avg. Process RSS vs total RAM.                                           | Eviction policy chosen on purpose? (Default is usually `allkeys-lru` without justification.) | Memory headroom monthly (we want headroom, not 95% utilization).   |
| `redis-cli INFO STATS`: hits/misses, `evicted_keys`, `expired_keys`, `instantaneous_ops_per_sec`. | Cache key design — are we colliding?                                                          | **Eviction event monitoring** (alert on unexpected eviction storms). |
| `SLOWLOG GET 10` in Redis (yes, Redis has its own slow log).                                        | In-process cache size limits configured, or is it growing unbounded?                          |                                                                    |
| Connection count in Redis: under `maxclients`? (Hidden cause of stalls.)                          | Connection pool sizing reviewed for current traffic?                                          |                                                                    |
| **Are we swapping?** Swap = death.                                                                 | TTLs configured by data type? (5 s for stock, 1 h for product details, etc.)                   |                                                                    |

### Free win

> **Most-called query gets the fix. Second gets the backlog.**
> Look at your top-volume queries. The #1 is often already cached somewhere by accident. Cache the **second-most-called** that hasn't been touched yet, and do it with a sensible TTL. Free latency in a sprint.

### Going deeper

- **Add a cache layer where there is none.** For sites without Redis/Memcached, this is the single highest-ROI win in this entire document.
- **In-process → shared cache (Redis)** when scaling horizontally (a duplicated in-process cache across N workers wastes RAM and creates inconsistency).
- **TTL tuning per data domain** — one-size-fits-all is rarely optimal.
- **Pre-computation**: cache expensive query results **on write**, not on read.
- **Eviction policy matched to pattern**: LFU for hot-cold workloads, LRU for time-locality, **TinyLFU** as the modern default (Caffeine, several modern Redis-compatible stores).

---

## Layer 6 — The Deep Storage (the database)

Cache miss. We go to the database. **The query parser builds a plan. The planner picks routes. The executor reads indexes** (from RAM if hot) **or disk pages if not**. Locks negotiate. MVCC decides which version you get. The result comes back.

### What's inside the box

- Query parser
- Query planner (cost-based optimizer)
- Query executor
- Buffer pool / shared buffers (DB's own RAM — overlaps conceptually with L5 but managed by the DB)
- Indexes (B-tree, hash, GIN, GiST, BRIN, etc.)
- Transaction manager (locks, MVCC)
- Write-Ahead Log (WAL)
- Replication (read replicas, streaming, logical)
- Connection pooler (pgbouncer, ProxySQL)

### Triage

| 🟢 DO                                                                                                          | 🟡 ASK                                                                                              | 🔴 DEMAND                                                                |
| ------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `ping` app → DB. **>5 ms = internal geography problem** (DB in another AZ or region).                         | Composite indexes on hot junction tables?                                                           | **Slow query log enabled AND reviewed monthly**, with a named owner.    |
| Slow query log enabled? Read top 10 queries.                                                                  | p95 query latency? Connection pool sized?                                                            | **Index review on every schema migration.** Not optional.               |
| **`EXPLAIN ANALYZE` every top query.** Look for `Seq Scan` on big tables — almost always a missing index.     | Profilers available? (py-spy, async-profiler, clinic.js, perf — for the code that talks to the DB.) | Flame graph producible for any request >300 ms p95.                     |
| Active connections vs max connections (stall pattern).                                                        | Are we using prepared statements (vs paying parsing time per query)?                                 | Explain plans archived for the top 50 queries (regression detection).   |
| **Custom script when off-the-shelf doesn't answer.** (See *Custom tooling* below.)                            | Read replicas configured? Read-after-write consistency model?                                        |                                                                         |
|                                                                                                              | Connection pooler in front of DB? (pgbouncer, ProxySQL.)                                             |                                                                         |

### Free win

> **The missing composite index.** Your hot junction table — orders × customers, posts × tags, line_items × products — is almost always missing the right composite index for the dominant query. Three good composite indexes can turn a multi-second query into hundreds of milliseconds, free, on the same hardware.

### War story

A real incident: a query that took **90 seconds** dropped to **200 milliseconds** after one composite index was added on the right join columns. **Same code. Same data. ~450× faster.** The fix took 30 minutes including review. The original query had been "slow" for 18 months. Nobody had run `EXPLAIN ANALYZE` on it.

`EXPLAIN ANALYZE` is your microscope. Use it.

### Going deeper

- **Connection pooler in front of DB** (pgbouncer in transaction-pooling mode) often gives 5–10× effective concurrency, free.
- **Read replicas** for read-heavy workloads.
- **Materialized views** for expensive aggregates that are read often.
- **Partitioning** for large time-series or append-only tables.
- **DB tuning**: `shared_buffers`, `work_mem`, `effective_cache_size` (Postgres), and equivalents in MySQL/MariaDB. Defaults are rarely correct at scale.

### Custom tooling — when off-the-shelf hits the ceiling

APMs (Datadog, New Relic, Sentry, Grafana Cloud) are the **floor**, not the ceiling. They aggregate beautifully. They alert reliably. They struggle when you ask **audit-grade** specific questions:

- *"What's the per-vendor query mix on Tuesdays after our deploy?"*
- *"Of all `SELECT` queries longer than 500 ms last week, how many are on tables without an index on the filtered column?"*
- *"What does the TTFB-by-country distribution look like for our top 10 product URLs, segmented by user-agent class, over the last 90 days?"*

Your APM doesn't know. A 40-line Python script does.

Three high-yield patterns:

1. **Profiler parser** — read py-spy / async-profiler flame graph output, surface top 10 hotspots with week-over-week delta.
2. **Slow query log to test suite** — categorise slow queries, run `EXPLAIN ANALYZE` automatically against a staging snapshot, archive plans.
3. **CrUX BigQuery export → unified TTFB-by-country report** — multi-domain audit, one dashboard, free apart from a few BigQuery slot-minutes.

> **Off-the-shelf is your first 80%. Audit-grade specifics — that's where Python earns its place.**

---

## Layer 7 — The Bare Metal (the infrastructure)

The hardware. Bytes traverse the memory bus. CPU pipelines. L1/L2/L3 cache lines. NVMe vs SATA. NICs. NUMA. **This is physics.**

If you're virtualised (almost everyone is), there's also the hypervisor, the container runtime, and a stack of cloud abstractions between your bill and your bytes.

> **The metal pays the bill. Rarely the latency.**

### What's inside the box

- **CPU** (cores, frequency, microarchitecture, L1/L2/L3 cache, branch predictor)
- **Memory** (DDR4 vs DDR5, channels, latency, NUMA topology)
- **Storage** (NVMe vs SATA SSD vs HDD; SSD generations; RAID; local vs networked)
- **NIC** (1 Gbps vs 10 Gbps vs 25 Gbps; offloading)
- **Hypervisor** (KVM, Xen, Hyper-V, ESXi) if virtualised
- **Container runtime** (cgroups, namespaces — affect scheduling)
- **Cloud abstractions** (instance types, burst credits, network credits)

### Two ways to look at this layer

| What you pay for           | What actually runs              |
| -------------------------- | ------------------------------- |
| Cloud abstraction (instance type, plan) | CPU, Memory                     |
| Hypervisor                 | Storage / **IOPS**              |
| Container runtime          | NIC (network throughput)        |

The asymmetry is the lesson. Most "make it bigger" upgrades don't add metal where the bottleneck is — they pay more for the **same shape** of problem.

### Triage

| 🟢 DO                                                                          | 🟡 ASK                                                  | 🔴 DEMAND                                                                          |
| ----------------------------------------------------------------------------- | ------------------------------------------------------- | --------------------------------------------------------------------------------- |
| **Right-size before you scale up.**                                            | What's our **CPU steal %**? (Noisy neighbours on shared metal.) | **Capacity plans from data, not fear.**                                            |
| **Match instance shape** to workload (compute-optimized vs memory-optimized vs IO-optimized). | **IOPS** limits before CPU? (Often the real ceiling.)   | **SLAs that include latency**, not just uptime.                                    |
| `dd` / `fio`, `iostat`, `vmstat`, `mpstat` when you have a shell.              | Are we on a **burstable** instance? Credits left? (Performance cliff when credits run out.) | **Visibility into hypervisor-level metrics** (steal, IO wait, network credits).   |
| Compare documented instance specs against what you actually observe.            | NUMA pinning? EBS-optimized? Network credits?            | **Right-sizing review** every quarter.                                             |
|                                                                               |                                                         | **DBs out of burstable instances. Always.**                                        |

### Free win

> **Match the SHAPE, not the SIZE.**
> Compute-heavy work on a memory-optimized instance is expensive *and* slow. Memory-heavy work on a compute-optimized instance is the same story. The wrong instance family is more expensive than oversized hardware.

### Going deeper

- **NVMe** for any IO-heavy workload (DB, cache).
- **DBs out of burstable instances.** Always. One of the most common errors in small setups.
- **NUMA awareness** for high-CPU apps (pin processes to NUMA nodes).
- **Memory headroom** sufficient to never swap.
- **Enhanced networking + jumbo frames** where applicable.

---

# Bonus sections

## Glossary (the terms you might hit looking at metrics)

- **TTFB (Time To First Byte)** — Time from request sent to first byte received. Includes everything from DNS to your server's response start.
- **CrUX (Chrome User Experience Report)** — Google's free dataset of real-world Web Vitals from Chrome users; includes TTFB. Available via PSI, BigQuery, and the API.
- **Lab vs field** — Lab = synthetic (Lighthouse on your laptop); field = real users (CrUX). They disagree often. Trust field.
- **POP (Point of Presence)** — A physical CDN location with cache and routing capability. Also called "edge location" or "edge node".
- **Anycast** — Routing technique where multiple servers share an IP and the network sends traffic to the nearest one.
- **WAF (Web Application Firewall)** — Inspects HTTP traffic for attack patterns. Adds latency. Usually a stack of rule engines.
- **0-RTT** — TLS 1.3 feature that lets returning clients send application data with the first packet. Saves one round-trip. Use carefully (replay risk on non-idempotent requests).
- **Early Hints (HTTP 103)** — Lets the server send `Link` headers (preload, preconnect) before the final response is ready. Speeds up resource discovery for the browser.
- **HTTP/3 / QUIC** — Newer HTTP transport over UDP. Theoretically faster on lossy networks; mixed results on fast fibre. **Measure**, don't assume.
- **APM (Application Performance Monitoring)** — Tooling category for tracing, metrics, and logs. Datadog, New Relic, Sentry, Grafana Cloud, OpenTelemetry stack.
- **GC (Garbage Collector)** — Memory reclaim subsystem in managed runtimes. Defaults are rarely tuned for production load.
- **Cache hit ratio** — % of requests answered from cache vs from origin. <80% per route usually means you have **no cache**, not a cache *problem*.
- **Eviction policy** — Rule for which cache entry to drop when full (LRU, LFU, ARC, TinyLFU).
- **CPU steal %** — Time your VM wanted CPU but the hypervisor gave it to a neighbour. High = noisy neighbour or oversubscription.
- **IOPS** — IO operations per second. Often the real bottleneck before CPU on storage-heavy workloads. Watch your provider's per-instance limits.
- **Burstable instance** — Cloud VM family (e.g. AWS T-series) with a small steady-state CPU allowance and "credits" for short bursts. **Performance cliff** when credits run out.
- **Buffer pool** — DB's own RAM for caching pages. Solapa with L5 conceptually but lives inside the DB.
- **WAL (Write-Ahead Log)** — DB durability log. Tuning matters at write-heavy load.
- **Connection pooler** — Layer between app and DB that recycles connections. pgbouncer, ProxySQL. Can give 5–10× effective concurrency for free.
- **`EXPLAIN ANALYZE`** — Postgres / SQL command that runs a query and reports the plan with real timings. **The microscope of L6.**

---

## Red flags cheatsheet (when triaging)

A short list of "if you see this, look here first":

| Symptom                                                        | First suspect            | Where to look                  |
| -------------------------------------------------------------- | ------------------------ | ------------------------------ |
| TTFB by country spread >300 ms                                 | Edge routing / POPs       | L2                             |
| Cache hit ratio <80% on critical routes                        | Missing cache layer      | L5                             |
| TTFB drifting up at flat traffic                               | Unbounded query           | L6 (slow query log + EXPLAIN)  |
| Big spread between request size and response body               | Framework / proxy overhead | L4 (middleware) / L3 (gateway) |
| SSL phase >100 ms in DevTools                                   | TLS / handshake           | L3                             |
| WAF p95 close to or larger than origin p95                      | WAF rules                 | L3                             |
| `Seq Scan` on a big table in `EXPLAIN ANALYZE`                  | Missing index             | L6                             |
| High CPU steal % on the VM                                      | Noisy neighbour           | L7                             |
| Performance cliff at peak                                       | Burstable instance ran out | L7                             |
| Active connections climbing to maxclients                        | Connection pool / pooler | L5 / L6                        |
| Memory utilization >90% sustained, swap active                   | Memory shape wrong / leak | L5 / L7                        |

---

## Tooling cheatsheet

### Free, off-the-shelf, every team should already have

- `curl`, `dig`, `traceroute`, `mtr` — network basics.
- `top` / `htop`, `iostat`, `vmstat`, `mpstat` — system basics on the app server.
- **Browser DevTools** (Chrome / Firefox) waterfall.
- **PageSpeed Insights** (with **field** column emphasis).
- **CrUX BigQuery export** (free, monthly, public dataset).
- **GSC Crawl Stats** (the SEO-shaped view of your edge).
- **SSL Labs** (ssllabs.com).
- `redis-cli INFO STATS` and `SLOWLOG GET`.
- DB slow query log + `EXPLAIN ANALYZE`.

### Paid / SaaS that pulls weight

- An **APM**: Datadog, New Relic, Sentry Performance, Grafana Cloud, Honeycomb, or an OpenTelemetry-based open-source stack.
- A **CDN with edge compute**: Cloudflare, Fastly, Akamai (or your provider's equivalent).
- **Real-User Monitoring (RUM)**: any RUM provider that segments by route, country, and device.

### Custom tooling — when off-the-shelf hits the ceiling

Python (or your language of choice) for:

1. Profiler output parsing (py-spy, async-profiler, clinic.js, perf, dotnet-trace).
2. Slow query log → automated `EXPLAIN ANALYZE` runner with categorisation.
3. CrUX BigQuery export → multi-domain TTFB-by-country reports.
4. Anything audit-grade your APM cannot answer.

> Embrace the duct tape. Python earns its place when off-the-shelf can't ask your specific question.

---

## Three ideas to take home

1. **Your cloud bill buys capacity, not speed.** Spending more rarely fixes a slow server. Shape and access patterns do.
2. **90% of slow servers are one of three things: missing cache, unbounded query, wrong geography.** Bet on these first.
3. **You don't need to fix it yourself — you need to know what to demand.** Most of the gains in this document come from the **DEMAND** column, not the **DO** one.

---

## Further reading (the references the talk pointed to)

- **HTTP Archive — Web Almanac (Performance chapter).** Annual state of TTFB, Web Vitals, and other server-side metrics across millions of sites.
  https://almanac.httparchive.org/
- **CrUX (Chrome User Experience Report).** Real-user TTFB and Web Vitals data, queryable via PSI and BigQuery.
  https://developer.chrome.com/docs/crux/
- **RFC 9211 — `Cache-Status` header.** The standard way for proxies and CDNs to report cache decisions in a single response header. Useful for triage at L2.
  https://www.rfc-editor.org/rfc/rfc9211
- **PostgreSQL `EXPLAIN ANALYZE`.** Read the plans, not just the times.
  https://www.postgresql.org/docs/current/sql-explain.html
- **HTTP/3 paradox.** Recent reports show HTTP/3 adoption falling and throughput on fast fibre sometimes negative vs HTTP/2. **Measure** before assuming a win. (Search current sources before quoting; this is a moving target.)
- **TinyLFU / W-TinyLFU eviction.** The modern default for cache eviction; better than LRU at most realistic workloads.
- **Profilers worth knowing**: py-spy (Python), async-profiler (JVM), clinic.js (Node), perf (Linux), dotnet-trace (.NET).

---

## About the talk and the author

This checklist is the companion to the talk **"Why the heck everything is so slow if my server is so expensive?"** by **Mou (Alfonso Moure)**, founder of **bigmomo** — a digital agency specialised in technical SEO, WPO, web analytics, data engineering, and PPC. Fully remote since 2016.

Mou works at the intersection of **server-side performance** and **SEO / conversion / cloud cost / dev coordination**. Most performance consultants stop at Lighthouse scores. This document goes down to the database query, the WAF rule, and the instance shape.

If something here saved you a sprint, mention it on LinkedIn — or come argue about the numbers in the comments. Both work.

- **LinkedIn**: https://www.linkedin.com/in/alfonsomoure/
- **bigmomo**: https://bigmomo.com/
- **Substack (English)**: https://alfonsomoureen.substack.com/
- **Substack (Spanish)**: https://alfonsomoure.substack.com/

---

## Versioning and license

- **Version**: v1.0 — first public release with the talk.
- **Last updated**: April 2026.
- **Feedback / corrections**: open an issue on the public repo (if/when published) or message Mou on LinkedIn.
- **License**: Free to use, share, and adapt for non-commercial use with attribution. For commercial reuse (workshops, course materials, internal training at scale), please ask first — happy to say yes in most cases.

---

> *"The fastest server is the one that doesn't run.
> And now you know how."*
