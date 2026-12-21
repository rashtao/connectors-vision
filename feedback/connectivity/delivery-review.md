# Delivery review of Hari’s connectivity proposal

**I would fund a limited recovery test and hold off on committing to the full proposal.** The [agreed integration of existing loaders with ArangoLink](../../knowledge/context/meeting.txt#L18) looks manageable. Hari’s [proposal to make Link the sole runtime](../../knowledge/proposal/vision.md#L171) is much harder. The team would have to build and operate a distributed ingestion system while migrating three existing projects onto it. I would expect months of work even with a dedicated team. The current plan gives me little confidence in a release date.

## Engineering difficulty

Hari’s strongest idea is the [restart test](../../knowledge/proposal/vision.md#L300). Kill the worker and loader, resume, then compare the graph and saved source position with a clean run. That gives the team a way to measure progress across components. The hardest case is a crash **after the database accepts a write but before the gateway records it**. The replacement worker must replay safely, even if the original worker comes back or a newer change has already arrived.

I checked `kube-arangodb` 1.4.8 (`04ff2e55`) against the [workbook’s revision](../../knowledge/proposal/plan/summary.csv#L26) (`58b9052`). The following evidence is unchanged across both revisions.

- Link [claims a job and checks status transitions](../../input/libs/kube-arangodb/integrations/link/v1/store.go#L291). Its [heartbeat](../../input/libs/kube-arangodb/integrations/link/v1/handler.go#L42) renews a handler entry. Expiry alone neither reassigns the job nor prevents the old worker from writing. The [lifecycle test](../../input/libs/kube-arangodb/integrations/link/v1/implementation_internal_test.go#L71) reaches `FINISHED` without producing output.
- The [worker API](../../input/libs/kube-arangodb/integrations/link/v1/definition/internal.proto#L34) supports file uploads. [StorageV2](../../input/libs/kube-arangodb/integrations/storage/v2/definition/storage.proto#L30) handles individual objects. The [proposed batch protocol](../../knowledge/proposal/contracts/link_sync.proto#L209) adds the work of deciding which files are complete, starting the loader and recording durable progress. Recovery across those steps is central to G5–G7.

## Technical risks, in order of concern

| Risk | Where the design can fail | Evidence I would require |
|---|---|---|
| **Silent omissions** | [V5](../../knowledge/proposal/plan/tasks.csv#L28) resumes PostgreSQL by timestamp and key. A transaction with an earlier timestamp can commit after the scan passes it. A key breaks ties but cannot recover that late commit. [G7](../../knowledge/proposal/contracts/link_sync.proto#L128) also saves a record version where [KS1–KS2](../../knowledge/proposal/plan/tasks.csv#L61) need Kafka offsets per partition distinct from database log positions. | Test late commits, equal timestamps and out-of-order acknowledgements. Preserve the source’s complete restart position and prove recovery never skips a gap. |
| **Incorrect graph during or after recovery** | Under the [epoch rule](../../knowledge/proposal/design.md#L314), overwriting an epoch 7 vertex with epoch 8 and then crashing hides the new version from readers pinned to 7. The old value is already gone. A replayed old update can also undo a delete unless its version survives deletion. | Run a traversal throughout a failed refresh. Check the previous result remains visible, then replay an old update after a delete. Budget for retaining previous values and deletion history if these guarantees stand. |
| **Incomplete loads reported as successful** | The [default error policy](../../knowledge/proposal/design.md#L499) advances past rejected rows. Under the [suggested 30-day retention policy](../../knowledge/proposal/design.md#L464), error records could expire before anyone replays them. | Inject a rejected edge, interrupt replay and verify that the run stays visibly incomplete until reconciliation succeeds. |
| **Unbounded storage and recovery time** | [G11–G13](../../knowledge/proposal/plan/tasks.csv#L51) require durable push events before replying. [G21](../../knowledge/proposal/plan/tasks.csv#L59) later caps partitions per run. Partition counts alone bound neither bytes nor a sustained backlog. | Stall the loader under continuous input. Measure stored bytes, acknowledgement latency and time to catch up. Verify every accepted event after restart. |

## Amount of work

I counted the [workbook tasks](../../knowledge/proposal/plan/tasks.csv) by milestone. **22 of the first 29 tasks belong to the generated-data milestone.** Most of the first phase builds shared machinery before the team proves one real source.

| Scope | Tasks | Small / medium / large |
|---|---:|---:|
| Phase 1, generator and platform | 22 | 8 / 13 / 1 |
| Phase 1, PostgreSQL and end-to-end test | 7 | 4 / 2 / 1 |
| Phase 2, deletes, publication, operations and polling migrations | 20 | 7 / 10 / 3 |
| Phases 3–5, push, bulk, Kafka, Spark and Delta | 16 | 4 / 10 / 2 |
| Later or unscheduled loaders and mapping UI | 3 | 0 / 2 / 1 |
| **Total** | **68** | **23 / 37 / 8** |

All 68 are marked *To do*. The [summary](../../knowledge/proposal/plan/summary.csv#L5) counts 21 gateway tasks. Its verification labels describe source checks. Thirty tasks are *Design only* and seven are *Not verifiable*. Even [L1](../../knowledge/proposal/plan/tasks.csv#L20), marked *Verified*, calls for a new graph loader. The inventory includes optional L5 and KS5, yet lacks explicit delivery tests for [priority sources](../../knowledge/context/meeting.txt#L7) Snowflake, S3 and Google Drive.

**Illustrative staffing scenario.** Suppose a small item takes 2 engineering days, a medium 5 and a large 10. That gives 119 person-days for phase 1 and 311 for the whole inventory. At five days a week with perfect parallelism, four dedicated engineers would need about 16 weeks for the inventory. Two would need about 31. These assumptions are mine. The workbook supplies no conversion, and the [radar’s roughly 20 days per connector](../../knowledge/context/connector-radar.md#L23) says little about shared infrastructure. The calculation excludes waiting, redesign and ongoing support. I would re-estimate from measured effort on G5–G7, L1 and the crash tests.

Include time to test the [agent-first requirement](../../knowledge/context/project-brief.md#global-vision) on self-managed ArangoDB and Cloud. The [setup example](../../knowledge/proposal/design.md#L38) assumes installed workers, credentials and kubectl. [G20](../../knowledge/proposal/contracts/pipeline-api.openapi.yaml#L6) covers inspection. Verify that an authorized agent can recognize when ArangoDB fits, recommend a loading method, design the graph, build a proof of concept and recover an incomplete run.

## Project management risks

1. **Competing definitions of the first release.** The [meeting](../../knowledge/context/meeting.txt#L17) prioritizes Spark, Kafka, flat files and JSONL with Link. [Slide 2](../../knowledge/proposal/vision.md#L26) highlights Databricks restart recovery. The [workbook](../../knowledge/proposal/plan/summary.csv#L28) starts with PostgreSQL and puts Kafka, Spark and Delta in phase 5. Hari and Ravi should agree on one release test and explicitly record what moves out. A PostgreSQL pass gives no evidence about a real Databricks workspace.
2. **Hidden dependencies.** Following every declared dependency of [M1](../../knowledge/proposal/plan/tasks.csv#L29) reaches neither G5–G6 nor the T1–T2 crash harness. [T1](../../knowledge/proposal/plan/tasks.csv#L22) puts PostgreSQL in phase 2 despite M1 being in phase 1. L1 requires replay tests from [C8](../../knowledge/proposal/plan/tasks.csv#L33) in phase 2. Bring those tests forward and correct the dependency list before scheduling parallel work.
3. **Contract rework.** [C5](../../knowledge/proposal/plan/tasks.csv#L6) needs an AMP mapping export that the author could not verify. The [example mapping](../../knowledge/proposal/design.md#L57) already fails the [draft schema](../../knowledge/proposal/contracts/mapping.schema.json#L7). It omits `graph` and uses an object where `nodes` requires an array. Test a real export before both the pipeline and loader teams build against it.
4. **One team becomes the bottleneck.** The [draft](../../knowledge/proposal/design.md#L501) gives Links the contracts, runtime, loader, reviews and eventual connector maintenance. The [meeting](../../knowledge/context/meeting.txt#L5) assigns Hari ownership but leaves [allocation, framework choice and the FedRAMP boundary](../../knowledge/context/meeting.txt#L21) open. Chandan should confirm actual capacity and resolve the boundary with Nils. Name reviewers and support owners before inviting more teams to ship.
5. **Premature migration.** [U8](../../knowledge/proposal/plan/tasks.csv#L48) and [M3](../../knowledge/proposal/plan/tasks.csv#L55) retire existing execution paths. Run old and new paths against isolated targets, compare graphs and restart positions, and rehearse rollback before either cutover. Include that overlap in the estimate.

**My decision point** would be one real source recovering from a lost acknowledgement with concurrent changes. Require matching vertices, edges, deletions and restart positions, plus a correct query result during the interruption. If the test fails, revise the guarantees and estimate before committing other teams to the shared runtime.
