# StorageV2 in kube-arangodb 1.4.8

[Platform evidence and revisions](README.md) · [ArangoLink](arangolink.md)

StorageV2 is the object service behind Link result files, also called FileStore. Link stores job metadata through MetaV1. StorageV2 holds the output bytes. Configuring an S3 backend for this service does not establish support for ingesting a customer’s S3 data into a graph. Google Cloud Storage and Google Drive are also separate integration targets.

## Reading Link results

1. Wait for `JOB_STATE_FINISHED`. [Pickup](../../input/libs/kube-arangodb/integrations/link/v1/store.go#L291) sets `result` to `/links/<link-id>/<job-id>/` before execution. A prefix can exist while work is incomplete or after a failure.
2. Use an authorized StorageV2 gRPC client against the deployment that holds the files. A Link HTTP response supplies the prefix. The [service](../../input/libs/kube-arangodb/integrations/storage/v2/storage.go#L72) registers gRPC and its HTTP gateway method adds no routes.
3. List the prefix and use each returned object path for reading. The [Go helpers](../../input/libs/kube-arangodb/integrations/storage/v2/definition/helpers.go) provide `List(ctx, client, job.GetResult())` and `Receive(ctx, client, obj.GetPath().GetPath(), writer)`. `List` collects all objects in memory. Consume the underlying stream directly for large listings.
4. Interpret files using the connector’s `GetInfo` and format. The [AQL worker](../../input/libs/kube-arangodb-test/tests/links/aql/main.go#L146) writes `result.0000000.jsonl` and so on. Order those files by batch number if order matters and parse one JSON value per line. Other connectors can name or encode their files differently.

The [gateway example](../../input/libs/kube-arangodb-test/tests/cases/aranged/gateway/aql_link.test.go) obtains a StorageV2 client separately from the token used for the job request. A client with HTTP-only access needs a way to perform the result read.

## Object API and permissions

[Protobuf](../../input/libs/kube-arangodb/integrations/storage/v2/definition/storage.proto) · [Service methods](../../input/libs/kube-arangodb/integrations/storage/v2/storage.go#L84) · [Role-based authorization wrapper](../../input/libs/kube-arangodb/integrations/storage/v2/rbac.go)

| RPC | Behavior | Permission when enforced |
| --- | --- | --- |
| `Init` | Initialize the backend, with an optional create flag | `storage:Init` on the empty resource |
| `WriteObject` | One client stream per object. Give the path on the first message. Later chunks can omit it or repeat it unchanged. Close and check bytes and checksum. | `storage:WriteObject` on the path |
| `ReadObject` | Server stream of byte chunks. Consume through end of stream. | `storage:ReadObject` on the path |
| `HeadObject` | Return size and last update time | `storage:HeadObject` on the path |
| `ListObjects` | Server stream of batches of paths and metadata matching a prefix | `storage:ListObjects` on the prefix |
| `DeleteObject` | Delete an individual object | `storage:DeleteObject` on the path |

Use `Send` or `SendFile` for direct Go uploads. Link workers can delegate file writes to [the Link sidecar](../../input/libs/kube-arangodb/integrations/link/v1/implementation_internal.go#L100), which closes a separate StorageV2 stream for each file. A successful response covers object storage. The interface defines no multi-file transaction, batch manifest, append log, graph write, cursor update, publication step or automatic deletion on acknowledgement.

## Configuration and operations

- **Provisioning.** The [platform guide](../../input/libs/kube-arangodb/docs/platform/storage.md) calls for an `ArangoPlatformStorage` with the deployment’s name. Check [the resource fields](../../input/libs/kube-arangodb/docs/api/ArangoPlatformStorage.V1Beta1.md) and wait for Ready. The [test helper](../../input/libs/kube-arangodb-test/tests/utils/helpers/platform_storage.go) illustrates that wait.
- **Backends.** [Configuration](../../input/libs/kube-arangodb/integrations/storage/v2/configuration.go) selects [S3](../../input/libs/kube-arangodb/docs/platform/storage/s3.md), [GCS](../../input/libs/kube-arangodb/docs/platform/storage/gcs.md) or [Azure Blob Storage](../../input/libs/kube-arangodb/docs/platform/storage/azure_blob_storage.md). [MinIO](../../input/libs/kube-arangodb/docs/platform/storage/minio.md) and [SeaweedFS](../../input/libs/kube-arangodb/docs/platform/storage/seaweedfs.md) are S3-compatible options. [Resource binding](../../input/libs/kube-arangodb/integrations/storage/v2/object.go) resolves backend settings, bucket, prefix and secret references. [Chart examples](../../input/libs/kube-arangodb/chart/arango-deployment/templates/storage/) show deployment configuration.
- **Sidecar.** Set `profiles.arangodb.com/deployment` to the deployment name and `integration.profiles.arangodb.com/storage: v2` as in the [label guide](../../input/libs/kube-arangodb/docs/integration-sidecar.md#L114). The [sidecar configuration](../../input/libs/kube-arangodb/pkg/integrations/sidecar/integration.storage.v2.go) validates readiness and rejects cross-namespace secret mounts. Keep credentials in the appropriate secrets.
- **Access.** [Central registration](../../input/libs/kube-arangodb/pkg/sidecar/register.sidecar.storagev2.go) checks the central-services flag and bucket configuration, then applies `WithRBAC`. [Local integration registration](../../input/libs/kube-arangodb/pkg/integrations/storage_v2.go) constructs the base service. Verify which path the client uses and what policies are enforced. For a reader, scope list and read to the intended result prefix and files. Add head only if needed. See [policy example](../../input/libs/kube-arangodb/docs/integration/storage.v2.md).
- **Lifecycle.** Decide who retains and deletes partial and completed results. The draft’s `keepResults`, backpressure, event offsets and short-lived batch credentials require logic beyond these six RPCs. See [tasks](../proposal/plan/tasks.csv) G6, G12, G15 and G21.

## Test references

[Object operations and listings](../../input/libs/kube-arangodb/integrations/storage/v2/storage_test.go) · [Permission unit tests](../../input/libs/kube-arangodb/integrations/storage/v2/rbac_test.go) · [Central permission-denial scenarios](../../input/libs/kube-arangodb-test/tests/cases/aranged/integration/rbac_negative.test.go) · [Platform storage resource tests](../../input/libs/kube-arangodb-test/tests/cases/aranged/platform/storage_resource.test.go)

The source describes expected behavior. No live backend or cluster was exercised for this collection.
