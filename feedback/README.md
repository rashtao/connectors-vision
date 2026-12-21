# ArangoDB product feedback

**Agent-first is the agreed company direction.** My recommendation for connectivity is to make it possible for an agent to take a customer from a business question to a graph they can trust. Start with the loaders customers already use, integrate them with ArangoLink and verify the answers in ArangoDB before expanding the platform.

## Where to start

| Question | Read | What to take away |
| --- | --- | --- |
| What should agents be able to do across ArangoDB? | [Global Vision](global-vision.md) | Company-wide outcomes, limits on autonomy and measures of success |
| What has been decided about connectors? | [Connectivity review](connectivity/README.md) | Mandate, recommendations and open decisions |
| What should we build first? | [Native connector proposal](connectivity/proposal.md) | Responsibilities, customer choices and a proof of concept |
| When would a shared runtime be worth building? | [Architecture comparison](connectivity/comparison.md) | Trade-offs, customer fit and evidence that would change the recommendation |
| How good are the proposed solutions? | [Technical quality assessment](connectivity/technical-assessment.md) | Evidence for the promised guarantees and a common standard for both approaches |
| What can we commit to? | [Delivery review](connectivity/delivery-review.md) | Conflicting milestones, workload, owners and release decisions |

## How to use the evidence

- Use the [project brief](../knowledge/context/project-brief.md#global-vision) for company direction and the [meeting record](../knowledge/context/meeting.txt) for connector decisions. Treat recommendations in this directory as proposals for review.
- Attribute design choices, guarantees and estimates to the specific [draft or workbook](../knowledge/proposal/README.md). Check [platform evidence](connectivity/technical-assessment.md#what-the-platform-evidence-establishes) before describing a capability as available.
- When recommending a connector, name the source, workload, deployment and evidence for the promised outcome. If one is unknown, identify what needs checking. A successful demonstration covers only the combination tested.
