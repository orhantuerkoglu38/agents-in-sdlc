---
title: "练习 5 - 监视和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义智能体][previous-lesson] |
|:--|

使用 GitHub Copilot 智能体模式时，它会自主探索代码库、提出改动、编辑文件并运行命令。这些工作会实时在本机执行，因此 VS Code 中的 Copilot Chat 会持续显示每次工具调用和文件编辑。你可以直接在编辑器中查看差异、接受或拒绝单项改动，并通过后续提示指导对话，无需离开编辑器即可完善或扩展工作。

在本练习中，你将：

- 实时监视无障碍智能体的工作。
- 审查并接受提议的文件编辑。
- 在会话进行期间指导智能体，在高对比度模式之外添加浅色模式切换。

## 场景

你在[练习 4][previous-lesson]中使用的无障碍自定义智能体正在实现高对比度模式。工作进行期间，设计团队提出了新需求：还需要提供浅色模式切换，供觉得默认主题太暗的用户使用。你无需从头开始新对话，而是可以指导现有会话扩展功能。

## 监视 Copilot 的进度

Copilot Chat 视图会显示智能体执行的每个步骤，包括探索的文件、运行的命令和提出的编辑。每个文件编辑都会在聊天中以内联差异显示，并提供 **Keep** 和 **Undo** 控件。

1. 返回练习 4 中的 Copilot Chat 视图。
2. 智能体工作时，在聊天中滚动查看每次工具调用。你会看到文件读取、文件编辑以及它请求运行的终端命令。
3. 智能体提出文件编辑时，差异会以内联方式显示：
   - 选择 **Keep** 接受改动。
   - 选择 **Undo** 撤销改动，让智能体重新尝试。
4. 也可以打开聊天顶部的 **Files changed** 指示器，查看智能体在本会话中修改的所有文件。

> [!NOTE]
> 如果工具调用请求权限（例如运行终端命令），智能体会暂停并显示 **Allow** 提示。只批准你认可的命令。

5. 等待智能体完成高对比度模式的实现。最后应会看到一条总结所做更改的消息。

## 指导智能体添加浅色模式

高对比度模式就绪后，在同一对话中继续添加浅色模式切换。由于继续使用同一个 Chat 会话，智能体会保留先前工作的上下文，包括修改的组件、采用的样式方式以及本地存储模式。

1. 在 Copilot Chat 输入框中发送以下后续提示：

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. 智能体会检查已完成的改动，并提出浅色模式的新增内容。
3. 新编辑出现时，像高对比度模式一样逐一审查。对每个差异选择 **Keep** 或 **Undo**。
4. 如果智能体的方向不符合预期（例如以不喜欢的方式重构切换 UI），可以使用聊天输入框旁的 **Stop** 按钮停止它，再发送澄清提示。

> [!TIP]
> 指导正在进行的会话比从头开始更快。可以用后续提示要求调整（“简化 CSS，使用 CSS 变量而不是重复选择器”）、纠正方向（“不要添加第三个切换项，将浅色模式放入现有设置面板”）或扩展范围（“同时为两个切换项添加键盘快捷键”）。

## 审查工作集

提交工作前，快速检查智能体修改的所有内容。

1. 在 VS Code 中打开 **Source Control** 视图。
2. 审查完整的变更文件列表。应能看到 Astro 组件、样式和相关测试的更新。
3. 打开几个变更文件并逐一查看差异。确认自定义智能体遵循无障碍模式，包括 ARIA 属性、键盘导航、语义化 HTML，以及通过本地存储持久化设置。
4. 满意后，在 Source Control 面板中暂存并提交改动。下一课将发布这些改动。

## 总结和后续步骤

你使用 Copilot Chat 智能体模式监视并指导了正在进行的会话：逐一审查文件编辑、接受或拒绝改动，并发送后续提示扩展工作，同时保留上下文。

本课介绍了以下内容：

- 实时监视智能体的工作。
- 接受和拒绝单个文件编辑。
- 使用后续提示指导进行中的会话。

在[下一课][next-lesson]中，你将把无障碍改动发布为拉取请求，并审查本实验中本地自定义智能体生成的变更。

## 资源

- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用智能体模式][agent-mode]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
