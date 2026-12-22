---
title: "练习 1 - 自定义说明（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：智能体模式 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务必须按照特定方式完成，或 Copilot 需要了解背景信息，就要确保它能获取相关上下文。可以通过多种方式向 Copilot 提供特定上下文，其中一种重要方式是使用[说明文件][instruction-files]指导代码生成。

在本练习中，你将：

- 了解项目上下文、编码准则和文档标准如何通过仓库自定义说明及按路径应用的说明文件传递给 Copilot。
- 使用当前说明生成筛选功能的第一个数据切片（发行商 helper）。
- 在 `.github/copilot-instructions.md` 中添加新的仓库级标准。
- 再次运行相同提示，观察生成的代码如何采用新标准。
- 将说明更新和筛选功能代码提交到 `main`，以便 Copilot 在下一练习中使用更新后的指导。

> [!CAUTION]
> 生成的代码可能不会完全遵循你设置的所有标准，因为 Copilot 的输出具有非确定性。本练习的目的是观察更新说明后行为的变化趋势，而不是要求输出与示例逐字一致。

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

- `.github/copilot-instructions.md`：针对仓库中的**每个**请求发送给 Copilot 的单一说明文件。内容应包括适用于大多数聊天或 CLI 请求的项目级信息，例如技术栈、项目概况、最佳实践和全局指导。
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
2. 浏览文件，留意项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。**Code standards** 下还有 **GitHub Actions Workflows** 子部分。这些内容适用于你与 Copilot 的各种交互。
3. 打开 `.github/instructions` 文件夹并查看内容。这里有 Astro 文件、Drizzle 数据层、测试等方面的说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意 `applyTo` 字段，它指定了相对于仓库根目录的 glob。任何符合 `**/*.test.ts` 的 TypeScript 测试文件都会匹配。
5. 查看专门用于本项目单元测试的说明。
6. 最后打开 `.github/instructions/drizzle.instructions.md` 并滚动到文件末尾。留意它链接到其他说明文件（例如 `unit-tests.instructions.md`）和项目现有文件。这样可以将大型说明拆分成可复用的小文件，并让 Copilot 参考示例。链接路径相对于说明文件，而非仓库根目录。

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分介绍了项目编码标准，但尚未要求代码中包含文档注释。接下来将添加 TSDoc 文档注释和文件注释头的要求。

## 创建用于变更的分支

遵循最佳实践，为改动创建分支。

1. 返回上一练习中的 Codespace。
2. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 更新说明前先使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，返回 Codespace，打开 Copilot Chat 面板并选择 **New Chat** 开始新对话。不同练习使用的模式和模型可能不同，相关步骤会在适用处说明。

为了观察自定义说明的影响，先在当前说明文件下发送提示。稍后更新说明后，再次发送相同提示并比较结果。

1. 关闭之前练习中打开的编辑器标签页，让 Copilot 只获取所需上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot 知道 helper 应放在哪里。
3. 在 Chat 视图的代理下拉列表中选择 **Agent**，让 Copilot 可以修改文件。

   ![Chat 视图中的智能体选择器截图。](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot 会探索项目并应用代码更新，通常会同时修改 helper 文件和测试。
6. 留意生成的 helper 是一个有类型的函数，第一个参数为 `db` 客户端，并返回有类型的发行商数组。这是 `.github/instructions/drizzle.instructions.md` 中数据层约定的作用，该文件适用于 `src/lib/*.ts`。
7. 注意生成的代码**没有** TSDoc 文档注释和文件级注释头。

> [!CAUTION]
> 由于 Copilot 的输出具有非确定性，即使没有明确要求，它也可能添加文档注释。这没有问题；更新说明后，观察行为是否更加一致才是本练习的重点。

## 添加新的仓库标准

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。现在添加编码标准，改进代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分（大约在第 27 行）。其中记录了项目编码标准，但尚未规定代码文档要求，这正是生成的 helper 没有文档注释的原因。
3. 在现有标准下方添加以下 Markdown 内容，要求 Copilot 添加文件注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 说明文件可以在仓库级文件 `.github/copilot-instructions.md` 中提供全局指导，也可以用 `*.instructions.md` 针对特定语言、文件类型或任务提供说明。仓库级文件适合放置刚才添加的文档注释规则等项目级标准。

## 重新运行提示并观察变化

1. 返回 Copilot Chat 并选择 **New Chat** 清空当前对话。
2. 再次打开 `src/lib/publishers.ts`，让 Copilot 聚焦到正确文件。
3. 发送与之前**相同的提示**：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 注意新文件现在会以类似以下注释开头：

   ```typescript
   /**
    * Tailspin Toys 众筹平台的发行商数据访问 helper。
    * 提供从数据库检索发行商信息的函数。
    */
   ```

5. 注意生成的函数现在包含类似以下 TSDoc 注释：

   ```typescript
   /**
    * 返回包含 ID 和名称的所有发行商列表。
    *
    * @param db - Drizzle 数据库客户端。
    * @returns 一个解析为发行商对象数组的 Promise。
    */
   ```

你刚刚引导 Copilot 遵循新的项目标准，并将它应用到下一练习将继续使用的实际代码中。

## 提交说明并推送分支

说明文件与仓库中的其他文件一样，需要通过源代码管理。现在提交并推送分支。

1. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开新终端。
2. 运行以下命令，确认说明更新和 helper 改动都已存在：

   ```bash
   git status
   ```

3. 暂存并提交说明更新以及 Copilot 为 helper 基础实现修改的所有文件：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # 如果 git status 显示还有其他支持性更新（例如测试），也请将这些文件加入暂存。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 将分支推送到仓库：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支推送后，创建拉取请求并将其关联到积压工作中的文档标准 issue。也可以让 Copilot 使用已连接到项目的 GitHub 工具查找 issue、创建 PR 并关闭 issue，最后合并 PR。

> [!NOTE]
> 这是第一次让 Copilot 代表你在 GitHub 上执行操作。项目模板已配置 GitHub 工具，无需额外设置。Copilot 首次使用工具时，VS Code 可能会要求你登录 GitHub。请按照提示授权。后续课程会介绍这种连接如何通过 Model Context Protocol 建立。

1. 在 Codespace 中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat 视图，并确认代理选择器中已选中 **Agent**。
3. 请 Copilot 查找与更新说明文件相关的 issue，并从当前分支创建 PR，说明其中包含说明更新和新的发行商 helper 基础实现：

   ```text
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot 会开始查找 issue 并创建 PR。
5. Copilot 请求代表你执行 GitHub 操作时，先检查命令，再按需选择 **Allow**。
6. PR 创建后，使用以下提示请 Copilot 合并 PR，并让当前分支返回 `main`：

   ```text
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Copilot 请求执行 GitHub 操作和 shell 命令时，先检查命令，再按需选择 **Allow**。

现在，你已借助 GitHub Copilot 创建并合并拉取请求！

## 总结和后续步骤

你已了解 Copilot 如何获取本项目说明文件中的上下文，并使用 VS Code 中的 Copilot Chat：

- 发送代码生成提示，观察 Copilot 在**现有**说明下生成的内容。
- 在 `.github/copilot-instructions.md` 中添加新的仓库级标准。
- 再次发送相同提示，观察生成代码如何采用新标准。
- 将说明更新和 helper 基础实现提交到 `main`，为下一练习做好准备。

接下来，在[智能体模式][next-lesson]中应用这些说明，让 Copilot 跨代码库添加新功能。

## 资源

- [GitHub Copilot 自定义说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 的个人自定义说明][personal-instructions]
- [Awesome Copilot — 说明文件和其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
