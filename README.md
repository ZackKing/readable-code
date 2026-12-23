# readable-code

**English** · [简体中文](README_CN.md)

[`readable-code`](SKILL.md) is an agent skill for writing, refactoring, and reviewing code in any language. It helps coding agents choose clear names, simplify control flow, and write tests that catch plausible mistakes.

**Project conventions and your explicit instructions come first.** When both leave a choice open, the skill favors the version the next maintainer can understand most quickly.

## Install

Run the [Skills CLI](https://github.com/vercel-labs/skills) in your project and select your coding agent.

```sh
npx skills add ZackKing/readable-code
```

For a manual [Codex installation](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills), copy `SKILL.md`, `LICENSE`, and the entire `references/` directory into one of these locations. Keep the directory structure intact.

| Scope | Destination |
| --- | --- |
| Current project | `.agents/skills/readable-code/` in the project root |
| All your projects | `~/.agents/skills/readable-code/` |

## Try it in Codex

Mention `$readable-code` in a prompt. For example, ask for a focused review of a task scheduler.

> $readable-code Review the scheduler. It should return the first task in input order that is due and hasn't been canceled. Which test would catch a mistake in how it chooses the first task?

Suppose it's 10:00 and both tasks are active. Task A appears first and was due at 09:00. Task B appears second and was due at 08:00. The expected result is **A**. An implementation that sorts by due time would return **B**. A test with only one ready task would miss the difference.

The [worked example](SKILL.md#worked-example) also covers cancellation and tasks due exactly now.

To make this the default for a project, add the following instruction to its `AGENTS.md` after installing the skill.

> When writing, editing, refactoring, or reviewing code, follow project conventions and my explicit instructions first. Use the `readable-code` skill only for choices both leave open. Apply the same rule to scripts, tests, and code examples.

## Chapter guides

| Topic | Guide |
| --- | --- |
| Naming, layout, and comments | [Chapters 1–6](references/01-naming-layout-comments.md) |
| Control flow, state, and decomposition | [Chapters 7–11](references/02-control-flow-state.md) |
| Expressing ideas, testing, and design | [Chapters 12–15 and appendix](references/03-expression-testing-design.md) |

The guides draw on [*The Art of Readable Code*](https://www.oreilly.com/library/view/the-art-of/9781449318482/) by Dustin Boswell and Trevor Foucher. The sections labeled **Modern Practice** add guidance on reviewing changes and deriving test expectations from a contract.

## License

The original content in this repository is licensed under the [MIT License](LICENSE).
