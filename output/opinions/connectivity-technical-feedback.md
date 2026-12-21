# Technical feedback on Hari’s connectivity proposal

**I would reject the proposal to make [ArangoLink the sole execution runtime](../../knowledge/proposal/vision.md#L171) for enterprise data integration.** ArangoLink can dispatch jobs and collect results. It cannot establish which source changes reached ArangoDB, whether the graph is complete, or where processing can safely resume after a failure.

The distinction matters in production. In ArangoLink 1.4.8, the [lifecycle test](../../input/libs/kube-arangodb/integrations/link/v1/implementation_internal_test.go#L71) reaches `FINISHED` without producing output. The [queue](../../input/libs/kube-arangodb/integrations/link/v1/store.go#L291) supports competing workers, but a [handler heartbeat](../../input/libs/kube-arangodb/integrations/link/v1/handler.go#L42) provides no automatic recovery of abandoned work. [StorageV2](../../input/libs/kube-arangodb/integrations/storage/v2/definition/storage.proto#L30) transfers objects. It provides no ordered event log, consumer offsets or atomic batch commit.

## What enterprise workloads require

| Area | Requirements the system must address |
|---|---|
| Execution and scale | Reliable scheduling, missed-run recovery, partition planning, parallel execution, reassignment, bounded retries and protection against stale workers |
| Data and mapping | Typed records, schema validation and evolution, transformations, stable vertex and edge identities, delete propagation and reconciliation |
| Batch and streaming | Consistent snapshots, change data capture, per-partition ordering, incremental reads and event-time watermarks where needed |
| Delivery and consistency | Durable checkpoints, replay, coordinated commits, explicit delivery guarantees, idempotent writes and defined visibility during partial loads |
| Quality of service | Backpressure, bounded queues and storage, workload isolation, measurable throughput, tail latency, freshness, recovery time and data-loss limits |
| Operations and governance | Lag and completeness metrics, alerts, failed-record quarantine and replay, access controls, credential isolation and audit history |

## What happens if a worker fails during a load?

| Runtime | How it tracks progress | What still needs proof |
|---|---|---|
| [Spark DataSource V2 with Structured Streaming](https://spark.apache.org/docs/latest/api/java/org/apache/spark/sql/connector/write/streaming/StreamingWrite.html) | Spark collects partition commit messages and coordinates each epoch. | Repeating an epoch commit leaves the graph unchanged. |
| [Kafka Connect](https://kafka.apache.org/43/javadoc/org/apache/kafka/connect/sink/SinkTask.html) | The sink reports which offsets are safe to commit per Kafka partition. | Offsets never advance past unpersisted writes. Replays are safe. |
| [SeaTunnel Connector V2 with Zeta](https://seatunnel.apache.org/docs/architecture/fault-tolerance/checkpoint-mechanism/) | Checkpoints preserve source positions and can coordinate prepared writes with transactional sinks. | The source can resume and the target can recover transactions or tolerate replay. |
| [ArangoLink 1.4.8](../../input/libs/kube-arangodb/integrations/link/v1/definition/internal.proto#L34) | A worker claims a job, uploads files and reports status. | The entire link between source progress, durable graph writes and restart is missing from the protocol. |

The [detailed comparison](connectivity-technical-details.md) also covers backpressure, parallelism and reader consistency.

The draft already illustrates the difficulty. [KS1 and KS2](../../knowledge/proposal/plan/tasks.csv#L61) require Kafka offsets for resuming consumption and database log positions for versioning records. [G7](../../knowledge/proposal/plan/tasks.csv#L18) advances the cursor using the record version. A PostgreSQL log position cannot tell a Kafka consumer where to resume.

## Engineering effort and enterprise trust

**Closing these gaps amounts to building, qualifying and maintaining a distributed data integration runtime.** The [draft workbook](../../knowledge/proposal/plan/summary.csv) lists 68 tasks, including 21 for the gateway alone. It supplies no defensible calendar estimate. The hardest work is proving that recovery, ordering and consistency hold together under concurrent writes, outages, overload and upgrades.

I would expect enterprise teams to favor established, operationally proven frameworks over a new in-house data broker. A failed job is visible. A job that reports success while silently dropping transactions can leave fraud detection systems blind to important relationships. **Reliability is a prerequisite for enterprise adoption.** The proposal lacks the fault-injection results, sustained load tests, source-to-graph reconciliation and production track record needed to justify that risk.
