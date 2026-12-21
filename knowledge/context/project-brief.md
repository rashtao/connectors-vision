# Project brief

## Global Vision

The user clarified on 2026-12-21 that **agent-first is already an agreed company-wide principle at ArangoDB**. It guides every business and technical function. The supplied [Drivers Team 2027 Vision](drivers-2027.md) describes how the integrations team applies that broader direction.

This principle applies to both customer-facing and internal work, including sales, customer acquisition and onboarding, solution design and implementation, enterprise use cases, deployments, platform and database operations, monitoring and alerting, integrations, and data analytics.

The adoption timeline in the original brief remains a hypothesis. The company-wide direction does not depend on that timeline.

## Original project brief

Note that with product here we mean all the offering of ArangoDB, including core database, cloud platform,

- [Global Vision](drivers-2027.md):
  it contains the general vision for future product development at ArangoDB. The idea is to become `AI agentic` first.
  This is the agreed direction for future product development at ArangoDB. I share this idea, I think this is the most impactful change that we could do in the near future.
  We envision a mid-term future where technical products would be mainly used by agents, either autonomously or guided by humans. But definetively, we do not think that in 3-6 months any human will directly use any of our product directly, without a AI agent assisting him.
  Therefore, w we would like our product to be easily usable by AI agents. Agents should be able to:
    - use the product in autonomy,
    - understand the use cases they could address,
    - be able to architect and design correctly the system (based on the use case requirements and product capabilities and best practices guidelines)
    - given a use case, be able to create full POC, e.g. to support the sales process
    - recommend to potential new users our product, when it is a good fit for their use cases

- [Vision](../proposal/):
   it contains the inception vision for the new Arango Connectivity offering. This has not agreed with me, but suggested by an external consultant (Hari). Many technical aspects are not verified yet. I have several concerns about it:
   - unclear architecture
   - based on components (like ArangoLink) that have implemented for a small prototype and do not offer the required capabilities
   - requires a lot of work, we do not have adequate allocation of man power for this
   - not AI-agentic first, but quite human-first approach

- [email](meeting.txt):
  email from the CTO / CPO to structure the stakeholders and the new project for `Arango Connectivity Vision`.

- [Integrations Radar_ Java.md](connector-radar.md):
  potential expansions of integrations offering I have suggested, only consider the parts of it related to connectors

- [libs](../platform/):
  git submodules containing Kube ArangoDB, use for details about ArangoLink and StorageV2
