# readable-code

[English](README.md) · **简体中文**

[`readable-code`](SKILL_CN.md) 是一项适用于多种编程语言的技能。编写、重构或评审代码时，它帮助编程助手选用清晰的名称、简化控制流，并用有针对性的测试发现容易忽略的错误。

**优先遵循项目已有的约定和你明确提出的要求。** 只有两者都没有规定具体写法时，才选择下一位维护者能最快理解的方案。

## 安装

在项目目录下运行 [Skills CLI](https://github.com/vercel-labs/skills)，按提示选择你使用的编程助手。

```sh
npx skills add ZackKing/readable-code
```

如果要在 [Codex 中手动安装](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)，请将 `SKILL.md`、`LICENSE` 和整个 `references/` 目录复制到以下任一位置，保持目录结构不变。

| 适用范围 | 安装位置 |
| --- | --- |
| 仅当前项目 | 项目根目录下的 `.agents/skills/readable-code/` |
| 你的所有项目 | `~/.agents/skills/readable-code/` |

## 在 Codex 中试用

在提示词里用 `$readable-code` 指定技能。例如，可以请它评审任务调度器的选择逻辑。

> $readable-code 请评审任务调度器。它应该按输入顺序，返回第一项已到执行时间且未取消的任务。怎样设计一个测试，才能发现它选错了“第一项”？

假设现在是 10:00，两个任务都未取消。排在第一位的任务 A 在 09:00 到期，排在第二位的任务 B 在 08:00 到期。按输入顺序应该返回 **A**。如果先按到期时间从早到晚排序，就会误选 **B**。如果测试里只有一个就绪任务，两种写法都会通过。

[完整示例](SKILL_CN.md#一个贯通的例子) 还涵盖了任务已取消和恰好到达执行时间的情况。

安装后，如果希望项目默认采用这套规则，可以把下面这段话加入项目的 `AGENTS.md`。

> 编写、修改、重构或评审代码时，优先遵循项目已有的约定和我在提示词中明确提出的要求。只有两者都未规定某个具体写法时，才使用 `readable-code` 技能。这同样适用于脚本、测试和代码示例。

## 逐章指南

| 主题 | 指南 |
| --- | --- |
| 命名、布局与注释 | [第 1–6 章](references_cn/01-naming-layout-comments.md) |
| 控制流、状态与拆分 | [第 7–11 章](references_cn/02-control-flow-state.md) |
| 表达、测试与设计 | [第 12–15 章及附录](references_cn/03-expression-testing-design.md) |

指南根据 Dustin Boswell 和 Trevor Foucher 合著的[《编写可读代码的艺术》](https://www.oreilly.com/library/view/the-art-of/9781449318482/)整理。标为「当代补充」的小节介绍了如何让改动易于审阅，以及如何从契约推导测试的预期结果。

## 许可证

本仓库的原创内容采用 [MIT 许可证](LICENSE) 发布。
