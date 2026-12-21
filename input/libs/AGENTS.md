# Existing platform

This directory contains git submodules containing Kube ArangoDB and related tests.

## `ArangoLink`

ArangoLink is called Platform Links in these repositories, with the Kubernetes resource ArangoPlatformLink.

### 1. Implementation

      Under .input/lib/kube-arangodb/

       Path                                               Purpose
      ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
       integrations/link/v1/                              Core Link service implementation
      ─────────────────────────────────────────────────  ──────────────────────────────────
       integrations/link/v1/implementation.go             Shared implementation
      ─────────────────────────────────────────────────  ──────────────────────────────────
       integrations/link/v1/implementation_external.go    Consumer-facing API
      ─────────────────────────────────────────────────  ──────────────────────────────────
       integrations/link/v1/implementation_internal.go    Connector-facing API
      ─────────────────────────────────────────────────  ──────────────────────────────────
       integrations/link/v1/store.go                      Job storage
      ─────────────────────────────────────────────────  ──────────────────────────────────
       integrations/link/v1/definition/                   Protobuf and gRPC contracts
      ─────────────────────────────────────────────────  ──────────────────────────────────
       pkg/integrations/link_v1.go                        Integration registration
      ─────────────────────────────────────────────────  ──────────────────────────────────
       pkg/integrations/sidecar/integration.link.v1.go    Sidecar configuration
      ─────────────────────────────────────────────────  ──────────────────────────────────
       pkg/handlers/platform/link/                        Kubernetes operator handlers
      ─────────────────────────────────────────────────  ──────────────────────────────────
       pkg/apis/platform/v1beta1/link*.go                 Kubernetes resource types
      ─────────────────────────────────────────────────  ──────────────────────────────────
       pkg/crd/crds/platform-link.yaml                    CRD definition


### 2. Documentation

  Under .input/lib/kube-arangodb/

   Path                                                                   Contents
  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   docs/platform/links.md                                                 Overview and quick start
  ─────────────────────────────────────────────────────────────────────  ───────────────────────────────────────────
   docs/platform/links/building.md                                        How to build a connector
  ─────────────────────────────────────────────────────────────────────  ───────────────────────────────────────────
   docs/platform/links/api.md                                             External and internal API reference
  ─────────────────────────────────────────────────────────────────────  ───────────────────────────────────────────
   docs/platform/links/jobs.md                                            Job lifecycle and results
  ─────────────────────────────────────────────────────────────────────  ───────────────────────────────────────────
   docs/platform/links/crd.md                                             Kubernetes resources and routing examples
  ─────────────────────────────────────────────────────────────────────  ───────────────────────────────────────────
   docs/api/ArangoPlatformLink.V1Beta1.md                                 Generated CRD reference
  ─────────────────────────────────────────────────────────────────────  ───────────────────────────────────────────
   design/platform/links/ (./lib/kube-arangodb/design/platform/links/)    Architecture and design documents



### 3. Usage examples

  Under .input/lib/kube-arangodb-test/

   Path                                                                              Contents
  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   tests/links/aql/README.md                                                         AQL Link usage and configuration
  ────────────────────────────────────────────────────────────────────────────────  ───────────────────────────────────────────
   tests/links/aql/main.go                                                           Complete example connector implementation
  ────────────────────────────────────────────────────────────────────────────────  ───────────────────────────────────────────
   tests/links/aql/aql-link/ (./lib/kube-arangodb-test/tests/links/aql/aql-link/)    Example Helm chart
  ────────────────────────────────────────────────────────────────────────────────  ───────────────────────────────────────────
   tests/links/aql/aql-link/templates/link.yaml                                      Link registration
  ────────────────────────────────────────────────────────────────────────────────  ───────────────────────────────────────────
   tests/links/aql/aql-link/templates/route.yaml                                     Gateway routing
  ────────────────────────────────────────────────────────────────────────────────  ───────────────────────────────────────────
   tests/links/aql/aql-link/templates/deployment.yaml                                Deployment and sidecar configuration
  ────────────────────────────────────────────────────────────────────────────────  ───────────────────────────────────────────
   tests/cases/aranged/styled/gateway/link/link.go                                   End-to-end consumer usage example
  ────────────────────────────────────────────────────────────────────────────────  ───────────────────────────────────────────
   tests/cases/aranged/styled/gateway/inventory_link.go                              Link inventory and discovery tests


## StorageV2

StorageV2 is the platform's object storage service, exposed through gRPC and configured through ArangoPlatformStorage. Both submodules are pinned to version 1.4.6.

### 1. Implementation

  Under .input/lib/kube-arangodb/

   Path                                                       Purpose
  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   integrations/storage/v2/                                   Core StorageV2 implementation
  ─────────────────────────────────────────────────────────  ─────────────────────────────────────────────────────────────
   integrations/storage/v2/storage.go                         gRPC service implementation and authorization
  ─────────────────────────────────────────────────────────  ─────────────────────────────────────────────────────────────
   integrations/storage/v2/definition/storage.proto           StorageV2 API contract
  ─────────────────────────────────────────────────────────  ─────────────────────────────────────────────────────────────
   integrations/storage/v2/definition/helpers.go              Client helpers for uploading, downloading and listing files
  ─────────────────────────────────────────────────────────  ─────────────────────────────────────────────────────────────
   integrations/storage/v2/configuration.go                   Service configuration
  ─────────────────────────────────────────────────────────  ─────────────────────────────────────────────────────────────
   integrations/storage/v2/object.go                          Storage backend creation from Kubernetes resources
  ─────────────────────────────────────────────────────────  ─────────────────────────────────────────────────────────────
   integrations/storage/v2/shared/io.go                       Shared storage interface
  ─────────────────────────────────────────────────────────  ─────────────────────────────────────────────────────────────
   integrations/storage/v2/shared/s3/                         S3-compatible backend
  ─────────────────────────────────────────────────────────  ─────────────────────────────────────────────────────────────
   integrations/storage/v2/shared/gcs/                        Google Cloud Storage backend
  ─────────────────────────────────────────────────────────  ─────────────────────────────────────────────────────────────
   integrations/storage/v2/shared/abs/                        Azure Blob Storage backend
  ─────────────────────────────────────────────────────────  ─────────────────────────────────────────────────────────────
   pkg/integrations/storage_v2.go                             Integration registration
  ─────────────────────────────────────────────────────────  ─────────────────────────────────────────────────────────────
   pkg/integrations/sidecar/integration.storage.v2.go         Sidecar configuration
  ─────────────────────────────────────────────────────────  ─────────────────────────────────────────────────────────────
   pkg/sidecar/register.sidecar.storagev2.go                  Sidecar registration
  ─────────────────────────────────────────────────────────  ─────────────────────────────────────────────────────────────
   pkg/deployment/resources/internal_sidecar_storage_v2.go    Internal sidecar deployment
  ─────────────────────────────────────────────────────────  ─────────────────────────────────────────────────────────────
   pkg/handlers/platform/storage/                             Kubernetes operator handlers
  ─────────────────────────────────────────────────────────  ─────────────────────────────────────────────────────────────
   pkg/apis/platform/v1beta1/storage.go                       Kubernetes resource definition


## 2. Documentation

  Under .input/lib/kube-arangodb/

   Path                                                                                                  Contents
  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   docs/integration/storage.v2.md                                                                        StorageV2 service, configuration and RBAC permissions
  ────────────────────────────────────────────────────────────────────────────────────────────────────  ───────────────────────────────────────────────────────
   docs/integration-sidecar.md (./lib/kube-arangodb/docs/integration-sidecar.md#storage-v2)              Enabling StorageV2 through sidecar labels
  ────────────────────────────────────────────────────────────────────────────────────────────────────  ───────────────────────────────────────────────────────
   docs/platform/storage.md                                                                              Platform storage overview
  ────────────────────────────────────────────────────────────────────────────────────────────────────  ───────────────────────────────────────────────────────
   docs/api/ArangoPlatformStorage.V1Beta1.md                                                             Generated CRD reference
  ────────────────────────────────────────────────────────────────────────────────────────────────────  ───────────────────────────────────────────────────────
   docs/platform/storage/seaweedfs.md                                                                    SeaweedFS configuration
  ────────────────────────────────────────────────────────────────────────────────────────────────────  ───────────────────────────────────────────────────────
   docs/platform/storage/minio.md                                                                        MinIO configuration
  ────────────────────────────────────────────────────────────────────────────────────────────────────  ───────────────────────────────────────────────────────
   docs/platform/storage/s3.md                                                                           Amazon S3 configuration
  ────────────────────────────────────────────────────────────────────────────────────────────────────  ───────────────────────────────────────────────────────
   docs/platform/storage/gcs.md                                                                          Google Cloud Storage configuration
  ────────────────────────────────────────────────────────────────────────────────────────────────────  ───────────────────────────────────────────────────────
   docs/platform/storage/azure_blob_storage.md                                                           Azure Blob Storage configuration
  ────────────────────────────────────────────────────────────────────────────────────────────────────  ───────────────────────────────────────────────────────
   docs/platform/links/api.md (./lib/kube-arangodb/docs/platform/links/api.md#accessing-result-files)    Accessing ArangoLink result files
  ────────────────────────────────────────────────────────────────────────────────────────────────────  ───────────────────────────────────────────────────────
   design/rbac/storage.md                                                                                Storage authorization design


### 3. Usage examples

  ### Integration and end-to-end tests

  Under .input/lib/kube-arangodb-test/

   Path                                                                                              Contents
  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   tests/cases/aranged/styled/integration/storage/v2/start.go                                        Complete StorageV2 client example covering initialization, upload, metadata, download and deletion
  ────────────────────────────────────────────────────────────────────────────────────────────────  ────────────────────────────────────────────────────────────────────────────────────────────────────
   tests/cases/aranged/styled/integration/storage/v2/central.go                                      Central StorageV2 service tests
  ────────────────────────────────────────────────────────────────────────────────────────────────  ────────────────────────────────────────────────────────────────────────────────────────────────────
   tests/cases/aranged/styled/gateway/link/link.go                                                   Listing and downloading ArangoLink job results
  ────────────────────────────────────────────────────────────────────────────────────────────────  ────────────────────────────────────────────────────────────────────────────────────────────────────
   tests/links/aql/README.md (./lib/kube-arangodb-test/tests/links/aql/README.md#reading-results)    Short example of reading results through StorageV2
  ────────────────────────────────────────────────────────────────────────────────────────────────  ────────────────────────────────────────────────────────────────────────────────────────────────────
   tests/utils/helpers/platform_storage.go                                                           Waiting for platform storage readiness
  ────────────────────────────────────────────────────────────────────────────────────────────────  ────────────────────────────────────────────────────────────────────────────────────────────────────
   tests/cases/aranged/styled/resources/arango/platform/storage/create.go                            Platform storage resource creation

### Production usage and deployment examples

  Under .input/lib/kube-arangodb/

   Path                                                                                                                               Contents
  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   integrations/link/v1/implementation_internal.go                                                                                    How ArangoLink uploads result files through StorageV2
  ─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────  ───────────────────────────────────────────────────────
   integrations/storage/v2/storage_test.go                                                                                            Storage service tests
  ─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────  ───────────────────────────────────────────────────────
   pkg/util/tests/integration/storage_v2.go                                                                                           Integration test utilities
  ─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────  ───────────────────────────────────────────────────────
   chart/arango-deployment/templates/storage/seaweedfs/ (./lib/kube-arangodb/chart/arango-deployment/templates/storage/seaweedfs/)    SeaweedFS deployment manifests
  ─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────  ───────────────────────────────────────────────────────
   chart/arango-deployment/templates/storage/ (./lib/kube-arangodb/chart/arango-deployment/templates/storage/)                        All supported storage deployment examples

