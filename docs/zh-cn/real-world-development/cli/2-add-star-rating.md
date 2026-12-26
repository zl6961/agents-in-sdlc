---
title: "课程 2 - 添加星级评分：快速上手"
description: "使用 Copilot CLI 小幅修改游戏卡片，在转发的浏览器中检查变更，并将其作为第一个拉取请求合并。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

安装 Copilot CLI 并尝试过对话后，现在可以开始修改项目了。先从一个小改动入手：游戏数据中已有星级评分，但主页上的游戏卡片尚未显示评分。让智能体显示评分、检查变更，并将它作为第一个拉取请求合并。

本课将完成以下任务：

- 在功能分支上启动一段专注于单项任务的 Copilot 对话。
- 请智能体进行一项小幅修改。
- 使用 `/diff` 检查变更。
- 运行应用，并在转发的浏览器中确认结果。
- 创建并合并第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都有星级评分，该评分已显示在游戏详情页上。不过，主页上的游戏卡片只显示标题、类别、发布者和说明。作为热身练习，让智能体在每张卡片上显示现有评分——这是一个范围明确、适合首次使用的简单改动。

## 对话的组成

**对话**是使用 Copilot CLI 完成任务的交互过程。与 Copilot app 不同，常规 CLI 对话使用终端中当前检出的存储库和 Git 分支，而不是创建专用工作树。保存的对话可供稍后继续；文件和分支则仍是磁盘上的常规 Git 状态。

对话中包含三部分：你发送的提示和智能体的回复、智能体探索和编辑文件时执行的工具操作，以及可通过 `/diff` 检查的变更。

## 启动对话并提出修改要求

启动新对话，开始实现功能。

1. 返回 Codespace。
2. 如果终端尚未打开，请按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
3. 如果 Copilot CLI 尚未运行，请执行以下命令：

   ```bash
   copilot --yolo
   ```

4. 使用斜杠命令 `/new` 并按 <kbd>Enter</kbd>，确保启动新会话。
5. 使用以下提示提出修改要求：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot 会探索项目、查找显示游戏详情所用的文件，并创建必要的代码。现在已经使用 Copilot CLI 添加了一项新功能。

## 检查差异

所有 AI 生成的变更，即使很小，也应在合并前检查。现在直接在 Copilot CLI 中查看变更。

1. 输入 `/diff` 并检查每个变更文件。
2. 确认游戏卡片在有评分时显示数字评分，在 `starRating` 为 `null` 时显示 `No rating yet`。
3. 确认测试覆盖这两种状态。
4. 检查 Copilot 运行的检查结果；如果有失败，请让它修复。
5. 检查完毕后，按 <kbd>Esc</kbd> 退出差异视图。

> [!NOTE]
> 与所有生成式 AI 工具一样，Copilot 的输出具有概率性，因此生成的代码可能有所不同。应检查实际行为，而不是要求实现与某个示例完全一致。

## 检查变更

不能只阅读代码就假定它能够运行。请让 Copilot 启动网站，然后在 Codespaces 转发的浏览器中查看更新后的界面。

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces 提示端口 `4321` 可用时，选择 **Open in Browser**。
3. 确认游戏卡片显示满分为五分的评分。
4. 返回 Copilot，并让它停止启动的服务器：

   ```plaintext
   Stop the development server you started.
   ```

## 创建并合并第一个拉取请求

功能已经实现，现在创建拉取请求（PR），将代码合并到项目中。

1. 请默认智能体提交变更：

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. 输入 `/pr create`。Copilot CLI 创建 PR 时会推送现有提交，并显示 PR URL。
3. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后选择 Copilot CLI 显示的 URL，以打开 PR。
4. 检查变更文件和检查结果。
5. 准备就绪后，选择 **Merge pull request**，然后确认合并。
6. 返回 Codespace，使用 `/exit` 退出 Copilot CLI。
7. 更新本地 `main` 分支：

   ```bash
   git checkout main
   git pull
   ```

## 总结和后续步骤

恭喜！已经使用 GitHub Copilot CLI 发布了第一个变更。具体来说，你完成了以下任务：

- 在功能分支上启动一段专注于单项任务的 Copilot 对话。
- 指示智能体小幅修改游戏卡片。
- 使用 `/diff` 检查变更。
- 运行应用，并在转发的浏览器中确认星级评分。
- 创建并合并第一个拉取请求。

接下来，从筛选 issue 入手，使用[计划模式和自动驾驶模式][next-lesson]构建更大型的功能。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
