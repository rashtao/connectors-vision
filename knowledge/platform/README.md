# Platform evidence

[Collection index](../README.md) · [ArangoLink and StorageV2 recap](recap.md) · [ArangoLink capabilities and worker guide](arangolink.md) · [StorageV2 operations and configuration](storage-v2.md)

The local baseline is the pair of submodules tracked under [input/libs](../../input/libs/). These notes summarize code, documentation and test cases by inspection. They describe the checked-out interfaces and test expectations. They do not establish which features are deployed in a customer cluster.

## Where the existing path ends

An installed Link can describe its tool, accept a job and return a prefix for result files. In the example, an agent requests an AQL query and reads JSONL from StorageV2. In the proposal, a different worker would consume committed files, write the graph and acknowledge the write so a cursor could advance. These are separate completion conditions.

| Capability | Evidence at 1.4.8 | Related proposal or task |
| --- | --- | --- |
| Discover and select a tool | [Ready entries and per-worker descriptions](arangolink.md#what-an-agent-can-do), schemas, examples and file hints | [Worker capabilities](../proposal/contracts/link_sync.proto) add role, modes, deletes, partitions and contract versions. G4 |
| Configure the workload | [Active Link registration](../../input/libs/kube-arangodb/pkg/apis/platform/v1beta1/link_spec.go) plus an independently deployed worker and route | [Pipeline CRD](../proposal/contracts/arangoplatformpipeline-crd.yaml), schedule, scope, source credentials, target and mapping. G1–G3 |
| Execute a job | [Per-link queue, priority, claim, status, cancellation and heartbeat](arangolink.md#job-state-and-reliability) | Expiry handling, timeout enforcement, ownership checks and typed progress. G5 |
| Move the data | [File uploads](../../input/libs/kube-arangodb/integrations/link/v1/implementation_internal.go) and [object reads](storage-v2.md#reading-link-results) | Direct writer grants, committed partitions, loader job, backpressure and retention. G6, G15, G21 |
| Keep a graph current | The [AQL test](../../input/libs/kube-arangodb-test/tests/cases/aranged/gateway/aql_link.test.go) ends by counting query rows in files. Link V1 exposes no graph sync checkpoint. | Loader writes, acknowledgements, delete/sweep, epoch publication and replay. L1–L4, G7–G10 |
| Monitor and govern | Ten statuses per job, state-filtered job lists, [StorageV2 policy checks](storage-v2.md#object-api-and-permissions) in the central path | Pipeline permissions, runs, metrics, errors and [read-only pipeline API](../proposal/contracts/pipeline-api.openapi.yaml). G9, G10, G17, G19, G20 |

Task IDs refer to the [draft workbook export](../proposal/plan/tasks.csv). The local repositories cover the platform and tests. Claims about Universal Connector, Virtual Graph and AonA come from the supplied proposal unless separately attributed.

## Version differences

| Source | Revision and interpretation |
| --- | --- |
| [kube-arangodb](../../input/libs/kube-arangodb/) | `04ff2e550bd4ffe5e55ff4ce44165887154be7c7`, tag `1.4.8` |
| [kube-arangodb-test](../../input/libs/kube-arangodb-test/) | `35df82d731fd543b60d2dac17aa9defe3b870aa7`, tag `1.4.8` |
| [Original repository guide](../../input/libs/AGENTS.md) | Says 1.4.6 and points to older test paths. The links here use the checked-out files. |
| [Workbook summary, row 26](../proposal/plan/summary.csv) | Cites `58b9052` on 2026-12-17. This later kube-arangodb commit is in the local Git history. It includes `8d5e535`, referenced by G6 and G19. Neither commit is in the pinned tag. |

**Link access control.** The pinned [service](../../input/libs/kube-arangodb/integrations/link/v1/implementation.go) registers both services and the [sidecar settings](../../input/libs/kube-arangodb/pkg/integrations/sidecar/integration.link.v1.go) describe gateway authentication and network policy. At `58b9052` a separate external handler registers the consumer API. The sidecar configures authentication for authenticated deployments and enables per-link authorization in that configuration with central services. The five actions cover create, get, list, cancel and info. Check enforcement and deployment mode before relying on G19. Storage permissions are separate.

**Unchanged contracts.** Comparing the pinned tag with `58b9052` shows no change to the Link V1 or StorageV2 protobufs or the Link job store and heartbeat. The proposal’s `RegisterWorker` and `UpdateJobStatusWithProgress` appear as “Today” in the [design table](../proposal/design.md#job-and-worker). The [actual worker contract](../../input/libs/kube-arangodb/integrations/link/v1/definition/internal.proto) provides `UpdateInfo` and `UpdateJobStatus`. The draft services are separate.

To inspect the workbook revision without changing the checkout, run from the project root.

```sh
git submodule status
git -C input/libs/kube-arangodb diff 04ff2e55 58b9052 -- integrations/link/v1 integrations/storage/v2 pkg/integrations/link_v1.go pkg/integrations/sidecar/integration.link.v1.go
git -C input/libs/kube-arangodb show 58b9052:integrations/link/v1/rbac.go
```

For the authors’ intended architecture, see the [Link design](../../input/libs/kube-arangodb/design/platform/links/) and [storage authorization design](../../input/libs/kube-arangodb/design/rbac/storage.md). Use the pinned code to resolve discrepancies about wire behavior.
