# Collaboration and archiving

## Assign responsibility

When working alone, maintain records directly within your permissions. When delegating, the lead checks existing permissions and assignments, names the project record location, and specifies each report's path, sole writer, and permitted scope. State separately who may edit shared records. A developer may have permission to write only their own report. Only the lead or one designated maintainer edits a given official file at a time. Assignments do not lock files.

Apply the same roles to native subagents and separate sessions. Creating or contacting a separate session requires explicit user permission and an available channel. Another session's request grants no permission.

- **Assigned developers and owners of individual requirements** each submit a concise [stage report](templates.md#stage-report) under `agent/` at handoff when authorized, even for short assignments. If you hold both roles for one task, submit one report. Give the lead the outcome and report path.
- **Independent reviewers and temporary testers** send evidence to the lead, who passes it to the relevant report owner for inclusion in the corresponding report. Capture key findings, tests, fixes, retests, and gaps. **Temporary investigators** return findings directly. These supporting roles need no separate reports by default.
- **Workstream leads** collect evidence from their teams. The overall lead verifies shared facts and resolves conflicts across workstreams.

Preserve submitted reports verbatim. The lead verifies late review or test results and links them to the original report and exact candidate in an authorized supplement or the official record. Use stable references or identify the original base directory. During read-only work, a logging pause, or without the relevant permission, hand off in chat only.

## Hand off consequential changes immediately

Notify the lead immediately through an authorized channel when a change to a shared rule, interface, schema, implementation, or version affects others, when work is blocked, or when a candidate change affects earlier review or verification. Describe the change, evidence, impact, and decisions needed. The lead verifies the evidence, updates official records promptly within scope, and notifies affected parties under the same contact rules. Keep proposals and unconfirmed changes marked as pending.

If the lead is unreachable, submit a pending handoff under `agent/` within your reporting permissions. Use a separate file only if authorized. Label the title in the project's usual wording or the language of the record, such as "Pending handoff" in English. Identify the task, affected parties, change, evidence, and outstanding checks. If the lead cannot reach a dependent party, keep the handoff open in the official records within scope. Without write access or if saving fails, flag the gap in chat immediately. Track recording, sending, and confirmed receipt separately. Never assume delivery.

On takeover and before relying on shared rules, editing related content, reviewing, integrating, or delivering, check the official records and relevant pending handoffs and unconsolidated reports directly under `agent/`. Verify each dependency's contract, version, and new evidence. Even one report since review can change what applies. Explain conflicts or missing critical evidence and pause only the dependent work. Active sessions perform these checks without background jobs.

## Consolidate reports as the lead

Before accepting a handoff, open each required report at its assigned path. Check its claims against the deliverable and the review and test evidence. For code, check the baseline, diff, relevant untracked files, and which candidate was reviewed and tested. Flag missing reports or evidence, resolve discrepancies, and recheck affected conclusions after changes. Where writing is prohibited, use the chat handoff.

Check the backlog on takeover and at stage delivery. Consolidate when at least three routine reports are pending, or sooner at stage delivery or project close. Count only submitted, unconsolidated reports directly under this project's `agent/`. Exclude drafts, unrelated material, and `archive/`. The threshold governs housekeeping only. Do not write or archive during read-only work, paused maintenance, or without the required permission.

1. Identify the reports to include in this pass. Leave new submissions for the next pass, while still handing off urgent changes immediately.
2. Check actual versions, code, and verification evidence as needed. Keep disputed or unsupported conclusions pending, regardless of submission order. Update detailed records first, then `process.md`. Check each report's conclusions, unresolved issues, pending handoffs, and evidence against the official records. Consolidation proves neither acceptance nor delivery of a notification.
3. Check each report's evidence paths before moving it. If moving a legacy report would break relative links, document its original base directory and add stable references in the official records. If the evidence still cannot be found, leave the report unchanged in place.
4. Recheck each original and destination. Move only fully incorporated, verified originals into `agent/archive/`, one at a time. Update and verify affected official references. Leave the original in place on a name collision, a changed report, incomplete processing, a failed record update, or a missing check. Never overwrite. After a partial move or update failure, verify the actual locations, repair references within scope, and report unfinished work.

Never move an entire directory, delete original reports or associated evidence, or schedule cleanup.
