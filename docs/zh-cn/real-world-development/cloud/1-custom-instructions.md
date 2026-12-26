---
title: "练习 1 - 自定义说明（Cloud agent）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot cloud agent →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要按特定方式完成，或存在 Copilot 应该了解的背景信息，就应确保这些信息可以访问。[说明文件][instruction-files]可以向 Copilot 提供指导，让它不仅了解要做*什么*，也了解应该*如何*完成。

本练习将：

- 了解项目专属上下文、编码准则和文档标准如何通过存储库自定义说明及按路径限定范围的说明文件传递给 Copilot。
- 在 `.github/copilot-instructions.md` 中添加一项新的全局标准。

> [!NOTE]
> 与 VS Code 和 CLI 路径不同，本路径不会执行修改前后的提示对比。Copilot cloud agent 会异步处理 GitHub issue，因此难以实时并排展示其影响。后续练习中审查 cloud agent 创建的拉取请求时，可以观察说明文件的作用。

## 说明文件

### 场景

和优秀的开发团队一样，Tailspin Toys 也有一套开发实践准则和要求，包括：

- 数据层始终需要单元测试。
- UI 应使用深色模式，并具有现代感。
- 应以 TSDoc 文档注释的形式为代码添加文档。
- 每个文件顶部都应添加一段注释，说明该文件的作用。

通过说明文件，可以确保 Copilot 获得正确的信息，并按上述实践要求完成任务。

### 自定义说明

自定义说明可向 Copilot 提供上下文和偏好，帮助它更好地理解编码风格和需求。借助这项功能，可以引导 Copilot 给出更相关的建议和代码片段；也可以指定编码约定、库以及偏好的注释类型。说明既可应用于整个存储库，也可针对特定文件类型提供任务级上下文。

说明文件分为两类：

- `.github/copilot-instructions.md`：每次存储库请求都会发送给 Copilot 的单一说明文件。它应包含项目级信息，也就是大多数 Copilot 聊天或 CLI 请求都会用到的上下文，例如技术栈、项目简介、最佳实践和其他全局指导。
- `.github/instructions/*.instructions.md`：可针对特定任务或文件类型创建，例如为 TypeScript 或 Astro 提供指导，或指导如何创建 UI 组件和单元测试。

> [!NOTE]
> 在 IDE 中工作时，说明文件只用于 Copilot Chat 生成代码，不会用于代码补全或下一处编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot cloud agent 生成代码时，都会使用存储库级说明文件和带有 `applyTo` front matter 的 `*.instructions.md` 文件。
>
> 此外，Copilot [还支持其他格式的说明文件][custom-instructions-support]，包括 `AGENTS.md` 和 `CLAUDE.md`。

### 管理说明文件的最佳实践

完整讨论如何创建说明文件超出了本工作坊的范围。不过，示例项目中的文件展示了一种有代表性的方式。总体来说：

- 将 `copilot-instructions.md` 聚焦于项目级指导，例如项目简介、结构和全局编码标准。
- 使用 `*.instructions.md` 为特定文件类型（例如单元测试、Astro 组件和数据层）或任务提供具体说明。
- 使用清晰的自然语言，并提供代码应如何编写或不应如何编写的示例。

创建说明文件并没有唯一正确的方法，使用 AI 也一样。通过实验找到最适合项目的做法。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应具备完善的说明文件。查看本项目的文件时，你会发现其中覆盖了许多任务类型，例如 [UI 更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 也可以帮助生成说明文件。不同界面提供此功能的方式不同，例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`。当前工作坊会在相关位置介绍对应功能。
>
> 想找模板或起点？可以查看 [awesome-copilot][awesome-copilot]，其中收集了说明文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 浏览本项目中的自定义说明文件

阅读存储库自带的说明文件——其中包含一个核心 `copilot-instructions.md` 和一组针对不同任务的 `*.instructions.md` 文件。可在编辑器或 GitHub Web UI 中打开它们。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览文件，注意其中的项目简介，以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。还要留意 **Code standards** 下的 **GitHub Actions Workflows** 子部分。这些内容适用于与 Copilot 的各种交互。
3. 打开 `.github/instructions` 文件夹并浏览其中的文件，注意这里包含针对 Astro 文件、Drizzle 数据层、测试等的说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段，它设置了一个相对于存储库根目录的 glob，用于指定说明适用的文件。例如，匹配 `**/*.test.ts` 的 TypeScript 测试文件都符合条件。
5. 查看其中专门针对本项目单元测试的说明。
6. 最后打开 `.github/instructions/drizzle.instructions.md` 并滚动到底部。注意其中指向其他说明文件（如 `unit-tests.instructions.md`）和项目现有文件的链接。这样可以将大型说明集拆分为较小的可复用文件，并指向 Copilot 可参考的示例。（这些路径相对于说明文件，而不是存储库根目录。）

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目编码标准，但尚未要求添加代码内文档。接下来将添加 TSDoc 文档注释和文件注释头规则。

## 添加新的全局标准

接下来会在这里进行一次编辑：添加一项项目级规则，要求使用 TSDoc 文档注释和文件级注释头。后续练习中，cloud agent 会读取这些说明并用于处理分配给它的 issue。

先创建一个分支（cloud agent 会读取 issue 目标分支上的说明；这里仍然会提交变更，以保持清晰的工作记录）：

1. 在 Codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。添加编码标准，以改善代码建议质量。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，通常位于第 27 行附近。这里已记录项目编码标准，但还没有代码内文档规则，因此生成的辅助函数没有文档注释。
3. 在现有标准下方添加以下 Markdown 内容，要求 Copilot 添加文件注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如上一课所示，说明文件既可以在存储库级别（`.github/copilot-instructions.md`）用于全局指导，也可以针对特定语言、文件类型或任务创建为 `*.instructions.md` 文件。像文档注释规则这样的项目级标准，应放在存储库级文件中。

## 提交、推送并合并说明更新

Copilot cloud agent 会从 issue 目标分支创建分支。下一节练习中，分配给 Copilot 的 issue 会以 `main` 为起点，因此必须先将说明更新合并到 `main`，cloud agent 才能读取它们。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 到 `main` 的拉取请求并合并。下一节中，cloud agent 会从 `main` 读取这些说明。

> [!TIP]
> 如果希望直接在 `main` 分支上完成本工作坊，可以跳过分支步骤并直接提交到 `main`。这里创建分支是为了模拟真实项目中的常见做法。

## 总结和后续步骤

已经探索 Copilot 如何读取项目说明，并在 `.github/copilot-instructions.md` 中添加了一项新的存储库级标准。后续练习中，cloud agent 创建的拉取请求会体现这项标准。

下一步将[把第一个 issue 分配给 Copilot cloud agent][next-lesson]。

## 资源

- [GitHub Copilot 自定义说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [编写更好 Copilot 自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot——说明文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
