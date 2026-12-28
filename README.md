<h1 align="center">
  <img src="./assets/brand/project-done.png" width="560" alt="Project Done">
</h1>
<p align="center"><strong>You decide. Agents execute. Knowledge stays with you.</strong></p>
<p align="center">
  English · <a href="./README.zh-CN.md">简体中文</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="./docs/en/guide.md">User guide</a> ·
  <a href="./examples/README.md">Worked examples</a> ·
  <a href="./LICENSE">MIT</a>
</p>

**Project Done is a collection of three complementary skills for Codex.** Use them individually or together to manage software development, from requirements and design through implementation, testing, code review, project handoffs, and retrospectives.

## Why I built Project Done

AI made writing code faster. Somehow, I was still spending a lot of time managing the work.

An agent would start coding while we were still discussing the design. Once it finished, I would remind it to review the changes, check what the tests actually covered, and fix anything it missed. Starting a new conversation often meant explaining decisions we had already made.

Sometimes, after a feature was complete, I had to go back and figure out how the generated code worked.

**I wanted to be able to step away.**

I wanted to explain the requirements, work through the design with an agent, and make the decisions that mattered. Then I could leave the implementation, testing, review, fixes, and progress tracking to the agents.

When I came back, I wanted to review the final changes, understand what had been verified, see what risks remained, and learn something from the work.

That's why I built Project Done.

## What can it do for you?

### Project Exec · Take a task through to completion

[`$project-exec`](skills/project-exec/SKILL.md) explores the existing code and helps you clarify requirements, agree on a design, and define acceptance criteria. Once you approve the plan and authorize the work, the agent proceeds through implementation, testing, code review, fixes, and verification until it reaches the agreed stopping point.

For complex tasks, multiple agents can work together. An agent who took no part in the design or implementation can review the changes independently. At handoff, you get an explanation of what changed, why it changed, what was actually tested, and where to start your own review.

### Project Log · Pick up where you left off

With your permission, [`$project-log`](skills/project-log/SKILL.md) keeps important decisions, technical designs, progress, verification results, and open questions in Markdown.

When a conversation gets long, context is compacted, you switch models, or another agent takes over, the next person can compare the record with the current code to see which decisions still apply. You spend less time explaining the same project over and over again.

### Project Retro · Learn from the work

Once a feature is complete, ask [`$project-retro`](skills/project-retro/SKILL.md) to walk you through the code, explain the design choices, and explore the tradeoffs behind the implementation. For difficult problems, revisit the investigation together and capture techniques, mistakes, and lessons you can apply to future projects.

I want AI to help me become a better engineer as well as a more productive one.

## What does a typical workflow look like?

Here’s how you might use all three skills together. Describe your requirements in Codex, then discuss the approach.

```text
$project-exec Explore the existing implementation and propose an approach.
Tell me which decisions you need from me. Read only. Don't change any files.
```

Once you're ready, hand off the work.

```text
I approve the plan. Go ahead. Take the lead and delegate as needed.
Implement the changes, run local tests, arrange an independent review,
fix any issues, and verify the fixes. You may maintain the agreed project
records through this handoff. Each developer may write their own stage report.
Stop when the changes are ready for my review. Don't commit anything.
```

When the work is complete, take a closer look.

```text
$project-retro Walk me through the core implementation. Explain why we chose
this design and what I can learn from it. Keep the walkthrough in chat.
```

You can do all of this in one conversation or continue across several sessions. **You decide what to build, where your input matters, and when the agents should stop. The agents carry the work forward within those limits.**

## Quick start

Start with Project Exec in English. If you use the skill installer, paste this into Codex.

```text
$skill-installer Install skills/project-exec from the GitHub repository
iamy1m/project-done at ref v1.1.0. Keep any existing installation.
```

Choose [`skills/`](skills/) for English or [`skills-zh-CN/`](skills-zh-CN/) for Simplified Chinese. Both editions use the same commands, so install each skill in one language only. See the [installation guide](docs/en/guide.md#installation) to add Log and Retro, install manually, or upgrade.

## How it works

```mermaid
flowchart TD
  A[You describe the task] --> B[Exec checks the code and proposes acceptance cases]
  B --> C{Approve the plan and authorize the work?}
  C -->|Revise| B
  C -->|Yes| D[Implement, test and self-review]
  D --> E[Independent review when needed and available]
  E -->|Issues found| D
  E --> F[Lead checks the final changes and evidence]
  F --> G[You review the diff and decide what ships]
  B -. Decisions .-> L[(Log)]
  F -. Results and gaps .-> L
  L -. Resume in a new session .-> B
  G -->|On request| R[Retro explains the code and extracts lessons]
```

For a small fix, a short plan, a focused test and self-review may be enough. For a larger change, the lead assigns one writer per workspace. Complex changes may warrant several reviewers who assess the same version independently. The lead resolves disagreements using evidence and brings scope changes back to you.

If independent review is unavailable, the handoff should say so. With permission to submit [stage reports](docs/en/guide.md#2-preserve-a-decision-and-resume), each developer and each owner of a separate requirement submits one, even for short assignments. The lead checks the evidence against the actual changes.

## Worked examples

**Three tests passed. The customer still saw the wrong answer.** In the fictional [order cancellation example](examples/README.md#feature-walkthrough), payment clears just before cancellation. The order stays paid, yet the handler tells the customer it was cancelled. An independent reviewer spots what all three tests missed. The developer reproduces the bug by making payment win the race in a test.

| Situation | What to ask |
| --- | --- |
| [Feature development](examples/README.md#feature-walkthrough) | Which outcome should the customer see if payment wins? Agree on that before implementation. |
| [Small bug](examples/README.md#small-bug) | Can we prove the fix with three formatter inputs and skip the project record? |
| [Incident investigation](examples/README.md#production-incident) | Which redacted event would tell us whether the first request or a retry changed the order? |
| [Multi-agent handoff](examples/README.md#5-pick-up-in-another-session) | Who owns the next edit, and do the previous tests still cover this version? |
| [Code walkthrough](docs/en/guide.md#3-learn-how-it-works) | Follow one exported row. Where could it disappear, and which test would notice? |

## Documentation

You can use each skill without a custom `AGENTS.md`. To set project preferences, including how to divide work between SQL and application code, see [Configuration](docs/en/guide.md#configuration). Database access and SQL execution each require permission.

[User guide](docs/en/guide.md) · [Worked examples](examples/README.md) · [简体中文手册](docs/zh-CN/guide.md) · [Logos](assets/brand) · [Changelog](CHANGELOG.md)

## FAQ

**Do the skills run in the background or lock files?** No. They are instructions for Codex. Agent availability, isolation and access controls depend on your tools. Keep private records outside public repositories.

**Does approval include pushing or deploying?** Only when you explicitly authorize those steps. A change ready for human review may still need integration testing.

**Can I use another language or switch models?** Either edition can reply and keep records in your preferred language. When switching models, start by checking the record against the current code. Behavior can vary by model.

## Contributing

Found a case where an agent started too early or missed a handoff? Share a small, fictional reproduction with the expected stopping point. See [Contributing](CONTRIBUTING.md).

## License

[MIT](LICENSE)
