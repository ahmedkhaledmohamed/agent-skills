---
name: system-design-interview
description: Create or revise complete system-design interview boards with a prominent user journey, connected request flows, and focused technical deep dives. Use for interview preparation; keep narrow follow-up questions scoped to the requested part.
---

# Prepare a system-design interview board

Create an editable interview artifact that explains how a user action becomes an observable outcome and why the proposed design fits its requirements. Default to a complete board with focused views for deep dives. Respect an explicitly narrower request, the requested format, existing approvals, and local instructions.

## Frame the design

Use the supplied prompt and existing task context. Separate stated requirements, assumptions introduced for practice, and decisions still open. Ask only for missing information that materially changes the design; label reasonable practice assumptions. Describe a hypothetical architecture as a proposal, and inspect current code or contracts before claiming how an existing system behaves.

Choose the important user journey before decomposing the backend. Identify the actor, trigger, immediate response, work completed later, visible outcome, and an important failure. Use as many stages as the scenario needs. A notification example's four stages are illustrative, not a required structure. Distinguish the primary user from other affected people, devices, and external actors.

## Build the board

Read the [board guide](references/board-guide.md) when creating or substantially revising a complete board. For a narrow follow-up, use only the relevant part and preserve the established design.

- Put the journey where the reader encounters it before infrastructure detail. Match its stage numbers or names to the architecture interactions. Identify which actions can overlap; reading order must not imply that independent work waits for an earlier stage.
- Keep editable requirements, quantified quality targets, scope exclusions, assumptions, and relevant capacity estimates on the board. Derive estimates from the scenario and distinguish request volume, external input, retries, and downstream fanout. Targets and arithmetic are not evidence of achieved performance.
- Draw a connected architecture from the client through needed edge or gateway components, backend services, storage, and downstream systems. Include components because they have a required responsibility. Show boundaries, directional relationships, protocols or payloads, and synchronous versus asynchronous work. Explain the transport separately when a workflow-level asynchronous callback uses an HTTP request.
- Include API contracts, high-level identifiers and access patterns, storage trade-offs, and representative success and failure flows. Connect decisions to requirements; choose deep dives for consequential bottlenecks, consistency, backpressure, retries, recovery, or alternatives. Adapt depth to the user's role and instructions.
- Distinguish acknowledgment, accepted work, completed processing, delivery evidence, and human action wherever the scenario makes them different. Show what the user sees while an outcome remains pending or uncertain.

## Choose focused views and tools

Use focused views when they answer a concrete question: context for scope and external actors; containers for runtime responsibilities; sequences for ordering and retries; deployment for placement and shared failure boundaries. Keep identities, behavior, and assumptions consistent across views. A container is a runtime application or data store, not necessarily an operating-system container; deployment is a supporting view, not C4's code level.

Honor the requested editor and native source format. Optional C4, Mermaid, or Excalidraw helpers may handle notation and mechanics when available, but must preserve the user's chosen surface, output scope, and this board's intended story. No particular helper, connector, cloud provider, or renderer is a prerequisite for the method.

For Excalidraw, deliver an actual editable `.excalidraw` scene with editable requirements and notes; a raster image alone is insufficient. Use available renderer/editor capabilities, follow applicable local delegation rules, and keep the native source alongside a preview. For text-defined formats, retain the editable definitions. A requested single-view artifact does not require a full additional board.

## Verify and deliver

Use the [review criteria](references/review.md) to check the artifact. Trace a success path and a consequential failure through the actual arrows and contracts. Check acknowledgment guarantees, retries, duplicates, and status reads against the selected consistency model. Repair contradictions before treating the artifact as ready.

Render and visually inspect at the intended reading size, including focused crops or zoom for dense boards. Check text, arrow endpoints, labels, panel boundaries, and consistency with focused views. If a renderer is unavailable, identify the unverified visual checks and deliver the editable source without claiming visual verification.

Return links or local paths to the native artifact and previews, summarize verification and material limitations, and preserve the user's publication and repository approval rules. Keep task decisions in the existing working document; this skill does not create a competing tracker or authorize publication.

For a compact fictional walkthrough and the distinction between explanatory order and execution order, see [the example](references/example.md).
