---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩む組織は少なくありません。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がなくバックログに残った機能などがあります。GitHub Copilot の cloud agent は、コード更新や機能追加などのタスクを自律的に実行します。作業が終わると、人間の開発者がレビューできるドラフト PR を作成します。手間のかかる作業を任せて開発を加速し、開発者がより大きな課題に集中できるようになります。

この演習では Copilot cloud agent を使って次のことを行います。

- コード生成用の環境をカスタマイズします。
- 操作を安全に行うことを確認します。
- Issue の範囲を明確に定めることの重要性を学びます。
- Issue を Copilot に割り当てます。

## シナリオ

Tailspin Toys には解消したい技術的負債があります。最初のサイトを作成した請負業者は、ドキュメントを十分に整備しませんでした。まず、アプリケーションのエクスポート関数すべてに TSDoc コメントを追加します。

また、デザインチームはゲームを見つけやすくしたいと考えています。各ゲーム詳細ページに、同じカテゴリの別のゲームを表示します。完成度の高い実装はまだ必要ありません。UX の受け入れテストに使えることが目的です。この作業は現在ブロッカーですが、優先度がさらに高い Issue もあります。

どちらも優先順位が下がりやすいタスクです。Copilot cloud agent に非同期で作業させれば、開発者は別の作業を続け、後で結果をレビューできます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドでタスクを実行します。[GitHub Issue を Copilot に割り当てる][assign-issue]など、複数の方法で作業を依頼できます。割り当てると Copilot は進捗を追跡するドラフトプルリクエストを作成し、環境を準備してタスクに取りかかります。作業中でも完了後でもセッションを確認できます。提案された解決策のレビュー準備ができると、PR で通知されます。

## 適切な範囲の指示が重要

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見簡単な作業でも、詳細を確認すると複雑な場合があります。[Copilot cloud agent に依頼するタスクの範囲を明確にしてください][cloud-agent-best-practices]。AI ペアプログラマーのように、段階的に作業し、学び、試し、調整します。生成 AI を追加しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

これまでの演習でカスタム指示と、Copilot の動作への影響を確認しました。まだ確認していない場合は、cloud agent に作業を割り当てる前に、このリポジトリにある指示ファイルを参照してください。後で PR をレビューするときに、指示の効果を確認できます。

リポジトリの GitHub Web UI または Codespace で、次のファイルを開きます。

- `.github/copilot-instructions.md`: **Code standards** セクションを確認し、TypeScript の慣習と TSDoc コメントに関する要件を読みます。
- `.github/instructions/unit-tests.instructions.md`: `applyTo` frontmatter が `**/*.test.ts` ファイルに指示を適用することを確認します。

次のセクションで `Code lacks documentation` Issue を cloud agent に割り当てます。作成された PR に TSDoc コメント、TypeScript の慣習、ファイルコメントが含まれるか確認してください。後の演習で PR をレビューするときにも説明します。

## Copilot cloud agent の開発環境を準備する

コードを作成するには、多くの場合、特定の環境やセットアップスクリプトが必要です。Copilot に作業を依頼するときも同様です。cloud agent は作業環境に GitHub Actions を使います。作業を始める前に実行する専用のセットアップワークフローを `.github/workflows/copilot-setup-steps.yml` に作成して、必要な開発ツールや依存関係を利用できるようにします。

ラボの進行を円滑にするため、このワークフローは事前に構成されています。Node.js、プロジェクトの依存関係、エンドツーエンドテスト用のブラウザーバイナリ、単一 Astro アプリ用にマイグレーションとシードを済ませた SQLite データベースを準備します。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます。
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 手順に必要な最小限の権限を設定します。Copilot には操作用の独自トークンが付与されます。
    permissions:
      # 依存関係のインストールなど、セットアップでリポジトリをクローンする場合は `contents: read` 権限が必要です。ここでクローンしない場合は、手順の完了後に Copilot が自動で行います。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (アプリ全体は Astro + Drizzle/libSQL です)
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

      # ビルドとテストで使うデータを用意するため、ローカル SQLite データベースをマイグレーションしてシードします。
      - name: Set up the database
        run: npm run db:setup
```

通常の GitHub ワークフローファイルと同じ形式ですが、次の点を確認してください。

- `copilot-setup-steps` という 1 つのジョブが定義されています。Copilot が PR の作業を始める前に、GitHub Actions で実行されます。
- `workflow_dispatch` トリガーを使うと、リポジトリの **Actions** タブからワークフローを手動で実行できます。Copilot が実行するのを待たずに、ワークフローが成功するか確認できます。

## ドキュメントを追加する

多くのプロジェクトでは、ドキュメントが古い、または不足しています。このような技術的負債は生産性を下げ、コードベースの保守や新しい開発者の受け入れを難しくします。Copilot はドキュメント作成を得意とするため、cloud agent に依頼できます。作業はバックグラウンドで進み、後の演習で結果をレビューします。

1. 新しいブラウザータブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択します。
4. **Blank issue** を選びます。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. **Create** を選んで Issue を作成します。
8. 右側の **Assign to Copilot** を選び、割り当てダイアログを開きます。

   ![Issue に Copilot を割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

   ![Copilot の割り当ての詳細](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. `[WIP]: Code lacks documentation` のようなタイトルの PR を開きます。新しい PR が表示されない場合は、少し待ってブラウザーを更新します。
12. 数分後に Copilot が todo リストを作成したことを確認します。

> [!NOTE]
> Copilot が todo リストを PR に表示するまで数分かかる場合があります。前に説明したワークフローを実行して環境を作成し、プロジェクトを分析して、作業方法を決めています。

13. todo リストと、Copilot が実行するタスクを確認します。
14. PR のタイムラインを下へスクロールし、Copilot が Issue に取り組み始めたことを示す更新を確認します。
15. **View session** を選択します。

   ![Copilot セッションの表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示を確認するために、ブラウザーを更新する必要がある場合があります。

16. ライブセッションをスクロールし、Copilot がコードを調査し、状態を理解し、計画を検討してコードを作成する様子を確認します。

この作業には数分かかります。cloud agent は非同期に作業するため、別のタスクに取り組めます。もう 1 つの作業を cloud agent に割り当てたら、アプリへの機能追加に進みます。

## ゲーム詳細ページに関連ゲームを追加する

cloud agent の利点の 1 つは、作業を分担できることです。デザインチーム向けの関連ゲーム機能が短時間で終わるとしても、その間に別の作業を進められます。cloud agent に依頼しましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブ、続いて **New issue** を選択します。
3. **Blank issue** を選びます。
4. **Title** に `Show related games on the game details page` と入力します。
5. **Description** に次の内容を入力します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

6. **Create** を選択して Issue を作成します。
7. 右側の **Assign to Copilot** を選び、**Assign** を選択します。

   ![Issue に Copilot を割り当てる](../../../_images/shared-assign-copilot.png)

しばらくすると、Issue の最初のコメントに 👀 が表示され、Copilot が作業を始めたことが分かります。

![Copilot が Issue に取り組んでいることを示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼にも取り組んでいます。cloud agent はソフトウェアエンジニアと同様に動作するため、常に監視する必要はありません。完了後に結果をレビューできます。次はカスタムエージェントを作成して使います。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents]を確認しました。Issue を割り当てると、Copilot は非同期で作業できます。技術的負債への対応、新機能の作成、別のフレームワークへのコード移行などに活用できます。

- コード生成用の環境をカスタマイズしました。
- 操作の安全性を確認しました。
- Issue の範囲を明確にすることの重要性を学びました。
- Issue を Copilot に割り当てました。

cloud agent がバックグラウンドで作業している間に、次はカスタムエージェントを作成して使います。[Copilot cloud agent は MCP サーバーも使用できます][cloud-agent-mcp]。前の演習で確認したカスタム指示も利用します。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップワークフローのベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
