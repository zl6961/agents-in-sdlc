---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几节练习中，你让 Copilot cloud agent 处理了三项任务，重点是改善用户体验和添加功能。cloud agent 可以异步自主工作，但监控这些任务仍然很重要。

可以使用多种工具管理分配给 cloud agent 的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个控制中心，可以查看所有拥有未关闭拉取请求（PR）的智能体任务、检查已执行的操作，也可以引导正在运行的会话。

本课将完成以下任务：

- 浏览智能体页面，监控 cloud agent 任务。
- 引导正在运行的会话，请求添加功能。

## 场景

分配高对比度模式任务后，团队意识到也可以同时添加浅色模式。由于目前正在更新网站样式并添加切换功能，因此加入浅色模式也很合适。现在引导智能体，让它同时添加浅色模式和高对比度模式。

## 查看 Copilot cloud agent 任务

查看分配给 Copilot cloud agent 的所有任务的当前状态。

1. 打开 [Copilot agents 页面](https://github.com/copilot/agents)。
2. 查看主窗格和左侧窗格中的任务列表。你应该能看到已分配给 Copilot 的任务，包括：
   - 更新代码文档。
   - 生成用于修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一项正在运行的任务，查看 Copilot 已执行的操作，例如：
   - 从存储库检出代码。
   - 为 Copilot 创建环境。
   - 设置 MCP 服务器。
   - 执行完成任务所需的其他步骤。

> [!NOTE]
> 显示的具体步骤会因 Copilot 的工作状态和处理方式而异。

4. 还可以查看右侧的拉取请求窗格，其中会显示 PR 和变更文件，方便进一步监控。

## 引导 cloud agent

现在已经了解如何查看活动任务，接下来请 Copilot 在实现高对比度模式时也添加浅色模式切换。

1. 选择与添加高对比度模式相关的会话。具体标题会因 Copilot 选择的名称和工作状态而异。

    ![mission control 中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到 Copilot 完成设置并开始工作。此时会看到类似下方的消息。
3. 在 **Steer active session while Copilot is working** 对话框中添加以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中突出显示引导活动云端智能体任务对话框的截图](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 会确认收到提示，并将其纳入工作流程。

## 让 Copilot 继续工作

与之前一样，Copilot 会继续处理更新后的任务！收到消息时正在执行的具体步骤完成后，它会把新要求纳入流程。

这仍然需要几分钟。等待期间，可以回顾目前学到和探索的内容。

## 总结和后续步骤

本课探索了 Copilot agents 页面——用于监控和引导 GitHub Copilot cloud agent 任务的中心位置。可以跟踪所有活动和已完成任务、审查正在执行的工作，也可以重定向运行中的任务，调整范围或提供更多指导。

本课探索了以下概念：

- 使用 mission control 和智能体页面监控 cloud agent 任务。
- 重定向正在运行的会话，请求添加功能。

Copilot 正在完成无障碍功能。接下来将[迭代改进 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot agents 页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
