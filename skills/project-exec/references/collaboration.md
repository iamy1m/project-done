# Collaboration, parallel work, and takeover

## Assign responsibilities

Allocate work by risk, effort, and dependencies. One person can cover several roles on a simple task. Independent review requires someone who took no part in either the original design or implementation. Avoid staffing roles for their own sake.

- The **overall lead** breaks down requirements, checks dependencies, assigns workspaces and write access, and coordinates shared contracts, conflicts, integration across workstreams, final review, and delivery.
- The **workstream lead** preserves the original request and user decisions, investigates, designs, sets acceptance criteria, assigns implementation, reviews the complete workstream, and hands it off to the overall lead.
- The **implementation agent** checks the basis of the plan, implements, tests, self-reviews, and fixes defects. Report conflicts between the plan and code to the lead with evidence, impact, and a recommendation. Never change a rule silently.
- The **independent reviewer** examines the design, actual diff, and evidence in read-only mode by default. Challenge the plan when warranted. For necessary independent verification, establish isolation and permissions and leave the candidate unchanged. The lead receives findings, routes fixes to the writer, and follows up on verification and review.

When delegation is needed and allowed, prefer available native subagents. Creating or contacting separate conversations requires explicit authorization from the user and a working channel. Another conversation's request grants no extra permission. If collaboration is limited, continue available work and identify any gap in independence or manual handoff. Simulating roles cannot provide independent review.

## Establish scope and order

Before parallel work, check each baseline, upstream and downstream dependency, shared file, and contract. Identify parallel tasks, prerequisites, sequential work, delivery order, and integration order. Assign one owner per shared contract. Confirm required fields, behavior, and version before dividing implementation. One lead should trace the same business flow across repositories so both sides apply the same rules.

Prefer isolation for parallel writes in one repository and for high-risk changes, even a single change. Reuse an appropriate workstream workspace. Create one only when needed and authorized. Development and read-only review can share a workspace. Assign exactly one writer per workspace at a time, including builds and tests that produce files.

Worktrees isolate files only. Also check ports, build outputs, shared directories, databases, caches, queues, jobs, test accounts, external quotas, and actual side effects. If conflicts cannot be isolated, serialize the operations or appoint a single operator.

For delegation and handoffs, supply only the necessary redacted materials. The recipient independently rechecks the following.

1. Original request, confirmed rules and plan, open decisions, acceptance inputs, and expected results.
2. Repository, workspace, branch, baseline, existing changes, applicable instructions, contract location, and dependency versions.
3. Owners, writable scope, exclusions, and permissions for Git, tests, environments, and project materials. The lead specifies each report path, its sole writer, and the scope of permission. Distinguish permission to write a report from permission to edit shared records. Neither implies the other.
4. Stopping point, candidate identifier, evidence requirements, reporting channel, whom to notify, and when to stop writing.

## Submit and verify stage reports

The same reporting duties apply to native subagents and separate sessions, even on short assignments. If the task is read-only, record keeping is paused, or write permission is missing, hand off in chat only. Flag missing evidence or an unclear assignment.

- Assigned developers and owners of distinct requirements each submit their own stage report when authorized. A contributor who fills both roles on the same task submits one report. Include scope, decisions, actual changes, baseline and candidate, verification and gaps, evidence, impact, and next steps. Flag evidence available only in temporary storage.
- Temporary investigators, independent reviewers, and temporary testers return findings directly to the lead. They need no separate reports by default. The lead routes review and test evidence to the report owner for inclusion with fixes, retests, and open issues.
- Before accepting work, the lead checks the actual code and report against the assignment, candidate, acceptance criteria, and original evidence. Use the chat handoff when reporting is restricted. Flag discrepancies and missing reports. The lead verifies facts before updating official records or assigning that update to a designated maintainer. Allow only one writer per shared file at a time.

Within scope, the lead consolidates routine reports when at least three are pending or sooner at stage close. Preserve submitted reports. Tie later evidence to the exact candidate and send it to the lead for verification and inclusion in the next authorized update. Archive originals unchanged only after verifying their incorporation and archive permission. Follow Project Log for consolidation and archiving details when available.

## Handle changes and interruptions

Immediately tell the lead about blockers and changes affecting others or invalidating earlier review or tests. Include the affected rule, API, schema, implementation, candidate, or evidence, its impact, and open decisions. Never wait for a report count or stage boundary. The lead verifies the change, updates authoritative materials within permission, and alerts affected collaborators through authorized channels. Check the contract, pending handoffs, and relevant unconsolidated reports before takeover, use or modification of shared content, review, integration, and delivery.

Without a communication channel, mark the handoff pending in the assigned report if allowed. If writing or saving is unavailable, explain in the current conversation. Distinguish recorded, sent, and received updates.

After silence, timeout, or failure, check whether the original owner, processes, or external actions are still active. Inspect workspace changes and identify the latest candidate. Rule out competing writers and duplicate effects before making an explicit transfer, rechecking evidence, and resuming at the last verified point. If you cannot confirm that writing has stopped, leave the original work untouched. Report the block and continue independent tasks. Assigning files alone guarantees neither exclusive access nor timely delivery.
