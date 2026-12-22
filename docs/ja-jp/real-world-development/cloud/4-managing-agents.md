---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

これまでの演習では、ユーザー体験の改善と機能追加に関する 3 つのタスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に動作しますが、作業の状況を監視することも重要です。

cloud agent に割り当てたタスクは、github.com の[agents ページ][agents-page]などで管理できます。Mission control では、オープンなプルリクエスト (PR) があるすべてのエージェントタスクを確認し、実行内容を調べたり、進行中のセッションに指示を追加したりできます。

このレッスンでは次のことを行います。

- agents ページで cloud agent のタスクを監視します。
- 進行中のセッションに追加機能を依頼します。

## シナリオ

高コントラストモードの作成をエージェントに依頼した後、チームはライトモードも追加したいと考えました。サイトのスタイルや切り替え機能をすでに変更しているため、ライトモードも含めるのが適切です。エージェントに指示を追加し、高コントラストモードとライトモードの両方を実装してもらいます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの状況を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メイン領域と左側にあるタスク一覧を確認します。次のようなタスクが表示されます。
   - コードベースのドキュメントの更新
   - ゲームを変更する API の生成
   - Web サイトへの高コントラストモードの追加
3. 実行中のタスクを選び、Copilot が行った作業を確認します。コードのチェックアウト、環境の作成、MCP サーバーのセットアップ、タスクの完了に向けた作業などが表示されます。

> [!NOTE]
> 表示される手順は、作業の進行状況や Copilot が選択した方法によって異なります。

4. 右側に表示される PR パネルで、PR と変更ファイルを確認します。

## cloud agent に追加の指示を送る

実行中のタスクを確認したら、高コントラストモードの作業と並行してライトモードも追加するよう依頼します。

1. 高コントラストモードに関するセッションを選択します。タイトルは Copilot が付けた名前や現在の状態によって異なります。

   ![Mission control に表示されたアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業が始まったことを示すメッセージが表示されるまで数分待ちます。
3. **Steer active session while Copilot is working** ダイアログに、次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Copilot が作業中のセッションに指示するダイアログ](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に追加したことを確認します。

## Copilot に作業を続けてもらう

Copilot は、メッセージを送信した時点で実行中だった手順を終えると、更新されたタスクに取り組みます。

この作業にも数分かかります。その間に、ここまで学んだ内容を振り返ってみましょう。

## まとめと次のステップ

このレッスンでは Copilot agents ページを確認しました。ここは Copilot cloud agent のタスクを監視し、指示するための場所です。実行中または完了したタスクの追跡、作業内容のレビュー、進行中のタスクの方向付けができます。

学んだ内容は次のとおりです。

- Mission control と agents ページで cloud agent のタスクを監視する
- 進行中のセッションに追加機能を依頼する

Copilot がアクセシビリティ機能を実装している間に、次は [Copilot が作成したプルリクエストを反復して改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
