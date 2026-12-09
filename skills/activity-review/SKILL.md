---
name: activity-review
description: Capture activity from the current workspace and prepare source-linked document updates for human approval using an installed activity-review queue.
---

# Review workspace activity

Find the installed activity-review CLI and the configuration explicitly bound to the originating workspace. Do not infer the queue from a repository remote or a changed shell directory. If the tool/config is absent, follow its reviewed setup guide; do not create an account-wide watcher or copy another workspace's configuration.

Capture explicit authored PR URLs with the actual originating workspace roots. Automatic hook coverage is best-effort; browser operations and wrapped commands may need explicit capture. Reconcile only captured PRs. Do not scan other workspaces, transcripts or account activity to fill gaps.

Keep workspace origin separate from source classification. Work evidence stays in authorized work storage. Personal activity stays in the personal queue. Unknown document destinations remain unmapped; suggest an existing maintained document or topic from the current task rather than creating a competing tracker. A public adaptation requires its own reviewed sanitized text and destination.

Before review, inspect source-check failures and preserve uncertainty. Prepare concise changes that distinguish PR activity from deployment, delivery and measured outcomes. Preserve manual decisions and edits. Display source evidence, originating workspace, destination, privacy classification, current/proposed text and exact version.

Ask the human to approve that exact version before invoking approval or apply. Implementation approval, a prior version and local queue approval do not authorize another destination or hosted approval. Changed facts, mappings or destination text require a fresh diff. Rejected, snoozed, applying and uncertain records are not invitations to retry publication.

After approval, apply only that version and verify the resulting file/record. Local Markdown application does not commit, push, create a PR, merge or deploy; follow the target's separate contribution rules. Hosted writes require an employee/account-bound source adapter, not a developer's credentials.

Create new task worktrees inside the originating workspace using its configured creation helper and location policy. Keep existing worktrees intact. Never move them or change editor-managed storage merely to make capture discover them.

Installation must preserve existing hooks, skills and approval gates. Keep capture and scheduling disabled until the owner reviews actual bindings, tests a native runtime event and accepts the cadence. Default to PR-only matching and separate background reconciliation; do not launch a collector after every shell command. Consult the installed tool's maintained README for exact CLI syntax and adapter limits.
