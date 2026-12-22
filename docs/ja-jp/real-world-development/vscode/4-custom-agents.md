---
title: "演習 4 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]を使うと、開発ワークフローの特定のタスクや領域に特化した AI アシスタントを作成できます。リポジトリの `.github/agents` にある Markdown ファイルでエージェントを定義し、特定の作業に役立つ指示、ベストプラクティス、コーディングパターン、専門知識を与えます。チームの知識を再利用可能なエージェントにまとめられます。たとえば、[WCAG][wcag] に基づくアクセシビリティエージェント、安全なコーディングを確認するエージェント、一貫したテストパターンを保つエージェントを作成できます。

カスタムエージェントは、プロジェクトの `.github/agents` またはグローバルな `~/.copilot/agents` にある Markdown ファイルで定義します。各ファイルには、少なくとも `name` と `description` を含む YAML frontmatter と、エージェントの動作、専門知識、指示を記述する Markdown プロンプトが含まれます。

### カスタムエージェントとエージェントスキルの違い

カスタムエージェントと[エージェントスキル][agent-skills-concept]には共通点があります。どちらも主に Markdown ファイルで定義し、AI にタスクの実行方法を伝えます。簡潔に言えば、**カスタムエージェントは作業者、スキルはツール**です。

カスタムエージェントには独自のコンテキストウィンドウがあり、作業の一部としてスキルやほかのエージェントを調整できます。このラボのアクセシビリティエージェントは、ガイドラインに沿ってサイトをレビュー、更新します。その際、プルリクエストのワークフロースキルやテスト管理スキルを使うこともできます。

> [!NOTE]
> カスタムエージェントの作成方法に唯一の正解はありません。AI のほかの用途と同様に、環境やシナリオに合わせて試行、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

この演習では次のことを学びます。

- カスタムエージェントの定義方法
- タスクをカスタムエージェントに割り当てる方法

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべての人がクラウドファンディングのプラットフォームを利用できるようにしたいと考えています。現在のダークテーマは、テキストと背景のコントラストが不十分で読みにくいという意見が寄せられました。デザインチームは、高コントラストモードをオン・オフできる機能を求めています。

アクセシビリティは重要です。機能をすばやく実装するために、カスタムエージェントを使います。

## アクセシビリティ用カスタムエージェントを確認する

アクセシビリティ用カスタムエージェントはすでに作成されています。Codespace に戻り、内容を確認します。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドを含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタムエージェントには `name` と `description` を含む frontmatter が必要です。

3. 続くセクションを確認します。
   - アクセシブルな Web サイトのコードを生成する際の主な責務
   - アクセシビリティのベストプラクティス
   - HTML、CSS、JavaScript のコード例
   - よくある落とし穴や誤り

## Copilot Chat でカスタムエージェントを使う

VS Code の Copilot Chat ビューでは、`.github/agents` にあるカスタムエージェントが、エージェント選択リストに表示されます。カスタムエージェントを選ぶと、その指示とツールに沿ったチャットセッションになります。

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習ごとに異なります。必要な場合は各手順で説明します。

1. Chat ビューのエージェント選択で **Agent** を選びます。

   ![Chat ビューのエージェント選択](../../../_images/shared-chat-mode-selector.png)

2. チャット下部にあるエージェント選択を開きます。既定では **default** が選択されています。
3. 一覧から **Accessibility agent** を選択します。
4. 次のプロンプトを送信します。

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot Chat がコードベースを調査し、変更を提案してプロジェクトファイルを編集します。各編集はファイルパスと差分とともにチャットに表示されます。
6. 編集が行われると、**Files changed** の表示が更新され、エージェントが変更したファイルが分かります。

> [!NOTE]
> この処理には数分かかる場合があります。Copilot はリポジトリを変更し、Astro コンポーネント、CSS、関連テストなどを編集します。

次の演習では、作業中の変更をレビューしてエージェントに追加の指示を出します。

## まとめと次のステップ

特定のタスクや領域に特化した AI アシスタントである GitHub Copilot の[カスタムエージェント][custom-agents]を確認しました。チームの専門知識や標準を再利用可能なエージェントにまとめられます。

このレッスンでは、カスタムエージェントの定義方法と、Copilot Chat のエージェントモードでの使い方を学びました。

次は[エージェントの作業を監視して方向付けます][next-lesson]。変更を確認し、同じセッションにライトモードの切り替えを追加します。

## リソース

- [カスタムエージェントについて][custom-agents]
- [IDE でカスタムエージェントを作成する][creating-custom-agents-ide]
- [VS Code のカスタムエージェント][custom-agents-vscode]
- [カスタムエージェントの構成][custom-agents-config]
- [awesome-copilot のカスタムエージェント][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP サーバーで機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
