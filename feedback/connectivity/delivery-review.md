# Connectivity delivery review

**I would fund a limited first phase that proves a real customer outcome and measures the effort to support it.** I would defer the commitment to build a shared runtime and migrate existing projects. The work includes long-term responsibility for recovery, upgrades and incident response. Available staffing is still open.

## Reconcile the milestones

| Source | Priority or test | What it establishes |
| --- | --- | --- |
| [Meeting decisions](../../knowledge/context/meeting.txt#L17) | Streamline Spark, Kafka, flat files and JSONL with ArangoLink. Emphasize Snowflake and Databricks. | Agreed execution priority and packaging. The precise acceptance test remains to be chosen. |
| [Hari's deck, slide 2](../../knowledge/proposal/vision.md#L28) | Recover a Databricks change feed after a restart without losing rows. | A concrete strategic outcome. A Spark snapshot from the same workspace would establish only initial loading. |
| [Workbook, phase 1](../../knowledge/proposal/plan/summary.csv#L28) | Start with generated data, then repeat the restart test with PostgreSQL. [T4, T1–T2 and M1](../../knowledge/proposal/plan/tasks.csv#L19) describe the work. | A useful recovery exercise for the proposed platform. [Kafka, Spark and Delta tasks KS1, KS2, KS4–KS6 and U4](../../knowledge/proposal/plan/tasks.csv#L61) appear in phase 5. |

The deck also describes [three phases for consolidating projects](../../knowledge/proposal/vision.md#L213) and [five phases for delivering capabilities](../../knowledge/proposal/vision.md#L286). Use the source and the actual outcome when reporting progress. “Phase 1 complete” would be ambiguous.

## What the workload tells us

[Slide 14](../../knowledge/proposal/vision.md#L284) says 56 tasks. The [workbook inventory](../../knowledge/proposal/plan/summary.csv#L5) lists **68 tasks, including 21 for the gateway**. All 68 [task rows](../../knowledge/proposal/plan/tasks.csv) are marked *To do*. Verification labels describe checks against sources. For example, [L1](../../knowledge/proposal/plan/tasks.csv#L20) is marked *Verified* and still calls for a new graph loader.

Of the [29 phase-one tasks](../../knowledge/proposal/README.md#delivery-workbook), 22 belong to the [generated-data milestone](../../knowledge/proposal/plan/tasks.csv#L2). That sequencing puts much of the shared infrastructure ahead of the first real source. The inventory includes no explicit acceptance test for Snowflake, S3 or Google Drive, all named in the [meeting priorities](../../knowledge/context/meeting.txt#L7).

The workbook supplies relative sizes. The [connector radar](../../knowledge/context/connector-radar.md#L23) suggests roughly 20 days per connector with one dedicated engineer. Neither supplies a conversion to calendar time for a shared service. The native proposal has no comparable estimate. **A release date or cost advantage would be speculation at this stage.**

## Proposed first phase

Use the [shared-device exercise](proposal.md#how-we-prove-agent-readiness) as the common acceptance test. Start with a real Databricks snapshot through Spark and a separate PostgreSQL recovery demonstration through Kafka Connect. This pairing tests strategic access and recovery early. It leaves the Databricks change-feed milestone open.

| Work to demonstrate | Evidence to bring to review |
| --- | --- |
| Integrate the existing loaders with Link | An agent discovers the appropriate path and can request a sample or one-off load. Flat files and JSONL produce a verified graph. For Spark and Kafka, show which operator owns the recurring work and how the agent checks the result. |
| Qualify strategic sources | Show a real Databricks workspace and a separate Snowflake load. Record access, deployment constraints and results for each. If Databricks restart recovery is the release objective, bring [U4](../../knowledge/proposal/plan/tasks.csv#L64) forward and add the restart test from slide 2. |
| Prove recovery on a live source | Interrupt a PostgreSQL update through Debezium and Kafka Connect. Verify the effect of a revocation during and after recovery. Keep the claim specific to that path. |
| Check file source coverage | Demonstrate an S3 import and Google Drive access independently. Distinguish access to a file from successful ingestion of its contents. |

Sequence these demonstrations as capacity allows. Apply the [quality criteria](technical-assessment.md#quality-criteria-for-both-architectures) on self-managed ArangoDB and ArangoDB Cloud. Record engineering time, operational effort, customer setup time, support incidents and the cost of running each path. Use the results to estimate the next increment and identify the combinations worth maintaining.

## Delivery risks to resolve early

1. **Tests arrive after the promises.** [M1](../../knowledge/proposal/plan/tasks.csv#L29) expects PostgreSQL recovery in phase 1, while [T1](../../knowledge/proposal/plan/tasks.csv#L22) places PostgreSQL in phase 2. [L1](../../knowledge/proposal/plan/tasks.csv#L20) depends for acceptance on [C8](../../knowledge/proposal/plan/tasks.csv#L33), also in phase 2. Bring the relevant tests into the milestone that claims the outcome.
2. **The product boundary is unclear.** The [meeting](../../knowledge/context/meeting.txt#L17) prioritizes community distribution. The [design](../../knowledge/proposal/design.md#L520) positions pipelines on ArangoLink as the product customers buy. Those positions can coexist if customers know what is free, what support is included and who operates the service. Validate demand for paid operation separately.
3. **Ownership could exceed capacity.** The [draft](../../knowledge/proposal/design.md#L501) concentrates standards, reviews, shared development and eventual maintenance in one team. Reserve capacity for ongoing support. For outside providers, check redistribution rights, upgrade commitments, support terms and exit costs before relying on their coverage.
4. **Migration could displace customer work.** [U8](../../knowledge/proposal/plan/tasks.csv#L48) and [M3](../../knowledge/proposal/plan/tasks.csv#L55) retire existing paths. Budget for overlap, compare results independently and rehearse rollback. Investigate the [reported risk of lost data](../../knowledge/proposal/vision.md#L19) in existing paths separately and address any confirmed issue without waiting for consolidation.

## Decisions and owners

The [meeting record](../../knowledge/context/meeting.txt#L5) assigns Hari Nayak the connector stream and Anastasia the separate PLG/AMP experience. Its [action items](../../knowledge/context/meeting.txt#L34) establish who should bring the plan together.

- **Hari** should propose one release outcome, list exclusions and estimate delivery and continuing support using observed effort. Identify any dependencies on the AMP team explicitly.
- **Chandan** should confirm actual staffing against other commitments and clarify the FedRAMP boundary with Nils. Community packaging alone leaves that question open.
- **Hari, Ravi and Chandan** should agree on the priority source, the acceptance test and the framework decision, including the [open Airbyte, CData and open-source options](../../knowledge/context/meeting.txt#L26).

At review, expand only the paths that passed and have a support owner. If a snapshot succeeds but ongoing recovery fails, offer the verified snapshot within its limits. Decide on [hosting or a shared runtime](comparison.md#what-would-justify-a-common-runtime) separately.
