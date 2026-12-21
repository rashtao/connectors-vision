# Feedback on Hari’s proposal and the connectivity plan

My feedback on Hari’s proposal covers two areas.
- the technical risks and feasibility of the proposed solution
- my personal view on our agent-first vision and its mean for PLG.

## Part 1 — Technical feedback

I would not recommend ArangoLink as the technical foundation for enterprise data integrations.

ArangoLink was designed to execute jobs, track their status and store their results in files.
It has been specifically implemented for one use case: Virtual Graph connectors.
It lacks the end-to-end guarantees for reliable data delivery, failure recovery and data consistency required for enterprise data synchronization.
ArangoLink’s job lifecycle allows a job to be marked as successfully completed without verifying that the data has reached the database.

Even considering the enhancements described in Hari’s proposal, I have concerns about the proposed data consistency and delivery guarantees.
Implementing all the missing capabilities in ArangoLink would require a substantial engineering effort, present significant technical challenges and carry considerable risks, with little to no strategic value for our business. Our focus should be on integrating ArangoDB with existing, mature and widely adopted data integration platforms.

I would therefore advice against using ArangoLink and recommend ruling out both using and extending ArangoLink for this purpose.

I also have serious concerns about the proposed scope and delivery timeline.
Hari’s draft plan has a substantial portion of the initial engineering effort would be dedicated to building the underlying connectivity platform.
The integrations team is already at full capacity with its current commitments.
Even with additional resources, the challenges and the risks remain and the confidence of the timeline is low.

## Part 2 — Alignment with the agent-first vision

Chandan has presented to the integrations team last week his vision for AI-agentic driven product development.
I fully share his vision, and we believe this can be the most effective way to contribute to our success.

I am not sure whether Chandan intended to take this vision as far as I would.
In my view, within the next few months, AI agents should become our primary audience across all areas, from identifying use cases and designing solutions to building POCs, developing applications, operating databases and monitoring deployments.
Even before a customer considers ArangoDB, an agent should be able to recognize when it fits their use case and recommend it.

I believe this shift is particularly important for PLG. We should start transitioning from a human-centered to an agent-centered PLG strategy. While human-centered PLG will remain relevant, I expect AI agents to become the primary channel for product discovery, evaluation and adoption within the next few months.

For example, a prospective customer might ask an AI agent to design a fraud detection system. Before the customer even visits our website, the agent should be able to identify ArangoDB as a suitable solution, recommend it, design the architecture and build a working POC. The agent should also validate the POC against the customer’s requirements and demonstrate the value of using ArangoDB.

For connectivity, this means that an AI agent should be able to autonomously identify the most appropriate integration technology, design the graph data model and configure the ingestion pipeline. It should also be able to manage non-functional requirements, like resiliency, performances, delivery guarantees, authorization, optimizations.

I see a practical advantage in starting with agent-centered PLG. If we design a low-level API that lets agents configure and run ingestion pipelines, we can support human-centered PLG by building a higher-level API and a set of UI tools on top of it. In my view, the reverse is less effective. We can adapt workflows designed for people so that agents can use them, but I believe agents work better with lower level APIs and well-known frameworks such as Kafka Connect and Apache Spark.

This should also influence our investment priorities. I would prioritize well-designed APIs, integration with widely adopted technologies, architectural best practices, working examples, agent skills and MCP tools, while continuing to improve the human experience where it adds value.

## Part 3 — Suggested direction

I recommend expanding our connectivity offering horizontally first, through established data integration frameworks. By developing a single ArangoDB connector per framework, we can leverage its existing ecosystem of connectors and address a broad range of enterprise use cases. The customer’s data platform should handle orchestration, scheduling, parallel execution and recovery. Our connectors should focus on efficient ingestion, graph mapping, data integrity and ArangoDB-specific optimizations, confirming writes so the platform can safely resume interrupted loads.

This approach also aligns naturally with our agent-first vision. AI agents are already familiar with widely adopted frameworks, their architectural patterns, best practices and limitations. This makes it easier for them to recommend the right solution for a given use case and implement it correctly.

From an enterprise perspective, established frameworks are more likely to be trusted, approved and already in use. An in-house solution like ArangoLink would likely offer less flexibility, impose more constraints and introduce additional evaluation, training and operational costs. Even when reusing third-party connectors, we would still be responsible for integrating, validating, maintaining and supporting each source within our own platform.

Established frameworks also provide proven mechanisms for reliable data delivery, fault tolerance, recovery, horizontal scalability and batch or streaming processing.

My main priority would be to expand our connectivity offering horizontally to meet the expectations of as many enterprise customers as possible. This includes strengthening our existing Spark DataSource V2 and Kafka Connect integrations and exploring additional integrations such as Debezium, Apache SeaTunnel, Apache Flink, Airbyte, Trino, Fivetran and CData. I would prioritize breadth of coverage across established integration frameworks before investing in more sophisticated, proprietary connectivity capabilities.

As additional offer, I would consider building a reusable mapping layer on top of established frameworks, like e.g. a relational-to-graph mapping on top of our Spark DataSource V2 connector. Even if, this is IMHO not strictly needed for agentic usages. I think an AI agent can better figure out and implement mapping autonomously, e.g. using Spark SQL.

Furthermore, we can explore offering connector frameworks as SaaS. For example, we could deploy a virtualized importer based on Kafka Connect in ArangoDB Platform, using the same ArangoDB connector that customers can run themselves.
