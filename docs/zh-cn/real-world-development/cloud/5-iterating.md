---
title: "练习 5：迭代改进 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作

在本实验中，你已与 GitHub Copilot 一起处理了多个改进用户体验和添加功能的任务：为代码添加文档、为设计团队构建相关游戏功能，以及实现高对比度和浅色模式切换等无障碍功能。现在查看代码变更；必要时提供反馈，让 Copilot 改进成果。

### 场景

如前所述，引入生成式 AI 并不会改变软件设计和 DevOps 的基本原则。始终需要审查生成的代码，并遵循常规 DevOps 流程。现在，在为团队其他成员启用审查前，先审查 GitHub Copilot 为创建文档、相关游戏功能和无障碍功能提出的变更。

## 安全与 GitHub Copilot 云智能体

Copilot 云智能体会异步且无人监督地执行任务，因此设置了一些安全限制：

- Copilot 对仓库只有读取权限，对其工作分支只有写入权限。
- 云智能体在 GitHub Actions 中运行，并在单独的临时环境中工作。
- 任何 GitHub Actions 工作流都必须经过人工批准才能运行。
- 默认情况下，[对外部资源的访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，MCP 服务器也不例外。

## 审查生成的文档

先查看 GitHub Copilot 云智能体创建的第一个拉取请求（PR）：为代码添加文档。此处使用 GitHub.com 上的标准 PR 界面。

> [!NOTE]
> 查看 PR 时，可能会看到 GitHub Copilot 被防火墙阻止的警告。这是**预期行为**，因为默认情况下 Copilot 对外部资源的访问受到限制，包括调用外部 MCP 服务器。如有需要，可以[自定义或禁用 Copilot 云智能体防火墙][agent-firewall]。

1. 返回 github.com 上的仓库。
2. 选择 **Pull Requests** 查看 PR 列表。
3. 打开标题类似于 **Add missing documentation** 的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 标题中会包含 **[WIP]** 标记。此时请等待 Copilot 完成，这可能需要几分钟。你可以休息一会儿，或回顾目前学到的内容。

4. PR 准备好后，选择 **Files changed** 选项卡并审查变更。

   ![Files changed 选项卡。](../../../_images/shared-pr-files-changed.png)

5. 查看更新后的代码，包括新创建的 TSDoc 文档注释和其他文档。具体改动可能不同。

   检查 TSDoc 文档注释、TypeScript 约定和文件注释头。这些内容来自你在练习 2 开始时查看的自定义说明文件。

6. 审查更新并确认无误后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有工作流等待批准的指示器。
8. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![批准并运行工作流。](../../../_images/shared-approve-workflows.png)

9. 工作流应会在 PR 的检查区域中排队运行。如果一切正常，单个 Astro 应用的项目检查应全部通过。此过程可能需要几分钟。

## 请求 GitHub Copilot 修改

与 Copilot 协作并非单向流程。你可以像提及团队成员一样，在 PR 评论或代码内联评论中提及 Copilot。Copilot 会读取评论并启动新会话处理请求。由于结果具有非确定性，无法提供固定的提示内容。可以请 Copilot：

- 在每个代码文件顶部添加简要说明文件用途的注释头。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 创建 README，介绍 Astro 应用的结构。

1. 添加评论，请求修改生成的文档，并像提及其他用户一样提及 **@copilot**。可以选择上面的建议，也可以提出其他文档改进请求。
2. 选择 **View Session** 查看 Copilot 的工作过程。注意 Copilot 会启动新会话进行更新。
3. 选择 **Back to pull request** 返回 PR。

   ![返回拉取请求。](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成更改后，PR 中应会出现新的提交。
5. 选择 **Files changed** 选项卡并审查变更。

可以继续迭代，直到对结果满意。满意后，可将 PR 从草稿状态改为准备审查，并合并到主分支。

![将 PR 标记为准备审查。](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

返回 Copilot 为解决“在游戏详情页显示相关游戏” issue 创建的 PR。

1. 返回 GitHub.com 上的仓库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似于 **Show related games on the game details page** 的 PR。
4. 选择 **Files changed** 选项卡，审查生成的代码。
5. 审查更新并确认无误后，返回 **Conversation** 选项卡并向下滚动。
6. 查看是否有工作流等待批准的指示器。
7. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![批准并运行工作流。](../../../_images/shared-approve-workflows.png)

8. 工作流应会在 PR 的检查区域中排队运行。如果一切正常，单个 Astro 应用的项目检查应全部通过。此过程可能需要几分钟。
9. **可选：**可以在 Codespace 中切换到此分支，手动测试相关游戏功能。打开 Codespace 终端，运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名，例如 **copilot/fix-8**）：

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot 已实现相关游戏功能！与之前一样，你可以通过迭代请求云智能体继续修改。例如，可以要求 Copilot 调整显示的相关游戏数量，或添加文件注释头和 TSDoc 文档注释（请记住，分配此任务时你**尚未**更新自定义说明）。与之前一样，可以在 **Conversation** 选项卡中发表评论，Copilot 会读取评论并启动新会话。

## 审查无障碍功能

最后，审查通过自定义无障碍智能体实现的功能。此 PR 应同时包含练习 3 中分配的高对比度模式，以及练习 4 在任务控制中心中提出的浅色模式。

1. 返回 GitHub.com 上的仓库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似于 **Add high contrast mode to website** 的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 标题中会包含 **[WIP]** 标记。此时请等待 Copilot 完成，这可能需要几分钟。

4. 选择 **Files changed** 选项卡，审查生成的代码。
5. 审查实现，重点查看：
   - 用于切换模式的 UI 组件。
   - 使用本地存储持久化用户偏好设置。
   - 高对比度和浅色模式对应的 CSS 或样式更改。
   - 无障碍属性（ARIA 标签、键盘导航等）。
   - 管理模式切换的 JavaScript/TypeScript 代码。
6. 审查更新并确认无误后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有工作流等待批准的指示器。
8. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![批准并运行工作流。](../../../_images/shared-approve-workflows.png)

9. 工作流应会在 PR 的检查区域中排队运行。如果一切正常，单个 Astro 应用的项目检查应全部通过。此过程可能需要几分钟。
10. **可选：**可以在 Codespace 中切换到此分支，手动测试无障碍功能。打开 Codespace 终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名）：

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   然后启动应用，在浏览器中测试高对比度和浅色模式切换，并确认设置在重新加载页面后仍然有效。

请注意，自定义无障碍智能体帮助 Copilot 按照无障碍最佳实践实现功能。如果发现无障碍方面的问题或改进机会，可以像之前一样在评论中提及 **@copilot** 并请求修改。

## 可选练习——继续委托任务

云智能体最适合处理真实积压工作中的任务，让你可以专注于其他工作。可以在仓库中创建更多 issue 并分配给 Copilot，以养成这种工作方式。以下是一些建议：

- 在游戏详情页创建支持者兴趣表单。
- 为游戏列表页添加分页。
- 为数据访问 helper 添加输入验证和错误处理。

## 总结

你已完成云智能体工作环境的练习。在这些课程中，你：

- **查看了仓库附带的自定义说明文件**，以便稍后观察它们对云智能体输出的影响。
- **将 issue 分配给 Copilot 云智能体**，并观察它如何设置环境、规划并异步执行任务。
- **创建并使用了自定义智能体**处理无障碍问题，实现高对比度和浅色模式切换。
- **使用 Copilot 智能体页面作为任务控制中心**，监视并指导正在运行的无障碍会话。
- **审查并迭代改进了云智能体创建的拉取请求**，通过提及 `@copilot` 请求修改并批准工作流。

## 回顾和后续步骤

你已完成云智能体工作环境的练习。其他工作环境可以进一步巩固本次练习中的经验：

- 🖥️ **[VS Code 工作环境](../../vscode/)**——直接在 IDE 中探索 Copilot Chat 智能体模式和 MCP 集成。
- 💻 **[CLI 工作环境](../../cli/)**——通过终端交付两项经过审查的改动，体验 Plan 和 Autopilot 模式、智能体技能、自定义 QA 智能体、Playwright MCP、Agent Merge，以及可选的 `/delegate` 云智能体桥接功能。

还可以在自己的仓库中尝试：

- 将重构或测试覆盖率 issue 分配给云智能体。
- 为其他领域创建自定义智能体。
- 为不同技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub issue 分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云智能体防火墙][agent-firewall]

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
