# Complete interview board guide

Use this as a coverage guide. Adapt placement and detail to the design and audience; it is not a requirement to use these exact headings or to draw unnecessary infrastructure.

## Journey and outcome

Start with the user's intent and action, then explain the immediate response, later work, and what each actor can observe. Connect journey stages to numbered or named paths in the architecture. Use plain-language outcomes alongside technical acknowledgments.

A stage describes behavior, not a screen or component. “The customer submits an order and sees Pending” identifies an action and response. A label such as “checkout service” needs a responsibility and actual relationships before it explains that experience. Explicitly show where the journey branches or repeats. If status checks or other actions can overlap background work, state that; the reading order is not a global execution schedule.

## Requirements and capacity

Keep the supplied prompt distinct from added assumptions. Include functional requirements, relevant quantified non-functional targets, excluded scope, and the assumptions behind estimates. Examples of quality targets include request latency percentiles, availability, freshness, durability, or recovery time; select what matters for the problem.

Show enough arithmetic to connect demand to design. Separate average demand from an explicitly assumed or scenario-derived peak. Distinguish active connections from connection establishments per second, incoming writes from fanout deliveries, and primary requests from retries. Relate backlog to outage duration and recovery capacity when a queue is involved. State what an estimate excludes, such as replication or indexes. Avoid adding calculations that do not influence a decision.

## Connected architecture

Trace the actual path between actors, client applications, backend responsibilities, storage, and external systems. Include a gateway, load balancer, cache, broker, or scheduler only when it serves a stated need. Make internal and external boundaries visible; add trust, ownership, or deployment boundaries when relevant.

Name relationships by what crosses them, with a direction that matches the label. Specify relevant protocol or payload details. Distinguish synchronous calls from asynchronous work with explicit labels or a legend. An HTTP callback may represent a later event in the workflow while still requiring an HTTP response. A dashed line has no universal meaning across notations; explain the selected convention, and preserve established UML semantics when claiming UML conformance.

Use one abstraction level per focused structural view. Show client/gateway/server communication, service responsibilities, scaling, backpressure, and failure consequences at the depth needed for the interview. Keep storage and data modeling high level unless they are central to a requirement or the user requests a deeper treatment.

## Contracts and data

Include representative operations with inputs, identifiers, authentication or authorization boundaries where relevant, response semantics, and meaningful failure behavior. Define idempotency scope when a request may repeat. Explain what an acknowledgment guarantees and what happens if the caller cannot tell whether a request succeeded.

List the important entities, identifiers, and access patterns. Explain storage choices through the operations and consistency they support. Tie cache freshness or invalidation to visible behavior. Keep the APIs, identifiers, events, and data ownership consistent with the architecture.

## Success, failure, and deep dives

Walk one complete successful interaction from the user action to its visible result. Walk a consequential failure to the point where the user receives a result, retries, waits, or can recover. Cover pending and uncertain states as needed.

Choose deep dives based on the design's limits. Useful questions include:

- Which resource saturates first, how is load partitioned, and what happens to new work?
- Which actions wait synchronously, and where can delayed processing change the user experience?
- How are duplicates, lost responses, late events, and retry amplification handled?
- What consistency is required, and which stale or conflicting observations are acceptable?
- How are dependencies recovered, work reconciled, and capacity preserved during backlog drain?
- Which measurements reveal a user-visible failure, and which alternative changes the main trade-off?

A focused sequence, deployment, or container view should resolve one of these questions. Preserve the complete board as the interview overview unless the user explicitly requests a narrower artifact.

## Format and evidence

Keep source editable and previews readable. A large board may need zoom and focused views; do not replace meaningful content with unreadably small text. Keep visual decoration subordinate to the journey and architecture. Label proposed behavior, practice assumptions, measured results, and unknown evidence distinctly.

Method references, rather than mandatory templates: [C4 diagrams](https://c4model.com/diagrams), [C4 notation](https://c4model.com/diagrams/notation), [arc42 runtime view](https://docs.arc42.org/section-6/), and [Hello Interview delivery framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery). The board combines selected ideas; it does not claim formal conformance to all of them.
