# Using Project Done

[Home](../../README.md) · [简体中文](../zh-CN/guide.md) · [Worked examples](../../examples/README.md)

For your first run, choose one task and one stopping point. A good trial is asking Exec to explain a small bug and waiting for its plan. You need no project records, special services or changes to your repository to try that.

## Installation

Use a Codex client that supports [Agent Skills](https://developers.openai.com/codex/skills/). Choose **one** installation method. The [v1.1.0](https://github.com/iamy1m/project-done/releases/tag/v1.1.0) examples below use the English edition from [`skills/`](../../skills/). For Simplified Chinese, use [`skills-zh-CN/`](../../skills-zh-CN/) as the source directory instead. The destination stays the same.

Both editions use the same commands. **Install only one edition of each skill.** Check user and project directories for existing copies and local edits. To upgrade or switch languages, [back up and move the old copy](#upgrade-migrate-or-roll-back) before installing the new one. Switching languages leaves task permissions unchanged.

### From a local copy of this branch

Check the version of your local copy, then copy the complete skill directory, including references and metadata. For example, copy `skills/project-exec/` to `$HOME/.agents/skills/project-exec/`.

### From Codex

If the [skill installer](https://github.com/openai/skills/blob/main/skills/.system/skill-installer/SKILL.md) is available, paste this into Codex. Keep only the paths you need. If you already installed Exec from the README, remove the `skills/project-exec` line to add Log and Retro.

```text
$skill-installer Install these paths from iamy1m/project-done on GitHub
at ref v1.1.0 in my user skills directory. Before copying, check for
existing installations. If you find any, stop and show me their paths.
skills/project-exec
skills/project-log
skills/project-retro
```

### Manual installation

If you prefer to inspect the files first, download the [v1.1.0 source ZIP](https://github.com/iamy1m/project-done/archive/refs/tags/v1.1.0.zip). Extract it and copy the desired directories from `skills/` into your user skills directory. For example, the execution skill entry point should be `$HOME/.agents/skills/project-exec/SKILL.md`. Project-only installs can use the repository's `.agents/skills/` with the project owner's approval.

Alternatively, run this in a POSIX shell with Git and `mktemp`. Keep only the names you need on the `set --` line. The script stops before copying if a destination already exists. The last line of output identifies the temporary checkout for inspection.

```sh
(
  set -eu
  src="$(mktemp -d)"
  git clone --quiet --depth 1 --branch v1.1.0 \
    https://github.com/iamy1m/project-done.git "$src"
  dst="$HOME/.agents/skills"
  set -- project-exec project-log project-retro
  for name do
    if [ -e "$dst/$name" ] || [ -L "$dst/$name" ]; then
      printf 'Already exists: %s\n' "$dst/$name" >&2
      exit 1
    fi
  done
  mkdir -p "$dst"
  for name do
    cp -R "$src/skills/$name" "$dst/"
  done
  printf 'Installed in %s\nSource checkout: %s\n' "$dst" "$src"
)
```

### Check your installation

Open a new turn in Codex and type `$` to find the installed names. If a skill is missing, check for an extra directory level, duplicate names across scopes, or a disabled skill, then restart Codex if needed. Try one of the read-only prompts below. A name in the menu confirms discovery. The answer should also respect the requested stopping point.

An existing conversation may still use earlier instructions. Ask it to “reread my personal and project rules, the installed `SKILL.md` and the relevant references, then continue within the original permissions.”

### Upgrade, migrate or roll back

1. Identify the active skill directories and any local edits. Back up the old directories outside all skill discovery locations. Move replaced versions out of those locations before installing. Keep private project records separate.
2. Coming from `engineering-workflow` or `project-progress`? Use `$project-exec` for execution and `$project-log` for continuity. Replace any old execution call to `$project-done` with `$project-exec`. Old names in conversation do not install command aliases.
3. Install your chosen version and language. Ask Log to read your existing `process.md` without writing. Verify the current decision and next step. Existing record names, languages and links can stay in place.
4. To uninstall, move the selected skill directories out of discovery. To roll back, restore your backup at the previous scope. Recheck discovery and any explicit references in your instructions. Leave your records intact.

## Configuration

The skills work without a custom `AGENTS.md`. For stable preferences, adapt [this optional example](../../examples/AGENTS.example.md) in your own instructions. Keep private paths and credentials out of public repositories. Either edition can use your preferred language for replies and records. For example, ask “请用中文讲解这次改动，保留原始方法名” for a Chinese explanation with the original identifiers.

You can specify how to divide work between SQL and application code and which exceptions need your approval. For an important query or a new table, Exec first checks similar local schemas, indexes and conventions. If live evidence is needed, check that the purpose, environment, scope and operations are authorized before connecting. Reuse valid permissions within scope. Schema inspection alone excludes access to business records. Approving a design grants no permission to run SQL.

The following names are placeholders for private folders you choose. Replace them in prompts. They are not environment variables. A storage location alone grants no write permission.

| What to keep | Typical location | When to use it |
| --- | --- | --- |
| Current task and handoff | `<progress-root>/<project>/process.md` | A decision or its evidence must survive a change of session |
| Standalone investigation | `<progress-root>/issues/<date>-<issue>.md` | A significant problem has no parent project |
| Project retrospective | `<progress-root>/<project>/retro.md` | Compare the original goal with the outcome |
| Personal lesson | `<retro-root>/lessons/<topic>.md` | A conditional rule could help in a different project |
| Incident | `<retro-root>/incidents/<date>-<issue>.md` | Preserve a difficult diagnosis, including unresolved causes |

A single feature can span several repositories. Keep one record for the feature. Split work when it has its own acceptance criteria and can be handed off separately.

## Run a task

### 1. Decide what needs your input

```text
$project-exec The order list shows a dash for zero. Trace the value
from the response to the formatter. Read only. Tell me which values
are affected and propose one small change with acceptance cases.
```

Look for the current behavior, affected scope and a test you can observe. If zero might mean “unknown,” decide the business meaning first. Once settled, you can grant a complete, bounded assignment.

```text
Zero is a valid quantity. I approve the proposed missing-value check.
Implement it in the formatter and its tests. Run local tests, review
and fix within scope. Stop at my review. No commit or external calls.
```

Give each workspace one writer. From design through final review, ask whether a new helper or type makes the main flow easier to follow. A clear sequence can stay together regardless of line count.

For complex changes, risk may justify multiple reviewers who took no part in design or implementation. Each assesses the same version, including new files, independently. The lead resolves disagreements using evidence. After a fix, repeat the affected checks and return the revised version to the same reviewers. Identify any review gaps at handoff.

### 2. Preserve a decision and resume

An isolated quick fix usually needs no new record. For ongoing work, agree once on the project, location, owner and duration. Record significant changes while work is happening. A session can run out of context without warning.

```text
$project-log Check for an existing order export record. I authorize
the lead in this session to create or update <progress-root>/order-export/
through review. Keep the current decision, why it changed, affected
version, test evidence, blockers and next action. No code changes.
```

The prompt above authorizes only the lead to write. If you also authorize stage reports, the lead assigns a path under `agent/`, one writer and explicit limits for each report. The role determines what to hand off, even for a short assignment.

- Each assigned developer and each owner of an individual requirement submits a stage report with the version, changes, evidence and gaps. One person covering both roles on the same task submits one report.
- Temporary investigators report back directly. Independent reviewers and temporary testers send findings to the lead, who checks that key evidence reaches the relevant report. These roles usually need no separate report.
- The lead checks reports against the actual changes. Only the lead or designated maintainer updates the shared record within its scope. For read-only work, paused logging or missing write permission, hand off in chat without writing or archiving.

Flag changes affecting others immediately. The lead consolidates routine reports once three accumulate or when the stage ends, whichever comes first. Archive originals unchanged only after checking the evidence and incorporating the findings. After a commit, integration or user feedback, check which conclusions still hold.

In a new session, start by reading. Transfer responsibility explicitly when the earlier assignment has expired.

```text
$project-log Read <progress-root>/order-export/process.md and pending
handoffs. Check the working copy. Which decision still applies, which
tests describe a different version, and what should happen next?
Read only. Do not archive or update anything.
```

### 3. Learn how it works

```text
$project-retro Walk me through one export from request to downloaded
row. Show me where duplicates could disappear and which test would
notice. Give me three files to read in order. Keep this in chat.
```

At a milestone or project close, Retro may suggest revisiting a specific outcome and explain how it could improve a future decision. It skips repeated suggestions and waits for your confirmation. You can also ask directly for a retrospective in chat.

For an incident, ask which evidence distinguishes competing causes. For a growth review, compare several decisions over time and request one practice to try next. Saving each kind of record needs its own scope. A project log does not authorize saving a lesson. Saving a walkthrough requires an explicit request for that walkthrough.

## Common questions

**Can I ask for diagnosis without granting access?** Yes. Share a redacted symptom and the known version. Ask for the smallest check an authorized operator could perform, the result to look for and what each outcome would mean. See the [incident example](../../examples/README.md#production-incident).

**What if an agent says “done”?** Ask which version was reviewed, what ran and what was actually observed. Compiling tests, running a mock, exercising a live service and releasing a change establish different facts.

**Can the skills keep two writers from colliding?** They guide assignments and handoffs. Isolation, file permissions and concurrency controls come from your tools. Use separate workspaces when edits need to overlap. Stop writes if ownership is unclear.

**Will behavior change with a different model?** It can. Try a read-only task and a handoff first. Use explicit skill names, short acceptance cases and clear limits. Verify that the model stops at the requested point before expanding its scope.
