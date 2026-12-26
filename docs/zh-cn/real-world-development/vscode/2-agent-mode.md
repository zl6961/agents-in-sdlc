---
title: "练习 2 - 使用 Copilot 智能体模式添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是对应用进行最简单的更新，通常也需要修改多个文件并执行测试等操作。开发人员往往需要先找到所有相关文件、进行修改、运行测试、调试、确定遗漏的文件，再继续修改……这样的工作会不断重复。

Copilot 智能体模式可以帮助处理这些工作。

Copilot 智能体模式可以在 IDE 中更自主地工作。它的行为类似开发人员：先探索现有项目结构，再进行所需更新、运行测试等任务，并自动修复发现的问题。现在来了解如何使用智能体模式为网站添加新功能。

> [!NOTE]
> 智能体模式和 cloud agent 名称相似，但适用于两种不同的工作方式。智能体模式在 IDE 中执行任务，便于快速反馈和交互。cloud agent 则像团队成员一样异步工作，通过 issue 和拉取请求与你协作。

本练习将介绍：

- Copilot 智能体模式如何探索项目、查找相关文件并协调修改。
- GitHub Copilot 智能体模式如何跨 UI 和数据层实现新功能。
- 如何在将代码合并到代码库之前审查 Copilot 智能体模式生成的变更和测试。

## 场景

游戏列表不断增长，因此需要允许用户按类别和发布者筛选。上一练习已经添加了 publishers helper，现在将使用 Copilot 智能体模式完成其余数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

修改代码前，先探索 Tailspin Toys 网站，了解当前功能。

这是一个带有开发者主题的桌游众筹平台，用户可以浏览游戏列表和详情。网站是一个单体 Astro 应用，在构建时将页面渲染为静态 HTML。页面通过 Drizzle ORM 在 frontmatter 中直接查询本地 SQLite 数据库，不存在单独的后端 API 或客户端 UI 框架。可复用的数据访问 helper 存放在 `src/lib/` 中；交互功能通过使用标准 DOM API 的小型、限定范围的 Astro `<script>` 实现。

### 启动网站

项目提供了 `npm run dev` 任务，用于启动单个 Astro 开发服务器。在 GitHub Codespace 中可以按以下步骤运行：

1. 返回 Codespace。上一练习结束后应已切回 `main`。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux），在 Codespace 中打开新终端。
3. 为筛选功能创建并切换到新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器就绪后，会显示类似下面的 URL 横幅：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果出现对话框，提示打开 `http://localhost:4321` 的浏览器窗口，请选择 **x** 关闭。

5. 在终端中按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后选择 Astro 服务器地址 `http://localhost:4321`，打开网站。

> [!NOTE]
> 在 Codespace 中选择终端里的 localhost 链接时，系统会自动将其转到 `https://<your-codespace-name>-4321.app.github.dev/`。这是通往 Codespace 的私有隧道，网站服务器现在就在其中运行。

### 浏览网站

网站运行后，可以体验现有功能：

- **主页**：显示桌游列表，包括标题、图片和说明。
- **游戏详情页**：选择游戏后进入详情页，其中显示标题、说明、发布者和类别等信息。

## 使用 Copilot 探索积压工作

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，返回 Codespace 并打开 Copilot Chat 面板，选择 **New Chat** 开始全新对话。不同练习的模式和模型选择可能不同；需要选择时会在相应步骤中说明。

网站的初始实现可以正常运行，但还可以添加新能力。先查看积压工作。根据模板设置项目时，系统已自动创建一组 issue；请 GitHub Copilot 显示这些 issue。

1. 在 Chat 视图的智能体下拉菜单中选择 **Agent**。此智能体可以自主规划和跨文件实现变更、运行终端命令并调用工具。

   ![Chat 视图中突出显示智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本工作坊作者并未表示偏好某个模型。编写本工作坊时使用了 Claude Sonnet 4.5，因此示例中也使用该模型，希望代码建议相对一致，以获得良好体验。不过，大型语言模型（LLM）的输出具有概率性，收到的建议可能与示例不同。这是正常且预期的情况。

> [!NOTE]
> 由于 LLM 的概率特性，Copilot 可能会使用不同的 MCP 命令，但仍应能完成任务。

3. 向 Copilot 发送以下提示，查看存储库中的积压 issue：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue**，允许 Copilot 运行命令并列出所有 issue。
5. 查看生成的 issue 列表。

注意 Copilot 会根据对用户的价值为这些事项排序。

## 查看说明文件

启动智能体生成代码前，先查看用于向 Copilot 提供上下文的说明文件。这里将使用[用户界面（UI）说明文件](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)，其中介绍了如何为网站添加功能。

1. 在 Codespace 中打开 `.github/instructions/ui.instructions.md`。
2. 查看其中关于如何添加功能的总体指导，包括：
   - 架构概览。
   - 组件设计、可测试性和无障碍原则。
   - 针对不同文件类型的说明文件链接，包括：
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> 说明文件可以引用其他说明文件和项目文件。路径相对于说明文件所在位置，因此可以复用内容，将复杂说明拆分为更小的部分，并提供示例和模板。

## 实现筛选功能

完成筛选功能至少需要对应用进行三项独立更新：

- 在数据层 (`src/lib/`) 中添加或完善其余筛选逻辑。
- 添加或更新筛选行为测试。
- 更新游戏列表页，加入筛选 UI。

此外，将所有内容合并到代码库之前，测试必须运行并通过。Copilot 智能体模式可以替你完成这些工作。

1. 可以继续当前 Copilot 对话，也可以选择 **New Chat** 开始新对话。
2. 选择 **Add Context**、**Instructions** 和 **ui** 作为说明文件。

   ![选择 UI 说明文件的示例截图](../../../_images/ex3-select-instructions-file.png)

3. 在 Chat 视图的智能体下拉菜单中确认已选择 **Agent**。

   ![Chat 视图中突出显示智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

4. 确认当前仍选择 **Claude Sonnet 4.5**。
5. 使用以下提示，请 Copilot 根据积压工作中的相关 issue 实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot 如何探索项目并查找相关文件。它会查找数据层 helper、UI 和测试，然后开始修改文件并运行测试。

   ![Copilot 探索项目文件的截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 会执行多个任务，例如探索项目、修改文件和运行测试。根据任务和代码库的复杂程度，这可能需要几分钟。在此过程中，代码编辑器中可能会出现 **Keep** 和 **Undo** 按钮。完成后，每项变更都会显示 **Keep** 或 **Undo**，无需在工作过程中提前选择。

7. Copilot 提示时，选择 **Continue** 运行测试。

   ![Copilot Chat 面板中询问是否确认运行测试的对话框截图](../../../_images/ex3-agent-mode-run-tests.png)

8. 过程中可能会暂停，也可能看到测试暂时失败。这没有问题！Copilot 会在生成代码和运行测试之间反复迭代，直到完成任务并且未发现错误。

   ![Copilot 智能体模式完整 Chat 会话截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 检查生成的代码，留意潜在问题。

> [!CAUTION]
> 始终需要审查 Copilot 或其他 AI 工具生成的代码。

10. 返回正在运行网站的浏览器，体验新功能。
11. 确认功能正常并审查代码后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结和后续步骤

恭喜！本练习介绍了如何使用 GitHub Copilot 智能体模式为 Tailspin Toys 网站添加新功能。你了解了以下内容：

- GitHub Copilot 智能体模式如何跨 UI 和数据层实现新功能。
- Copilot 智能体模式如何探索项目、查找相关文件并协调修改。
- 如何在将代码合并到代码库之前审查 Copilot 智能体模式生成的变更和测试。

现在使用 [Playwright MCP 服务器测试功能][next-lesson]，并为其创建拉取请求。

### 拓展练习——实现分页

随着游戏列表不断增长，需要添加分页。使用本练习中学到的技能，请 Copilot 为网站实现分页。编写代码时可以考虑：

- 遵循现有最佳实践，包括使用现有说明文件。
- 确定分页方式，例如允许用户选择每页大小，或使用固定值。
- 编写提示时提供 Copilot 实现所需的指导。
- 可能需要通过向 Copilot 提出修改要求并补充上下文来迭代。这是与 Copilot 协作的正常流程。

## 资源

- [Copilot 的 ask、edit 和 agent 模式：功能及适用场景][choose-mode]
- [VS Code 中的智能体模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
