---
name: project-exec
description: Analyze requirements, design changes, troubleshoot failures, implement features and fixes, test, review code, or prepare a handoff for a specific software project. Use for engineering requests under the former project-done name as well. Skip this workflow for general questions or requests limited to walkthroughs or record keeping.
---

# Project Exec

Identify the problem and the requested stopping point. Investigation, a proposal, handoff for human review, preparation for testing, and release each have a distinct scope. Scale the work to risk and read only the relevant guides. One person can work from the current conversation, project materials, and source code.

Use the user's preferred language for communication and project records. Otherwise follow the language of the request, including Chinese for Chinese requests. For code comments, follow explicit preferences and project conventions, falling back to the language of the request. Preserve identifiers, commands, paths, and error text exactly, redacting sensitive details.

## Start or resume work

1. Check the latest request, decisions, and permissions against [workspace rules, current versions, and existing changes](references/workspace.md). Reuse evidence that still applies. Recheck what could change the decision. If documentation conflicts with the code, use the [knowledge maintenance guidance](references/delivery.md) to distinguish version differences from factual errors.
2. **Agree on a plan before implementation, even for one line.** [Investigate first](references/planning.md). Explain the current behavior, recommended change, impact, and testable acceptance criteria. Confirm both approval of the specific plan and explicit permission to implement it. One message can grant both. Proceed if the user already supplied the plan and requested execution. Do not infer permission to start from agreement in principle, invocation of this skill, or an existing draft.
3. For analysis, discussion, diagnosis, review, scoping, prompts, or requested file contents alone, deliver in chat by default. Leave source and files untouched. Standing permission to maintain project records covers important conclusions within its scope. **An explicit read-only, no-save, or no-file-change instruction prohibits all writes**, including logs, archives, temporary files, checks that write, and external changes.
4. Carry valid authorization through to the agreed stopping point. For substantive changes to business rules or design, expanded scope, or missing permission, explain the change, impact, and decision needed. Pause only the affected work. Require explicit permission to delete files, modules, or fields, run migrations, upgrade dependencies, change authentication, permissions, or environment configuration, or take destructive or hard-to-reverse actions. Check permission separately for each Git step, database operation, external action, and release.

## Choose the relevant guides

- **Failures.** [Investigate](references/troubleshooting.md) the cause and current state before retrying. Resolve what you can within scope and provide minimal steps to gather any missing evidence.
- **Assigning or receiving work.** Check [responsibilities, stage reports, and handoffs](references/collaboration.md), even for brief assignments. Assign one writer per workspace at a time and one owner per shared contract. Creating or contacting a separate conversation requires explicit user authorization.
- **Design, implementation, or review.** Check [existing capabilities, readability, and call costs](references/engineering.md). When authorized, make the smallest sufficient change and complete comments on affected methods and key steps. Read [database guidance](references/database.md) for schema design, queries, transactions, database access, or calls that retrieve important data. Read [Java](references/languages/java.md) and [frontend](references/languages/frontend.md) guidance as applicable.
- **Tests and integration.** [Verify](references/verification.md) which tests actually ran and what happened at each business step. Prepare instructions, parameters, and expected evidence for operations the user must perform.
- **Review and fixes.** [Review the actual candidate](references/review.md). Start with self-review, which may suffice for small, low-risk edits. Use independent review by default for business application development and as a rule for high-risk changes. Complex risks may warrant several independent reviewers. Fix confirmed issues within scope, verify again, and repeat affected reviews. The lead checks the original request, evidence, and opportunities to simplify. Disclose gaps in required review.
- **Handoff or integration.** [Explain the change](references/delivery.md), rationale, human review path, verification coverage, and residual risk. Distinguish implementation, review, integration, release, and observed outcomes. Check for stale records, documentation updates, and reasons to retain worktrees.

## Records and experience

On handoff or after context compaction, recover the context from available materials. Check significant changes and pending handoffs. If Project Log is available, follow its activation and maintenance rules. For work needing continuity across stages, check existing records first. If none exist, ask once whether to create them, where, and what to maintain. Respect existing approval or refusal. Skip new project logs for routine small changes.

In collaborative projects with permission to record, each assigned developer and each owner of a distinct requirement submits a stage report. Check permission for that report separately from shared records. Hand off significant changes immediately. Keep decisions, candidates, defects, verification, blockers, and handoffs current within scope. Recheck them at stage boundaries and after commits, integration, or user feedback. If read-only, paused, or lacking record permission, hand off in chat only.

Consult permitted lessons as needed and verify them against the current version. At important milestones, [suggest a useful follow-up](references/delivery.md#suggest-a-useful-follow-up) when the evidence warrants one. Use Project Retro if available for difficult production incidents, retrospectives, lessons, and walkthroughs. Check permission separately for producing material, saving it, ongoing maintenance, and workflow changes. Never change rules or schedule background tasks on your own.
