# Who should run an ArangoDB data pipeline?

**I would fund [native connectors](proposal.md) first for customers with an established data platform.** For teams without one, start with a simple import. If they need ongoing synchronization, test whether hosting the same connectors would meet the need before building a new runtime.

[Hari's platform](../../knowledge/proposal/vision.md#L30) aims to reuse one source connection for ingestion, on-demand access and, where possible, virtual graph queries. Native connectors reuse one ArangoDB destination across many sources in a customer's framework. Both can share graph rules, agent guidance and tests.

## How the architectures compare

| Criterion | ArangoLink as the common runtime | Native connectors in the customer's platform |
| --- | --- | --- |
| Customer fit | Attractive to a team seeking one place to define and monitor ongoing work. The [draft deployment](../../knowledge/proposal/design.md#L32) still assumes the customer can operate infrastructure. | Attractive where teams already run Spark or Kafka and want to retain their operating practices. A poor entry point if a customer must install a new platform for one import. |
| Technical design | Clear separation of source access, execution and loading. Central coordination could apply consistent rules for complete refreshes. The proposed guarantees exceed the [available evidence](technical-assessment.md#assessment-of-the-four-promises). | Fewer new responsibilities for ArangoDB in each recurring pipeline. Differences between frameworks can produce inconsistent graph behavior unless each path passes the same tests. |
| Reliability and support | One team could explain an entire run. A shared failure or incompatible upgrade could disrupt many sources at once. | Incidents may stay local to one integration. Tracing a missing relationship across customer and vendor systems is harder. |
| Agent experience | Consistent discovery and run history could simplify operation. The [setup example](../../knowledge/proposal/design.md#L38) starts after the customer has selected a product, secured access and designed a mapping. | An agent can work in the customer's environment. It needs reliable guidance to choose a path, coordinate permissions and interpret results across tools. |
| Economics and maintenance | Shared development may pay off across many similar workloads. Platform operations, migrations, data movement and vendor commitments add continuing costs. | Each path can deliver value independently. Supported versions, customer configurations and troubleshooting effort can multiply as coverage grows. |
| Scope | The broader vision includes document ingestion and access to data where it lives. Each needs its own evidence of quality. | The initial proposal covers ingestion. Federated reads, virtual traversal and extraction from documents remain separate investments. |

The choice is less absolute than [slide 10](../../knowledge/proposal/vision.md#L171) suggests. The [design](../../knowledge/proposal/design.md#L546) and [task KS6](../../knowledge/proposal/plan/tasks.csv#L66) allow the same graph loader to run directly in Kafka Connect. The proposed path covers updates and deletes. Removing records absent from a complete snapshot and deciding when a whole refresh becomes visible remain outside its scope.

## Where the decision changes

| Customer constraint | Recommendation | What could change it |
| --- | --- | --- |
| Existing platform, recurring loads | Keep execution with the customer's operator. | The operator cannot deliver the required recovery or visibility, and a shared service demonstrates it can. |
| No platform, occasional imports | Use a guided file import through Link. | Keeping data current becomes essential and the customer wants someone else to operate it. |
| Several sources, one accountable service | Pilot ArangoDB Cloud hosting with the same connectors and one support owner. | Customers need coordination across sources that hosted connectors cannot provide, and a common runtime proves it. |
| Data movement is restricted | Establish permitted access and storage before selecting an architecture. | An approved query-in-place option meets the need within those limits. |

One important distinction is **who operates the service**. Moving scheduling into Link in a customer's cluster still leaves someone there responsible for its availability and upgrades. Conversely, ArangoDB could operate native connectors in Cloud. Ask whether customers want fewer tools, less operational work or stronger guarantees. Each answer suggests a different investment.

## What would justify a common runtime?

Use the [same customer scenario](proposal.md#how-we-prove-agent-readiness), permissions, data volumes and service expectations for both alternatives. Compare time to a correct answer, recovery from an interruption, impact on existing workloads, operator effort and total cost to the customer and ArangoDB. Include upgrades, support and the cost of leaving the solution.

Revisit the sole-runtime proposal if customers repeatedly need a capability that native or hosted connectors cannot supply, a Link pilot meets the [quality criteria](technical-assessment.md#quality-criteria-for-both-architectures) and the additional value justifies migration and ongoing ownership. If the main problem is choosing the right mapping, improve mapping guidance first.

These are architectural judgments. The supplied material contains no like-for-like benchmark, cost comparison or customer study establishing a winner.
