---
title: "课程 9 - Copilot CLI 高效工具"
description: "探索用于管理上下文、选择模型、共享会话以及可选委派给云端智能体的斜杠命令。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

和其他优秀的 CLI 工具一样，GitHub Copilot CLI 也提供了许多斜杠命令。这些命令可用于访问高级功能、查看内部信息和设置其他选项。之前已经使用过 `/diff`、`/mcp`、`/skills`、`/agent` 和 `/pr`。现在来看看其他实用命令。

本课将完成以下任务：

- 使用 `/context` 和 `/compact` 了解 Copilot 如何管理对话上下文。
- 使用 `/model` 查看可用模型。
- 了解如何使用 `/share` 导出或共享会话。
- 了解用于并行工作、工作树和委派给云端智能体的可选命令。

## 场景

核心 CLI 工作流已经完成。现在再看看一些其他能力——管理上下文、切换模型、共享会话，以及可选地将工作委派给 [Copilot cloud agent][about-cloud-agent]。

## 探索 Copilot CLI 上下文

处理大型或复杂任务时，可能会接近模型的最大上下文窗口。Copilot CLI 会在必要时自动压缩对话，也可以使用斜杠命令自行查看或压缩上下文。

1. 返回 Codespace。如果 Copilot CLI 尚未运行，请从存储库根目录启动。
2. 输入：

   ```plaintext
   /context
   ```

3. 查看模型、当前 token 用量，以及上下文在系统说明、工具、消息和剩余空间之间的分配情况。
4. 压缩对话：

   ```plaintext
   /compact
   ```

5. 再次输入 `/context` 并比较结果。如果当前对话较短，变化可能不明显。

> [!NOTE]
> 上下文窗口接近满载时，Copilot CLI 会自动压缩上下文。需要自行决定压缩时机时，可以使用 `/compact`。如果要切换到不相关的任务并开始全新对话，请使用 `/clear` 或 `/new`。

## 选择模型

不同模型各有所长，不同开发者也有不同偏好。Copilot CLI 支持查看和选择所需模型。

1. 输入：

   ```plaintext
   /model
   ```

2. 查看可用模型和用量信息。
3. 保留当前模型、选择其他模型，或按 <kbd>Esc</kbd> 关闭列表。

## 共享会话

团队协作并分享经验，有助于提升所有人使用 AI 工具的能力。`/share` 命令可以将会话导出为 Markdown 或 HTML 文件、创建可共享的链接，或发布为 GitHub gist。

1. 输入 `/help`，查看当前安装版本中 `/share` 的选项。
2. 如果要共享此会话，请选择适合的目标位置，例如使用 `/share file` 导出本地 Markdown 文件。
3. 发送给他人或发布之前，请检查导出的内容。会话导出内容可能包含提示、回复和项目详细信息。

是否发布链接或 gist 由你决定。不要公开发布团队不打算分享的存储库内容或对话内容。

## 可选：扩展并行工作或委派任务

核心工作坊流程已完成。Copilot CLI 还提供了处理大型任务的命令：

- `/fleet` 可将独立子任务分配给多个子智能体并行执行。
- `/worktree` 可为单独任务创建隔离的 Git 工作树。
- `/delegate` 可将任务发送给 Copilot cloud agent，由其异步处理并可能创建拉取请求。

这些命令是可选的，因为它们可能会创建其他工作树或远程任务。尝试前请先启动新的、范围明确的任务，并按常规工作流检查结果。要进一步了解异步智能体工作，请继续学习 [cloud agent 工作坊][cloud-workshop]。

## 总结和后续步骤

使用 Copilot CLI 斜杠命令可以进行配置、共享会话，并了解 Copilot 的工作情况。本课完成了以下任务：

- 使用 `/context` 和 `/compact` 了解 Copilot 如何管理对话上下文。
- 使用 `/model` 查看可用模型。
- 了解如何使用 `/share` 导出或共享会话。
- 了解用于并行工作、工作树和委派给云端智能体的可选命令。

Copilot CLI 还有更多斜杠命令和功能值得探索。接下来通过[回顾已学内容][next-lesson]，并了解如何继续学习，为这段旅程收尾。

## 资源

- [Copilot CLI 命令参考][cli-reference]
- [Copilot CLI 中的上下文管理][context-management]
- [关于 Copilot cloud agent][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
