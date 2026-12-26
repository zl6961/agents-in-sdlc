---
title: "课程 4 - 使用自定义说明引导 Copilot"
description: "探索存储库说明，添加文档标准，并将其应用于筛选功能代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务需要按特定方式完成，就应向 Copilot 提供相应指导。[说明文件][instruction-files]不仅说明希望生成*什么*代码，也说明代码应当*如何*组织。筛选功能已经实现，现在来了解 Copilot 使用的说明、添加一项文档标准，并将其应用于代码。

本课将完成以下任务：

- 了解存储库说明文件和按路径限定范围的说明文件如何为智能体提供指导。
- 更新说明文件，确保遵循编码标准。
- 观察说明文件对代码的影响。

## 场景

和优秀的开发团队一样，Tailspin Toys 也有一套开发实践准则和要求，包括：

- 注释应说明意图和不明显的设计决定，而不是重复代码内容。
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 说明其用途、参数和返回值；如果存在可注入的 `db` 参数，也应记录。
- 可复用的 Astro 组件应说明其 `Props` 接口，且代码变更后应及时更新注释。
- 应保留现有格式和 lint 指导。

通过说明文件，可以为 Copilot 提供正确的信息，使其按照这些实践要求完成任务。

## 说明文件

自定义说明可向 Copilot 提供上下文和偏好，帮助它更好地理解编码风格和需求。借助这项功能，可以指定编码约定、库以及偏好的注释类型。既可以为整个存储库创建说明，也可以针对特定文件类型创建说明，以提供任务级上下文。

说明文件分为两类：

- `.github/copilot-instructions.md`：每次存储库请求都会发送给 Copilot 的单一全局说明文件。应在其中记录与大多数请求相关的项目级信息。
- `.github/instructions/*.instructions.md`：针对特定语言、文件类型或任务提供指导。

> [!NOTE]
> 其他说明格式及其支持情况因环境而异。使用特定格式前，请查阅[自定义说明支持参考][custom-instructions-support]。

## 浏览项目中的自定义说明文件

起始项目中已经包含一组说明文件。先查看现有文件，再作出修改，以便了解其影响。

1. 返回 Codespace。
2. 在 Codespaces 编辑器（而非终端）中打开 `.github/copilot-instructions.md`。
3. 浏览文件中的项目简介和编码指导。这些说明适用于在此存储库中与 Copilot 进行的所有交互。
4. 打开 `.github/instructions` 文件夹并浏览其中的文件。注意其中包含针对 Astro 文件、Drizzle 数据层、测试等的说明。
5. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段，它设置了一个 glob，用于指定说明所适用的文件。
6. 打开 `.github/instructions/drizzle.instructions.md`，查看其中指向其他说明文件和项目现有文件的链接。这样可以将较大的说明集拆分为更小、可复用的文件，并为 Copilot 提供示例。

## 更新说明以匹配团队指导

现有文件已经提供了很好的起点，但还缺少一项规则。修改核心文件 `copilot-instructions.md`，确保新生成的 TypeScript 代码包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到 **Code formatting guidance** 部分，该部分应位于第 35 行附近。
2. 在该部分末尾添加以下内容：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存。

## 使用更新后的指导

Copilot CLI 会在会话启动时加载存储库说明。保存修改后，退出并恢复筛选功能对话，让 Copilot 在保留功能上下文的同时加载新指导。

1. 如果筛选功能对话仍在运行，请输入 `/exit` 退出。Copilot CLI 会自动保存对话。
2. 在存储库根目录的 `game-filters-cli` 分支上恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果出现提示，请选择筛选功能对话，并确认当前检出的是 `game-filters-cli` 分支。
3. 请 Copilot 应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff` 并查看变更的 TypeScript 文件。注意新添加的 TSDoc 注释，并确认其准确说明了代码。

## 总结和后续步骤

已经了解 Copilot CLI 如何从说明文件中获取上下文，并将新标准应用于功能代码。具体来说，你完成了以下任务：

- 了解存储库说明文件和按路径限定范围的说明文件如何为智能体提供指导。
- 更新说明文件，确保遵循编码标准。
- 观察说明文件对代码的影响。

下一步将[自定义并运行可复用的 quality-checks 技能][next-lesson]，确保按一致方式运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义说明][instruction-files]
- [自定义说明支持][custom-instructions-support]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [Awesome Copilot——说明文件及其他资源集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
