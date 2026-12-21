# ArangoLink and StorageV2 at a glance

**ArangoLink coordinates jobs. StorageV2 stores files.** Together they let an agent discover an installed tool, submit work and retrieve results. The worker supplies the connector logic. Keeping a graph in sync requires additional orchestration and a loader.

This recap covers [kube-arangodb](../../input/libs/kube-arangodb/) `04ff2e55` and [kube-arangodb-test](../../input/libs/kube-arangodb-test/) `35df82d7`, both tagged **1.4.8**. It reflects code and test inspection. Availability and permissions in a particular cloud deployment remain unverified.

## What an agent can do

The [AQL worker](../../input/libs/kube-arangodb-test/tests/links/aql/main.go#L102) runs a query against ArangoDB and writes numbered JSONL files. The [gateway test](../../input/libs/kube-arangodb-test/tests/cases/aranged/gateway/aql_link.test.go#L117) submits `FOR i IN 1..10 RETURN i` with a five-row batch size and checks for ten decoded rows across the files.

1. **Find a tool.** Check [gateway inventory](../../input/libs/kube-arangodb/pkg/deployment/resources/config_map_gateway.go#L143) at `/_inventory` for Ready Links. Call [`GetInfo`](../../input/libs/kube-arangodb/integrations/link/v1/definition/info.proto) on the configured route for the worker’s description, tags, input and output schemas, examples and expected files.
2. **Submit and monitor.** Use the [Link API](../../input/libs/kube-arangodb/integrations/link/v1/definition/external.proto) over gRPC or HTTP. Save the ID from `CreateJob`, poll `GetJob`, list jobs by state or cancel queued or claimed work.
3. **Wait for `JOB_STATE_FINISHED`.** [Pickup](../../input/libs/kube-arangodb/integrations/link/v1/store.go#L291) assigns `/links/<link-id>/<job-id>/` before execution. A path alone says nothing about completeness. Failed or cancelled jobs can leave partial files.
4. **Read the results.** Use a separately authorized [StorageV2 gRPC client](../../input/libs/kube-arangodb/integrations/storage/v2/storage.go#L72) to list the job’s `result` prefix and read each object. The service registers no HTTP routes. Interpret the bytes according to the worker’s format.

## ArangoLink capabilities and limits

| Feature | What the platform provides | What the operator or worker must handle |
| --- | --- | --- |
| Deployment | [`ArangoPlatformLink`](../../input/libs/kube-arangodb/pkg/apis/platform/v1beta1/link_spec.go) supports active polling and references a deployment and route. | Deploy the [worker and route](../../input/libs/kube-arangodb-test/tests/links/aql/aql-link/templates/) separately. [Ready](../../input/libs/kube-arangodb/pkg/handlers/platform/link/handler.go) checks the spec. Verify connectivity and credentials independently. |
| Worker registration | The [worker API](../../input/libs/kube-arangodb/integrations/link/v1/definition/internal.proto) lets a worker publish its description with `UpdateInfo`, poll for jobs, report status and upload files. | Register again after sidecar replacement. The [sidecar](../../input/libs/kube-arangodb/integrations/link/v1/implementation.go) keeps the description in memory and uses it for health checks. |
| Job execution | [MetaV1 stores a queue per Link](../../input/libs/kube-arangodb/integrations/link/v1/store.go). Higher priorities go first, then older jobs. Workers claim `TODO` jobs as `PENDING` and report `FINISHED`, `FAILED` or `CANCELLED`. | Validate input and enforce deadlines. [Creation](../../input/libs/kube-arangodb/integrations/link/v1/implementation_external.go) stores raw input and the requested timeout. Workers must interrupt ongoing work after cancellation. |
| Monitoring and recovery | The [job store](../../input/libs/kube-arangodb/integrations/link/v1/store.go#L345) retains the latest ten statuses. Each [handler](../../input/libs/kube-arangodb/integrations/link/v1/handler.go) refreshes a one-minute heartbeat every 30 seconds. | Detect stuck jobs and reconcile retries. Link lacks automatic reclaim on expiry, owner checks on status updates and a submission idempotency key. Retrying can duplicate work. |

## StorageV2 capabilities and limits

| Feature | What the platform provides | What the operator or worker must handle |
| --- | --- | --- |
| Backends | [StorageV2](../../input/libs/kube-arangodb/integrations/storage/v2/configuration.go) supports S3, Google Cloud Storage and Azure Blob Storage. [MinIO](../../input/libs/kube-arangodb/docs/platform/storage/minio.md) and [SeaweedFS](../../input/libs/kube-arangodb/docs/platform/storage/seaweedfs.md) use the S3 interface. | Configure [platform storage](../../input/libs/kube-arangodb/integrations/storage/v2/object.go), bucket, prefix and credentials. Using S3 for results does not provide an S3 ingestion connector. |
| Object operations | The [API](../../input/libs/kube-arangodb/integrations/storage/v2/definition/storage.proto) initializes storage, streams reads and writes, lists by prefix, returns size and modification time, and deletes individual objects. | [Link uploads](../../input/libs/kube-arangodb/integrations/link/v1/implementation_internal.go#L70) return bytes and a checksum per file. Even a streamed batch closes each file separately. Define how to verify a complete set and clean up partial or expired results. |
| Access control | [Central registration](../../input/libs/kube-arangodb/pkg/sidecar/register.sidecar.storagev2.go) applies [role-based checks](../../input/libs/kube-arangodb/integrations/storage/v2/rbac.go) to object operations by path or prefix. [Local registration](../../input/libs/kube-arangodb/pkg/integrations/storage_v2.go) constructs the base service. | Verify enforcement and grant readers list and read access to the intended results. Check Link access separately. The [1.4.8 sidecar](../../input/libs/kube-arangodb/pkg/integrations/sidecar/integration.link.v1.go) relies on gateway authentication. [Per-Link authorization](README.md#version-differences) appears in the later revision `58b9052` under specific deployment settings. |

## Where a graph load needs more work

For a proof of concept, the AQL example demonstrates how to retrieve query results with privileged test credentials. For recurring ingestion, **a finished job records the worker’s report of success**. Neither API confirms that vertices and edges were written or that a source cursor can safely advance.

The [meeting](../context/meeting.txt) prioritizes integrating existing loaders with ArangoLink. Scheduling, batch commits, graph mapping, loader acknowledgements, checkpoints and retention appear in [Hari’s draft tasks](../proposal/plan/tasks.csv) G2–G3, G6–G8, L1 and G15. These remain proposed extensions to the interfaces reviewed here.

See the [ArangoLink worker guide](arangolink.md) and [StorageV2 operations guide](storage-v2.md) for implementation details.
