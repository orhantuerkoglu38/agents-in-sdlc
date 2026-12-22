---
title: "演習 5: GitHub Copilot の作業を反復して改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー体験と機能を改善するいくつかのタスクを GitHub Copilot に依頼しました。コードへのドキュメント追加、デザインチーム向けの関連ゲーム機能、高コントラストとライトモードの切り替えを含むアクセシビリティ機能です。コードの変更を確認し、必要に応じて Copilot にフィードバックを送って改善します。

### シナリオ

生成 AI を導入しても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスに従います。チームメンバーにレビューを依頼する前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能に関する提案を確認します。

## GitHub Copilot cloud agent のセキュリティ

Copilot cloud agent は非同期かつ監督なしでタスクを実行するため、安全性を保つ制約があります。

- Copilot はリポジトリへの読み取りアクセスを持ち、書き込みアクセスは作業用ブランチに限定されます。
- cloud agent は GitHub Actions 内で、独立した一時的な環境を作って作業します。
- GitHub Actions ワークフローを実行するには、人間による承認が必要です。
- [外部リソースへのアクセスは既定で制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。MCP サーバーも対象です。

## 生成されたドキュメントをレビューする

最初に、GitHub Copilot cloud agent が作成した 1 つ目のプルリクエスト (PR)、コードへのドキュメント追加を確認します。GitHub.com の標準的な PR 画面を使います。

> [!NOTE]
> PR に GitHub Copilot がファイアウォールでブロックされたという警告が表示される場合があります。外部リソースや MCP サーバーへのアクセスは既定で制限されているため、これは想定どおりです。必要に応じて [Copilot cloud agent のファイアウォールを構成または無効化][agent-firewall]できます。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択して PR の一覧を開きます。
3. **Add missing documentation** など、同様のタイトルの PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が含まれます。その場合は Copilot の作業が完了するまで待ちます。数分かかる場合があるため、その間に休憩したり、ここまでに学んだ内容を振り返ったりしてください。

4. PR の準備ができたら **Files changed** タブを選び、変更をレビューします。

   ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新しく追加された TSDoc コメントなど、変更されたコードとドキュメントを確認します。内容は実行ごとに異なります。

   TSDoc コメント、TypeScript の慣習、ファイルコメントを探します。これらは演習 2 の冒頭で確認したカスタム指示ファイルに由来します。

6. 変更をレビューして問題がなければ **Conversation** タブに戻り、下へスクロールします。
7. ワークフローの実行待ちを示す表示があることを確認します。
8. 承認待ちのワークフローがあれば **Approve and run workflows** を選びます。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. PR のチェック欄でワークフローがキューに入ったことを確認します。問題がなければ、単一 Astro アプリのプロジェクトチェックが成功します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

PR での Copilot とのやり取りは一方向ではありません。チームメンバーと同じように、PR やコードのインラインコメントで Copilot にメンションできます。Copilot はコメントを確認し、対応する新しいセッションを開始します。結果は確率的に変わるため、決まった依頼文はありません。たとえば、次のような変更を依頼できます。

- 各コードファイルの先頭に、ファイルの役割を説明するコメントを追加します。
- TypeScript と Astro ファイルに TSDoc コメントを追加します。
- Astro アプリの構成を説明する README を作成します。

1. 上記の例などから依頼内容を選び、**@copilot** にメンションして生成されたドキュメントの変更を依頼します。
2. **View Session** を選んで Copilot の作業を確認します。Copilot が更新用の新しいセッションを開始します。
3. **Back to pull request** を選択すると PR に戻れます。

   ![プルリクエストに戻る](../../../_images/ex7-back-to-pr.png)

4. Copilot の作業が終わると、PR に新しいコミットが追加されます。
5. **Files changed** タブを開いて変更をレビューします。

納得できるまで反復してかまいません。問題がなければドラフト PR をレビュー可能な状態にして `main` にマージします。

![PR をレビュー可能な状態にする](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する Issue に対応して Copilot が作成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** など、同様のタイトルの PR を選びます。
4. **Files changed** タブで生成されたコードをレビューします。
5. 問題がなければ **Conversation** タブに戻り、下へスクロールします。
6. ワークフローの実行待ちを示す表示を確認します。
7. 承認待ちのワークフローがあれば **Approve and run workflows** を選びます。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. PR のチェック欄にワークフローがキューに入ったことを確認します。問題がなければ、単一 Astro アプリのプロジェクトチェックが成功します。完了まで数分かかる場合があります。
9. **任意:** Codespace でこのブランチに切り替え、関連ゲーム機能を手動でテストできます。Codespace のターミナルで Copilot が作成したブランチ名 (`copilot/fix-8` など) に置き換えて、次のコマンドを実行します。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot は関連ゲーム機能を作成しました。必要に応じてコメントを追加して、cloud agent に変更を依頼できます。たとえば、表示する関連ゲームの数を調整したり、指示を更新する前に割り当てた Issue について、ファイルコメントや TSDoc コメントを追加したりできます。前と同じように **Conversation** タブにコメントを追加すると、Copilot が新しいセッションで対応します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ用カスタムエージェントが実装した機能を確認します。この PR には、演習 3 で依頼した高コントラストモードと、演習 4 で mission control から追加を依頼したライトモードが含まれます。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** など、同様のタイトルの PR を選びます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が含まれます。その場合は完了するまで待ちます。数分かかる場合があります。

4. **Files changed** タブを選び、生成されたコードをレビューします。
5. 実装を確認し、特に次の点に注意します。
   - モードを切り替える UI コンポーネント
   - ユーザー設定を保存する local storage の使用
   - 高コントラストモードとライトモードの CSS またはスタイル
   - ARIA ラベルやキーボード操作など、アクセシビリティ属性
   - モード切り替えを管理する JavaScript/TypeScript コード
6. 問題がなければ **Conversation** タブに戻り、下へスクロールします。
7. ワークフローの実行待ちを示す表示を確認します。
8. 承認待ちのワークフローがあれば **Approve and run workflows** を選びます。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. PR のチェック欄にワークフローがキューに入り、単一 Astro アプリのプロジェクトチェックが成功することを確認します。完了まで数分かかる場合があります。
10. **任意:** Codespace で Copilot が作成したブランチに切り替え、アクセシビリティ機能を手動でテストできます。ブランチ名を置き換えて次のコマンドを実行し、アプリを起動してブラウザーで両方の切り替えを確認します。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   ページを再読み込みした後も設定が保持されることを確認します。

カスタムアクセシビリティエージェントが、ベストプラクティスに沿って機能を実装するよう Copilot をガイドしました。アクセシビリティに懸念や改善点があれば、前の PR と同じようにコメントで **@copilot** に修正を依頼できます。

## 任意の演習 - さらに作業を委任する

cloud agent には実際のバックログ項目を依頼し、その間に別の作業を進める方法が適しています。この習慣を身につけるため、リポジトリにいくつか Issue を作成して Copilot に割り当ててみてください。

- ゲーム詳細ページに支援者向けの関心表明フォームを作成します。
- ゲーム一覧ページにページネーションを実装します。
- データアクセスヘルパーに入力検証とエラー処理を追加します。

## まとめ

Cloud agent ハーネスを完了しました。

- リポジトリに用意されたカスタム指示ファイルを確認し、cloud agent の出力に与える影響を把握しました。
- Issue を Copilot cloud agent に割り当て、環境の準備、計画、非同期の実行を確認しました。
- アクセシビリティ用カスタムエージェントを作成して使い、高コントラストとライトモードの切り替えを追加しました。
- Copilot agents ページを mission control として使い、作業中のセッションを監視して方向付けました。
- cloud agent の PR をレビューし、`@copilot` に変更を依頼してワークフローを承認しました。

## レビューと次のステップ

Cloud agent ハーネスは完了です。ほかのハーネスでは、ここで学んだことを別の環境で試せます。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE から Copilot Chat のエージェントモードと MCP を使います。
- 💻 **[CLI ハーネス](../../cli/)** — Plan と Autopilot、エージェントスキル、QA カスタムエージェント、Playwright MCP、Agent Merge、任意の `/delegate` を使って、ターミナルから 2 つの変更をレビュー、リリースします。

自分のリポジトリで次のことも試せます。

- リファクタリングやテストカバレッジの Issue を cloud agent に割り当てます。
- 別の領域向けにカスタムエージェントを作成します。
- 別の技術スタック用に `copilot-setup-steps.yml` を設定します。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agents について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップワークフローのベストプラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを構成する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
