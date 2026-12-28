# Contributing to Project Done

Start with an example where a skill made the wrong decision. Include the prompt, what you expected, what happened, and the smallest change that would help. A synthetic example is best. Remove credentials, real project details, private paths and personal settings from every attachment and commit.

## Making a change

1. Update [English](skills/) and [Simplified Chinese](skills-zh-CN/) together. Each skill should still work alone, without private configuration. Keep the entry point short. Put specialized guidance in a linked reference.
2. Keep skill and command names, activation criteria, permission limits and stopping points consistent across editions. Check descriptions, metadata and links to each edition’s own references. Keep the [English guide](docs/en/guide.md), [Chinese guide](docs/zh-CN/guide.md), both READMEs and affected examples in sync when user-facing behavior changes.
3. Test each edition separately with equivalent prompts. Try one that should activate the behavior and one that should stop before it. For example, compare “show me the plan, read only” with “implement this approved plan through local tests.” Check that no record is written for the first prompt.
4. Try a handoff in a fresh conversation for each edition. Can it find the latest decision, identify stale evidence and respect the original permission limits? Check output in both languages when changing language behavior.
5. Describe the actual checks and remaining gaps in the pull request. Preview Markdown and diagrams on GitHub. Inspect new files and commit metadata for private content before pushing.

Please use an [issue](https://github.com/iamy1m/project-done/issues) for wider workflow changes so others can discuss the tradeoff first. Keep reports free of sensitive information.

## 中英文同步维护

同一次改动同步更新 [英文版](skills/) 和 [中文版](skills-zh-CN/)，保持技能名、命令名、触发条件、权限边界和停止点一致。检查各自的说明、元数据和参考链接。用户可见的行为有变化时，同步两版首页、手册和相关示例。用等价的请求分别验证两版的触发、停止和新会话交接行为，说明实测结果和缺口。
