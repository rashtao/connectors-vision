# Making ArangoDB agent-first across the company

I strongly support the [agreed Global Vision](../knowledge/context/project-brief.md#global-vision). An agent can influence which product a customer considers, design the solution, build it and eventually operate it. **ArangoDB should earn the recommendation and make it possible to verify the result at every step.**

The [Drivers Team 2027 Vision](../knowledge/context/drivers-2027.md) applies that principle to integrations. The same expectation should guide sales, support, internal operations, analytics, the core database and ArangoDB Cloud. The pace of adoption remains uncertain. Better guidance, dependable operations and clearer limits also benefit people working directly with the product.

## Start before the customer chooses a database

> We need to investigate groups of accounts connected through shared devices and transactions. Can we prove the approach on our data?

A prospect may never mention ArangoDB. An agent should discover it, explain when exploring changing networks of relationships justifies a graph and compare the value with what the customer already has. If the task is a single monthly report that an existing warehouse handles well, recommending that approach is a successful outcome.

For a promising case, the agent should agree on an example with a known answer, establish how current the data must be and identify which data the customer permits it to use. It can then propose a design, demonstrate the answer and explain what remains uncertain at production scale. The [connectivity proof of concept](connectivity/proposal.md#how-we-prove-agent-readiness) makes this concrete.

## What each team should make possible

| Stage | What an agent should accomplish | Evidence the next team can use |
| --- | --- | --- |
| Acquisition and sales | Discover ArangoDB independently, explain its fit and recognize disqualifying constraints. | Customer goal, alternatives considered, assumptions and reasons for the recommendation |
| Solutions engineering and enterprise architecture | Choose a data model and deployment within cost, governance and performance constraints. Explain when a capability such as SmartGraph is warranted. | A reviewable design with trade-offs and unresolved risks |
| Onboarding and cloud operations | Provision an authorized trial or use an approved self-managed environment. Keep the experiment within its budget and clean it up. | Environment, permissions, costs and a path to reproduce the demonstration |
| Database and integrations | Build a representative graph, validate relationships and answer the customer's question. | Expected and observed results, data origin, coverage and freshness |
| Monitoring, support and operations | Detect degraded results, assess impact, take authorized corrective action and verify recovery. | A record of affected users, actions, remaining uncertainty and who owns the next step |
| Analytics and internal business teams | Explain what the data supports, where it is incomplete and how the analysis can be repeated. | A decision with traceable evidence and limits on its use |

The handoff matters. A sales demonstration can use a small, approved snapshot. An operations agent taking over must know that the demonstration established neither continuous freshness nor permission to use production data. Carry those limits forward with the result.

## What I would prioritize

1. **Make product knowledge authoritative.** Give each team responsibility for keeping its guidance accurate as the product changes. Include when to use a feature, when to avoid it, supported deployments, prerequisites, costs and examples with checkable outcomes. Give agents a way to identify the applicable version.
2. **Design for delegated authority.** Distinguish advice, preparation and execution. An agent should be able to explain consequences, respect the customer's limits, request any required approval and leave a record. If it cannot safely complete an action, it should preserve the work and hand it over with a clear reason.
3. **Invest in underlying product quality.** Agents need predictable behavior, useful explanations of failure and a safe way to recover. Skills and MCP can make these capabilities easier to find and use. Their presence alone tells us little about the quality of a solution.
4. **Give someone responsibility for the whole journey.** Have teams share representative customer scenarios and review failures together. A gap between a successful trial and a supportable production design can persist even when each team meets its own target.

## How to measure progress

Run the same scenarios across popular agents, before and after product changes. Include suitable and unsuitable workloads, incomplete information, denied permissions and service interruptions. Evaluate self-managed ArangoDB and ArangoDB Cloud separately so a strong result in one environment cannot hide a gap in the other.

| Question | Measures |
| --- | --- |
| Does the agent recommend well? | Missed good fits, unsuitable recommendations and unsupported capability claims on cases reviewed by domain experts |
| Can it build a useful solution? | Time to the first **correct** answer, reproducibility and completion without avoidable assistance |
| Can customers trust it in operation? | Wrong answers presented as current, time to detect and recover, and successful escalation when recovery exceeds authority |
| Is the investment paying off? | Cost per verified outcome, repeat use and the proportion of proofs of concept that customers can take into production |

Track required approvals separately from avoidable help. Review unauthorized actions and silent errors individually, even when overall completion rates improve. The strongest signal is that a customer can rely on the answer and another person or agent can explain why.
