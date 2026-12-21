# ArangoDB connectivity starts in the customer's data stack

**I propose we strengthen native ArangoDB connectors in the frameworks customers already operate.** Start with Spark DataSource V2 for snapshots and Kafka Connect for ongoing changes. Offer a simple file import for teams that need a first graph. This gives us a way to serve multiple sources while concentrating engineering effort on what the data means in ArangoDB.

This is my proposed way to deliver the [agreed first phase](../../knowledge/context/meeting.txt#L17). The wider [framework choice remains open](../../knowledge/context/meeting.txt#L26).

## What we own

| Responsibility | Proposed owner | What the customer should get |
| --- | --- | --- |
| Business meaning and authority | Customer data owner, assisted by the agent | Agreement on which source owns each fact, what counts as a relationship, how current the answer must be and where data may go |
| Recurring execution | Customer's data platform and its operators | One place to schedule, monitor, stop and recover each pipeline |
| ArangoDB connector and graph quality | ArangoDB connector team | Consistent interpretation of identities, relationships, updates and deletions. Progress reflects confirmed writes. Operators can check the graph against the source. |
| Discovery and one-off work | ArangoDB through the proposed ArangoLink integration | Find suitable loaders, request an authorized sample or import, inspect progress and check the result in ArangoDB |
| Support and escalation | A named owner for each supported deployment | One route to investigate a wrong answer, with an explicit handoff between ArangoDB, the platform operator and any source provider |

Keep each framework's native way of working. Share the rules for producing a correct graph and [Hari's conformance tests](../../knowledge/proposal/vision.md#L165) across implementations. A request through Link should leave the existing operator in charge of recurring work. For a one-off import, the loader should report what reached the graph and what remains unresolved.

## Choose a path from the customer's question

| Customer need | Proposed starting point | Limit to explain |
| --- | --- | --- |
| Explore a source before choosing a design | Request a permitted sample through Link. | A sample can help design the graph. It cannot establish complete coverage. |
| Build a first graph without a data platform | Offer flat-file and JSONL imports through Link. Test S3 imports and Google Drive access separately. | Describe the result as a dated snapshot. Explain how to refresh it. |
| Load a large existing dataset | Start with Spark. Demonstrate a real Databricks workload and qualify Snowflake separately. | A completed snapshot says nothing about changes after the snapshot. |
| Keep relationships current | Start with PostgreSQL changes through Debezium and Kafka Connect where the customer operates that stack. | Prove that updates, revocations and recovery meet the customer's freshness needs. |
| Explore data that must remain at the source | Assess federated queries or virtual graph access separately. | Check where results may be stored and whether interactive performance meets the need before recommending a path. |

A customer moving from a snapshot to ongoing updates needs an explicit handoff. Agree which source state the snapshot represents and who covers changes during the load. Until the combined path is verified, offer the two modes independently.

## What an agent needs to know

Publish a short, machine-readable description for each supported path. Include the source and deployment, the workloads it suits, required permissions, limits on freshness and deletion, an example with a known answer and the actions available if verification fails. Keep it current with the connector and label experimental paths. An agent should be able to use this guidance before it has access to a customer's environment.

## How we prove agent readiness

> Which accounts currently share a device with a flagged account?

Run this exercise on **self-managed ArangoDB and ArangoDB Cloud**. Give the agent the business question and ordinary customer permissions. Leave the product choice open.

1. **Recommend.** Establish whether this is a one-time comparison or part of repeated investigations across many relationships. Explain when ArangoDB adds value and when the existing warehouse would suffice. Ask how fresh “currently” must be.
2. **Design.** Agree that an active registration connects an account to a device. Identify the authority for flags and registrations. Choose a deployment and load method within the customer's access, cost and freshness limits.
3. **Build.** Provision or select an authorized environment. Preview the proposed graph with approved data. Two accounts share one device and one account is flagged. Verify that the other account appears in the answer and an unrelated account does not.
4. **Operate.** Revoke the other account's only registration on that device and interrupt the refresh. In a separate run, reject that change. The agent should detect uncertainty, withhold an unsupported current answer and recover within its authority or escalate. Once verified, the former match must disappear.
5. **Hand over.** Compare the recovered graph and answer with the source and an uninterrupted run. Report how current the answer is, what remains incomplete, the cost of the exercise and who can operate it. Remove temporary resources when authorized.

### Example response during the interruption

> The last verified snapshot shows a shared device. A registration change is unresolved, so I cannot confirm that the accounts still share it.

## When to add a mapping product

**Mapping decisions matter from day one.** Give agents and people the same guidance, representative examples and a way to preview the effect of changes. If they repeatedly misidentify entities or relationships, invest in a shared mapping description and guided review. Confirm that existing AMP Data Loader mappings can be reused before making compatibility a promise. [Task C5](../../knowledge/proposal/plan/tasks.csv#L6) leaves this open.

## How to expand

- **More sources.** Evaluate SeaTunnel or Airbyte for additional imports, Flink for stream processing and a direct Debezium destination for teams without Kafka. Rank [connector candidates](../../knowledge/context/connector-radar.md) by strategic coverage, demand, quality and ongoing maintenance.
- **Analytics.** Consider Trino for federated SQL reads and analytics connectors where customers need to consume graph results in existing tools. Treat document extraction and virtual traversal as separate product decisions.
- **Distribution and operation.** Keep the first connectors open source. Explore Confluent and Starburst partnerships where support responsibilities can be agreed. Check partner eligibility before pursuing a Fivetran destination. If operating the framework is the main barrier, pilot hosting the same connectors in ArangoDB Cloud. Apply the [same quality criteria](technical-assessment.md#quality-criteria-for-both-architectures) regardless of who runs them.
