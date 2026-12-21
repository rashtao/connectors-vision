# Arango connectivity platform: Design

> Draft proposal · [Original design](../../input/Arango%20Connectivity%20Vision/Arango%20connectivity%20platform%20design.docx) · [Standalone contracts](contracts/)
>
> The text below includes the author’s descriptions of current behavior and decisions. Check [the implementation notes](../platform/) for the pinned code. Diagram alt text is editorial.

Two parts.

- Part 1, how it works - set up and run a pipeline.
- Part 2, how it is built - building the platform: contracts, flows, state.

## Part 1: How it works

### What you can do

Four things you can do with any source that has a connector.

| Capability | Description |
| --- | --- |
| Bulk load | Load a whole table or a set of files once, as fast as possible. Partitions load in parallel through the normal loader (or optionally arangoimport or Spark) and retain per-partition acks so crashes only redo un-acked partitions. One publish at the end. Same mapping and keys as a sync, so a sync can take over the table afterwards. |
| Sync | Keep a graph current with a source. Rows from Salesforce, files from Google Drive and tables from Snowflake become vertices and edges in ArangoDB and stay up to date. |
| Ask | Get a slice of a source on demand. An agent asks for one Slack thread or a sample of a table. Nothing is copied. |
| Query as a graph | Run a traversal over tables that stay in Postgres. The query runs at the source. The data does not move. |

### The pieces

![Figure 1. Source → connector → Arango Links → loader → ArangoDB. The pipeline specifies scope, frequency, loader and database.](figures/01.png)

| Component | Description |
| --- | --- |
| Connector | Talks to one kind of source. Logs in, lists what is there, reads what changed, runs a query. |
| Arango Links | The engine. Runs connectors and loaders on a schedule. Remember where each sync stopped. Retries. Records every run. Runs in your Kubernetes cluster next to ArangoDB. |
| Loader | Writes what the connector reads. Uses a mapping you define: which column is the key, which columns become edges. |
| Pipeline | What you configure. One source, one schedule, one loader, one target database. |

Connectors come from vendors where possible. Arango Links and the loaders are ours.

### Setting up a pipeline

A pipeline is one YAML file. It says what to read, how often, and where to write.

```yaml
kind: ArangoPlatformPipeline
metadata: {name: crm-accounts}
spec:
  source:
    link: salesforce                 # which connector
    scope: [Account, Contact, Opportunity]   # which objects or tables
    credentials: sf-integration      # a secret you created
  schedule:
    delta:   "0 */4 * * *"           # pick up changes every 4 hours
    compare: "0 2 * * 0"             # weekly: catch deletes the source did not report
    full:    "0 2 1 * *"             # monthly: reload everything
  loader:
    link: graph-loader               # which loader
    target: {deployment: prod, database: crm}
    mapping:
      contract: mapping/1.0
      nodes:
        Account: {collection: accounts, key: [Id]}
        Contact: {collection: contacts, key: [Id]}
      edges:
        AccountContact: {collection: account_contacts, from: Account, to: Contact, from_key: [AccountId], to_key: [Id]}
```

| Field | Description |
| --- | --- |
| source.link | the connector. One per source type. The platform team installs them. |
| scope | the tables, objects or folders to read. Each one syncs on its own. |
| credentials | A k8s secret with the source login |
| schedule | three cadences. delta is the normal run. compare and full exist because some sources cannot report deletes. |
| loader and mapping | how rows become a graph. The mapping format is the one the AMP Data Loader designer produces. |

Google Drive and Snowflake look the same. For Drive, scope is a folder and the loader is AutoGraph. For Snowflake, scope is a table.

Apply the file with kubectl. Before the run, the platform checks if it can log in to the source, if it can reach the database, and if the mapping fits the data.

### What happens when a sync runs

![Figure 2. Each table can run separately. After a scheduled read, repeat graph write and checkpoint per batch, then publish.](figures/02.png)

| Step | Description |
| --- | --- |
| 1 | The schedule fires. Arango Links creates one job per table, starting from where the last sync stopped. |
| 2 | A connector picks up the job and reads everything that changed since that spot. It writes the rows out in batches. |
| 3 | A loader picks up the batches and writes them into ArangoDB with your mapping. Every row has a fixed key, so it is idempotent. |
| 4 | After the database confirms a batch, Arango Links saves the new spot. |
| 5 | After the last batch, the loader publishes. Readers now see the whole sync at once. |

Note:

- The connector and loader never talk to each other. Both talk to Arango Links.
- Arango Links is the only thing that remembers anything between runs.
- Change a pipeline mid-run and the running sync keeps the old settings. The next run uses the new ones.
- A failed sync never publishes. Readers keep seeing the last good sync until a good run completes.

### What you can rely on

Four guarantees. Every connector and loader is tested against them before it ships.

- Nothing is lost. After a crash, the next run starts from the last confirmed spot and reads the gap again.
- Nothing is doubled. Every row has a key built from the source. Writes are idempotent.
- Deletes reach the graph. If the source reports deletes, they apply right away. If not, the weekly compare run finds the missing rows and removes them and their edges.
- No half syncs. Each sync stamps its documents with a sync number. Readers see the last complete sync until the new one publishes.
- Not promised: that a sync is fast, or that two sources agree. The graph matches the source as of the last published sync. Nothing more.

### When things go wrong

| What happened | What you see | Next run |
| --- | --- | --- |
| Source down or login fails | Run fails before reading. Reason on the pipeline status | Try again at the next schedule. |
| Connector crashes mid-read | Running fails. Confirmed batches stay | Reads again from the last confirmed spot |
| Loader crashes mid-write | Running fails. Part of a batch may be in the graph | Rewrite the batch without duplicates. |
| ArangoDB down | Nothing written. Spot unchanged | Starts again from the same spot |
| A row cannot be mapped | Row goes to the error list with the reason. The rest of the batch loads | Nothing. Fix the mapping or the data, then replay the error list |
| Pipeline edited mid-run | Running sync keeps the old settings | Uses the new settings |
| Source lost its change history | Run falls back to a full reload | Normal |

### Sources that push

Slack and Kafka push events. A long-running push connector per pipeline handles both webhooks (via gateway ingress) and sockets (e.g., Slack Socket Mode), writes events durably to StorageV2 before returning 200, and closes batches every N events or T seconds for the loader to read directly (no separate drain job or separate socket listener job).

- The long-running push connector hosts the webhook handler or socket listener, writes each event to StorageV2 before replying, and closes batches every N events or T seconds.
- Events are written as record files directly into StorageV2, so the loader reads closed batches without needing a separate drain job.
- A scheduled run drains the store the same way a sync reads a table. The position in the store is the spot.
- All four guarantees still hold.

Some sources push only over a socket with no public URL. For those, a small listener holds the socket open and writes to the same store.

### Watching it

Things that need watching are stored in ArangoDB. Any tool that reads the database can show them: the web UI, a dashboard, an AQL query, an alert.

| Component | Description |
| --- | --- |
| Pipeline health | Last sync time, published sync number, whether the source login and database connection work, rows moved in the last run. |
| Run history | One record per run: table, mode, start and end time, rows read and written, deletes, failures, result. Filter by pipeline for trends, by result for failures. |
| Error list | Every row the loader could not write, with the reason and the row. Fix the cause, then replay. Replayed rows go through the normal loader. |
| Freshness alarm | Fires when a pipeline has not been published in its expected window. Page on this one. Look at the rest afterwards. |

## Concepts

| Term | Meaning | Example |
| --- | --- | --- |
| Cursor | Bookmark for how far a sync got in one table. The next run reads everything after it. Part 1 calls it "the spot". | lsn:16/B3A0F120 for a Postgres table |
| Change data capture (CDC) | Reading the database's change log instead of its tables. The log has every insert, update and delete, in order. Nothing is missed, deletes included. | Postgres replication slot, Delta change data feed |
| LSN | Log sequence number. A position in the Postgres change log. It only grows, so it makes a good cursor. | 16/B374D9A0 |
| Watermark | A cursor built from a timestamp column, for sources with no change log. Cheap. Cannot see deletes. | updated_at > '2026-12-11 08:00' |
| Tiebreaker | A second column added to a watermark. Stops rows with the same timestamp being skipped or read twice when a batch ends among them. | (updated_at, id) |
| Key | Stable identity of a record, built from the source row. Never generated. The same row always gets the same key. | Postgres primary key 42 becomes _key: "42" |
| Source version | Says which version of a row this is, so the loader can tell newer from older. | The LSN of the change, a Salesforce SystemModstamp |
| Upsert | Insert if the key is new, overwrite if it exists. The loader does not need to know which. | Writing order 42 twice leaves one document |
| Idempotent | Doing it twice gives the same result as doing it once. Every loader write must be idempotent, so a replay after a crash is safe. | Upsert is idempotent. "Add 1 to a counter" is not |
| Hard delete, tombstone | Hard delete removes the row. Only the CDC sees it. A tombstone keeps the row with a deleted flag, so a normal read sees it. | Postgres DELETE vs Salesforce IsDeleted = true |
| Sweep | Delete by absence. Given every key still in the source, remove everything else in the graph for that table. How deletes reach the graph when the source cannot report them. | Keys 1, 2, 4, 5 present: document 3 is removed |
| Partition, batch | A partition is one file the driver writes. A batch is what the loader writes in one call. Rows in a partition stay in order. | data.0000.jsonl, 2,000 rows |
| Ack | The loader confirming a batch is in the database. The cursor moves only on an ack. | AckBatch(job, partition 0, last_version) |
| At-least-once, exactly-once effect | A record may arrive more than once after a crash. Writes are idempotent, so the graph ends up as if it arrived once. | A replayed batch rewrites the same documents |
| Epoch, publish | Epoch is a sync number stamped on every document a sync writes. Publish marks the sync complete in one step. Readers who filter by it never see half a sync. | Sync 419 published, sync 420 still running |
| Job, leg, worker | A job is one unit of work for one table. A sync job has two legs: driver and loader. A worker is a pod that picks up legs from its link's queue. | Job 7f3a: driver leg on salesforce, loader leg on graph-loader |
| StorageV2 | Arango Links' object store. Holds driver output files and pushes events. Not the customer graph. | links/salesforce/7f3a/ |

### Sample Run

Pipeline crm-postgres syncs Postgres table public.orders into the orders collection. Delta every 4 hours, with a replication slot. Follow order 42.

- Insert. Monday 07:30, order 42 is placed with status new. Postgres logs it at LSN A. At the 08:00 tick the gateway creates a sync job with the last cursor. The driver reads the log after that cursor and emits {key: "42", op: upsert, source_version: A, payload: {status: new}}. The loader upserts document 42 and acks with last_version: A. The gateway moves the cursor to A. The loader publishes epoch 418. Order 42 is visible.
- Update. 10:15, the order is paid: LSN B. The 12:00 run emits an upsert with version B. B is newer than A, so the loader overwrites the document. Cursor moves to B. Epoch 419 is published.
- Crash. 14:00, the order ships: LSN C. In the 16:00 run the loader writes half its batch, order 42 included, then its pod dies before it acks. The job fails. The cursor stays at B because nothing was ack’ed. Epoch 420 is never published. At 20:00 the next run reads again from B, gets changed C a second time, and upserts it again. Same key, same version, same document. Nothing doubled, nothing lost. Cursor moves to C. Epoch 421 is published.
- Delete. Tuesday, the order is cancelled and its row deleted: LSN D. The log has the delete, so the next run emits {key: "42", op: delete, source_version: D}. The loader deletes document 42 and the edge from its customer. Cursor moves to D.
- Without a replication slot. With an updated_at watermark instead, step 4 is invisible. A deleted row has no updated_at to read. Document 42 stays until the weekly compare run lists every key in the table, finds 42 missing, and sweeps it.

| After step | Cursor | Order 42 in the graph | Published epoch |
| --- | --- | --- | --- |
| 1 Insert | A | new | 418 |
| 2 Update | B | paid | 419 |
| 3 Crash, before retry | B | shipped, written but not ack’ed | 419 |
| 3 Retry | C | shipped | 421 |
| 4 Delete | D | gone | 422 |

What makes step 3 safe: the cursor moves only after the loader acks.

Today's universal connector moves it when the driver finishes reading. A loader crash then leaves the cursor past rows that never reached the graph. Those rows are lost.

## Part 2: How it is built

Part 1 and Part 2 use different names for the same things:

| Part 1 Plain english | Part 2 technical Terms |
| --- | --- |
| connector | driver |
| the engine, Arango Links | gateway (with the operator) |
| the spot | cursor, in _links_sync_state |
| confirmed in the database | acked (AckBatch) |
| sync number | epoch |
| run history | run records, _links_runs |
| error list | error records, _links_errors |
| event store | push buffer |

### Components and where they run

Three rules:

- Every driver and loader runs as an Arango Links worker pod.
- Only the gateway schedules, holds state, or talks to StorageV2.
- Only loaders write customer data to ArangoDB.

Repos: arango-universal-connector (UC), virtual-graph-connectors-structured (VG), kube-arangodb (Arango Links).

![Figure 3. Proposed Kubernetes topology with drivers, gateway, loaders, StorageV2 and ArangoDB. The dashed transfer to the loader is labelled open in this drawing.](figures/03.png)

| Component | Runs as | Holds | Talks to |
| --- | --- | --- | --- |
| Arango Links gateway | kube-arangodb operator and gRPC server | Job queue, schedules, sync state, event buffer offsets | Workers (LinkV1Internal), clients (LinkV1External), StorageV2, ArangoDB |
| Driver worker | One pod per ArangoPlatformLink. VG in Java, UC in Python | Nothing between jobs | Source (native protocol), gateway (claim, status, BatchUploadFiles) |
| Loader worker | One pod per loader link | Nothing between jobs | Gateway (claim, status, ack), ArangoDB (/_api/import) |
| StorageV2 | S3-compatible object store | Result files, push event buffer | Gateway only |
| ArangoDB | The customer's deployment | Customer graph. _links_sync_state, _links_runs, _links_errors | Loaders (data), gateway (state) |

- Drivers and loaders are separate processes so that driver crashes or language-specific dependencies (e.g. Python vs Java) do not impact database loading stability.
- Loader workers do not exist as standalone deployments today; loading logic is being factored out into dedicated worker pods.
- Protocol version pinning (e.g., operator 1.4.5) ensures that gateway and worker contract definitions remain strictly synchronized across cluster upgrades.

### Contracts

Four contracts: driver, record, loader, job and worker.

- The platform owns each one: a spec, a conformance suite, a reference implementation.
- Versioned with semver. Always backward compatible: no breaking changes. Fields can be added or deprecated, never removed or changed in meaning. The Arango Links team owns and approves every change.
- A component that fails conformance does not ship.

#### Driver

```text
capabilities() -> {
  deletes: full | tombstone | none,     # can the driver see deletes at all
  modes:   [delta, compare, full],      # which sync modes it supports
  query:   bool,
  cursor:  version | timestamp | offset | opaque
}
check(source)                            -> Check {ok, auth, reach, latency_ms, source_version, detail}
discover(source)                         -> Structure            # tables, columns, types, keys
read(source, scope, since: Cursor, mode) -> stream<Record>, Cursor
query(source, native: string, limit)     -> stream<Record>       # ad-hoc and virtual graph
close()

Record = {key, op: upsert | delete, source_version, payload}      # full definition under Record
```

- check connects, logs in, and does the cheapest read the source allows. No data. Under 10 s or it fails. Runs at link registration, before every job, and on demand. If it fails, the job fails before read.
- read returns records in source_version order within a partition. The cursor it returns is the last version fully emitted.
- The cursor belongs to the driver. The gateway stores it and hands it back. It never parses it. The cursor must hold everything the source needs to resume with no gap, including a tiebreaker when the ordering column is not unique. Examples: Postgres with a slot, the LSN. Postgres without a slot, (updated_at, primary key). Salesforce, (SystemModstamp, Id). Kafka, an offset per partition. Google Drive, the changes page token. Conformance test: resume from any acked cursor while the source keeps changing, then diff against a clean run.
- Errors. SourceUnavailable: retry. CursorExpired: fall back to full. AuthFailed: stop and alert.

A driver reports a delete as a record with op: delete. capabilities.deletes says whether it can see deletes at all.

| deletes | Source example | Driver emits | Scheduler runs | Loader does |
| --- | --- | --- | --- | --- |
| full | Postgres replication slot, Delta CDF | op: delete with key and version | delta only | delete(keys) |
| tombstone | SaaS objects with is_deleted | op: upsert with the flag | delta only | Mapping treats the flag as a delete |
| none | updated_at watermark, most REST APIs, CSV | Nothing | delta plus compare on a cadence | sweep(present_keys) |

| Mode | Reads | Writes | When |
| --- | --- | --- | --- |
| delta | Changes since the cursor | Upserts and deletes | Every tick |
| compare | Keys and versions of every row | sweep, plus upserts for rows whose version moved | Weekly, or whenever deletes: none |
| full | Everything | Upserts everything, sweep the rest | Monthly, on CursorExpired, on first run, after a mapping change |

- delta and full are standard. Airbyte calls them incremental and full refresh. Fivetran calls them incremental and re-sync.
- compare is not a named mode in other tools. They catch deletes with CDC or a full refresh. We have it to find deletes on large tables whose source cannot report them. It reads only keys and versions, so it costs a fraction of a full reload.
- A driver must support, compare or full. Conformance requires one.
- full on a large table can hand partition files to arangoimport instead of streaming.
- Today. VG Connector has verifySource, checkConnectivity, getStructure, getSamples, query, close. These maps check, discover, query. No read, no capabilities. UC adapters have read (as poll_once) and cursors. No shared interface, no check.

#### Record

One result is metadata.json plus one or more data.NNNN.jsonl files. VG already writes this shape.

```text
metadata.json: {contract: "record/1.0", schema: "<JSON Schema>", version: {kind: "timestamp"}, source: {link, scope}, cursor: {from, to}, mode, partitions: [{id, file, rows}], batch: {id: 0, count: 1}}
data.jsonl:    {"key": "42", "op": "upsert", "source_version": 1734500000000000, "payload": {...}}
               {"key": "43", "op": "delete", "source_version": 1734500000000100}
               {"key": "44", "op": "present", "source_version": 1734500000000200}
```

- key comes from the source's own identity. Never generated. Loaders build _key from it.
- source_version is a microsecond integer (int64 or fixed-width sortable string) that the loader compares: LSN, Delta commit, event offset, etag. Order is strictly increasing within a driver.
- op is upsert or delete. No insert vs update.
- op is upsert, delete, or present. present is for compare mode: a key and version, no payload. The loader passes these keys to sweep.
- Today. VG writes the schema only. UC uses an Envelope object. Neither has key, op or source_version.

#### Loader

```text
check(target, mapping)                    -> Check {ok, auth, reach, latency_ms, collections, mapping_valid, detail}
open(target, mapping)                     -> Session
write(session, batch: [Record])           -> Ack {written, failed: [key, reason], last_version}
delete(session, keys: [Key])              -> Ack
sweep(session, present_keys: stream<Key>) -> Ack      # compare and full modes
publish(session, epoch)                   -> Ack      # readers see this sync as a unit
close(session)
```

| Method | What it does |
| --- | --- |
| check(target, mapping) | Checks authentication, reachability, collections, mapping validity, and latency to the target database. |
| open(target, mapping) | Opens a new write session targeting the specified database and mapping configuration. |
| write(session, batch) | Writes a batch of records using the bulk endpoint, returning an acknowledgment with written count, failed keys, and the last version. |
| delete(session, keys) | Deletes the specified records by their keys from the target database. |
| sweep(session, present_keys) | Deletes records by absence, comparing the stream of present keys against the graph for compare and full modes. |
| publish(session, epoch) | Marks the sync complete for the given epoch so readers can view the sync output as a single unit. |
| close(session) | Closes the active loader session. |

Writes use the bulk endpoint. write calls POST /_api/import?type=documents&onDuplicate=update. Its per-document error report is the batch ack. Batch size of 2,000 (AonA) or 4,096 (arangoimport) both work.

- Idempotent. The same batch twice leaves the same documents. Upsert on _key. Overwrite only when the incoming source_version is greater or equal.
- No dangling edges. When a record is rewritten with different references, the old edges are removed. Dangling edges fail conformance.
- Schema changes. New unmapped column: ignored. Missing optional column: null. Missing required column: the batch fails with a typed error.
- Publish. Every document a sync writes carries _sync_epoch = N. publish sets epoch = N in sync state in one write. Readers that want consistency filter _sync_epoch <= published. A failed sync never publishes. The next good sync overwrites its documents. No staging swap: edges across collections and manual overrides make a swap unsafe. No transaction: a sync is too big and too long.
- Today. UC sinks take list[Envelope] and insert one document at a time. No delete, sweep or publish. AonA has batched upsert, a _deleted archive, edge pruning and an atomic version.

#### Data types

| Source type | In the record | Schema in metadata.json | Loader writes |
| --- | --- | --- | --- |
| String | String | {"type": "string"} | String |
| Integer | Integer / Number | {"type": "integer"} | Number |
| Float / Double | Number | {"type": "number"} | Number |
| Decimal / Numeric | String (lossless) | {"type": "string", "contentEncoding": "decimal"} | String (lossless) |
| Boolean | Boolean | {"type": "boolean"} | Boolean |
| Timestamp with TZ | ISO 8601 string | {"type": "string", "format": "date-time"} | ISO 8601 string |
| Date | ISO 8601 date string | {"type": "string", "format": "date"} | Date string |
| Bytes / Binary | Base64 string | {"type": "string", "contentEncoding": "base64"} | Base64 string |
| JSON / Object | Object | {"type": "object"} | Object |
| Array / List | Array | {"type": "array"} | Array |

- Lossless decimals: Decimals are stored as strings to prevent precision loss across drivers and loaders.
- Timezones: Timestamps strictly preserve original timezone offsets in ISO 8601 format.
- Invalid numbers: Floating point NaN, infinity, and unknown types immediately fail the affected row.
- Canonical keys: Keys are normalized with an `h-` SHA-256 hash prefix when long composite keys are generated.

VG and UC updates: Both VG and UC drivers must update serialization formats to strictly enforce these mapping conventions.

#### Job and worker

| RPC | Service | Caller | Today | Target |
| --- | --- | --- | --- | --- |
| RegisterWorker(LinkInfo) | Internal | Worker on start | Yes | Registers worker capabilities and contract version |
| PickUpJob() | Internal | Worker loop | Yes | Unchanged |
| GetJob(id) | Internal, External | Worker, client | Yes | Unchanged |
| UpdateJobStatusWithProgress(id, progress) | Internal | Worker | Yes | Reports progress and heartbeat |
| OpenBatch(job, partition) | Internal | Driver | No | Gets upload URL and token for StorageV2 |
| CommitBatch(job, partition, rows) | Internal | Driver | No | Registers partition file and triggers load leg |
| SubmitPlan(job, partitions) | Internal | Driver | No | Submits partition plan for bulk jobs |
| ListBatches(job) | Internal | Loader | No | Lists committed partitions for loading |
| AckBatch(job, batch, ack) | Internal | Loader | No | Acks partition write and advances sync state (note: sync state has no direct RPC) |

- Job states. TODO -> PENDING -> FINISHED | FAILED | CANCELLED. Job.input is opaque bytes. The contract fixes its JSON per job type: sync, drain, bulk, query, listener.
- Worker rules. Register with backoff. Claim one job. Heartbeat through UpdateJobStatus. Check for cancellation between batches. VG WorkerLifecycle and ClaimProcessor are the reference. UC gets the same through a Python SDK.

![Figure 4. Workers poll per-link queues. The Salesforce and graph-loader legs share a pipeline job ID. The first partition triggers the load leg.](figures/04.png)

- Workers pull, nobody pushes. Each worker pod calls PickUpJob() on its sidecar in a loop. VG polls every 100 ms and backs off when the sidecar is down. The call moves one pending job to scheduled, atomically.
- One queue per link. Two replicas polling at once get different jobs, or nothing. Never the same job.
- Two legs per sync job. The driver leg goes on the source link's queue. The load leg goes on the loader link's queue once the first partition exists. Both carry the same job id.
- Idle polling. If it ever costs too much, switch PickUpJob to long-poll. The model stays the same.

#### Pipeline

Two objects. ArangoPlatformLink exists and says how to run a worker.

ArangoPlatformPipeline is new and says what to sync. Part 1 has the YAML.

| Object | What it is | Who writes it | How many |
| --- | --- | --- | --- |
| ArangoPlatformLink | Worker deployment: image, deployment, route, credentials secret | Platform team, once per driver or loader | One per connector type |
| ArangoPlatformPipeline | One flow: source.link, scope, credentials, deletes override, schedule per mode, loader.link, target, mapping, options, ingress for push sources | The data owner | One per flow. Many per link |

- The binding is two names. source.link and loader.link each name a link. Each link has a queue and worker pods. Pipelines are never registered with workers.
- Mapping. Same format as the AMP Data Loader designer: one node type per table with a primary key, one edge type per pair of origin and destination columns. The designer is the mapping UI.
- Validation. On create or change the gateway checks: both links exist, driver check passes, loader check passes, mapping fits discover.
- Workers never read the pipeline. At each tick the gateway turns it into one Job.input per leg (Appendix A.2). A running job keeps the input it started with.

What the gateway does on each event:

| Event | From | Gateway does |
| --- | --- | --- |
| Schedule tick | Operator | One job per scope on the source link's queue: {type: sync, pipeline, scope, mode, cursor}. Starts a run record |
| PickUpJob | Driver or loader pod | TODO to PENDING. Records the handler. Starts the heartbeat timer |
| UpdateJobStatus(progress) | Driver | Refreshes the heartbeat. Stores progress. Does not move the cursor |
| BatchUploadFiles | Driver | Streams to StorageV2. Validates metadata.json. Records the partition. On the first partition, creates the load leg |
| Driver leg FINISHED | Driver | Stores cursor.to as the expected end. Tells the load leg there are no more partitions after N |
| AckBatch(partition, last_version) | Loader | Writes _links_sync_state.cursor = last_version. The only place the cursor moves |
| Final AckBatch after publish(epoch) | Loader | Sets epoch. Writes the run record. Job FINISHED. Deletes result files unless keep_results |
| Either leg FAILED | Any | Job FAILED. Loader finishes and acks partitions already landed. Cursor stays at the last ack. The next tick retries |
| Missed heartbeats | Timer | Leg FAILED with lost_handler. A late report from that pod is rejected |
| CancelJob | Client | Both legs CANCELLED. Acked partitions stay |

The gateway never moves the cursor based on anything the driver reports. It never reads data.jsonl beyond validation.

Open question 4: one pipeline with a list of scopes, or one pipeline per table. The mapping is inline, under the loader section.

### Flows

Four job types. All run on the same worker lifecycle. They differ in what they read, whether a loader runs, and whether a cursor moves.

| Job type | Created by | Driver does | Loader does | Cursor | Publish |
| --- | --- | --- | --- | --- | --- |
| sync | Schedule tick, one per scope | read(since cursor, mode) into partitions | Writes batches, acks each | Moves per acked batch | Once at the end |
| push | Pipeline start. Runs until stopped | Long-running push connector receives webhooks or holds socket open, writes events durably to StorageV2, and closes batches every N events or T seconds. | Same as sync | The buffer offset | Once at the end |
| bulk | On demand, or first run of a pipeline | read(mode: full) via SubmitPlan; driver submits partition plan, loader instances process partitions in parallel with per-partition acks. | Parallel copies of the normal loader. Optional: hands each file to arangoimport or Spark. Acks per partition | Written once at the end | Once at the end |
| query | A client, through CreateJob | query(native, limit). Uploads data.jsonl and metadata.json | None. The client reads the files | None | None |

- Sync and drain are the same once records exist.
- Bulk gives up the per-batch guarantee for speed. A crash restarts the bulk job.
- Query is the existing ad-hoc path. Virtual graph uses it.

#### Scheduled Sync

![Figure 5. Scheduled sync. The driver reports progress. Only AckBatch after the upsert triggers SetSyncState. The loader publishes the epoch at the end.](figures/05.png)

- How records reach the loader (step 7). Files in StorageV2 that the load leg reads. This is what VG and AonA do today. A direct stream through the gateway can be added later, if needed. Loaders do not care which one fed them.

#### Push

![Figure 6. Slack push. Verify and deduplicate, buffer before returning HTTP 200 within three seconds, then drain by offset. A socket listener uses the same buffer.](figures/06.png)

- Ingress. One HTTP endpoint per pipeline. Verifies the source signature. Drops duplicate event ids. Appends to the buffer. Returns 200. No parsing.
- Buffer. Append-only per pipeline, addressed by offset. Files in StorageV2, written by the push connector, read by the same loader.
- Batches. No separate job. The loader reads each closed batch from the last acked offset. The driver's parse_event turns events into records. Then it runs the sync path.
- Push connector. One long-running push connector per pipeline. It hosts the webhook handler, reached only through the gateway ingress with auth at the gateway, or holds the socket for sources such as Slack Socket Mode. It writes each event to the buffer before replying and heartbeats. The gateway restarts it if it dies.

#### Bulk Load

![Figure 7. Bulk load. The drawing shows parallel StorageV2 partitions, arangoimport, a full restart on failure and one final publish and cursor update.](figures/07.png)

- Bulk. The driver reads mode: full on a plan. The gateway runs the driver’s plan step, saves the snapshot point, and makes one job per partition, with the count set on the pipeline. Parallel copies of the normal loader take them. The optional fast path hands each file to arangoimport or Spark. Acks per partition. One run at a time per pipeline. One publish, and the cursor set to the snapshot point, at the end.

#### Query

![Figure 8. Ad hoc query. Client or agent submits a job, the driver queries the source and the client reads StorageV2 files. No loader, cursor or publish.](figures/08.png)

ad-hoc query · no loader, no cursor

- Query. The existing ad-hoc path. The driver runs the native query and uploads result files. The client reads them. Virtual graph uses this for each traversal step.

### State

The gateway owns all platform state. Workers hold nothing between jobs. Loaders write customer data only. Schemas are in Appendix A.1.

| Store | Where | Written by | Read by |
| --- | --- | --- | --- |
| Job queue | Gateway | Operator, clients, workers through status | Workers |
| Sync state | _links_sync_state in the target ArangoDB. One document per pipeline per scope, keyed pipeline:scope | Gateway, on loader ack only | Gateway. Handed to the driver at claim |
| Run records | _links_runs. One per job. Modelled on AonA import_runs | Gateway, at job end | Operators, verification job |
| Error records | _links_errors. One per failed row. Replayable | Gateway, from loader acks | Replay job, operators |
| Result files | StorageV2 links/{link}/{job}/ | Driver, through BatchUploadFiles | Loader, clients |
| Push buffer | StorageV2 record files written directly by the long-running push connector. | Ingress | Drain job |
| Customer graph | Target ArangoDB | Loaders only | Everyone |

- The cursor in sync state is the source's own position marker, not a row number. Postgres: the replication-slot LSN, or an updated_at watermark with a tiebreaker. Delta: the commit version. Salesforce: SystemModstamp. Slack: the event offset. It moves per acked batch, so a crash mid-table resumes from the last confirmed batch, not the start.
- Why ArangoDB, not the operator. Sync state must survive operator restarts, be readable by the verification job, and sit next to the data it describes. The gateway is still the only writer.
- Today. UC keeps cursors in connector_state, written by the connector. VG keeps nothing. AonA keeps watermarks in a git checkout. The platform store replaces all three.
- Retention. Result files are deleted after the load is acked and the run record is written, unless the pipeline sets keep_results. Error records stay until replayed, or 30 days.

### Delivery guarantee

At-least-once delivery, exactly-once effect. Four rules. Each one is a conformance test.

- The cursor moves only on a loader ack. The gateway writes _links_sync_state from AckBatch.last_version. Never from the driver's report.
- Every record has a fixed key and a comparable version. The loader upserts on _key. It overwrites only when the incoming version is greater or equal.
- A batch acks as a unit. A row that cannot be written goes to _links_errors. The batch still acks, with failed > 0, and the cursor still moves. Replays go through the same loader.
- Loaders are idempotent. No counters, no append-to-list, no insert triggers. The suite replays every batch twice and diffs the collections.
- Rows out of order within a partition are a driver bug. The record validator checks that source_version only grows within a partition.
- A delete followed by a replayed older upsert cannot bring a row back. Rule 2: the delete carries the higher version.
- Push sources: the buffer offset is the cursor and the ingress drops duplicates. The four rules apply from the drain job on.
- Today. UC pipeline._handle swallows loader exceptions and the adapter saves the cursor anyway. That one line is why a brief outage loses rows. AonA already follows rule 1.

### Existing Loaders

Arango already ships five ways to get data in. None connects to a source or runs on a schedule. All are loaders, and all stay.

| Product | Today | How it fits |
| --- | --- | --- |
| /_api/import | Server bulk import. JSON lines. onDuplicate insert, update, replace or ignore. Per-document errors | The primitive under write(batch) |
| arangoimport | CLI over /_api/import. JSON, JSONL, CSV, TSV. Multi-threaded, with pacing | The shortcut for full and bulk. No cursor, deletes or mapping |
| AMP Data Loader | CSV upload plus a no-code node and edge designer. Cloud only. One-shot | Its mapping format is loader.mapping. Its designer is the mapping UI |
| Importer service (graphragimporter) | Documents to knowledge graph. POST /v1/import, /v1/import-multiple. Async jobs. _key from a content fingerprint. AutoGraph's incremental updates run on it | Has fixed keys, async batches, idempotent writes. Missing delete, sweep, publish and a per-batch ack. Closest to the loader contract |
| Spark Datasource | Batch read and write of DataFrames | Hand-off for very large first loads. Not a pipeline component |
| oasisctl import | Copies collections and databases between deployments | Arango to Arango only |

Each keeps working the way customers use it today. Arango Links builds on top. Nobody is forced to migrate.

### Decisions

| Topic | Decision |
| --- | --- |
| Loader delivery | Files in StorageV2 first. Direct streams later, if needed. |
| Partly failed batch | Per-pipeline setting onRowError. record writes good rows, sends bad rows to the error list, acks, and moves the cursor. fail fails the batch and keeps the cursor. Default: record. |
| Sync epoch | The loader stamps _sync_epoch on every node and edge it writes. The gateway publishes the epoch when the run completes. No filtered reader view in v1. |
| Ownership | The Arango Links team owns the specs, the conformance suites, the gateway and the loader. Any team can write a connector. To ship to customers, it must pass conformance and be reviewed by the Arango Links team. Shipped connectors move to Arango Links ownership over time. |
| Contract changes | The Arango Links team approves every change. Always backward compatible. Deprecate, never break. |
| Limits | Per pipeline: batch size (default 2,000 rows), partition size (default 2,000 rows). At the gateway: heartbeat timeout (default 2 min), job timeout (default 6 h). |
| Auth and tenancy | Source credentials in Kubernetes secrets, referenced by name from the pipeline. One tenant per deployment in v1. |
| Push buffer | Files in StorageV2, written by the push connector before it replies. The same loader reads closed batches. |
| Push connector | One long-running push connector per pipeline hosts the webhook handler or socket listener, writes each event to StorageV2 before replying, and closes a batch at N events or T seconds (per-pipeline). Webhooks come through the gateway ingress, with auth at the gateway. The gateway restarts it if it dies. No separate drain job. |
| VG streaming | No streaming protocol. VG drivers read in pages and write each page as a file to StorageV2. The query path is unchanged. |
| Jobs per pod | Worker setting, default 1. Raise it for light drivers. |
| AutoGraph | Stays a separate product, out of scope. The Importer service becomes the unstructured loader once it has delete, sweep, publish and ack. |
| Bulk | A setting on sync, not a job type. The pipeline sets the partition count. The driver splits by key range; the gateway makes one job per partition. Parallel copies of the normal loader, each acked. The cursor is set to the snapshot point once, at the end. |
| Writing to StorageV2 | One batch API for every writer: OpenBatch returns a write location and short-lived credentials, the writer puts files there directly, CommitBatch registers them and starts the load. The gateway never carries data. |
| Mapping | Loader configuration, inline in the pipeline under the loader section. The driver emits flat records and knows nothing about the graph. |
| Data types | Lossless by default. Decimals stored as strings. Timestamps in ISO 8601 with the source offset. NaN and unknown types fail the row. See Data types. |

- arangoimport stays the CLI people script against. Inside Links, bulk jobs hand files to it, and every loader writes through /_api/import.
- AMP Data Loader stays the cloud upload-and-map UI. Its mapping format becomes loader.mapping, so its designer edits pipeline mappings. Later, its imports can run as bulk jobs on Links.
- Importer service gets exposed through Links. It becomes the unstructured loader once it has delete, sweep, publish and a per-batch ack. Its own API stays for existing callers.
- Spark Datasource stays a Spark tool. Links can hand very large first loads to it. It is not a Links product.

The product customers buy is pipelines on Arango Links. These tools are how Links writes.

### Kafka and Spark: connectors, not the control plane

Kafka and Spark are best used as connectors.

Runs need a control plane that schedules them, knows when a full read is done, then sweeps and publishes. That is Arango Links.

![Figure 9. Arango Links handles scheduling, cursors, sweep, publish, errors and agent queries. Kafka and Spark participate as drivers or loaders.](figures/09.png)

Use them when:

- Changes in seconds across many databases: Debezium into Kafka, then the Kafka driver.
- Heavy transforms or joins: a Spark job with the record writer.
- Very large one-time loads: the Spark bulk loader.
- Anything else: a native driver.

![Figure 10. Kafka offsets, Spark batch IDs and Delta changes feed the gateway. The drawing shows the graph loader, Spark Datasource and arangoimport as write paths.](figures/10.png)

| Piece | How it works | What we get |
| --- | --- | --- |
| Kafka driver | Reads a topic from the stored offset to the end, then the job ends. Debezium events map to upsert and delete. | Change capture with real deletes. Any source with a Kafka connector. |
| Webhooks through Kafka | Webhook events go to a topic instead of Arango. Drain jobs read it with the Kafka driver. | Push sources for teams that run Kafka |
| Spark record writer | A foreachBatch sink writes record files and starts a load job. Batch ID is the cursor. | Spark transforms get mapping, sweep and publish |
| Delta driver | Read the Delta change feed with SQL or Spark. | Databricks at scale, with deletes |
| Spark bulk loader | Loads partition files with the ArangoDB Spark Datasource. | Large tables loaded in parallel |
| Kafka sink | Our loader is packaged as a Kafka Connect sink. Upserts and deletes only, no sweep or publish. | Graph mapping without Links in the path |

Note: Kafka topics never end and Spark jobs only know their own batches. Arango Links provides the control plane wrapper for complete lifecycle management.

### Open questions

| # | Question | Who decides |
| --- | --- | --- |
| 1 | Schema change default for sparse app records | Arango Links team |
| 2 | Protocol pinning: how the gateway and driver repos move together on a new contract version | Arango Links team |
| 3 | Retention of result files and error records | Arango Links team |
| 4 | One pipeline with a list of scopes, or one per table | Arango Links team |

## References

- Deck: [Arango connectivity vision](https://claude.ai/artifact/LE6MXr4Nv3JrjNjmczJ8XP)
- AonA ingest architecture: [ingest architecture tab](https://claude.ai/artifact/9JpUAT2X9ehq62abN7rzyM#c4981006-6d99)
- arango-universal-connector: docs/design/links.md, sources/databricks/client.py, pipeline.py, sinks/graph.py, state/arango.py
- virtual-graph-connectors-structured: docs/design/architecture.md, serialization.md, platform-integration.md, domain/.../spi/Connector.java
- kube-arangodb: integrations/link/v1/definition/{internal,external,job}.proto, pkg/apis/platform/v1beta1/link_spec.go
- docs.arango.ai: arangoimport, Import HTTP API, AMP Data Loader, Importer service, Spark Datasource

## Appendix

### A.1 State schemas

_links_sync_state, one per pipeline per scope:

```text
{"_key": "crm-accounts:Account", "cursor": "1734500000000000", "cursor_kind": "version",
 "mode_last": {"delta": "1734500000000000", "compare": "1734200000000000", "full": "1733000000000000"},
 "bulk": {"plan_id": "plan-99", "acked_partitions": [0, 1]},
 "epoch": 418, "updated": "2026-12-10T08:04:12Z", "job": "job-7f3a"}
```

_links_runs, one per job:

```text
{"_key": "job-7f3a", "pipeline": "crm-accounts", "scope": "Account", "type": "sync", "mode": "delta",
 "started": "...", "finished": "...", "state": "FINISHED",
 "rows_read": 1823, "rows_written": 1819, "deletes": 4, "failed": 0,
 "cursor_from": "...", "cursor_to": "...", "epoch": 418}
```

_links_errors, one per failed row, replayable:

```text
{"_key": "job-7f3a:Account:42", "pipeline": "...", "job": "...", "key": "42", "source_version": "...",
 "reason": "required column missing: customer_id", "record": {...}, "replayed": null}
```

Push buffer, StorageV2 record files written directly by the long-running push connector:

```text
{"offset": 88213, "event_id": "Ev0A1B2C", "received": "...", "raw": {...}}
```

### A.2 Job inputs

Driver leg, on the source link's queue:

```text
{"contract": "job-input/1.0", "type": "sync", "pipeline": "crm-accounts", "job": "7f3a", "leg": "driver",
 "scope": "Account", "mode": "delta", "cursor": "1734500000000000",
 "credentials": "secret/sf-integration", "deletes": "full",
 "output": {"path": "links/salesforce/7f3a/", "partition_rows": 2000}}
```

Loader leg, on the loader link's queue, created when the first partition lands:

```text
{"contract": "job-input/1.0", "type": "sync", "pipeline": "crm-accounts", "job": "7f3a", "leg": "loader",
 "scope": "Account", "mode": "delta", "epoch": 419,
 "target": {"deployment": "prod", "database": "crm"},
 "mapping": {"contract": "mapping/1.0", "nodes": {"Account": {"collection": "accounts", "key": ["Id"]}}},
 "input": {"path": "links/salesforce/7f3a/"}, "options": {"batch_size": 2000, "on_row_error": "record"}}
```

Credentials and mapping are passed by reference. The sidecar or a mounted secret resolves them. Everything else is a few hundred bytes.

For bulk jobs, Job.input includes `plan` and `read` steps with `ListBatches` discovery for partition loading.

### A.3 Specs

Draft machine-readable specs for the contracts. Proposals for review, not merged code. The full files are shared alongside this doc.

| File | Defines | Checked |
| --- | --- | --- |
| link_sync.proto | New gRPC service LinkV1Sync: capabilities, progress, OpenBatch, CommitBatch, AckBatch | Compiles against kube-arangodb |
| record.schema.json | metadata.json and one record line | JSON Schema 2020-12 |
| mapping.schema.json | Loader mapping: node types, keys, edges, tombstones, delete behaviour | JSON Schema 2020-12 |
| job-input.schema.json | Job.input per job type and leg | JSON Schema 2020-12 |
| arangoplatformpipeline-crd.yaml | ArangoPlatformPipeline CRD: spec and status | Parses |
| pipeline-api.openapi.yaml | REST API spec for managing ArangoPlatformPipeline resources | OpenAPI 3.0 |

Three things the specs add beyond the text above:

- SubmitPlan RPC allows drivers to submit partitioned execution plans for bulk operations.
- ListBatches RPC allows loaders to discover all committed partitions for a given job.
- AckBatch includes typed failure reasons for fine-grained error reporting.
- The `partitions` capability flag indicates driver support for plan-based bulk parallel loading.
- op: present on records, for compare mode.
- OpenBatch and CommitBatch on the gateway. Every writer, our workers, Spark or an external script, opens a batch, gets a StorageV2 location and short-lived credentials, writes files there directly, and commits. Commit starts or feeds the load leg. The gateway never carries data. A direct stream, if added later, would replace it.

Capabilities go in a new RegisterWorker call next to the existing LinkInfo, which already has input_schema and output_schema.

#### link_sync.proto IDL Definitions

```text
syntax = "proto3";
package arango.platform.link.v1;
service LinkV1Sync {
  rpc RegisterWorker (Capabilities) returns (RegisterResponse);
  rpc OpenBatch (OpenBatchRequest) returns (OpenBatchResponse);
  rpc CommitBatch (CommitBatchRequest) returns (CommitResponse);
  rpc SubmitPlan (SubmitPlanRequest) returns (SubmitPlanResponse);
  rpc ListBatches (ListBatchesRequest) returns (ListBatchesResponse);
  rpc AckBatch (AckBatchRequest) returns (AckResponse);
}
message Capabilities { string link = 1; bool partitions = 2; string contract_version = 3; }
message OpenBatchRequest { string job = 1; int32 partition = 2; }
message OpenBatchResponse { string upload_url = 1; string token = 2; }
message CommitBatchRequest { string job = 1; int32 partition = 2; int64 rows = 3; }
message SubmitPlanRequest { string job = 1; int32 total_partitions = 2; }
message AckBatchRequest { string job = 1; int32 partition = 2; int64 last_version = 3; repeated string failed_keys = 4; }
```

#### mapping/1.0 Concrete JSON Example

```text
{"contract": "mapping/1.0",
 "nodes": {"Account": {"collection": "accounts", "key": ["Id"]}, "Contact": {"collection": "contacts", "key": ["Id"]}},
 "edges": {"AccountContact": {"collection": "account_contacts", "from": "Account", "to": "Contact", "from_key": ["AccountId"], "to_key": ["Id"]}}}
```

#### kubectl get arangoplatformpipeline YAML Status Example

```yaml
apiVersion: platform.arango.com/v1beta1
kind: ArangoPlatformPipeline
metadata: {name: crm-accounts}
status:
  phase: Running
  lastSyncTime: "2026-12-18T17:00:00Z"
  publishedEpoch: 418
  sourceCheck: {ok: true, latencyMs: 14}
  targetCheck: {ok: true, latencyMs: 3}
```
