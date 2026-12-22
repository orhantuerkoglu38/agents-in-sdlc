---
title: "练习 0：先决条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 Copilot 云智能体练习前，需要先完成准备工作。你将创建 Tailspin Toys 仓库副本，并启动 [Codespace][codespaces]，用于编辑说明文件和审查云智能体生成的成果。

## 设置实验仓库

要为本实验创建代码仓库副本，需要根据[模板仓库][template-repository]创建一个实例。新实例包含实验所需的所有文件，后续练习会使用它。

1. 在新的浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 在实验仓库页面选择**使用此模板**，然后选择**创建新仓库**。

   ![使用此模板按钮。](../../../_images/ex0-use-template.png)

3. 如果你参加的是由 GitHub 或 Microsoft 组织的活动，请遵循导师提供的说明。否则，可以在你有权使用 GitHub Copilot 的组织中创建新仓库。

   ![输入仓库模板设置。](../../../_images/ex0-repository-settings.png)

4. 记下所创建的仓库路径（**organization-or-user-name/repository-name**），稍后会在实验中使用。

## 创建 Codespace

接下来，你将使用 Codespace 完成实验练习。

[GitHub Codespaces][codespaces] 是基于云的开发环境，可让你直接在浏览器中编写、运行和调试代码。它提供功能齐全的 IDE，支持多种编程语言、扩展和工具。

1. 打开刚创建的仓库。
2. 选择绿色的 **Code** 按钮。

   ![选择 Code 按钮。](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces** 选项卡，再选择 **+** 按钮创建新的 Codespace。

   ![创建新的 Codespace。](../../../_images/ex0-create-codespace.png)

Codespace 需要几分钟才能创建完成，不过这仍比手动安装所有服务快得多。等待期间，可以探索 GitHub Copilot 的其他功能，接下来我们会介绍这些功能。

> [!CAUTION]
> 后续练习还会使用这个 Codespace。暂时不要关闭浏览器标签页。

> [!NOTE]
> 本工作坊可在 Codespace 或本地[开发容器][dev-containers]中运行。两者都已安装所有必要的先决条件，可确保顺利体验。如果希望在本地运行，请在 VS Code 中打开克隆的仓库，并在出现提示时选择**在容器中重新打开**。VS Code 会构建与 Codespace 相同的开发容器。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 总结

恭喜！你已创建实验仓库副本，并开始创建 Codespace，后续将与 Copilot 云智能体协作时使用它。

## 下一步

接下来添加云智能体需要遵循的自定义说明。继续学习[练习 1：自定义说明][next-lesson]。

## 资源

- [GitHub Codespaces 概述][codespaces]
- [从模板创建仓库][template-repository]
- [开始使用 Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
