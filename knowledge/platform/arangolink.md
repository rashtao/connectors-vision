# ArangoLink in kube-arangodb 1.4.8

[Platform evidence and revisions](README.md) · [StorageV2](storage-v2.md) · [Proposed extensions](../proposal/README.md)

**ArangoLink** appears as **Platform Links**, `ArangoPlatformLink` and `LinkV1`. The pinned service lets a client discover an installed connector, submit a unit of work, poll or cancel it and locate its files. The worker decides what the input means and what the files contain. The supplied example is a query against ArangoDB.

## What an agent can do

| Step | Client behavior | Evidence |
| --- | --- | --- |
| Find candidates | Read the gateway’s `/_inventory`. It lists Ready links by name from the namespace. The connector entry uses the CR description and type in `version`. | [Gateway inventory](../../input/libs/kube-arangodb/pkg/deployment/resources/config_map_gateway.go#L143), [entry builder](../../input/libs/kube-arangodb/integrations/inventory/v1/definition/inventory.go#L99) |
| Inspect one | Resolve its configured route and call `GetInfo`, e.g. `GET /link/aql-link/info`. Read `info` for description, tags, input and output JSON Schema strings, example input/output pairs and expected files. Check that the worker has registered. | [LinkInfo](../../input/libs/kube-arangodb/integrations/link/v1/definition/info.proto), [route example](../../input/libs/kube-arangodb-test/tests/links/aql/aql-link/templates/route.yaml) |
| Submit | Construct connector-specific input. `CreateJob` takes bytes, optional timeout and integer priority. For HTTP `POST /link/<name>/job`, encode the bytes using protobuf JSON (base64). Save the returned ID. Creation stores the bytes without validating the published schema. | [External contract](../../input/libs/kube-arangodb/integrations/link/v1/definition/external.proto), [creation](../../input/libs/kube-arangodb/integrations/link/v1/implementation_external.go) |
| Follow or stop | `GetJob` via `GET …/job/{id}` returns the job. Inspect the newest status and description. `ListJobs` via `GET …/job` accepts an optional state filter. `CancelJob` via `POST …/job/{id}/cancel` changes a queued or claimed job’s state. | [Status accessor](../../input/libs/kube-arangodb/integrations/link/v1/definition/job.go), [cancellation](../../input/libs/kube-arangodb/integrations/link/v1/store.go#L362) |
| Consume | Wait for `FINISHED`. Use the job’s `result` prefix with a separately configured [StorageV2 client](storage-v2.md#reading-link-results). Parse according to the worker’s published format. | [AQL gateway test](../../input/libs/kube-arangodb-test/tests/cases/aranged/gateway/aql_link.test.go) |

The sample route rewrites `/link/<release>/` to `/_integration/connector/v1/`. The [external protobuf](../../input/libs/kube-arangodb/integrations/link/v1/definition/external.proto) defines that destination. Inventory alone does not provide the full schema or prove the route, pod, credentials and upstream source work. The [operator handler](../../input/libs/kube-arangodb/pkg/handlers/platform/link/handler.go) checks the spec. The gateway test separately waits for routing, inventory and containers.

## Job state and reliability

Use the [wire enum](../../input/libs/kube-arangodb/integrations/link/v1/definition/job.proto) and [transition rules](../../input/libs/kube-arangodb/integrations/link/v1/store.go#L416). The [jobs guide](../../input/libs/kube-arangodb/docs/platform/links/jobs.md) uses Scheduled, Running and Completed, which are absent from this enum.

| Wire state | Meaning and allowed next steps |
| --- | --- |
| `JOB_STATE_TODO` | Created and queued. Pickup moves it to `PENDING`. Cancellation is possible. |
| `JOB_STATE_PENDING` | Claimed. The worker may send further `PENDING` descriptions or report `FINISHED`, `FAILED` or `CANCELLED`. The caller may cancel. |
| `JOB_STATE_FINISHED`, `JOB_STATE_FAILED`, `JOB_STATE_CANCELLED` | Terminal. Further status changes are rejected. Cancellation requires worker cooperation to interrupt ongoing source operations. |

- **Queue.** [Job storage](../../input/libs/kube-arangodb/integrations/link/v1/store.go#L41) uses MetaV1 keys grouped by link, state, inverse priority and time-prefixed ID. Higher priorities come first, negative priorities sort like zero, and ties favor older jobs. [Priority tests](../../input/libs/kube-arangodb/integrations/link/v1/priority_test.go) cover that intent.
- **Claim.** [Pickup](../../input/libs/kube-arangodb/integrations/link/v1/store.go#L291) uses [MetaV1 Move](../../input/libs/kube-arangodb/integrations/meta/v1/impl.go#L240) to claim a queued entry. It then sets the handler ID, status and result prefix with a revision check. The state bucket is authoritative and the newest ten statuses are retained per job. A successful claim says nothing about whether a downstream database write succeeded.
- **Recovery.** The [handler heartbeat](../../input/libs/kube-arangodb/integrations/link/v1/handler.go) refreshes a per-instance key every 30 seconds with a one-minute TTL. The pinned Link code shows no automatic reclaim on expiry, timeout enforcement or owner check in [status updates](../../input/libs/kube-arangodb/integrations/link/v1/store.go#L345). A restarted pod alone does not ensure job recovery. Compare task G5.
- **Scale and retention.** [Lookup and listing](../../input/libs/kube-arangodb/integrations/link/v1/store.go#L209) enumerate keys, with lookup matching a job ID suffix. The external API has no pagination, job deletion or idempotency key. Retrying an ambiguous submission can create another job. The ten-status cap does not bound job count or file retention.

## Building and operating a worker

1. Deploy the worker as an independent Kubernetes workload. [ArangoPlatformLink](../../input/libs/kube-arangodb/pkg/apis/platform/v1beta1/link_spec.go) supports `Active` polling, description, deployment and route references. The example uses separate [Deployment](../../input/libs/kube-arangodb-test/tests/links/aql/aql-link/templates/deployment.yaml), [Service](../../input/libs/kube-arangodb-test/tests/links/aql/aql-link/templates/service.yaml), [Link](../../input/libs/kube-arangodb-test/tests/links/aql/aql-link/templates/link.yaml) and [route](../../input/libs/kube-arangodb-test/tests/links/aql/aql-link/templates/route.yaml) manifests. Set resources, replicas and health monitoring on the workload.
2. Use the deployment label and the example’s integration labels for Link v1, Meta v1, AuthN v1 and Storage v2. The [profile](../../input/libs/kube-arangodb-test/tests/links/aql/aql-link/templates/profile.yaml) supplies `INTEGRATION_LINK_V1_CONNECTOR_ID`. Keep a distinct stable ID per logical queue, shared by its replicas. The [service registration](../../input/libs/kube-arangodb/pkg/integrations/link_v1.go) requires that ID and `INTEGRATION_SERVICE_ADDRESS`.
3. Connect to the sidecar using [LinkV1Internal](../../input/libs/kube-arangodb/integrations/link/v1/definition/internal.proto). Retry `UpdateInfo` at startup. [Health](../../input/libs/kube-arangodb/integrations/link/v1/implementation.go) depends on in-memory metadata, so re-register after sidecar replacement. Publish examples that explain when to use the connector and how to interpret files.
4. Poll `PickUpJob`. An empty ID means no work. Fetch `GetJob`, validate the input, execute within the supplied timeout and check cancellation between batches. Report progress through `UpdateJobStatus`. Keep durable outputs in storage. The [building guide](../../input/libs/kube-arangodb/docs/platform/links/building.md) also covers direct Helm installation and managed chart deployment.
5. Use `UploadFile` for one file or client-streaming `BatchUploadFiles` for multiple files. Start each file with a job ID and a new name, then send its remaining chunks. A name change or stream end closes a file. Check the final response before reporting success. [Upload implementation](../../input/libs/kube-arangodb/integrations/link/v1/implementation_internal.go#L70) returns bytes and checksum per file. A file receipt is distinct from a graph loader acknowledgement.

## Example and limits of the evidence

The [AQL worker](../../input/libs/kube-arangodb-test/tests/links/aql/main.go#L102) accepts `query` and optional `bindVars`. It calls `QueryBatch`, streams numbered JSONL files and reports completion. Its defaults are five seconds between polls and 1,000 rows per batch. The [test](../../input/libs/kube-arangodb-test/tests/cases/aranged/gateway/aql_link.test.go) sets five rows per batch, submits a ten-row query using protobuf JSON and counts decoded rows across stored files. The [inventory test](../../input/libs/kube-arangodb-test/tests/cases/aranged/gateway/inventory_family.test.go) covers appearance and removal.

These examples show how to implement an agent-callable tool. They leave product selection, installation from scratch, appropriate access for an ordinary tenant, graph design and automated proof-of-concept construction untested. The example uses privileged test credentials. Check [version-specific access controls](README.md#version-differences) before drawing deployment conclusions.
