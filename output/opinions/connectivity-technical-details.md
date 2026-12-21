# Technical assessment of Hari’s connectivity proposal

Technical evidence for the [short feedback on Hari’s connectivity proposal](connectivity-technical-feedback.md)

**I would reject the proposal to make ArangoLink the sole execution runtime for enterprise ingestion.** It coordinates claims on queued jobs. An enterprise operator needs to know which source changes reached the graph, what readers can see during a failure and where a replacement worker can safely resume. The current service cannot answer those questions.

The [meeting decision](../../knowledge/context/meeting.txt#L18) calls for integrating existing loaders with ArangoLink. Making it the [only runtime](../../knowledge/proposal/vision.md#L171) is a further architectural choice in Hari’s draft. This review addresses that choice.

**What holds up technically.** The [separation of source drivers, orchestration and graph loaders](../../knowledge/proposal/vision.md#L44) gives each component a clear responsibility. Shared contracts and conformance tests could expose differences between Java and Python implementations. Moving the checkpoint after a confirmed write addresses the failure described in the [Universal Connector example](../../knowledge/proposal/design.md#L477). Comparing the recovered graph and cursor with a clean run is a meaningful test. The difficulty lies in extending those ideas to concurrent changes, partial failures and graph readers.

## Verdict on the four advertised guarantees

| [Draft promise](../../knowledge/proposal/design.md#L97) | Assessment | Consequence for a customer |
|---|---|---|
| Nothing is lost | Unproven. The default policy can advance past rejected rows. Timestamp scans can miss late commits. | A completed synchronization can omit source data. |
| Nothing is doubled | Conditional. Stable keys limit duplicates, but the specified write path does not enforce version order or preserve delete history. | Replay can restore obsolete properties, vertices or relationships. |
| Deletes reach the graph | Source-dependent. Some sources rely on a later comparison of all keys. | A stale relationship can survive until a successful comparison. An incomplete comparison can also make a valid key appear absent. |
| Readers see the last complete sync | Contradicted by the proposed in-place overwrite and epoch filter. | During a failed refresh, a reader can see a premature update or lose sight of a previously visible record. |

The draft explicitly excludes speed and agreement across independent sources from its promises. The consistency failure above occurs within **one source and one record**. It does not depend on either exclusion.

## Fit by enterprise workload

| Workload | Assessment of the proposed path |
|---|---|
| Initial graph import and periodic file loads | Strongest fit for object staging and bounded jobs. Recovery, throughput and verification remain unproven. |
| Asynchronous document ingestion and GraphRAG | File transfer fits the workload. The document and Importer loaders [L6–L7](../../knowledge/proposal/plan/tasks.csv#L67) have no assigned delivery phase. |
| Daily CRM refresh and customer 360 | Delayed deletion may be acceptable for some reports. Independent table updates can leave inconsistent entity relationships. |
| Published analytical graph | A report pinned to the previous successful refresh cannot rely on the proposed visibility rule. |
| Real-time fraud and security event processing | No demonstrated bound on ingestion lag, recovery time or queued data under sustained overload. A missing edge can change a decision. |
| Financial audit and temporal analysis | Reconstructing current state after source history expires cannot recover every intermediate event. |
| Interactive exploration and virtual traversals | The file path is plausible for an asynchronous export. Per-hop execution and materialization costs remain unmeasured for interactive requests. |

[Framework comparison](#1-what-the-frameworks-give-a-connector-developer) · [ArangoLink implementation](#2-what-the-arangolink-implementation-establishes) · [Delivery guarantees](#3-where-the-proposed-guarantees-break-down) · [StorageV2](#4-storagev2-and-the-cost-of-moving-data) · [Contracts and access](#5-contracts-deployment-and-operational-control) · [Quality of service](#6-quality-of-service-and-enterprise-qualification) · [Engineering scope](#7-engineering-scope-and-enterprise-trust)

## 1. What the frameworks give a connector developer

The comparison includes Spark SQL and Structured Streaming alongside DataSource V2, distributed Kafka Connect alongside Kafka, and SeaTunnel Connector V2 running on the Zeta engine. Each framework divides responsibility differently between runtime, connector and destination.

| Capability | ArangoLink 1.4.8 | Spark DataSource V2 and Spark | Kafka Connect | SeaTunnel Connector V2 and Zeta |
|---|---|---|---|---|
| Unit of work | Job with opaque input and result path | Input partition, task and streaming epoch | Source or sink task processing records with partition and offset metadata | Source split assigned to a reader |
| Parallelism | Workers can claim separate jobs | Spark schedules tasks over connector-defined splits | Workers share tasks, sink consumers receive Kafka partitions | Enumerator distributes splits to parallel readers where supported |
| Recovery | Handler heartbeat and job state | Failed task retries and streaming checkpoint recovery | Worker rebalancing, stored offsets and retriable sink operations | Restore operator state and source positions from checkpoints |
| Delivery coordination | Worker reports completion | Partition writers send commit messages, driver commits or aborts an epoch | Sink reports safe offsets through flush and pre-commit hooks | Checkpoint coordination with participating sinks, including two-phase commit where supported |
| Data model | Connector-specific JSON Schema descriptions and files | Typed rows, optional columnar reads and query pushdown | Records, optional schemas, converters and single-message transforms | Shared row types, field mapping and transformations |
| Flow control | Workers pull jobs. No bound on a claimed job’s output | Participating streaming sources can limit reads per trigger | Sink can pause and resume assigned partitions | Bounded queues can block producers. Optional metrics expose queue occupancy and wait time. |
| Processing modes | Bounded invocation and file transfer. No stream progress model | Batch, streaming triggers, stateful processing and event-time watermarks | Continuous record transfer with partition offsets. No general event-time processing engine | Batch and streaming jobs with connector-dependent semantics |
| Operational evidence | Recent job statuses and a result prefix | Query progress, offsets, input rates and processing rates | Task status, lag, retries and error counts | Checkpoint state and optional queue and operator metrics |

**Spark.** [Batch scans](https://spark.apache.org/docs/latest/api/java/org/apache/spark/sql/connector/read/Batch.html) and [micro-batch streams](https://spark.apache.org/docs/latest/api/java/org/apache/spark/sql/connector/read/streaming/MicroBatchStream.html) expose partitions and offset ranges. [StreamingWrite](https://spark.apache.org/docs/latest/api/java/org/apache/spark/sql/connector/write/streaming/StreamingWrite.html) distinguishes task retries from whole-job recovery. A sink must tolerate repeated commits of the same epoch. [Admission control](https://spark.apache.org/docs/latest/api/java/org/apache/spark/sql/connector/read/streaming/SupportsAdmissionControl.html) depends on source support.

**Kafka Connect.** The [connector contract](https://kafka.apache.org/43/kafka-connect/connector-development-guide/) separates source partitions from offsets. A [sink task](https://kafka.apache.org/43/javadoc/org/apache/kafka/connect/sink/SinkTask.html) can request retries and restrict offset commits to durable writes. It can also [pause individual partitions](https://kafka.apache.org/43/javadoc/org/apache/kafka/connect/sink/SinkTaskContext.html). Worker loss triggers redistribution, but [failed tasks do not automatically restart](https://kafka.apache.org/43/kafka-connect/administration/).

**SeaTunnel.** With a capable [Connector V2 source](https://seatunnel.apache.org/docs/introduction/concepts/connector-v2-features/), an enumerator assigns splits to parallel readers. A checkpoint records the split and the position within it. Zeta can [restore operator state](https://seatunnel.apache.org/docs/engines/zeta/state-storage-and-recovery/) after a failure. [Transforms](https://seatunnel.apache.org/docs/introduction/concepts/config/) cover mapping, filtering and type conversion. For transactional sinks, [checkpoint completion coordinates the final commit](https://seatunnel.apache.org/docs/architecture/fault-tolerance/exactly-once/). Support varies by connector.

None of these mechanisms alone guarantees a consistent graph, exactly-once effects in an external database, or recovery of missed calendar runs. Those guarantees depend on the complete deployment and must be specified per workload.

**Enterprise operations.** Spark exposes [scheduling pools](https://spark.apache.org/docs/latest/job-scheduling), configurable [executor allocation, task retries and speculative execution](https://spark.apache.org/docs/latest/configuration), and [source progress](https://spark.apache.org/docs/latest/api/scala/org/apache/spark/sql/streaming/SourceProgress.html). Concurrent attempts make duplicate external writes a real consideration. Kafka Connect exposes [task lag and retry metrics](https://kafka.apache.org/43/operations/monitoring/), [pause, resume and restart operations](https://kafka.apache.org/43/kafka-connect/administration/) and [configurable error handling and dead-letter reporting](https://kafka.apache.org/43/kafka-connect/user-guide/). SeaTunnel exposes [queue and operator metrics](https://seatunnel.apache.org/docs/engines/zeta/busyness-and-backpressure/). These controls help operators distinguish a slow destination, an idle source and a failed task. A Link job marked pending does not distinguish them.

### One failure across four runtimes

Suppose a loader writes a customer vertex and its ownership edge. The worker crashes before the runtime learns whether the write succeeded. Retrying may repeat a committed change. Skipping the input may lose a change. What evidence survives the crash?

| Runtime | Recovery decision | Remaining risk for ArangoDB |
|---|---|---|
| Spark Structured Streaming | Spark may retry a task or repeat an epoch commit. The writer must recognize repeated work. | Writes already visible outside Spark can survive an aborted attempt. |
| Kafka Connect | A replacement sink task can resume at the committed Kafka position. Records written after that position can arrive again. | Committing offsets early can skip changes. Committing after writes requires replay-safe vertex and edge updates. |
| SeaTunnel Zeta | A participating transactional sink prepares writes using the checkpoint ID. The committer uses the prepared transaction information after checkpoint completion. | This depends on recoverable target transactions. A sink issuing immediate upserts must separately handle replay and partial writes. |
| ArangoLink 1.4.8 | The job may remain pending. A result path and status history do not establish which graph mutations succeeded. | The runtime lacks a standard recovery decision for this failure. |

SeaTunnel makes the engineering gap particularly clear. Its [checkpoint protocol](https://seatunnel.apache.org/docs/architecture/fault-tolerance/checkpoint-mechanism/) connects the reader’s resume position to recoverable sink state. Hari’s [G6–G7](../../knowledge/proposal/plan/tasks.csv#L17) describe file registration and a later loader acknowledgement. The [draft protocol](../../knowledge/proposal/contracts/link_sync.proto#L128) identifies the batch and partition, but leaves recovery of an uncertain graph write unspecified. A batch ID helps identify a retry. The destination still has to establish which effects are durable.

## 2. What the ArangoLink implementation establishes

This is a static review of `kube-arangodb` at `04ff2e55` and `kube-arangodb-test` at `35df82d7`, both tagged `1.4.8`. The [workbook](../../knowledge/proposal/plan/summary.csv#L26) cites the later `58b9052`. That revision adds conditional per-link authorization. The Link and StorageV2 protocols, job store and heartbeat remain unchanged across those revisions. See the [revision comparison](../../knowledge/platform/README.md#version-differences). No live deployment or throughput benchmark was run.

The [gateway inventory](../../input/libs/kube-arangodb/pkg/deployment/resources/config_map_gateway.go#L143) lists ready Links. The [consumer API](../../input/libs/kube-arangodb/integrations/link/v1/definition/external.proto#L34) supports inspection, submission, polling, listing and cancellation. The [worker API](../../input/libs/kube-arangodb/integrations/link/v1/definition/internal.proto#L34) supports pickup, lookup, status reporting, file uploads and tool descriptions. This is useful infrastructure for bounded queries, discovery and asynchronous exports. A streaming RPC for file chunks does not supply continuous record ingestion, ordering or replay.

The [job message](../../input/libs/kube-arangodb/integrations/link/v1/definition/job.proto#L56) carries opaque input bytes, identifiers, up to ten status entries, a timeout, creation time, a result path and priority. It represents no source partitions, offsets, dependencies, processing attempts, commit decisions or graph acknowledgements. A worker can implement these privately. Link cannot enforce a common guarantee over state it never sees.

| Finding | Evidence and consequence |
|---|---|
| Job claiming has real concurrency control | [Pickup](../../input/libs/kube-arangodb/integrations/link/v1/store.go#L291) uses a [transactional move](../../input/libs/kube-arangodb/pkg/util/cache/remote_cache_move.go#L51) from queued to pending. A crash after that move can leave work outside the queue that replacement workers poll. |
| A heartbeat can outlive useful progress | The [handler’s background loop](../../input/libs/kube-arangodb/integrations/link/v1/implementation.go#L87) renews its [registration](../../input/libs/kube-arangodb/integrations/link/v1/handler.go#L35) every 30 seconds with a one-minute expiry. I found no automatic job reclamation on expiry or enforcement of the submitted timeout in Link V1. |
| Completion is self-reported | The [lifecycle test](../../input/libs/kube-arangodb/integrations/link/v1/implementation_internal_test.go#L71) reaches `FINISHED` without producing output. The [gateway integration test](../../input/libs/kube-arangodb-test/tests/cases/aranged/gateway/aql_link.test.go#L267) verifies ten query rows in files. Neither establishes delivery to a graph. |
| Submission can duplicate work | [CreateJob](../../input/libs/kube-arangodb/integrations/link/v1/implementation_external.go#L32) allocates a fresh ID. If the reply is lost after persistence, resubmission can create a second job. It also stores input bytes without enforcing the [advertised schema](../../input/libs/kube-arangodb/integrations/link/v1/definition/info.proto#L30). |
| Cancellation cannot revoke a database write | [Status updates and cancellation](../../input/libs/kube-arangodb/integrations/link/v1/store.go#L345) change metadata. An isolated worker can continue external writes. Reassignment needs a way for the destination to reject obsolete attempts, even if the gateway rejects their late reports. |
| Queue costs grow with retained work | [Lookup](../../input/libs/kube-arangodb/integrations/link/v1/store.go#L209) collects keys under the Link prefix and searches by ID suffix. Pickup lists queued keys. The [listing loop](../../input/libs/kube-arangodb/integrations/link/v1/store.go#L241) also treats any receive error as end-of-stream, so interrupted listings can appear complete. Actual capacity remains unmeasured. |

### Scheduling, ownership and recovery

[Priority tests](../../input/libs/kube-arangodb/integrations/link/v1/priority_test.go#L46) cover priority and FIFO ordering within a priority. The [Link resource](../../input/libs/kube-arangodb/pkg/apis/platform/v1beta1/link_spec.go#L38) describes active polling and deployment and route references. The example [worker deployment](../../input/libs/kube-arangodb-test/tests/links/aql/aql-link/templates/deployment.yaml) is separate. Queue ordering says nothing about when work starts, fair access under load or recovery of a missed schedule.

[G2](../../knowledge/proposal/plan/tasks.csv#L15) adds cron schedules. The [failure table](../../knowledge/proposal/design.md#L107) generally defers retries to the next tick, while the [driver contract](../../knowledge/proposal/design.md#L253) distinguishes retryable, expired-cursor and authentication errors. The material does not settle duplicate ticks after failover, competing delta and full runs, retry budgets, backoff, rate limits or the maximum time a pipeline may remain stale. The [draft defaults](../../knowledge/proposal/design.md#L503) specify a two-minute heartbeat timeout and a six-hour job timeout. Neither bounds recovery time.

Consider a worker isolated from the gateway while it retains database access. If the gateway reassigns its job, both attempts can write. [G5](../../knowledge/proposal/plan/tasks.csv#L12) addresses liveness and late status reports. Neither that task nor the [acknowledgement message](../../knowledge/proposal/contracts/link_sync.proto#L128) establishes how a stale attempt loses write authority at the destination. This also limits what cancellation can promise. A process restart alone establishes neither eventual delivery nor execution at most once.

### Partitioning and scale

The ability to claim independent jobs does not divide a single large table. [V8](../../knowledge/proposal/plan/tasks.csv#L60) proposes equal ranges between minimum and maximum PostgreSQL keys. Equal ranges can contain radically different row counts. Sparse, composite and non-numeric keys, variable row widths and hot graph vertices complicate balancing. [G14 and G18](../../knowledge/proposal/plan/tasks.csv#L56) add partition jobs and worker concurrency. Recording a snapshot position alone does not demonstrate that parallel readers share the same source snapshot or that changes during the load reach the subsequent delta run exactly once.

The proposed bulk recovery cost is ambiguous. The [flow description](../../knowledge/proposal/design.md#L415) and [Figure 7](../../knowledge/proposal/design.md#L435) describe restarting the entire bulk load. The [decision](../../knowledge/proposal/design.md#L510) and G14 describe retaining partition acknowledgements. These produce very different restart times and storage costs after a failure near the end of a large import.

## 3. Where the proposed guarantees break down

The [delivery contract](../../knowledge/proposal/design.md#L466) combines at-least-once delivery with exactly-once effects. At-least-once means every covered change reaches the agreed destination one or more times under the stated failure assumptions. Exactly-once effects require the final state to match one successful application of every change. Neither implies that readers see an atomic snapshot during a run. A restart test that compares only the final graph cannot prove all three properties.

### Failure boundaries in the proposed pipeline

The [gateway sequence](../../knowledge/proposal/design.md#L384) separates batch registration, database writes, acknowledgements, checkpoint persistence and publication. Each step can succeed while its reply or the next step fails.

| Interruption | Unresolved consequence |
|---|---|
| Upload finished, batch registration uncertain | The writer cannot infer from the files whether retrying the commit starts another loader. |
| Vertex write succeeded, edge write failed | A record may be partially applied. Counts alone cannot identify the broken relationship. |
| Database accepted writes, loader acknowledgement lost | Reprocessing can repeat side effects or overwrite newer changes. |
| Gateway received the acknowledgement, checkpoint persistence failed | The durable cursor may lag the graph. Retrying the acknowledgement must have a defined outcome. |
| Checkpoint persisted, publication failed | A resumed read can skip already acknowledged mutations that were never published. The draft does not define their visibility during recovery. |
| Publication succeeded, completion response lost | A retry may publish or account for the same run twice. The outcome of a repeated final acknowledgement is unspecified. |

The [state design](../../knowledge/proposal/design.md#L447) puts synchronization state, run history and error records in the target database. A target outage can therefore affect the graph, progress tracking and incident evidence together. The design has separate writers for graph data and progress. Physical proximity of the collections does not make their updates atomic.

### Source position and record version can disagree

[KS1 and KS2](../../knowledge/proposal/plan/tasks.csv#L61) combine Kafka offsets with database log positions. [G7](../../knowledge/proposal/plan/tasks.csv#L18) and the [draft acknowledgement protocol](../../knowledge/proposal/contracts/link_sync.proto#L128) advance a sync cursor using the highest record version written in a partition.

For one change to customer 42, the Kafka position might be partition 3, offset 981234, while the PostgreSQL log position is `16/B374D848`. The customer key identifies the entity. The database log position helps order changes. Only the Kafka position identifies where to resume that consumer.

Even with the right units, the highest completed offset can be unsafe. Within one ordered partition, suppose records 1–100 and 201–300 succeeded while 101–200 failed. The last contiguous success ends at 100. Resuming after 300 would silently skip 100 records. Each partition needs independent progress and a rule for gaps.

The [driver contract](../../knowledge/proposal/design.md#L252) correctly allows composite watermarks, partition offsets and opaque page tokens. The [record schema](../../knowledge/proposal/contracts/record.schema.json#L48) has a separate cursor. The inconsistency arises when G7 derives the durable cursor from a record version. Encoding both as strings does not explain how an acknowledgement recovers a page token, a primary-key tiebreaker or a vector of partition positions. A source transaction may also span multiple rows or batches.

### A timestamp scan can miss late commits

[V5](../../knowledge/proposal/plan/tasks.csv#L28) uses a PostgreSQL `(updated_at, primary_key)` watermark. A transaction writes a row timestamped 10:00 and stays open. Another commits a row timestamped 10:01. A scan sees the latter and advances. The first transaction then commits behind the watermark. The primary key resolves timestamp ties but cannot recover that late commit. [PostgreSQL snapshot visibility](https://www.postgresql.org/docs/17/sql-set-transaction.html) explains the failure.

An extraction watermark, a durable resume position and a [Spark event-time watermark](https://spark.apache.org/docs/latest/streaming/apis-on-dataframes-and-datasets.html) serve different purposes. A full reload after source history expires can restore current state while losing intermediate events needed for audit or fraud analysis.

The [sample run](../../knowledge/proposal/design.md#L163) assumes log-based change data capture (CDC). V5 explicitly defers replication. Even [PostgreSQL logical decoding](https://www.postgresql.org/docs/current/logicaldecoding-explanation.html) can redeliver changes after a crash. A passing test with a static table and equal timestamps would not establish safe CDC recovery.

### What source-specific guarantees mean for this proposal

| Reference system | Relevant behavior | Implication for Hari’s contract |
|---|---|---|
| [Kafka](https://kafka.apache.org/43/design/design/) | Kafka transactions can coordinate consumed offsets and Kafka outputs. External effects require destination cooperation. | [KS1](../../knowledge/proposal/plan/tasks.csv#L61) reads to the current end offset and exits. Continuous lag, partition reassignment and safe external progress remain the gateway’s responsibility. The gateway also needs a definition of completion when more records arrive. |
| [Databricks Delta change data feed](https://docs.databricks.com/aws/en/tables/features/change-data-feed) | A commit can contain multiple changes, including update preimages and postimages. History has finite retention. | [U4](../../knowledge/proposal/plan/tasks.csv#L64) cannot establish reliable recovery from a commit version alone if only part of the commit has loaded. The draft’s [strictly increasing version assumption](../../knowledge/proposal/design.md#L287) and generic operations do not resolve ties, image selection or gaps. |
| [Snowflake Streams](https://docs.snowflake.com/en/user-guide/streams-intro) | Consuming DML advances a stream’s position on transaction commit. | The external graph write sits outside that transaction. The proposal does not establish how Snowflake consumption and graph recovery remain aligned. |
| [Neo4j Kafka Cypher sink](https://neo4j.com/docs/kafka/current/sink/cypher/) | The default is at-least-once. Optional exactly-once processing tracks destination offsets by strategy, topic and partition. | This illustrates how narrow an exactly-once claim can be. Hari’s claim spans sources, graph mutations and deployments with no comparable proof of scope. |

### Loader acknowledgement does not prove completeness

The [default row-error policy](../../knowledge/proposal/design.md#L499) advances progress despite rejected records. If 50 of 100,000 rows enter quarantine, the graph contains only 99,950 successful rows from that batch. The system must durably preserve the failures before advancing and expose degraded completeness to operators and agents. Otherwise a green status can mask missing relationships.

The [proposed loader](../../knowledge/proposal/design.md#L292) also relies on deterministic keys and version guards. The [ArangoDB import API](https://docs.arango.ai/arangodb/stable/develop/http-api/import/) supports duplicate-key updates but exposes no conditional comparison of source versions. A separate read followed by a write can race. A physical delete at version 120 can also erase the evidence needed to reject a replayed update at version 110. Edge rewrites and pruning need equivalent protection.

Three details affect the credibility of [L1–L4](../../knowledge/proposal/plan/tasks.csv#L20).

- **Durability and partial errors.** The documented import defaults are `waitForSync=false`, `complete=false` and `details=false`. The example request does not establish disk synchronization before acknowledgement, rejection of the whole request on error or how every failed input becomes a replayable error. A bulk response and a durable graph commit have different meanings.
- **Updates and schema changes.** `onDuplicate=update` preserves omitted attributes. The [loader rules](../../knowledge/proposal/design.md#L318) turn missing optional fields into null and fail a batch for missing required fields. The interaction with sparse updates, the default per-row error policy and subsequent replay remains unresolved. A delayed replay may also encounter a newer mapping.
- **Deletes and sweeps.** [V7](../../knowledge/proposal/plan/tasks.csv#L35) infers absence by comparing source keys. Correctness depends on a complete, consistent scan and a clear definition of which source owns each vertex and edge. A partial scan or an overlapping update can otherwise look like a deletion. A weekly scan leaves an explicit staleness window even in normal operation.

Strict delivery to the graph, delivery to either the graph or quarantine, and best-effort loading offer different assurances. The [run schema](../../knowledge/proposal/contracts/pipeline-api.openapi.yaml#L123) has an optional failed count and no distinct degraded state. The [retention text](../../knowledge/proposal/design.md#L464) contemplates removing error records after 30 days. A freshness alarm based on publication alone can miss unresolved errors.

### A successful retry cannot repair what readers already observed

In [Hari’s example](../../knowledge/proposal/design.md#L163), order 42 is paid at published epoch 419. A loader overwrites it as shipped at epoch 420 and crashes before publishing. An ordinary reader sees the premature update. A reader applying the [proposed epoch filter](../../knowledge/proposal/design.md#L319) sees no order at all because the paid version was overwritten.

The next retry may converge to the correct graph. During the outage, neither reader sees the promised prior snapshot. The same failure across vertices and edges can change traversal results. Any claim that a transaction solves this must specify the deployment topology and account for [ArangoDB’s multi-collection transaction limits](https://docs.arango.ai/arangodb/stable/features/list/).

The [v1 decision](../../knowledge/proposal/design.md#L500) excludes a filtered reader view. Even a client applying the filter itself cannot retrieve an overwritten value. In a cluster, the documented multi-collection ACID guarantee depends on OneShard. Independently issued imports into several collections do not form one transaction. With [a job and cursor per scope](../../knowledge/proposal/contracts/arangoplatformpipeline-crd.yaml#L60), the proposal also leaves the publication boundary ambiguous when accounts, contacts and their edges finish at different times.

### Spark completion and graph completion are separate events

[KS4](../../knowledge/proposal/plan/tasks.csv#L63) stages files from Spark and calls [CommitBatch](../../knowledge/proposal/contracts/link_sync.proto#L195), which returns a loader job ID. If the callback returns then, Spark can record success before any graph write. ArangoLink must recover every accepted batch independently. If the callback waits for graph completion, a lost response can trigger replay after successful writes. [Spark documents at-least-once behavior for foreachBatch](https://spark.apache.org/docs/latest/streaming/apis-on-dataframes-and-datasets.html). The end-to-end contract must cover both failure windows.

[Databricks documents the relationship between application identity and transaction version](https://docs.databricks.com/aws/en/structured-streaming/delta-lake) for replay-safe Delta writes. KS4 uses the batch ID as a cursor without defining its identity across independent jobs or checkpoint resets. The [Kafka Connect sink task KS6](../../knowledge/proposal/plan/tasks.csv#L66) explicitly excludes sweep and publication. Its acceptance test checks mapping equivalence, which cannot establish the same delivery guarantees as the full pipeline. [Kafka Connect’s exactly-once support](https://kafka.apache.org/43/kafka-connect/user-guide/) depends on connector capabilities and configuration. Source-side exactly-once support requires distributed mode.

## 4. StorageV2 and the cost of moving data

### Bulk staging and recovery

[StorageV2](../../input/libs/kube-arangodb/integrations/storage/v2/definition/storage.proto#L30) is a reasonable staging service for snapshots and bulk transfers. Its [S3, Google Cloud Storage and Azure Blob backends](../../input/libs/kube-arangodb/integrations/storage/v2/configuration.go#L51) let extraction and loading proceed independently. Backend support alone says nothing about importing a customer’s S3 dataset or accessing Google Drive.

[BatchUploadFiles](../../input/libs/kube-arangodb/integrations/link/v1/implementation_internal.go#L100) closes each object separately. The [receipt](../../input/libs/kube-arangodb/integrations/storage/v2/storage.go#L117) carries bytes and a checksum. A crash can leave three complete objects from an incomplete four-file batch. The proposed [OpenBatch and CommitBatch](../../knowledge/proposal/contracts/link_sync.proto#L175) recognize this gap. Their partition entries identify files, row counts and version bounds, but the contract does not establish immutable object versions, checksum validation, duplicate commit behavior, cleanup after abandoned uploads or protection against changes after registration. [Amazon Neptune’s bulk loader](https://docs.aws.amazon.com/neptune/latest/userguide/load-api-reference-load.html) illustrates the operational significance of explicit resume behavior, load dependencies, parallelism and failure policy.

The [topology](../../knowledge/proposal/design.md#L205) gives the gateway exclusive storage access. The [decision table](../../knowledge/proposal/design.md#L511) hands short-lived storage credentials to writers and keeps record traffic out of the gateway. Those paths have different bandwidth, credential and failure boundaries. The reviewed Link upload path streams through the sidecar. The direct grant mechanism is proposed work.

### Transfer volume and object counts

For 1 TB of serialized records, staging adds about 1 TB of intermediate writes and 1 TB of intermediate reads, excluding retries, compression and replication. The [default settings](../../knowledge/proposal/design.md#L503) use 2,000 rows for both a database batch and a partition. At one data file per full partition, the object counts before metadata are as follows.

| Rows | Data files |
|---:|---:|
| 10 million | 5,000 |
| 100 million | 50,000 |
| 1 billion | 500,000 |

These estimates describe object counts only. Database batches affect transaction cost, memory and write latency. Object size affects request count, serialization, network overhead and recovery granularity. Equal row counts do not bound either byte size or latency. The draft provides no evidence that one default is efficient for both narrow relational rows and large documents.

### Continuous events and interactive queries

The [push design](../../knowledge/proposal/design.md#L424) requires durability before a webhook acknowledgement. Buffering only in memory risks loss. Persisting every event separately increases request and metadata load. The object interface supplies no ordered append log, consumer coordination or retention policy tied to processing progress. The draft does not demonstrate how the event ID, event bytes and resume position survive a crash between storage and acknowledgement, or how a partially filled batch is recovered.

[Figure 6](../../knowledge/proposal/design.md#L426) and the [state table](../../knowledge/proposal/design.md#L458) describe a drain job. [G12–G13](../../knowledge/proposal/plan/tasks.csv#L52) and the [later decision](../../knowledge/proposal/design.md#L506) give the long-running worker and loader that responsibility. The [flow table](../../knowledge/proposal/design.md#L410) describes a push job that runs until stopped and publishes once at the end. That leaves normal reader freshness undefined. The [push batch defaults](../../knowledge/proposal/contracts/arangoplatformpipeline-crd.yaml#L106) of 1,000 events or 60 seconds determine when a batch closes. They provide no bound on end-to-end latency.

For ad hoc access the draft says [nothing is copied](../../knowledge/proposal/design.md#L14), yet the [query flow](../../knowledge/proposal/design.md#L439) materializes selected results in StorageV2. Even without persistent graph ingestion, that creates a data copy with access and retention implications. [StorageV2 exposes no HTTP gateway routes here](../../input/libs/kube-arangodb/integrations/storage/v2/storage.go#L72). The test reads the result using a separate storage client.

Each virtual traversal step can incur queueing, worker pickup, a source query, serialization, upload, completion polling, download and decoding. The proposal does not quantify the cumulative cost across hops or demonstrate predicate, projection and join pushdown, connection reuse, consistent reads across calls, bounded intermediate results, cancellation or end-to-end deadlines. The [deck](../../knowledge/proposal/vision.md#L104) identifies the resolver itself as missing.

## 5. Contracts, deployment and operational control

### Interoperability of the draft contracts

| Area | Finding and consequence |
|---|---|
| Worker protocol | The [design table](../../knowledge/proposal/design.md#L344) marks `RegisterWorker` and `UpdateJobStatusWithProgress` as current. Link V1 exposes `UpdateInfo` and `UpdateJobStatus`. The [appendix](../../knowledge/proposal/design.md#L652) combines calls that the [standalone draft](../../knowledge/proposal/contracts/link_sync.proto#L209) splits between two services. These differences affect compatibility, deployment and authorization. |
| Mapping | I checked the [Salesforce example](../../knowledge/proposal/design.md#L57) against the [mapping schema](../../knowledge/proposal/contracts/mapping.schema.json#L7). It omits the required graph name, supplies keyed objects for nodes and edges instead of arrays, and uses a different key shape. [C5](../../knowledge/proposal/plan/tasks.csv#L6) records that compatibility with an actual AMP Data Loader export remains unverified. |
| Data fidelity | The [type table](../../knowledge/proposal/design.md#L322) represents decimals as strings with decimal content encoding. The [record schema](../../knowledge/proposal/contracts/record.schema.json#L81) describes exact JSON numbers and a decimal format. [C6–C7](../../knowledge/proposal/plan/tasks.csv#L7) call for cross-language validation, including large integers, high-precision decimals, timestamp offsets and invalid numbers. The draft does not demonstrate lossless round trips. |
| Schema evolution | The [record example](../../knowledge/proposal/design.md#L280) uses a timestamp version kind and a structured batch value, while the [metadata schema](../../knowledge/proposal/contracts/record.schema.json#L39) permits integer or string version kinds and a string batch ID. [C10](../../knowledge/proposal/plan/tasks.csv#L10) records protocol version skew. Sparse records, contract pinning, retention and scope boundaries remain [open questions](../../knowledge/proposal/design.md#L550). |
| Unstructured inputs | The [deck](../../knowledge/proposal/vision.md#L213) includes AutoGraph in the common contract. The [design decision](../../knowledge/proposal/design.md#L509) excludes it. The draft gives the Importer responsibility for unstructured loading while acknowledging gaps in deletes, sweep, acknowledgement and publication. |

### Authorization, tenancy and auditability

The [draft](../../knowledge/proposal/design.md#L504) assumes one tenant per deployment and references source credentials by Kubernetes secret name. At `58b9052`, `integrations/link/v1/rbac.go` defines five per-link actions for creation, lookup, listing, cancellation and information. The [revision comparison](../../knowledge/platform/README.md#version-differences) documents the dependency on authenticated deployments, central services and policy enforcement. The pinned [central StorageV2 registration](../../input/libs/kube-arangodb/pkg/sidecar/register.sidecar.storagev2.go#L36) applies [separate object permissions](../../input/libs/kube-arangodb/integrations/storage/v2/rbac.go#L104).

Many pipelines can share a Link. Permission to invoke that Link does not establish which pipeline, source secret, database, collection, object prefix or replay operation a caller may use. [G19–G20](../../knowledge/proposal/plan/tasks.csv#L40) propose team-level controls. The material does not demonstrate end-to-end authorization, expiry and rotation of writer credentials, audit coverage, transport protection across every hop, or isolation of staged files and rejected rows. [FailedRow](../../knowledge/proposal/contracts/link_sync.proto#L120) carries the original record for replay, so the error store can contain sensitive customer data.

### Agent and operator access across the database and cloud

Tool descriptions and examples help an agent call an installed worker. The [setup procedure](../../knowledge/proposal/design.md#L38) presupposes installed Links, a Kubernetes secret, the correct data model and a hand-authored mapping applied with `kubectl`. The [draft OpenAPI 3.1 file](../../knowledge/proposal/contracts/pipeline-api.openapi.yaml#L1) provides five read-only routes covering pipelines, runs and errors. The [appendix](../../knowledge/proposal/design.md#L639) describes a management API. The Kubernetes resource supplies configuration, but the API alone cannot create a pipeline, repair a mapping or replay a failed row.

Against the [agent-first product direction](../../knowledge/context/project-brief.md#global-vision), the supplied evidence starts after an important set of technical decisions. It does not show an agent evaluating workload fit, recommending ArangoDB or SmartGraphs where appropriate, selecting and provisioning a core or cloud deployment, discovering a source, validating a mapping, building a working graph proof of concept and diagnosing an incomplete sync under ordinary tenant permissions. A successful query-file test covers only a small part of this sequence.

## 6. Quality of service and enterprise qualification

**Backpressure affects availability.** If extraction sustains 100 MB/s and loading sustains 25 MB/s, the backlog grows by 270 GB per hour before compression. This is illustrative arithmetic. [G21](../../knowledge/proposal/plan/tasks.csv#L59) caps unacknowledged partition counts, which leaves byte usage and backlog age unbounded when partition sizes or processing times vary.

The frameworks intervene at different points. Spark can limit intake for the next micro-batch. Kafka Connect can pause a slow partition while Kafka retains the backlog. [SeaTunnel Zeta](https://seatunnel.apache.org/docs/engines/zeta/busyness-and-backpressure/) can block a producer at a full intermediate queue and, when monitoring is enabled, measure both queue occupancy and producer wait time. Those metrics help distinguish brief bursts from a persistently overloaded sink. A bounded internal queue still leaves the enterprise operator responsible for upstream retention and catch-up capacity.

### Service levels and workload isolation

The [monitoring plan](../../knowledge/proposal/design.md#L130) and [G9–G10, G16–G17](../../knowledge/proposal/plan/tasks.csv#L36) identify run records, replay, metrics and freshness alarms. They do not establish service objectives. The technical distinction matters because a job can finish promptly while the source falls further behind or the graph remains incomplete.

| Dimension | Evidence missing from the proposal |
|---|---|
| Availability and recovery | Successful execution rate, downtime, time to resume and time to clear the backlog. A recovery time objective (RTO) depends on both restart and catch-up. A recovery point objective (RPO) describes acceptable data loss under defined failures. |
| Throughput and latency | Sustained records, vertices, edges and MB per second. End-to-end p50, p95, p99 and p99.9 latency under normal load, bursts and recovery. |
| Freshness and completeness | Source lag and oldest unprocessed event by partition, rejected or duplicated records, unresolved errors, stale relationships and visible graph generation. |
| Efficiency and isolation | CPU, memory, object requests, network volume and storage per pipeline. Effect on foreground queries and other tenants under competing bulk, streaming and operational work. |

Adding loader replicas can increase index maintenance, replication traffic, transaction contention and storage I/O. Queue priority alone does not establish quotas, fairness or target-aware throttling. The proposal supplies no scaling curve across worker counts, source skew or database shard layouts, and no evidence that foreground latency remains acceptable during a catch-up run.

### What the proposed tests leave open

| Workload or failure | What a credible test must establish |
|---|---|
| Large backfill while the source changes | A consistent starting snapshot, no gap when incremental reads begin, correct recovery of failed partitions and measured performance under skew |
| Continuous change capture | Per-partition lag, sustained throughput, tail latency, duplicate and missing records, safe handling of out-of-order acknowledgements |
| Worker isolation, cancellation or reassignment | Old attempts cannot alter newer results. Replacement workers resume safely within the recovery objective. |
| Lost acknowledgement or partial graph write | Replaying a committed batch preserves vertices, edges and deletes. Compare actual records and relationships against a clean run. |
| Target outage and source history expiry | Bounded memory and storage, measured catch-up time, explicit data-loss limits and visible history gaps |
| Mixed production workloads | Measured impact on foreground query latency, fair resource allocation and protection against one pipeline exhausting shared capacity |
| Schema drift, quarantine and upgrades | Detect incompatible records, preserve replayable errors, maintain checkpoint compatibility and report incomplete results |
| Managed and self-managed operations | Enforce per-pipeline permissions, isolate credentials and staged data, audit replay and expose freshness, completeness and recovery status to people and agents |

The [ten-million-row milestone](../../knowledge/proposal/plan/summary.csv#L36) exercises one useful scale scenario. A row count alone cannot establish service quality. The workload, data sizes, graph density, concurrency, hardware, duration and acceptable thresholds determine whether a result is meaningful.

## 7. Engineering scope and enterprise trust

The [workbook](../../knowledge/proposal/plan/summary.csv) lists 68 tasks, including 21 gateway tasks and 29 tasks across all components in phase 1. [Slide 14](../../knowledge/proposal/vision.md#L284) says 56. All 68 [task rows](../../knowledge/proposal/plan/tasks.csv) are marked “To do”. The verification labels concern source checks, with 30 entries classified as design only and seven as unverifiable. Even [L1](../../knowledge/proposal/plan/tasks.csv#L20), marked verified, explicitly describes a new loader. Relative sizes and the [radar’s per-connector estimate](../../knowledge/context/connector-radar.md) give no defensible calendar estimate for a distributed runtime.

The [three consolidation phases](../../knowledge/proposal/vision.md#L213) and [five delivery phases](../../knowledge/proposal/vision.md#L286) have different exit criteria. The [deck’s Databricks restart milestone](../../knowledge/proposal/vision.md#L11) is not exercised by the first workbook milestone. [T4, T1–T3 and M1](../../knowledge/proposal/plan/tasks.csv#L19) cover generated data and PostgreSQL. [L2–L3, C8 and G8](../../knowledge/proposal/plan/tasks.csv#L31) put deletion, publication and loader conformance later. The [workbook](../../knowledge/proposal/plan/summary.csv#L28) puts push in phase 3, backpressure and bulk recovery in phase 4, and Kafka, Spark and Delta in phase 5. An early passing restart test therefore leaves the most demanding connector guarantees untested.

The [AonA account](../../knowledge/proposal/vision.md#L144) provides useful examples of batching, reconciliation, publishing and monitoring. Its reported single-machine operation does not establish the same properties with concurrent workers, independent clients and distributed graph writes. Claims about AonA, Universal Connector and Virtual Graph come from the proposal and workbook. The two available platform repositories do not independently verify them.

Scheduling and durable state (G2–G3), worker recovery (G5), batch coordination (G6–G8), replay (G10), push buffering (G12–G13), parallelism (G14, G18) and backpressure (G21) interact on every failure path. The draft assigns the Link team responsibility for the runtime, loader, contracts, compatibility and conformance reviews. It also makes that team responsible for explaining the outcome when Spark, Kafka, the gateway and the database disagree about progress.

The same evidence limits confidence in ArangoLink as the sole management service for enterprise pipelines. The queue and status API demonstrate invocation and inspection. They leave reliable scheduling, bounded lookup costs, durable operational history and safe administrative recovery unproven, even if a worker implements data delivery internally.

**Extending ArangoLink to cover these responsibilities amounts to building and maintaining a distributed data integration runtime.** The engineering burden includes proving its behavior across failures, deployment topologies and upgrades, then diagnosing production incidents for its lifetime.

I would expect enterprise buyers to scrutinize a new in-house broker more closely than a framework with established operating practices and a production track record. This is a technical risk assessment. The review included no customer survey. The decisive question is whether customers can independently verify that a reported success means their graph is complete, current and safe to use. The proposal does not yet establish that.
