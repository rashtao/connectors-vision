# Connectivity review and recommendation

**Fund the existing loader integrations first. Keep recurring execution in the customer's data platform where one exists. I would reject making ArangoLink the sole runtime on the evidence available.**

The most valuable part for ArangoDB to own is the quality of the graph. Customers need to know which relationships are present, how current they are and whether they can trust an answer during a refresh. An agent should be able to explain that from the first demonstration through a production incident.

## Decision status

| Status | Position | Source |
| --- | --- | --- |
| Agreed direction | Agent-first applies across the company, including the core database and ArangoDB Cloud. | [Global Vision](../../knowledge/context/project-brief.md#global-vision) |
| Meeting decision | Streamline Spark, Kafka, flat files and JSONL and integrate them with ArangoLink first. Keep community or open-source packaging. Prioritize Snowflake and Databricks strategically, with PostgreSQL, S3 and Google Drive also in scope. | [Priority sources](../../knowledge/context/meeting.txt#L7) and [first execution phase](../../knowledge/context/meeting.txt#L17) |
| Hari's draft | Share source access, orchestration and graph loading across projects. The deck makes Link the only runtime. The design also allows a direct Kafka Connect path. | [Slide 10](../../knowledge/proposal/vision.md#L160) and [Kafka sink](../../knowledge/proposal/design.md#L546) |
| My recommendation | Share graph rules, quality tests and agent guidance. Use Link for discovery, samples and one-off imports. Give each recurring pipeline one owner for execution and recovery. | [Proposed architecture](proposal.md#what-we-own) |
| Open decisions | Framework selection, staffing and the FedRAMP boundary still need confirmation. The meeting does not select a sole runtime. | [Pending confirmations](../../knowledge/context/meeting.txt#L21) and [resource allocation](../../knowledge/context/meeting.txt#L32) |

## What to keep and what to challenge

**Keep the strongest parts of Hari's design.** [Separating source access, execution and graph loading](../../knowledge/proposal/vision.md#L44) makes responsibilities easier to test. Adopt the [shared tests](../../knowledge/proposal/vision.md#L165) and [compare an interrupted run with a clean run](../../knowledge/proposal/vision.md#L300) in either architecture.

**Challenge the expansion of scope.** The [platform evidence](technical-assessment.md#what-the-platform-evidence-establishes) supports invoking a tool and obtaining files. A service that keeps graphs current would also have to recover interrupted work, account for missing data and stand behind what readers see. Owning that service would create a continuing operational commitment across sources.

**Start the agent experience earlier.** The [draft walkthrough](../../knowledge/proposal/design.md#L38) assumes the customer has already chosen the architecture, arranged access and defined the graph. The [proposed inspection tools](../../knowledge/proposal/contracts/pipeline-api.openapi.yaml#L6) help an agent review a run. The missing demonstration is an agent choosing a suitable approach, building it with ordinary customer permissions and recovering it when the answer is wrong.

**Hold the native alternative to the same standard.** Reusing a customer's framework can limit new infrastructure. It can also divide responsibility when something goes wrong. A customer who reports a missing relationship needs one investigation and a clear owner, even if several teams contribute.

## What to decide next

1. Choose a real customer question and agree on the [proof of concept](proposal.md#how-we-prove-agent-readiness), including how an agent should act if the data is incomplete.
2. Apply the [same quality criteria](technical-assessment.md#quality-criteria-for-both-architectures) to each proposed path. Limit claims to the sources, modes and deployments that pass.
3. Use the [delivery review](delivery-review.md) to agree on scope and resources. Use the [architecture comparison](comparison.md) to decide when managed hosting or a common runtime deserves a separate investment.
