# Connectivity vision deck

> Draft proposal · [Original slides](../../input/Arango%20Connectivity%20Vision/Arango%20Connectivity%20Vision.pptx) · Text grouped by slide, with the speaker note on slide 3.

## 1. Arango connectivity vision

**ENGINEERING, DECEMBER 2026**

Structured, semi-structured and unstructured data: ingest, ad-hoc access and virtual graph.

## 2. What is broken today

**WHY NOW**

**Customer**  
Databricks ingest does not work against a real workspace  
The Databricks source reads local Delta files only. The SQL client is a TODO. No change feed, no deletes.

**Reliability**  
A brief ArangoDB outage loses rows  
The cursor advances before the write is confirmed. Rows go to a dead-letter file nobody replays. Slack events are lost outright.

**Cost**  
Three projects, three ingestion pipelines  
Universal connector, Virtual Graph and AonA each have their own scheduler, cursor store and loader. No shared contract.

**MILESTONE**  
Databricks change feed into ArangoDB, surviving a restart with zero rows lost.

## 3. Any customer data, any shape, reachable from graph

**VISION**

|  | Ingest<br>Graph kept in sync with the source | Ad-hoc access<br>An agent gets a slice on request | Virtual graph<br>Query where the data lives |
| --- | --- | --- | --- |
| Structured<br>Tables, change feeds | Rows become vertices and edges by a declarative mapping. Deletes and schema changes propagate. | Rows on request: a filter, a sample, a join, no sync. | Tables look like a graph. Traversals are pushed down as SQL. |
| Semi-structured<br>Email, chat, tickets, CRM objects | Records become typed documents, linked to the entities they mention. | Search, fetch a thread, export a project. | Not planned<br>APIs are paginated and rate-limited. Cache and sync instead. |
| Unstructured<br>Documents, PDFs, pages | Chunks, entities and relations extracted into the graph. | One document, fetched and extracted on demand. | Not planned<br>No query engine at the source. |

One connector per source serves every column it has. One credential, one driver, three uses.

> Speaker note — Rows are the shape of the data. Columns are what the customer does with it. Seven cells are product; two are deliberately out. Today three projects (universal connector, Virtual Graph, AonA) light four cells, none through a shared contract.

## 4. Three layers, each with one responsibility and one owner

**THE STACK**

| LAYER | RESPONSIBILITY | OWNER |
| --- | --- | --- |
| 3. Data loaders | Turn records into graph | Arango: own |
| 2. Processing / orchestration | Schedule runs, keep sync state, run jobs | Arango Links: own |
| 1. Connectors / drivers | Talk to the source | OEM by default; Arango-built where native query or change feed is needed |

Delivery contract: at-least-once; cursor advances only after the loader acks

Record contract: schema, key, op, source version, payload

Every cell on the vision slide is one path through these three layers.

## 5. Connectors / drivers: talk to the source

**LAYER 1**

**RESPONSIBILITY**  
Discover structure. Read since a point. Run a native query. Deliver records in the record contract.

**PRODUCTS TODAY**

**virtual-graph-connectors-structured**  
Postgres, MySQL, MongoDB, Trino, ArangoDB. Operations: getStructure, getSamples, query. Structured, virtual graph.

**arango-universal-connector sources**  
Gmail, Slack, Jira: semi-structured ingest and ad-hoc. Delta tables: structured ingest, local stand-in only.

**AonA export scripts (internal)**  
Salesforce, HubSpot, Gong, Jira, GA4, Sheets, Drive PDFs, Slack. CSV out. No contract.

**DECISION**  
OEM the catalog: Airbyte Embedded or CData for tables and apps, Unstructured or LlamaCloud for documents.  
Arango-built: Databricks (change feed, Spark bulk load) and the Virtual Graph SQL drivers (type fidelity, native query).

## 6. Processing / orchestration: schedule, state, jobs

**LAYER 2**

**RESPONSIBILITY**  
Schedule runs. Keep sync cursors. Retry. Run ad-hoc and query jobs for agents. Enforce the delivery contract: advance a cursor only after the loader acks.

**PRODUCTS TODAY**

**Arango Links (kube-arangodb)**  
Job queue, claim, status, results to StorageV2. Ad-hoc jobs only: no scheduling, no sync state. Both repos implement it.

**arango-universal-connector standalone**  
PollingSource loop with cursors in connector_state. Scheduled ingest. Stand-in until Links can schedule.

**AonA daily_refresh.sh (internal)**  
launchd on one Mac, 3 runs a day. Watermarks commit after a good load. Delta, compare and full modes. Run audit in import_runs.

**DECISION**  
Extend Arango Links with scheduled jobs and per-link sync state. One worker lifecycle as reference.  
Retire the standalone poll loop once Links can schedule.

## 7. Data loaders: turn records into graph

**LAYER 3**

**RESPONSIBILITY**  
Map rows to vertices and edges. Type app records as documents. Extract entities and relations from text. Idempotent on key, so a repeat is an overwrite.  
Virtual graph results are not loaded: a resolver answers them at query time, or lands them in a scratch collection on request.

**PRODUCTS TODAY**

**arango-universal-connector graph sink**  
YAML mapping, rows to vertices and edges. Structured ingest. Renames only, one insert per document.

**AutoGraph / Auto Ingest**  
Entities and relations from documents. Unstructured ingest. Separate input path today.

**AonA load (internal)**  
Batched upsert, deletes archived, stale edges pruned, pipeline graph, atomic data version publish.

**Virtual graph resolver**  
Does not exist. Today query results are files in StorageV2 that nothing loads.

**DECISION**  
Own. This is the reason a customer picks Arango.  
One input contract for both loaders, so any connector result lands the same way.

## 8. Production requirements and where we stand

**THE STACK**

| LAYER | PRODUCTION AND ENTERPRISE READINESS | TODAY |
| --- | --- | --- |
| 3. Data loaders | Throughput: batched, parallel writes. Idempotent on key. Deletes and schema changes applied. Verification: counts against source, no dangling edges. | Partial<br>Platform: idempotent keys only. AonA has batching, deletes and verification. |
| 2. Processing / orchestration | Delivery guarantee enforced once for every pipeline. Retries, error records, replay. Scheduling and sync state that survive restarts. Health, metrics, alerts, run history. Secrets, tenancy, audit, TLS. | Gap<br>Arango Links: ad-hoc only, no schedule, no sync state. AonA has schedule, modes, watermarks after load, run audit. |
| 1. Connectors / drivers | Source auth and rate limits. Incremental reads with deletes reported. Type fidelity. Vendor SLA and upgrade cadence for OEM connectors. | Partial<br>Auth and cursors: yes. Deletes not reported. Databricks: local files only. No OEM vendor yet. |

Delivery guarantee: at-least-once + idempotency; cursor advances only after the loader acks

Record contract: schema, key, op, source version, payload

## 9. AonA already solved five of these

**THE STACK**

AonA is Arango's internal sales and marketing hub over Salesforce, HubSpot, Gong, Jira, GA4 and Slack. Its ingest runs three times a day on one Mac.

| Requirement | How AonA does it | Where it goes in the platform |
| --- | --- | --- |
| Cursor after the load | Watermarks commit only after a good load. A failed run re-pulls the gap. | Delivery guarantee. Arango Links sync state. |
| Deletes | Weekly compare and monthly full reload. Deleted records archived to _deleted. Stale edges pruned after upsert. | Driver contract: sync modes delta, compare, full. Loader contract: deletes and edge pruning. |
| Throughput | Upsert in 2,000-row batches. | Loader contract: batched writes. |
| Readers never see a half-loaded sync | Data version marked refreshing; app serves the last published version; one atomic publish at the end. | Loader contract: publish step. Arango Links design for loader delivery. |
| Run history and alarms | import_runs table. Freshness alarms. Read-only user verified after each run. | Arango Links run record, metrics and a verification job. |

Not moving: AonA's bespoke export scripts (they become drivers) and its one-Mac runtime (it becomes Arango Links). Enrichment stays in AonA.

## 10. Consolidate into one connectivity platform

**WHAT NEXT**

**01**  
The platform defines four contracts. Driver, record, loader, job/worker. Each with a spec, a conformance suite and a reference implementation.

**02**  
Every component implements them. Universal connector, Virtual Graph, Arango Links. Conformance decides what is in.

**03**  
Arango Links becomes the only runtime. It absorbs the standalone service and the universal connector Links runtime. Scheduling, sync state and the delivery guarantee live there.

**04**  
Then reorganise by layer. Drivers, platform-links, loaders. One owner holds the contracts.

## 11. Before and after: three projects become one platform

**CONSOLIDATION**

**TODAY: THREE PROJECTS, NO SHARED CONTRACT**

**arango-universal-connector**  
Gmail, Slack, Jira, Delta sources. Standalone poll loop. Python Links runtime. Graph and document sinks.

**virtual-graph-connectors-structured**  
Postgres, MySQL, MongoDB, Trino, ArangoDB drivers. Java Links worker. Results as files.

**AonA ingest (internal)**  
Export scripts to CSV. launchd on one Mac. Watermarks, modes, batched upsert, atomic publish.

**Arango Links (kube-arangodb)**  
Ad-hoc jobs only. No scheduling, no sync state, never writes to ArangoDB.

**Three schedulers, three loaders, three cursor stores**  
Only AonA commits the cursor after the load and handles deletes. No conformance test.

**AFTER: ONE PLATFORM, FOUR CONTRACTS**

**3. Data loaders**  
Graph-mapping loader, document loader, AutoGraph  
Implement the loader contract: idempotent on key, deletes, edge pruning, atomic publish. AonA's load rules become the contract.

**2. Processing / orchestration**  
Arango Links: the only runtime  
Scheduled, long-running and ad-hoc jobs. Sync state and modes. Cursor advances only on loader ack. Run history. AonA's schedule moves here.

**1. Connectors / drivers**  
Drivers: Virtual Graph SQL, Databricks, OEM catalog, AonA sources  
Implement the driver contract: discover, read since, query. Report deletes: full, tombstone or none. Emit the record contract.

**The platform owns the four contracts (driver, record, loader, job/worker), each with a spec, a conformance suite and a reference implementation.**

## 12. Three phases, each with an exit test

**CONSOLIDATION**

**Phase 1**  
The platform defines the spec  
Publish four contracts: driver, record, loader, job/worker. Spec, conformance suite, reference implementation each.  
Reference: Virtual Graph Postgres driver, universal-connector graph sink, Java Links worker. AonA's load rules are input to the loader contract.  
Fix cursor-before-ack in standalone now.  
Python links conform to the worker spec.  
Exit: every component passes conformance.

**Phase 2**  
Arango Links is the only runtime  
Links gains scheduled and long-running jobs, sync state, and the loader side of a job.  
Error records with replay, metrics, alerts, run history.  
Migrate universal-connector ad-hoc operations, then scheduled sources, onto Links.  
Move AonA's schedule and loaders onto Links: first internal customer.  
Retire the standalone service and the Python Links runtime.  
Exit: AonA runs on Arango Links with no Mac. Restart mid-sync: zero rows lost.

**Phase 3**  
Fill the grid  
OEM connectors behind the driver contract. Retire hand-written Gmail, Slack, Jira and AonA clients.  
read(since) on Virtual Graph drivers: one driver, three modes.  
AutoGraph behind the record contract.  
Virtual graph resolver, with the core database team.  
Exit: One Postgres connection used three ways.

**Code is reorganised by layer (drivers, platform-links, loaders) only after phase 2. One platform owner holds the contracts.**

## 13. Risks and what we do not know yet

**CONSOLIDATION**

**LINKS TO LOADERS**  
Arango Links writes files. It does not write to ArangoDB yet.  
Option: when a file lands, trigger a load job.

**VIRTUAL GRAPH HOLDS RESULTS IN MEMORY**  
Fine for queries. Too small for ingest of large tables.  
Needs streaming.

**PUSH SOURCES (SLACK)**  
Slack pushes events. Arango Links jobs start and finish; they cannot listen forever.  
Arango Links receives events, stores them, and loads them on a schedule.

**AONA ENRICHMENT**  
AonA also calls live APIs and a model after loading. That is not ingestion.  
Stays in AonA as a step after the load. Only export, schedule and load move.

**TWO LANGUAGES**  
Virtual Graph is Java. Universal connector is Python. This stays.  
The contracts are the shared part. Same rules in both.

## 14. Implementation Plan

**CONSOLIDATION**

**Phase 1**  
Contracts  
Four specs, conformance suites, reference implementations. Both repos made to pass.

**Phase 2**  
Arango Links sole runtime  
Schedule, sync state, push receiver, loader delivery (design doc first), retire standalone.

**Phase 3**  
Fill the grid  
read(since) on Virtual Graph, Delta CDF, OEM drivers, virtual graph resolver.

**Detailed task list per phase: 56 tasks, each with repo, code reference, size, dependencies and status.**

## 15. Five phases, each closed by a test

**DELIVERY**

| Phase | Deliverables | Acceptance Criteria |
| --- | --- | --- |
| 1. Postgres end to end | Milestone 1: the platform, tested with generated data. Milestone 2: the Postgres driver. | Kill pods mid-sync, restart: the graph matches, nothing lost or doubled. |
| 2. Correct and visible | Milestone 1: deletes. <br>Milestone 2: runs, errors, access control, pipeline API. Milestone 3: other teams ship. | Deletes land. Polling sources run in production on Arango Links. |
| 3. Push sources | Webhooks and sockets through one push connector per pipeline. | A Slack message reaches the graph and survives a crash. |
| 4. Bulk and scale | Parallel partitions as a setting on a normal sync. | 10 million rows load across pods; storage stays under the cap. |
| 5. Kafka and Spark | Kafka and Spark as connectors, not the control plane. | Debezium deletes and Spark batches land through the normal loader. |

Phase 1 proves the platform before any real source. Other teams join once deletes land.

## 16. Phase 1: Postgres end to end

**DELIVERY: PHASE 1**

**Milestone 1**  
The platform, no real source  
Contracts, conformance suites and the worker SDK  
Arango Links: dead-worker reclaim, pipeline CRD, sync state, scheduler, two-leg jobs on the batch API, ack that moves the cursor  
Random data generator that writes record files to StorageV2  
Graph loader: map, write with version guard, ack  
Test harness and crash tests  
Acceptence Criteria: kill a worker and a loader mid-sync, restart, and the graph matches the generated data.

**Milestone 2**  
Postgres  
VG Postgres connector on the driver contract  
Watermark cursor with a primary-key tiebreaker  
First real pipeline: Postgres to graph  
Done when: the same crash test passes with Postgres in place of the generator.

**All Arango Links team work. Contracts start from the current drafts and get fixed as we build.**

## 17. Phase 2: correct and visible, then other teams ship

**DELIVERY: PHASE 2**

**Milestone 1**  
Deletes  
Loader delete and sweep, with edge pruning  
Publish and epoch stamping  
Postgres compare mode  
Loader conformance suite  
Acceptance Criteria: a row deleted in Postgres leaves the graph after the next run.

**Milestone 2**  
Visible and safe  
Run history, error list and replay  
Metrics, retention, freshness alarm  
Access control on pipelines  
Pipeline API with JSON responses  
Acceptence Criteria: each team sees its pipelines, runs and errors through the API.

**Milestone 3**  
Other teams ship  
AonA: Salesforce  
UC: Jira and Gmail, record format, tiebreaker cursors  
VG: paging, delta reads for MySQL, MongoDB, Trino  
Acceptence Criteria: these sources run in production on Arango Links.

## 18. Phases 3 to 5: push, bulk, Kafka and Spark

**DELIVERY: PHASES 3 TO 5**

**Phase 3**  
Push sources  
Webhook URL on the gateway, signature checked there  
One long-running push connector per pipeline  
Each event written to StorageV2 before the reply  
Slack, the rest of AonA, launchd retired  
Done when: a Slack message reaches the graph and survives a crash.

**Phase 4**  
Bulk and scale  
Bulk is a setting on sync; the user sets the partition count  
Parallel copies of the normal loader  
More than one job per pod; backpressure cap  
Done when: 10 million rows load across pods and storage stays under the cap.

**Phase 5**  
Kafka and Spark  
Kafka driver with Debezium deletes  
Spark writes through OpenBatch and CommitBatch  
Databricks Delta driver  
Loader as a Kafka Connect sink  
Done when: Debezium deletes and Spark batches land through the normal loader.

## 19. Other teams start once deletes land

**DELIVERY**

**01**  
Start after phase 2, milestone 1. Build, test and ship to production in one pass. No rework.

**02**  
Polling sources first. AonA Salesforce, UC Jira and Gmail, VG databases. Push sources such as Slack wait for phase 3.

**03**  
Arango Links reviews every connector. Any team can write one. It ships to customers only after conformance and a Links review.
