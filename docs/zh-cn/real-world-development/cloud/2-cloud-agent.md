---
title: "练习 2 - GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义说明][previous-lesson] |
|:--|

几乎所有组织都会遇到技术债务，例如尚未解决的安全问题、需要更新的旧代码，或因缺少时间而长期搁置在积压工作中的功能请求。GitHub Copilot 云智能体可以自主更新代码和添加功能。完成后，它会创建草稿 PR，供开发人员审查。这样可以将繁琐任务交给智能体，加快开发流程，让开发人员专注于更重要的工作。

本练习将使用 Copilot 云智能体了解以下内容：

- 自定义代码生成环境。
- 确保操作安全。
- 编写范围明确的 issue。
- 将 issue 分配给 Copilot。

## 场景

Tailspin Toys 有一些待处理的技术债务。最初受雇开发网站的承包商没有留下完善的文档，实际上代码几乎完全缺少文档。因此首先要为应用中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队准备改进游戏发现体验。他们希望在每款游戏的详情页中显示相关游戏，也就是同一类别下的其他游戏，方便用户继续浏览。暂时不需要完善的实现，只需要能用于验收测试用户体验的版本。虽然这项工作目前受到阻塞，但有其他优先级更高的 issue。

这两类任务很容易被不断推迟，因此非常适合分配给 Copilot 云智能体。云智能体可以在后台处理它们，让开发人员专注其他工作；之后再回来审查 Copilot 的成果并确认一切符合预期。

## 了解 GitHub Copilot 云智能体

[GitHub Copilot 云智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可以像人类开发人员一样在后台执行任务。可以通过多种方式安排工作，例如[将 GitHub issue 分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配后，Copilot 会创建草稿拉取请求跟踪进度、设置环境并开始处理任务。你可以在会话进行中或完成后查看详情。解决方案准备好供你审查时，Copilot 会在拉取请求中提及你。

## 明确说明任务范围的重要性

GitHub Copilot 并非魔法，不能免去思考。即便是看似简单的操作，深入分析后也会发现其中的复杂性，因此要谨慎为 Copilot 云智能体[确定任务范围][cloud-agent-best-practices]。请把它当作 AI 结对程序员：分阶段开展工作，不断学习、试验和调整。引入生成式 AI 并不会改变软件开发的基本原则。

## 此仓库中的自定义说明

前面的练习介绍了自定义说明以及它们如何指导 Copilot。如果你已经完成自定义说明练习，就见过 `.github/copilot-instructions.md` 的效果；否则现在可以快速查看一下。将工作分配给 Copilot 云智能体前，先只读查看仓库中已有的说明文件，以便之后观察它们的影响。

在 GitHub 网页界面或已启动的 Codespace 中打开以下文件：

- `.github/copilot-instructions.md`：查看 **Code standards** 部分，尤其留意 TypeScript 约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：查看 `applyTo` frontmatter，了解这些说明如何限定到 `**/*.test.ts` 文件。

下一节将 `Code lacks documentation` issue 分配给云智能体时，请留意生成的拉取请求中是否包含 TSDoc 文档注释、TypeScript 约定和文件注释头。这些内容来自说明文件。后续练习审查 PR 时会再次提到。

## 为 Copilot 云智能体设置开发环境

通常，创建代码需要特定环境并运行设置脚本，确保环境正常。将任务分配给 Copilot 时也是如此，因为它会像软件工程师一样处理任务。

云智能体使用 [GitHub Actions][github-actions] 作为工作环境。你可以创建[专用设置工作流][setup-workflow]，配置在 `.github/workflows/copilot-setup-steps.yml` 中，并在云智能体开始工作前运行，从而提供所需的开发工具和依赖项。本实验已预先配置此工作流，以简化流程并提供学习机会。它会为单个 Astro 应用准备 Node.js、项目依赖、端到端测试所需的浏览器二进制文件，以及已迁移并填充种子数据的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 可从仓库的“Actions”选项卡测试设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 为你的步骤配置尽可能低的权限。Copilot 会使用自己的令牌执行操作。
    permissions:
      # 如果设置步骤需要克隆仓库（例如安装依赖项），则需要 `contents: read` 权限。如果不在设置步骤中克隆仓库，步骤完成后 Copilot 会自动执行此操作。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端/应用设置 - Node.js（整个应用现已使用 Astro + Drizzle/libSQL）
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

      # 迁移并填充本地 SQLite 数据库，以便构建和测试有数据可用。
      - name: Set up the database
        run: npm run db:setup
```

这看起来与其他 GitHub 工作流文件类似，但有几点值得注意：

- 其中只有一个名为 `copilot-setup-steps` 的作业。在 Copilot 开始处理拉取请求前，GitHub Actions 会运行此作业。
- `workflow_dispatch` 触发器允许你从仓库的 **Actions** 选项卡手动运行工作流。等待 Copilot 启动工作流之前，可以先用它测试设置步骤是否正常。

## 添加文档

大家都知道文档的重要性，但大多数项目的信息要么已经过时，要么根本不存在。这类技术债务经常得不到处理，降低工作效率，也增加维护代码库和引入新开发人员的难度。幸运的是，Copilot 擅长创建文档，因此这是分配给 Copilot 云智能体的理想任务。它会在后台生成必要文档，之后的练习中你会回来审查成果。

1. 在新的浏览器标签页中打开 github.com 上的仓库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新建 issue 对话框。
4. 选择 **Blank issue** 新建空白 issue。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. 选择 **Create** 创建 issue。
8. 在右侧选择 **Assign to Copilot** 打开分配对话框。

   ![将 Copilot 分配给 issue。](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

   ![Copilot 分配详情。](../../../_images/ex4-assign-copilot-details.png)

10. 选择 **Pull Requests** 选项卡。
11. 打开新生成的拉取请求（PR），标题可能类似于 `[WIP]: Code lacks documentation`。如果列表中暂未出现新 PR，请稍等片刻并刷新浏览器。
12. 几分钟后，Copilot 应会创建待办列表。

> [!NOTE]
> Copilot 创建的待办列表可能需要几分钟才会出现在 PR 中。Copilot 正在创建环境（运行前面介绍的工作流）、分析项目并确定最佳处理方案。

13. 审查待办列表及 Copilot 计划执行的任务。
14. 在 PR 时间线中向下滚动，应能看到 Copilot 已开始处理 issue 的更新。
15. 选择 **View session** 按钮。

   ![Copilot 会话视图。](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新窗口才能看到更新后的状态指示器。

16. 查看实时会话，了解 Copilot 如何解决问题，包括探索代码并了解状态、暂停思考并确定合适的计划，以及创建代码。

这可能需要几分钟。Copilot 云智能体的主要优势之一就是能够异步执行任务，让我们可以专注其他工作。接下来就利用这一点：再分配一个任务给云智能体，同时开始开发应用功能。

## 在游戏详情页中添加相关游戏

如前所述，GitHub Copilot 云智能体的一大优势是可以拆分工作，让你专注处理一组任务，而它负责另一组任务。即使为设计团队添加相关游戏部分并不复杂，委托给云智能体仍能腾出时间处理其他工作。现在将任务分配给 Copilot 云智能体。

1. 返回 github.com 上的仓库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新建 issue 对话框。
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
8. 在右侧选择 **Assign to Copilot** 打开分配对话框。

   ![将 Copilot 分配给 issue。](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

稍后，你会在 issue 的首条评论中看到 👀，表示 Copilot 已开始处理任务！

![Copilot 使用眼睛表情符号表示正在处理 issue。](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 现在正在处理第二个请求！Copilot 云智能体的工作方式类似软件工程师，因此无需持续监视；等任务完成后再审查即可。现在开始了解和使用自定义智能体。

## 总结和后续步骤

本课介绍了 [GitHub Copilot 云智能体][copilot-agents]。你可以分配 issue，让云智能体异步处理技术债务、创建新功能，或协助将代码迁移到其他框架。

本课介绍了以下内容：

- 自定义代码生成环境。
- 确保操作安全。
- 明确界定 issue 的范围。
- 将 issue 分配给 Copilot。

云智能体正在后台工作，接下来开始创建并使用自定义智能体。[Copilot 云智能体也可以使用 MCP 服务器][cloud-agent-mcp]，并且可以读取自定义说明；这些内容已在前面的模块中介绍。

## 资源

- [关于 Copilot 云智能体][copilot-agents]
- [将 GitHub issue 分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]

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
