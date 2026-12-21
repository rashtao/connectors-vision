# ArangoDB connectors and the agent-first product direction

Start with the [Global Vision](context/project-brief.md#global-vision). Agent-first is an established company-wide principle at ArangoDB, from customer acquisition and sales through implementation, operations and analytics. The [Drivers Team 2027 Vision](context/drivers-2027.md) covers the integrations team's part of that direction.

For connectors, the [meeting record](context/meeting.txt) assigns ownership and sets priorities. Hari’s [connectivity proposal](proposal/README.md) is a draft for review. The [platform evidence](platform/README.md) describes the code available in this repository.

## Reading guide

| Question | Read first | What it establishes |
| --- | --- | --- |
| What should an agent be able to do? | [Drivers Team 2027](context/drivers-2027.md) and [project brief](context/project-brief.md) | Recognize when Arango fits, recommend relevant capabilities such as SmartGraph, install and use the product, design a system and build a proof of concept. Skills and MCP are named directions. The adoption timeline is a hypothesis. |
| Who owns the work and what was prioritized? | [CTO/CPO meeting notes](context/meeting.txt) | Ownership, workstreams, first execution phase, strategic sources, pending confirmations and action items. The full record includes the separate trial experience. |
| What other connectors were considered? | [Connector radar](context/connector-radar.md) | Library, analytics and importer ideas plus the AI team’s rough per-connector estimate. The excerpt follows the brief’s connector-only scope. |
| What does Hari propose? | [Proposal guide](proposal/README.md), [slides](proposal/vision.md), [design](proposal/design.md) | Use cases, source drivers, orchestration, graph loaders, rollout alternatives and unresolved differences across drafts. |
| What engineering work is described? | [Task list](proposal/plan/tasks.csv), [workbook notes](proposal/plan/summary.csv), [six draft contracts](proposal/README.md#machine-readable-drafts) | Dependencies, acceptance tests, relative sizes, verification notes and proposed APIs. Cite task IDs when discussing effort or sequencing. |
| What can the platform do at the pinned revision? | [ArangoLink](platform/arangolink.md), [StorageV2](platform/storage-v2.md), [version comparison](platform/README.md#version-differences) | Discovery, job semantics, worker deployment, object handling, examples, limits and implementation references. |

## Keep these distinctions in view

**Mandate and staffing.** The meeting assigns the connector stream to Hari Nayak and the PLG/AMP experience to Anastasia. Chandan is to align staff and clarify the FedRAMP boundary with Nils. The available team allocation and framework choice remain open in that record. The radar’s estimate of one dedicated engineer and roughly 20 days per connector has no stated conversion to the workbook’s sizes.

**Strategic targets and delivery order.** The meeting names Snowflake, Databricks, Postgres and S3/Google Drive, with community or open-source packaging. Its first execution phase streamlines Spark, Kafka, flat files and JSONL with ArangoLink. The [deck](proposal/vision.md#2-what-is-broken-today) highlights a Databricks restart milestone. The [workbook](proposal/README.md#delivery-workbook) begins with a generator and Postgres and places Delta in phase 5. Keep the source attached to any priority claim.

**Agent scope.** The [agent-facing example](platform/arangolink.md#what-an-agent-can-do) starts with a deployed Link and ends with result files. The [draft](proposal/design.md#setting-up-a-pipeline) describes configuring a scheduled graph load. The broader product goal also covers recommendation, architecture, provisioning and proof of concept. The brief raises concerns about feasibility, staffing and how much of the draft assumes a human operator.

## Provenance

[Source map](sources.csv) covers each original file and both Git submodules, with source paths from the project root, SHA-256 digests or Git commits, extraction method and destinations relative to this directory. The [originals](../input/) include the [archived project instructions](../input/AGENTS.archived.md). The [project brief](context/project-brief.md) preserves their full content with updated links. The [repository guide](../input/libs/AGENTS.md) informed the platform extraction. Both checkouts are tagged `1.4.8`. The workbook cites a later kube-arangodb commit.

Use slide numbers, design headings and figure numbers, workbook IDs, or code paths with revisions when citing evidence. The guides and platform notes are editorial. Statements under “Today”, “Decision” or “Verified” in the proposal retain the source author’s meaning. External projects and live deployments were outside this source review.
