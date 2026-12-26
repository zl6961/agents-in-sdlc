---
title: "课程 10 - 回顾与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义项和更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

在 Tailspin Toys 的完整工作流中，你使用了 GitHub Copilot CLI，并完成了以下任务：

- 准备 Codespace、安装 Copilot CLI、探索项目，并找到预置的筛选 issue。
- 添加星级评分，在转发的浏览器中检查结果，并手动合并第一个拉取请求（PR）。
- 从筛选 issue 开始，在计划模式中确定方案，在自动驾驶模式中实现功能，并在交互模式中检查结果。
- 使用自定义说明指导智能体，然后自定义现有的 `quality-checks` 技能，运行单元测试、lint 和类型检查。
- 添加 Playwright Model Context Protocol (MCP) 服务器，并在真实浏览器中体验筛选功能。
- 创建并选择质量保证（QA）自定义智能体，检查需求、测试覆盖率、技能结果和浏览器证据。
- 检查完整的筛选功能变更，并授权 Agent Merge 合并筛选 PR。
- 探索用于管理上下文、模型、会话共享和可选云委派的斜杠命令。

## 已交付的内容

本工作坊包含两个 PR 里程碑，分别从更新后的 `main` 分支创建各自的分支：

1. **星级评分**：在游戏卡片上显示现有 `starRating`，并明确显示未评分状态。
2. **筛选功能和质量工作流**：实现筛选、更新说明并将其应用于功能、自定义 `quality-checks` 报告格式、创建 QA 配置文件，并包含相关测试。

从规划筛选功能到创建其 PR，你始终使用同一段对话和同一个分支。为简化工作坊，这些工作最终合并到一个 PR 中。

## 不同类型的验证

你通过多种方式检查代码：运行自动化测试、在浏览器中手动检查，以及通过 MCP 让 Copilot 在浏览器中体验功能。`quality-checks` 技能运行单元测试、lint 和类型检查，并按新格式报告结果。QA 智能体在检查需求和测试覆盖率后，将这些结果汇总起来。

新增的测试应解决真实的覆盖缺口；如果 QA 检查后确认无需新增测试，也可能是合理结果。合并授权前，请检查代码和验证证据。代码变更后，也要更新受影响的证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作结果。在本工作坊中，你更新了说明文件、自定义了技能、创建了 QA 配置文件，并配置了 MCP 服务器。可以在不同对话中复用这些自定义项，并根据团队需求调整。说明用于设定标准，技能描述可重复执行的任务，自定义智能体定义专门角色，MCP 服务器连接外部工具。请检查实际变更和工具结果，不要只看智能体的摘要。

根据任务选择合适的**模式和模型**。使用**计划模式**先梳理方案，使用**交互模式**处理需要密切协作的重点变更，使用**自动驾驶模式**处理范围明确的任务。常规编辑可选择更快的模型，复杂工作则可选择能力更强的模型。

上下文与基础设施同样重要。清楚描述要构建*什么*、*为什么*构建以及*如何*构建，会显著影响输出结果。

## 继续探索

核心工作流已完成。还可以了解一些 Copilot CLI 功能：

- 使用 `/review` 让代码审查智能体分析变更。
- 使用 `/rubber-duck` 讨论问题并获取另一个视角。
- 使用 `/fleet` 并行编排互相独立的子任务。
- 使用 `/worktree` 隔离单独任务。
- 使用 `/delegate` 将任务发送给 Copilot cloud agent。

## 后续步骤

提升工具使用能力的最佳方式就是持续使用。可以将其用于生产代码、个人项目，或那个构思多年却一直没有开始开发的小应用。与团队分享经验，也向团队学习。一如既往，继续查阅文档。

如果想通过终端继续扩展 Tailspin Toys，可以继续学习可选的[使用 Foundry 构建 Backer Concierge 系列][foundry]。如果要比较其他开发环境，可以探索 [VS Code 工作坊][vscode]、[GitHub Copilot app 工作坊][app]或 [Copilot cloud agent 工作坊][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
