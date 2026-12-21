# Technical quality of the connectivity architectures

**The strongest part of Hari's design is the separation of responsibilities. The weakest is the promise that readers can always rely on the graph during a failed refresh.** The proposed recovery test is useful, but a correct result after recovery cannot repair a decision someone made while the graph was incomplete.

I would keep [the three layers](../../knowledge/proposal/vision.md#L44), [shared conformance tests](../../knowledge/proposal/vision.md#L165) and the principle of recording progress only after a confirmed write. For recurring ingestion, the [native alternative](proposal.md) has a narrower engineering scope. Its quality still depends on what customers can observe and recover across the entire path.

## What the platform evidence establishes

I reviewed the supplied design, code and tests. I did not run a live deployment, production recovery exercise or performance benchmark.

| Evidence | Architectural conclusion |
| --- | --- |
| At `kube-arangodb` 1.4.8 (`04ff2e55`), [Link describes installed tools](../../input/libs/kube-arangodb/integrations/link/v1/definition/info.proto#L30) and [lets clients submit and inspect jobs](../../input/libs/kube-arangodb/integrations/link/v1/definition/external.proto#L33). The [lifecycle test](../../input/libs/kube-arangodb/integrations/link/v1/implementation_internal_test.go#L71) reaches completion without producing output. | Link is a useful starting point for discovery and one-off work. Job completion alone cannot certify the graph. |
| At the same revision, the [worker interface](../../input/libs/kube-arangodb/integrations/link/v1/definition/internal.proto#L34) and [StorageV2](../../input/libs/kube-arangodb/integrations/storage/v2/definition/storage.proto#L30) cover jobs and files. The [gateway test](../../input/libs/kube-arangodb-test/tests/cases/aranged/gateway/aql_link.test.go#L267) at `kube-arangodb-test` 1.4.8 (`35df82d7`) checks query results in files. | The example ends at result retrieval. It leaves open which source changes reached ArangoDB and where a failed graph load can safely resume. |

The [workbook](../../knowledge/proposal/plan/summary.csv#L26) cites a later platform revision, `58b9052`. The interfaces and lifecycle test cited above are unchanged there. See the [revision comparison](../../knowledge/platform/README.md#version-differences) for changes outside that evidence. The broader workflow in [G5–G7 and L1](../../knowledge/proposal/plan/tasks.csv#L12) remains proposed work.

## Assessment of the four promises

The [draft guarantees](../../knowledge/proposal/design.md#L97) cover a sync from one source. The draft explicitly leaves speed and agreement across independent sources outside the promise.

| Promise | Assessment | What a customer could experience |
| --- | --- | --- |
| Nothing is lost | **Unproven.** The [default error policy](../../knowledge/proposal/design.md#L499) allows progress past rejected records. The [recovery design](../../knowledge/proposal/design.md#L466) and [Kafka tasks KS1–KS2](../../knowledge/proposal/plan/tasks.csv#L61) leave a gap between the latest change written and the point where reading can safely resume. | A run can finish while a relationship is missing. A saved error gives an opportunity to repair it, but the graph remains incomplete. |
| Nothing is doubled | **Conditional.** Giving each entity a stable identity helps. The [delivery rules](../../knowledge/proposal/design.md#L468) leave open how an older change is prevented from undoing a later deletion. | A retry can restore an obsolete relationship even when the number of records looks reasonable. |
| Deletes reach the graph | **Source-dependent.** Some sources require a [later comparison](../../knowledge/proposal/design.md#L103) against the full source. A missing record can also mean the scan was incomplete or access changed. | A revoked relationship may remain visible. Removing everything absent from a partial scan could also erase valid relationships. |
| Readers see the last complete sync | **Contradicted by the proposed design.** The [loader](../../knowledge/proposal/design.md#L314) can replace an old value before a refresh is published. [The first version](../../knowledge/proposal/design.md#L500) also leaves filtering to readers. | If a refresh fails after replacing an order's status, hiding the new status cannot bring back the previous one. Readers can see a premature change or lose the order altogether. |

For a historical report, the last verified snapshot may be perfectly adequate. For a decision about a current relationship, the agent needs evidence that every relevant source is sufficiently current and complete. If flags and registrations come from different systems, two individually successful runs may describe different moments. State whether that difference is acceptable for the decision.

## Where native connectors can fail

A familiar framework can run a job successfully while the graph is wrong. Suppose a Spark snapshot captures an active registration. The Kafka path then applies a revocation. If the delayed snapshot subsequently restores the registration, both jobs may report success. The customer sees a false match.

This hypothetical failure illustrates a risk in combining the two paths. The initial load and ongoing updates need one agreed handoff and an owner who can reconcile the answer with the source. If that responsibility falls between teams, the native proposal loses much of its operational advantage.

## Quality criteria for both architectures

Agree on the workload, acceptable delay, recovery time, data loss tolerance and operating budget before comparing results. Apply these criteria separately to each supported source, load method and deployment.

| Quality | Evidence required before making a production claim |
| --- | --- |
| Correctness and data fidelity | Compare actual entities, values, relationships, removals and business answers with the source. Include a changed source structure and a rejected relationship. Matching totals alone are insufficient. |
| Reliability and recovery | Interrupt a load after ArangoDB accepts a change but before success is recorded. Keep the source changing. After recovery, verify the same graph, answer and safe point to resume as an uninterrupted run. Check the transition from initial load to ongoing updates. |
| Consistency and freshness | Observe what readers see throughout a failed refresh. Show the last verified coverage, unresolved errors and age of each relevant source. Distinguish a current answer, a dated snapshot and an answer that cannot be established. |
| Performance and scalability | Measure sustained load, time to catch up after an outage, storage growth and the impact on other queries. A successful [large import](../../knowledge/proposal/plan/summary.csv#L36) alone leaves steady operation under load untested. |
| Governance and isolation | Verify that people and agents can access only approved sources, results and recovery actions. Include temporary copies and rejected data in retention, deletion and audit decisions. Check that denied actions leave data unchanged. |
| Operability and agent usability | With ordinary permissions, identify the affected data, explain the impact, recover or escalate and verify the outcome. Repeat on self-managed ArangoDB and in Cloud using the [agent exercise](proposal.md#how-we-prove-agent-readiness). |
| Maintainability and portability | Name supported combinations and owners. Demonstrate an upgrade, a change to the mapping and a safe return to the prior version without losing confirmed work. Measure the support effort. |

## Where to limit the offer

- **One-off imports and samples** are the strongest starting point. Verify the resulting graph for imports and label the scope and date of samples.
- **Continuous updates and published reports** need distinct guarantees. A continuously changing graph may be acceptable for exploration. A report that must remain reproducible needs a complete, identifiable version. Qualify each separately.
- **Historical analysis** requires an explicit history policy. The [proposed full reload](../../knowledge/proposal/design.md#L117) may rebuild today's state after source history expires. It cannot reconstruct missing events from that state alone.
- **On-demand and virtual access** require clarity about data movement. The [customer description](../../knowledge/proposal/design.md#L22) suggests no copying, while the [query flow](../../knowledge/proposal/design.md#L439) writes results to files. Establish where those results may live, for how long and at what cost before making a no-copy or interactive performance claim.

**Release judgment.** If the result is incomplete, the product should make that visible to both humans and agents. Narrow the supported workload when a guarantee cannot be shown. An unsafe current answer is a reason to withhold that claim even if every job finished successfully.
