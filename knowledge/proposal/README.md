# Hari’s connectivity proposal

[Collection index](../README.md) · [Deck](vision.md) · [Design](design.md) · [Task list](plan/tasks.csv) · [Platform baseline](../platform/README.md)

The [project brief](../context/project-brief.md) identifies this as an inception proposal. The deck’s “Decision” labels and the design’s [Decisions](design.md#decisions) express choices within that draft. The [meeting record](../context/meeting.txt) separately records executive direction and pending confirmations.

## Where to look

| Topic | Source |
| --- | --- |
| Customer problems, ingest, ad hoc agent access and virtual graph | [Slides 2–3](vision.md#2-what-is-broken-today), including slide 3’s speaker note |
| Existing projects, proposed ownership and vendor options | [Slides 4–11](vision.md#4-three-layers-each-with-one-responsibility-and-one-owner). UC means Universal Connector, VG means Virtual Graph, AonA is Arango’s internal sales and marketing hub. |
| Customer setup, outcomes and failure behavior | [Design part 1](design.md#part-1-how-it-works), [terminology and Postgres example](design.md#concepts) |
| Worker placement, roles, data types, job lifecycle and pipeline binding | [Design part 2](design.md#part-2-how-it-is-built), [contracts](design.md#contracts) |
| Scheduled sync, push, bulk and query | [Flows](design.md#flows), [state](design.md#state), [delivery guarantee](design.md#delivery-guarantee) |
| Existing loaders, proposed ownership, Kafka and Spark | [Existing loaders onward](design.md#existing-loaders) |
| Sparse records, protocol pinning, retention and number of scopes per pipeline | [Four open questions](design.md#open-questions), [references and appendix](design.md#references) |

The [design](design.md) preserves the body, code blocks, tables and ten embedded figures in document order. The original automated contents list and page furniture are omitted. The split specification table is joined. Figure captions in the image alt text are editorial descriptions. The [deck](vision.md) groups text by slide and restores the data matrices. Use the linked originals for layout and arrows.

## Delivery workbook

[Tasks](plan/tasks.csv) preserves all 15 columns, including dependency IDs, code references, acceptance criteria, verification notes and comments. [Summary](plan/summary.csv) retains cached results and the author’s notes. [Summary formulas](plan/summary-formulas.csv) preserves the 59 expressions by cell. [Dropdown options](plan/dropdown-options.csv) comes from the hidden sheet. Its columns correspond to Size, Status and Verified. The CSVs omit trailing empty rows and columns. [Original workbook](../../input/Arango%20Connectivity%20Vision/Arango%20connectivity%20platform%20task%20list.xlsx)

All 68 tasks have status **To do**. The workbook’s “Verified” column classifies source checks. It records 21 Verified, 10 Corrected, 30 Design only and 7 Not verifiable. Size counts are 23 S, 37 M and 8 L. The workbook supplies no conversion from these sizes to person-days.

| Workbook phase | Tasks | Intended test or milestone |
| --- | ---: | --- |
| 1 | 29 | Restart during generated-data sync, then repeat with Postgres. Compare graph and cursor with a clean run. |
| 2 | 20 | Delete propagation, publication, run visibility, access controls and production polling sources. |
| 3 | 5 | A Slack event survives a crash and reaches the graph. |
| 4 | 5 | Ten million rows across pods, recovery within a storage cap. |
| 5 | 6 | Debezium deletes, Spark batches, Delta driver and Kafka Connect sink. |
| Unplaced or later | 3 | L6 document loader and L7 Importer have blank phases. L8 mapping UI is marked Later. |

Use the [five delivery phases](vision.md#15-five-phases-each-closed-by-a-test) for workbook lookups. The [three consolidation phases](vision.md#12-three-phases-each-with-an-exit-test) use different milestones. Slide 14 mentions 56 tasks. The workbook contains 68 distinct IDs. The meeting’s first execution phase has its own scope.

## Machine-readable drafts

The six files below retain the original bytes. Filenames omit the download suffix ` (1)`. The files are proposed interfaces. The [pinned code comparison](../platform/README.md) identifies what already exists.

| File | What to inspect | Workbook examples |
| --- | --- | --- |
| [link_sync.proto](contracts/link_sync.proto) | `LinkV1Sync` for registration, progress, planning, discovery of committed batches and loader acknowledgements. `LinkV1Batch` for open and commit. Imports use the kube-arangodb root. | G4–G7, G14, KS4 |
| [record.schema.json](contracts/record.schema.json) | Metadata, row identity, operation, source version, payload and typed columns | C2, C6, U5, V2, V9 |
| [mapping.schema.json](contracts/mapping.schema.json) | Target graph, nodes, key columns, edges and deletion rules | C5, L1–L4, L8 |
| [job-input.schema.json](contracts/job-input.schema.json) | Driver, loader, push and query inputs. Resolve the mapping URI using the local mapping schema’s `$id`. | C4, G3, G6, G13 |
| [arangoplatformpipeline-crd.yaml](contracts/arangoplatformpipeline-crd.yaml) | Namespaced pipeline, source, schedule, loader, options and status | G1–G3, G21 |
| [pipeline-api.openapi.yaml](contracts/pipeline-api.openapi.yaml) | Five GET routes for pipeline, run and error inspection | G19, G20 |

## Differences to preserve for later review

- **Agent interaction.** The [query flow](design.md#query) gives a client or agent files on demand. The [setup example](design.md#setting-up-a-pipeline) uses YAML and kubectl. The standalone OpenAPI 3.1 file offers read-only inspection. The appendix calls it an OpenAPI 3.0 management API.
- **Worker APIs.** The [appendix sketch](design.md#link_syncproto-idl-definitions) combines calls in one service. The standalone proto splits them into two and uses different messages. See [the pinned API names](../platform/README.md#version-differences) before interpreting the design’s “Today” column.
- **Mapping.** The example uses keyed objects for nodes and edges. The standalone schema requires a graph name and a nodes array with structured keys. C5 says compatibility with an actual AMP export needs a sample.
- **Push and bulk.** [Figure 6](figures/06.png) uses a drain job. The [decisions](design.md#decisions) and G12–G13 describe a long-running push connector feeding the loader. [Figure 7](figures/07.png) restarts an entire bulk job, while G14 and the draft proto describe acknowledgements per partition.
- **Publication and retention.** Compare [user-facing guarantees](design.md#what-you-can-rely-on) with the [loader’s reader-side epoch filter](design.md#loader) and the absence of a filtered view in the proposed first version. Retention has suggested defaults in [State](design.md#state) and remains in the open questions.
- **Unstructured data.** Slides 7 and 12 include AutoGraph. The design decisions leave it separate and point to the Importer service. L6 and L7 remain unplaced.
