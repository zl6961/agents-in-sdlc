---
title: "课程 7 - 创建并使用 QA 智能体"
description: "创建 QA 自定义智能体，结合 issue 需求、quality-checks 技能和 Playwright MCP。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

已经使用 `quality-checks` 技能运行自动化检查，也使用 Playwright MCP 在浏览器中体验了筛选功能。现在将这些能力整合到一个自定义智能体中，并为其定义清晰的 QA 流程。

本课将完成以下任务：

- 了解自定义智能体如何结合说明、技能和 MCP 工具。
- 创建并检查可复用的质量保证配置。
- 选择 QA 智能体，根据筛选功能的 issue 检查其发现。

## 场景

Tailspin Toys 希望在创建拉取请求（PR）前，以一致的方式检查需求、代码质量、自动化检查、测试覆盖率和浏览器行为。自定义智能体可以协调整个 QA 流程，并生成可复用的报告。

## 什么是自定义智能体？

自定义智能体是通过 Markdown 配置文件定义的专用 Copilot。配置文件会说明智能体的用途、说明和可用工具。本工作坊将在 `.github/agents/qa.agent.md` 中定义 QA 角色，并在 Copilot CLI 中选择它。

之前使用过的自定义项各有不同的作用：存储库说明用于描述团队标准，`quality-checks` 技能封装可重复执行的检查，Playwright MCP 提供浏览器工具。QA 配置文件会指示 Copilot 如何使用这些能力来评估需求并报告结果。它不会取代其他功能，也不需要另开一段对话。

## 创建 QA 配置文件

打开功能 PR 前，请 Copilot 创建可复用的 QA 配置文件。配置文件将明确 QA 应执行哪些检查，以及必须遵守哪些边界。

1. 返回 Codespace，并确认筛选功能对话处于交互模式。
2. 请默认智能体创建自定义智能体：

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## 检查配置文件

使用新智能体前，先检查其配置文件，确认 Copilot 已记录预期的 QA 流程和边界。这样可避免配置不完整或范围过宽的智能体在你只想验证功能时修改实现。

1. 输入 `/diff`，打开 `.github/agents/qa.agent.md`。
2. 阅读 frontmatter。`description` 是必填字段；`name` 是可选字段，但填写后会显示清晰的名称。
3. 阅读配置说明，确认 QA 会从需求开始，遵循存储库说明、运行 `quality-checks` 技能并使用 Playwright MCP。
4. 确认 QA 会提供支持证据、修改实现代码前会先询问，而且不会提交变更或打开拉取请求。
5. 如果配置文件遗漏了上述职责或边界，请让默认智能体修改后再继续。

## 根据 issue 执行 QA

Copilot CLI 会在对话启动时加载项目智能体。创建配置文件后，恢复同一段筛选功能对话，然后选择 QA，以便它使用已有的 issue 和规划决定。

1. 输入以下命令启用智能体：

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 刚创建的智能体可能尚未显示在可用智能体列表中。不过，它仍可通过上述命令启用。

2. 使用以下提示，请 QA 智能体检查功能：

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA 智能体会开始工作。
4. 完成后阅读它生成的报告。

## 总结和后续步骤

已经添加了一个可复用的专用角色，并检查了它的工作。本课完成了以下任务：

- 了解自定义智能体如何结合说明、技能和 MCP 工具。
- 创建并检查可复用的质量保证配置。
- 选择 QA 智能体，根据筛选功能的 issue 检查其发现。

实现、技能更新、QA 配置文件、测试和验证报告都已准备好进行审查。下一步将[汇总这些内容并创建功能 PR，再使用 Agent Merge][next-lesson]。

## 资源

- [为 Copilot CLI 创建自定义智能体][create-agents]
- [自定义智能体配置][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
