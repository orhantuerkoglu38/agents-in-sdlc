---
title: "练习 1 - 自定义说明（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot 云智能体 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务必须按照特定方式完成，或 Copilot 需要了解背景信息，就要确保它能获取这些上下文。[说明文件][instruction-files]可以提供指导，让 Copilot 不仅了解要做什么，也了解如何完成。

在本练习中，你将：

- 了解项目上下文、编码准则和文档标准如何通过仓库自定义说明及按路径应用的说明文件传递给 Copilot。
- 在 `.github/copilot-instructions.md` 中添加新的全仓库标准。

> [!NOTE]
> 与 VS Code 和 CLI 工作环境不同，本练习不会比较更新说明前后的提示效果。Copilot 云智能体会异步处理 GitHub issues，因此较难实时对比。之后审查云智能体创建的拉取请求时，你会看到说明文件的影响。

## 说明文件

### 场景

Tailspin Toys 有一套开发实践准则和要求，其中包括：

- 数据层始终需要单元测试。
- UI 应使用暗色模式并具有现代感。
- 应通过 TSDoc 文档注释为代码添加文档。
- 每个文件开头都应添加一段注释，说明文件用途。

使用说明文件可以确保 Copilot 获得正确的信息，并按这些实践完成任务。

### 自定义说明

自定义说明可为 Copilot 提供上下文和偏好，使它更好地理解代码风格和需求。你可以指定编码约定、库以及希望添加的注释类型。可以为整个仓库创建说明，也可以针对特定文件类型创建说明。

说明文件有两种：

- `.github/copilot-instructions.md`：针对仓库中的**每个**请求发送给 Copilot 的单一说明文件。内容应为适用于大多数聊天或 CLI 请求的项目级信息，例如技术栈、项目概况、最佳实践和全局指导。
- `.github/instructions/*.instructions.md`：可针对特定任务或文件类型创建的说明文件，例如 TypeScript、Astro、UI 组件或单元测试。

> [!NOTE]
> 在 IDE 中，说明文件只用于 Copilot Chat 生成代码，不用于代码补全或下一步编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体在生成代码时都会使用仓库级说明和带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> Copilot 还[支持其他标准的说明文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md。

### 管理说明文件的最佳实践

完整介绍如何创建说明文件超出了本工作坊范围，不过示例项目展示了具有代表性的方法。总体而言：

- 将 `copilot-instructions.md` 中的内容限定为项目级指导，例如项目简介、项目结构和全局编码标准。
- 使用 `*.instructions.md` 为特定文件类型（单元测试、Astro 组件、数据层）或任务提供指导。
- 使用自然语言。说明应清晰明确，并给出代码的正反示例。

创建说明文件没有唯一正确的方法，使用 AI 也是如此。通过实践找到最适合项目的方式。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应配备完善的说明文件。查看本项目中的文件时，可能会发现它们涵盖多种任务，例如 [UI 更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 也可以帮助生成说明文件。不同界面的操作方式各不相同，例如 VS Code 中的**配置聊天 → 生成智能体说明**，或 Copilot CLI 中的 `/init`。当前工作环境的课程会在适用时介绍相应操作。
>
> 想寻找模板或起点？可以查看 [awesome-copilot][awesome-copilot]，其中包含说明文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 探索项目中的自定义说明文件

花些时间阅读仓库附带的说明文件：包括一个核心 `copilot-instructions.md` 和多个针对不同任务的 `*.instructions.md` 文件。可以在编辑器或 GitHub 网页界面中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览文件，留意项目简介，以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。**Code standards** 下还有 **GitHub Actions Workflows** 子部分。这些内容适用于你与 Copilot 的各种交互。
3. 打开 `.github/instructions` 文件夹并浏览其中内容。可以看到 Astro 文件、Drizzle 数据层、测试等方面的说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意 `applyTo` frontmatter：它使用相对于仓库根目录的 glob 指定适用文件。这里任何符合 `**/*.test.ts` 的 TypeScript 测试文件都会匹配。
5. 查看专门用于本项目单元测试的说明。
6. 最后打开 `.github/instructions/drizzle.instructions.md` 并滚动到文件末尾。留意它链接到其他说明文件（例如 `unit-tests.instructions.md`）和项目现有文件。这样可以将大型说明拆成可复用的小文件，并让 Copilot 参考示例。链接路径相对于说明文件，而非仓库根目录。

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分介绍了项目编码标准，但尚未要求代码中包含文档注释。接下来将添加 TSDoc 文档注释和文件注释头的要求。

## 添加新的仓库标准

接下来需要进行本课唯一的编辑：添加一条项目级规则，要求在代码中使用 TSDoc 文档注释和文件级注释头。之后，云智能体会在本工作环境中处理所分配的 issue 时使用这些说明。

编辑前先创建分支（云智能体会读取 issue 目标分支上的说明文件；此处仍通过单独提交保持改动整洁）：

1. 在 Codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

之前提到，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。现在添加编码标准，改进代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分（大约在第 27 行）。注意其中记录了项目编码标准，但尚未规定代码文档要求，这正是生成的 helper 没有文档注释的原因。
3. 在现有标准下方添加以下 Markdown 内容，要求 Copilot 添加文件注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如上一课所示，可以在仓库级文件 `.github/copilot-instructions.md` 中提供全局指导，也可以用 `*.instructions.md` 针对特定语言、文件类型或任务提供说明。仓库级文件适合放置刚才添加的文档注释规则等项目级标准。

## 提交、推送并合并说明更新

云智能体会读取 issue 目标分支上的说明文件。下一练习将把 issue 分配给 Copilot，因此它会从 `main` 分支创建分支。要让云智能体获取刚才的说明，必须先将变更合并到 `main`。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 到 `main` 的拉取请求并合并。下一练习中，云智能体处理 issue 时就会读取这些说明。

> [!TIP]
> 如果本工作坊中希望直接在 `main` 上工作，可以跳过分支，直接提交到 `main`。创建分支是为了让工作坊更贴近真实项目的处理方式。

## 总结和后续步骤

你已了解 Copilot 如何获取本项目说明文件中的上下文，并在 `.github/copilot-instructions.md` 中添加了新的仓库级标准。之后的练习中，可以在云智能体创建的拉取请求里看到这条标准的作用。

接下来，[将第一个 issue 分配给 Copilot 云智能体][next-lesson]。

## 资源

- [GitHub Copilot 自定义说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot — 说明文件和其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
