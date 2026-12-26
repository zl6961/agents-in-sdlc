---
title: "练习 5：迭代改进 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作成果

在本实验中，你与 GitHub Copilot 合作完成了多个改善用户体验和添加功能的任务：为代码添加文档、构建供设计团队迭代的相关游戏功能，以及实现高对比度和浅色模式等无障碍功能。现在查看代码变更；如有需要，也可以向 Copilot 提供反馈，改进结果。

### 场景

前面已经多次强调，加入生成式 AI 并不会改变软件设计和 DevOps 的基本原则。仍然需要审查生成的代码，并遵循正常的 DevOps 流程。接下来审查 GitHub Copilot 创建文档、相关游戏功能和无障碍功能的建议，然后再为团队启用代码审查。

## 安全与 GitHub Copilot cloud agent

由于 Copilot cloud agent 会在无人监督的情况下异步执行任务，因此设置了一些安全限制：

- Copilot 只对存储库拥有读取权限，对其工作分支拥有写入权限。
- cloud agent 在 GitHub Actions 中运行，并在单独的临时环境中工作。
- 任何 GitHub Actions 工作流都必须经过人工批准后才能运行。
- 默认情况下，[对外部资源的访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，MCP 服务器也在限制范围内。

## 审查生成的文档

先查看 GitHub Copilot cloud agent 创建的第一个拉取请求（PR），其中为代码添加了文档。此处将使用 GitHub.com 上的标准 PR 界面。

> [!NOTE]
> 查看 PR 时，可能会看到 GitHub Copilot 被防火墙阻止的警告。这是**预期行为**，因为 Copilot 默认只能有限访问外部资源，包括外部 MCP 服务器。如果需要，可以[自定义或禁用 Copilot cloud agent 的防火墙][agent-firewall]。

1. 在新浏览器选项卡中打开 GitHub.com 上的存储库。
2. 选择 **Pull Requests**，打开 PR 列表。
3. 打开标题类似 **Add missing documentation** 的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 会带有 **[WIP]** 标记。此时请等待 Copilot 完成工作，这可能需要几分钟。你可以稍作休息，或回顾已经学到的内容。

4. PR 准备就绪后，选择 **Files changed** 选项卡并审查变更。

    ![Files changed 选项卡](../../../_images/shared-pr-files-changed.png)

5. 查看更新后的代码，其中包含新增的 TSDoc 文档注释和其他文档。具体变更会有所不同。

    查看时，留意 TSDoc 文档注释、TypeScript 约定和文件注释头。这些要求来自练习 2 开始时查看的自定义说明文件。

6. 审查更新并确认没有问题后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有工作流等待批准的提示。
8. 如果工作流正在等待批准，请选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 工作流应在 PR 的 checks 区域中排队运行。正常情况下，单一 Astro 应用的项目检查会通过。完成可能需要几分钟。

## 请求 GitHub Copilot 修改

与 Copilot 协作处理 PR 并非单向流程。你可以像标记团队成员一样，在 PR 评论或代码行内评论中标记 Copilot。Copilot 会读取这些评论，并启动另一个会话来处理请求。由于结果具有非确定性，无法提供固定的提示文本。可以请 Copilot：

- 在每个代码文件顶部添加简要说明文件用途的注释头。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 创建 README，说明 Astro 应用的结构。

1. 在生成的文档相关位置添加评论，并像标记其他用户一样标记 **@copilot**。可以采用上述建议，或针对代码文档提出其他修改要求。
2. 选择 **View Session**，观察 Copilot 执行工作。注意 Copilot 会启动新的会话来进行更新。
3. 选择 **Back to pull request** 可返回 PR。

    ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成变更后，PR 中应会出现新的提交。
5. 选择 **Files changed** 选项卡并审查变更。

可以继续迭代，直到对结果满意。满意后，可将 PR 从草稿改为准备审查，然后合并。

![Convert PR to ready](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

现在查看 Copilot 为解决“在游戏详情页显示相关游戏” issue 而创建的 PR。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似 **Show related games on the game details page** 的 PR。
4. 选择 **Files changed** 选项卡并审查生成的代码。
5. 确认更新没有问题后，返回 **Conversation** 选项卡并向下滚动。
6. 查看是否有工作流等待批准的提示。
7. 如果工作流正在等待批准，请选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. 工作流应在 PR 的 checks 区域中排队运行。正常情况下，单一 Astro 应用的项目检查会通过。完成可能需要几分钟。
9. **可选：**可以在 Codespace 中切换到此分支，手动测试相关游戏功能。打开 Codespace 中的终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名，例如 **copilot/fix-8**）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot 已经构建了相关游戏功能！与之前一样，可以通过迭代请求 cloud agent 修改，例如调整显示的相关游戏数量，或要求添加文件注释头和 TSDoc 注释（请记住，分配此任务时还没有更新自定义说明）。可以在 **Conversation** 选项卡中添加评论，Copilot 会读取评论并启动新会话。

## 审查无障碍功能

最后，审查使用无障碍自定义智能体实现的功能。此 PR 应同时包含练习 3 中分配的高对比度模式，以及练习 4 中在 mission control 里提出的浅色模式。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似 **Add high contrast mode to website** 的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 会带有 **[WIP]** 标记。请等待 Copilot 完成工作，这可能需要几分钟。

4. 选择 **Files changed** 选项卡并审查生成的代码。
5. 检查实现，重点关注：
   - 用于切换模式的 UI 组件。
   - 使用 local storage 保存用户偏好。
   - 高对比度和浅色模式的 CSS 或样式变更。
   - 无障碍属性（ARIA 标签、键盘导航等）。
   - 管理模式切换的 JavaScript/TypeScript 代码。
6. 确认更新没有问题后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有工作流等待批准的提示。
8. 如果工作流正在等待批准，请选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 工作流应在 PR 的 checks 区域中排队运行。正常情况下，单一 Astro 应用的项目检查会通过。完成可能需要几分钟。
10. **可选：**可以在 Codespace 中切换到此分支，手动测试无障碍功能。打开终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    然后启动应用，在浏览器中测试高对比度和浅色模式切换，确认设置在重新加载页面后仍然保留。

注意，无障碍自定义智能体如何引导 Copilot 按照无障碍最佳实践实现功能。如果发现无障碍问题或改进机会，可以像处理前一个 PR 一样，在评论中标记 **@copilot** 并请求修改。

## 可选练习——继续委派任务

cloud agent 适合处理真实积压工作，让你可以同时专注于其他任务。为养成这一习惯，可以再创建几个 issue 并分配给 Copilot。以下是一些想法：

- 在游戏详情页创建支持者兴趣表单。
- 为游戏列表页实现分页。
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

已经完成 Cloud agent 路径。本系列课程中，你：

- **检查了存储库自带的自定义说明文件**，了解它们如何影响 cloud agent 的工作。
- **将 issue 分配给 Copilot cloud agent**，观察它如何设置环境、规划并异步执行任务。
- **创建并使用了无障碍自定义智能体**，实现高对比度和浅色模式切换。
- **使用 Copilot agents 页面作为控制中心**，监控并引导正在运行的无障碍会话。
- **审查并迭代了 cloud agent 创建的拉取请求**，通过标记 `@copilot` 请求修改，并批准工作流。

## 回顾和后续步骤

已经完成 Cloud agent 路径。如果想继续探索，可以学习其他环境中的工作坊：

- 🖥️ **[VS Code 路径](../../vscode/)**——在 IDE 中体验 Copilot Chat 智能体模式和 MCP 集成。
- 💻 **[CLI 路径](../../cli/)**——从终端交付两项经过审查的变更，体验计划和自动驾驶模式、智能体技能、自定义 QA 智能体、Playwright MCP、Agent Merge，以及可选的 `/delegate` 云端委派。

在自己的存储库中，还可以尝试以下后续任务：

- 将重构或测试覆盖率 issue 分配给 cloud agent。
- 为其他领域创建自定义智能体。
- 为其他技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub issue 分配给 Copilot][assign-issue]
- [Copilot cloud agent 设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot cloud agent 防火墙][agent-firewall]

---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
