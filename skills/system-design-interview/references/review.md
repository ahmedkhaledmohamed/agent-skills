# Review a system-design interview artifact

Assess observable qualities separately. A rendered diagram, a successful syntax check, or plausible component names alone do not establish a sound design. Use the user's requirements and chosen scope as the basis; do not turn this guide into a numerical benchmark or an automatic publication gate.

| Dimension | Evidence to inspect | Material problem |
| --- | --- | --- |
| User journey | Actor, initiating action, immediate response, later work, and visible result; matching architecture paths | Reader must infer the user's goal or cannot connect it to the backend |
| Complete board | Editable requirements, quality targets, exclusions, assumptions, estimates, contracts, data, architecture, and selected deep dives | A component inventory is delivered for a complete interview request |
| Connected flow | Actual directed requests, responses, events, and data access within understandable boundaries | An important participant or dependency is disconnected or a label contradicts its direction |
| Timing and outcomes | Meaning of acknowledgments, pending states, overlapping actions, and actual outcome evidence | Acceptance is presented as completion, or reading order invents a dependency |
| Failure behavior | A complete failure path, retry/duplicate behavior, overload response, and recovery when relevant | Happy-path components conceal an unresolved loss, duplication, or overload problem |
| Design justification | Calculations and trade-offs connected to requirements | Targets are treated as measured performance, or infrastructure is added without a responsibility |
| Cross-view consistency | Same participants, identifiers, contracts, assumptions, and guarantees across views | A focused view silently changes the architecture |
| Visual quality | Actual render at useful zoom, labels, arrow endpoints, boundaries, and readable text | Clipping, obstructed relationships, or a preview that hides material content |
| Portability | Complete editable source, usable relative references, declared tool limitations | Artifact depends on a private source or an unavailable tool without saying so |
| Scope | Work matches the current task and requested format | A narrow follow-up is expanded into unrelated redesign or a different editor |

A useful readiness decision explains which material issues were corrected, which remain, and what verification was actually performed. Keep assumptions explicit rather than assigning unsupported confidence scores.

## Behavioral checks for changes to the skill

Try a realistic request from a different system before broadening the method. For example, a collaborative cursor-presence service has long-lived connections, expiry, and fanout concerns; a queued report generator has delayed completion and download authorization. Give a trial agent the request and skill without supplying an intended architecture.

Inspect its actual artifact for connected user flows, honest assumptions, justified components, visible pending/failure states, and compliance with the requested format. Also try a narrow follow-up to confirm that the skill does not regenerate the complete design unnecessarily. Record the actual scope, method, artifacts, and limits in the change review. A structured review is useful evidence for that trial, not proof of cross-runtime compatibility.
