---
title: "练习 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义说明][previous-lesson] |
|:--|

几乎所有组织都会遇到技术债务，例如尚未解决的安全问题、需要更新的旧代码，或因缺少时间而一直搁置的功能请求。GitHub Copilot cloud agent 可以自主执行更新代码、添加功能等任务。完成工作后，它会创建草稿 PR，供开发人员审查。这样可以把繁琐任务交给智能体，加快开发过程，让开发人员专注于更重要的工作。

本课将探索 Copilot cloud agent 的以下用法：

- 自定义代码生成环境。
- 确保安全地执行操作。
- 明确 issue 范围的重要性。
- 将 issue 分配给 Copilot。

## 场景

Tailspin Toys 有一些技术债务需要处理。最初受雇开发网站的承包商没有留下完善的文档——实际上，项目完全缺少文档。团队首先希望为应用中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队希望改进游戏发现体验。他们希望在每款游戏的详情页中显示相关游戏，也就是同一类别下的其他游戏，方便用户继续浏览。暂时不要求完善的实现，只需要能用于验收测试 UX。目前该工作已列入积压工作，但优先级低于其他 issue。

这两项工作都容易被延后，很适合分配给 Copilot cloud agent。cloud agent 可以在后台异步处理，开发人员则可以继续其他工作，之后再回来审查 Copilot 的结果。

## 了解 GitHub Copilot cloud agent

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) 可以像人类开发者一样在后台执行任务。可以通过多种方式分配工作，例如[将 GitHub issue 分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配后，Copilot 会创建草稿拉取请求跟踪进度、设置环境并开始处理任务。你可以在任务进行中或完成后查看 Copilot 会话。提出的方案准备好供审查时，Copilot 会在 PR 中标记你。

## 范围明确的说明为何重要

GitHub Copilot 并没有什么魔法——不能因此跳过思考。即使看似简单的操作，深入分析后也会发现复杂性，因此[应仔细确定 Copilot cloud agent 任务的范围][cloud-agent-best-practices]。把它当作 AI 结对程序员：分阶段工作、学习、实验并逐步调整。加入生成式 AI 并不会改变软件开发的基本原则。

## 本存储库中的自定义说明

前面的练习介绍了自定义说明以及它们如何指导 Copilot。如果已经完成自定义说明的练习，就会看到 `.github/copilot-instructions.md` 的作用；如果还没有，可以在分配任务前快速查看。请先只读检查存储库已有的说明文件，以便之后观察它们的影响。

在 GitHub Web UI 中或已启动的 Codespace 中打开以下文件：

- `.github/copilot-instructions.md`——查看 **Code standards** 部分，尤其是 TypeScript 约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`——注意 `applyTo` frontmatter，它将说明限定为 `**/*.test.ts` 文件。

在下一节将 `Code lacks documentation` issue 分配给 cloud agent 时，注意观察它创建的 PR 是否包含 TSDoc 文档注释、TypeScript 约定和文件注释头。这些要求来自上述说明文件。稍后的练习中审查 PR 时会再次检查这些内容。

## 为 Copilot cloud agent 设置开发环境

开发代码通常需要特定环境和一些设置步骤，以确保运行所需工具。将任务分配给 Copilot 时也一样，因为它会以类似软件工程师的方式工作。

cloud agent 使用 [GitHub Actions][github-actions] 环境。可以在 `.github/workflows/copilot-setup-steps.yml` 文件中创建[专用设置工作流][setup-workflow]来自定义环境，在开始工作前安装所需的开发工具和依赖项。本实验已提前配置该工作流，以便顺利进行学习。它会为 Copilot 准备 Node.js、项目依赖项、端到端测试所需的浏览器二进制文件，以及单体 Astro 应用所用的迁移和填充后的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 可从存储库的“Actions”选项卡测试这些设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 将权限限制为这些步骤实际需要的最低级别。Copilot 会使用自己的令牌执行操作。
    permissions:
      # 如果设置步骤需要克隆存储库（例如安装依赖项），则需要 contents: read 权限。如果不在设置步骤中克隆，步骤完成后 Copilot 会自动为你克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端/应用设置 - Node.js（整个应用现为 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并填充本地 SQLite 数据库，为构建和测试准备数据。
      - name: Set up the database
        run: npm run db:setup
```

这个文件与其他 GitHub 工作流类似，不过有几个重点：

- 它包含名为 `copilot-setup-steps` 的单个 job。Copilot 开始处理 PR 前，GitHub Actions 会运行此 job。
- `workflow_dispatch` 触发条件允许你从存储库的 **Actions** 选项卡手动运行工作流。这样可以先测试工作流，而不用等 Copilot 启动它。

## 添加代码文档

每个人都知道文档的重要性，但许多项目中的文档已经过时或完全缺失。这类技术债务往往一直得不到处理，降低工作效率，也增加维护代码库和引入新开发人员的难度。Copilot 擅长创建文档，因此很适合把这项工作分配给 Copilot cloud agent。它会在后台生成所需文档，后续练习中再回来审查。

1. 在新浏览器选项卡中打开 GitHub.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新 issue 对话框。
4. 选择 **Blank issue** 创建空白 issue。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. 选择 **Create** 创建 issue。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将 Copilot 分配给 issue](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。
10. 选择 **Pull Requests** 选项卡。
11. 打开新生成的 PR，其标题可能类似 `[WIP]: Code lacks documentation`。如果列表中尚未出现新 PR，请稍等片刻并刷新浏览器。
12. 几分钟后，Copilot 应会创建待办事项列表。

> [!NOTE]
> Copilot 的待办事项列表可能需要几分钟才会显示在 PR 中。Copilot 正在创建环境（运行前面介绍的工作流）、分析项目并确定解决问题的方案。

13. 查看待办事项列表以及 Copilot 准备执行的任务。
14. 在 PR 时间线中向下滚动，查看 Copilot 已开始处理 issue 的更新。
15. 选择 **View session** 按钮。

  ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新窗口才能看到更新的状态指示器。

16. 查看实时会话，了解 Copilot 如何解决问题，包括探索代码、了解当前状态、暂停思考并确定合适的方案，以及创建代码。

这可能需要几分钟。Copilot cloud agent 的主要目标之一是异步执行任务，让开发人员可以专注于其他工作。现在利用这一点，再分配一项任务给 Copilot，同时开始编写代码，为应用添加功能。

## 在游戏详情页中添加相关游戏

GitHub Copilot cloud agent 的一项优势是可以拆分工作：你专注于一组任务的同时，让它处理另一组任务。即使设计团队所需的相关游戏功能不一定需要很长时间，也可以把这段时间用于其他工作。现在将该任务分配给 Copilot cloud agent。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新 issue 对话框。
4. 选择 **Blank issue** 使用空白模板。
5. 将 **Title** 设置为 `Show related games on the game details page`。
6. 将 **Description** 设置为：

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. 选择 **Create** 创建 issue。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将 Copilot 分配给 issue](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

不久后，issue 中的第一个评论下方会出现 👀 表情，表示 Copilot 已开始处理任务。

![Copilot 使用 eyes 表情表示已开始处理 issue](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在处理第二项任务！Copilot cloud agent 的工作方式类似软件工程师，无需主动监控，等它完成后再审查即可。现在继续学习如何创建并使用自定义智能体。

## 总结和后续步骤

本课探索了 [GitHub Copilot cloud agent][copilot-agents]。可以将 issue 分配给 cloud agent，由它异步完成任务。它可以帮助处理技术债务、创建新功能，或协助将代码从一种框架迁移到另一种框架。

本课探索了以下概念：

- 自定义代码生成环境。
- 确保安全地执行操作。
- 明确 issue 范围的重要性。
- 将 issue 分配给 Copilot。

cloud agent 正在后台工作。现在可以转而学习如何创建和使用自定义智能体。[Copilot cloud agent 也可以使用 MCP 服务器][cloud-agent-mcp]，并支持前面练习中介绍的自定义说明。

## 资源

- [关于 Copilot cloud agent][copilot-agents]
- [将 GitHub issue 分配给 Copilot][assign-issue]
- [Copilot cloud agent 设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
