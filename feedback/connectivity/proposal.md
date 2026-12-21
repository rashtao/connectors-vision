# ArangoDB connectivity starts in the customer’s data stack

**I propose we expand horizontally first, starting with Spark DataSource V2 and Kafka Connect.** One well-tested ArangoDB connector can serve many sources available through a customer’s existing framework. Enterprises keep their pipelines, monitoring and operating practices whether they choose self-managed ArangoDB or ArangoDB Cloud.

Under our [agent-first vision](../../knowledge/context/project-brief.md#global-vision), this is a product goal in its own right. Agents can use familiar, precise APIs to generate transformations and configure ArangoDB. We should prove they can recommend, build and operate a working solution before investing in hosting or a mapping product.

## What we own

**Source → customer’s framework with an ArangoDB connector → ArangoDB**

The customer’s data platform schedules work, runs transformations and manages retries and checkpoints. We own how the connector reads and writes ArangoDB. For each ingestion path, test how it handles keys, types, updates and deletes. Only acknowledge progress once the corresponding writes are durable. Document what readers can see during replay. Share conformance tests across frameworks while keeping each framework’s native API.

I would keep [Hari’s proposed conformance tests](../../knowledge/proposal/vision.md#L165) and build on the [direct Kafka sink in his design](../../knowledge/proposal/design.md#L546). For the [agreed ArangoLink integration](../../knowledge/context/meeting.txt#L17), let agents discover loaders, request a one-off import or sample, and inspect its status. I would decline the deck’s [sole runtime proposal](../../knowledge/proposal/vision.md#L171). Keeping recovery in the native framework avoids building a second system to track the same pipeline.

> In `kube-arangodb` 1.4.8 (`04ff2e55`), [Link exposes job controls](../../input/libs/kube-arangodb/integrations/link/v1/definition/external.proto#L33) and [StorageV2 transfers objects](../../input/libs/kube-arangodb/integrations/storage/v2/definition/storage.proto#L29). The [lifecycle test](../../input/libs/kube-arangodb/integrations/link/v1/implementation_internal_test.go#L71) reaches `FINISHED` without writing output. Verify delivery in the database itself.

## How we expand

| Customer need | Proposed direction |
|---|---|
| Load existing data | Strengthen [Spark DataSource V2](https://docs.arango.ai/ecosystem/integrations/arangodb-datasource-for-apache-spark/) for batch loads. Test Databricks and Snowflake workflows against real workspaces. Keep flat files and JSONL simple, including S3 imports. Validate Google Drive access separately. |
| Keep data current | Strengthen the [Kafka Connect sink](https://docs.arango.ai/ecosystem/integrations/kafka-connect-arangodb-sink-connector/). Test PostgreSQL changes captured by [Debezium](https://debezium.io/documentation/reference/stable/architecture), including deletes and recovery after a restart. |
| Expand ingestion | Evaluate SeaTunnel and Airbyte destinations for multi-source loads, Flink for stateful stream processing and a direct Debezium Server sink for customers without Kafka. |
| Query across systems | Offer a Trino connector for federated SQL reads when customers want to query ArangoDB alongside other data. |

Keep the initial connectors open source. Start with batch loads and ongoing changes, then choose each addition by the [priority sources](../../knowledge/context/meeting.txt#L7) it unlocks, enterprise demand and maintenance cost. Framework selection, staffing and the FedRAMP boundary [remain open](../../knowledge/context/meeting.txt#L21).

## Who runs the connectors

Start with customer-operated deployments. We can expand distribution in two independent ways.

- **Partners.** Explore Starburst for Trino and Confluent for Kafka Connect, subject to compatibility and support agreements. Revisit a Fivetran destination if its [Partner-Built program](https://fivetran.com/docs/connectors/partner-built-program) reopens to new partners.
- **ArangoDB Cloud.** Where customers want us to operate the service, host a Spark importer or managed Kafka Connect using the same connectors and tests.

## How we prove agent readiness

Give agents machine-readable capability descriptions, selection guidance, runnable examples and actionable errors. Then give an agent a customer question.

> Which accounts currently share a device with a flagged account?

The agent should explain why ArangoDB fits, choose between a snapshot and ongoing sync, provision an authorized target and model accounts and devices as vertices. Suppose the customer defines “currently” as an active device registration. Each registration becomes an edge. Revoking the only shared registration should remove that match from the query result.

Interrupt the load during that change. Can the agent detect lag, recover and verify both the graph and the query result against a clean run? Run the exercise on self-managed ArangoDB and ArangoDB Cloud. Record where a human had to intervene.

## When to add a mapping product

**Mapping decisions are essential from day one. A dedicated mapping layer is optional.** An agent can express transformations in the framework and configure ArangoDB through its APIs. For example, it can derive stable `_key` values from external keys, resolve references to `_from` and `_to`, and keep source versions separate from [ArangoDB-managed `_id` and `_rev`](https://docs.arango.ai/arangodb/3.12/concepts/data-structure/documents/).

If Product sees people struggling to build their first graph, add a shared mapping description with adapters for each connector. Let users preview table-to-graph transformations and propose named graphs, field indexes, inverted indexes, ArangoSearch views and vector indexes where the workload warrants them. Generate the same native configuration an agent could produce directly.
