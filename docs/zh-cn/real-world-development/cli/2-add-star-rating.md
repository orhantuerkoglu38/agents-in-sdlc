---
title: "课程 2 - 添加星级评分：快速入门"
description: "使用 Copilot CLI 为游戏卡片添加一个小功能，在转发的浏览器中检查结果，并将其作为第一个拉取请求合并。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

安装 Copilot CLI 并尝试过一次对话后，现在可以开始对项目进行第一次修改了。这次改动会很小：游戏数据中已有星级评分，但主页上的游戏卡片尚未显示它。你将请智能体显示评分、审查改动，并将其作为第一个拉取请求合并。

在本课中，你将：

- 在功能分支上开始一个专注的 Copilot 对话。
- 请智能体对项目进行小幅修改。
- 使用 `/diff` 审查改动。
- 运行应用，并在转发的浏览器中确认改动。
- 创建并合并第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都有星级评分，而且游戏详情页已经显示了评分。不过主页上的游戏卡片只显示标题、类别、发行商和说明。作为热身练习，你将让智能体在每张卡片上显示已有评分。这个小改动独立且范围明确，非常适合作为第一次会话任务。

## 对话的组成

**对话**是你使用 Copilot CLI 完成任务的工作空间。与 Copilot 应用不同，普通 CLI 对话使用终端中当前检出的仓库和 Git 分支，而不会创建专用工作树。保存的对话可以稍后继续；文件和分支仍是磁盘上的普通 Git 状态。

对话中有三类内容：你发送的提示和智能体的响应、智能体探索和编辑文件时的工具活动，以及可用 `/diff` 检查的改动。

## 开始对话并请求改动

新建对话，开始实现功能。

1. 返回 Codespace。
2. 如果终端尚未打开，请按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
3. 如果 Copilot 尚未运行，请使用以下命令启动：

   ```bash
   copilot --yolo
   ```

4. 使用斜杠命令 `/new` 并按 <kbd>Enter</kbd>，确认已启动新会话。
5. 使用以下提示请求改动：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot 会探索项目，找到显示游戏详情的文件，并创建所需代码。现在已使用 Copilot CLI 添加了一个功能！

## 审查差异

所有 AI 生成的改动在合并前都应审查，即使是很小的改动也不例外。现在就在 Copilot CLI 中查看改动。

1. 输入 `/diff` 并检查所有变更文件。
2. 确认游戏卡片在有评分时显示数值，在 `starRating` 为 `null` 时显示 `No rating yet`。
3. 确认测试覆盖这两种情况。
4. 查看 Copilot 运行的检查结果；如果有失败，请让它修复。
5. 审查完成后，按 <kbd>Esc</kbd> 退出差异视图。

> [!NOTE]
> 与所有生成式 AI 工具一样，Copilot 的输出具有概率性，而不是确定性的。具体代码可能不同。请审查行为，不要要求实现与某个示例完全一致。

## 检查改动

不要只读代码就假设功能可用。让 Copilot 启动网站，然后在 Codespaces 转发的浏览器中检查更新后的用户界面（UI）。

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces 报告端口 `4321` 可用时，选择**在浏览器中打开**。
3. 确认游戏卡片显示满分为五分的评分。
4. 返回 Copilot，并请它停止自己启动的服务器：

   ```plaintext
   Stop the development server you started.
   ```

## 创建并合并第一个拉取请求

功能已完成！现在创建拉取请求（PR），将代码合并到项目中。

1. 请默认智能体提交改动：

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. 输入 `/pr create`。Copilot CLI 创建 PR 时会推送现有提交，并显示 PR URL。
3. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后选择 Copilot CLI 显示的 URL，以打开 PR。
4. 审查变更文件和检查结果。
5. 准备好后，选择**合并拉取请求**并确认合并。
6. 返回 Codespace，使用 `/exit` 退出 Copilot CLI。
7. 更新本地 `main` 分支：

   ```bash
   git checkout main
   git pull
   ```

## 总结和后续步骤

恭喜！你使用 GitHub Copilot CLI 发布了第一个改动。具体来说，你：

- 在功能分支上开始了一个专注的 Copilot 对话。
- 指示智能体修改游戏卡片。
- 使用 `/diff` 审查改动。
- 运行应用，并在转发的浏览器中确认星级评分。
- 创建并合并了第一个拉取请求。

接下来，你将[从筛选功能 issue 开始，使用计划和 Autopilot 模式][next-lesson]构建更大的功能。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
