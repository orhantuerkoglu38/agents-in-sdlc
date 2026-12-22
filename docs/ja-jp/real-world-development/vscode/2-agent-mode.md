---
title: "演習 2 - Copilot Agent Mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの小さな変更でも、通常は複数ファイルの更新やテストの実行が必要です。開発者は関連ファイルを探し、変更し、テストを実行し、問題をデバッグし、見落としたファイルを探して再度変更します。Copilot Agent Mode を使うと、IDE 内でより自律的に作業できます。プロジェクト構成を調べ、必要な変更を行い、テストなどのタスクを実行し、問題が見つかれば修正します。Agent Mode でサイトに機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、エージェントモードと cloud agent は異なる体験です。エージェントモードは IDE 内で動作し、すばやく対話しながら進められます。cloud agent はチームのメンバーのように非同期で動作し、Issue とプルリクエストを介してやり取りします。

この演習では次のことを学びます。

- Copilot Agent Mode がプロジェクトを調べ、関連ファイルを特定し、複数ファイルを調整して変更する方法
- UI とデータ層をまたぐ新機能の実装方法
- マージ前に Copilot Agent Mode が生成した変更とテストをレビューする方法

## シナリオ

ゲームの一覧が増えてきたため、カテゴリと発行元で絞り込めるようにします。前の演習で発行元ヘルパーを追加したので、残りのデータ層、UI、テストの作業を Copilot Agent Mode で完了します。

## Tailspin Toys の Web サイトを起動する

変更を加える前に、Tailspin Toys の Web サイトを確認します。

この Web サイトは、開発者をテーマにしたボードゲームのクラウドファンディングプラットフォームです。ゲームの一覧と詳細を表示します。単一の Astro アプリで、ビルド時にページを静的 HTML としてレンダリングします。Drizzle ORM を使い、frontmatter からローカルの SQLite データベースを直接検索します。別のバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータアクセスヘルパーは `src/lib/` に置き、インタラクティブな機能は標準 DOM API を使う小さな Astro `<script>` で追加します。

### Web サイトを起動する

`npm run dev` タスクで単一の Astro 開発サーバーを起動できます。

1. 前の演習の後、`main` に戻っていることを確認して Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押してターミナルを開きます。
3. `main` を更新してフィルター機能のブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行して Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーが起動すると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くダイアログが表示された場合は、**x** を選択して閉じます。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながらターミナルに表示された `http://localhost:4321` を選択して、Web サイトを開きます。

> [!NOTE]
> Codespace のターミナルから localhost の URL を選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に転送されます。これは Codespace 上の Web サーバーへのプライベートトンネルです。

### Web サイトを確認する

Web サイトを起動したら、主な機能を確認します。

- **ホームページ**: タイトル、画像、説明があるボードゲームの一覧を表示します。
- **ゲーム詳細ページ**: ゲームを選ぶと、タイトル、説明、発行元、カテゴリなどの詳細を表示します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 次の作業を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択します。モードとモデルの選択は演習によって異なります。必要な場合は各手順で説明します。

テンプレートからプロジェクトを作成すると、Issue のバックログが自動的に用意されています。GitHub Copilot に一覧を表示してもらいます。

1. Chat ビューのエージェント選択で **Agent** を選びます。Agent は複数ファイルにわたる変更を計画、実装し、ターミナルコマンドやツールを実行できます。

   ![Chat ビューのエージェント選択](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデルの一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップは、特定のモデルを推奨するものではありません。作成時に Claude Sonnet 4.5 を使ったため、体験を一定にするために手順にも記載しています。LLM は確率的に動作するため、提案が説明と異なる場合があります。これは想定どおりです。

> [!NOTE]
> 確率的な動作のため、Copilot が別の MCP コマンドを使う場合がありますが、タスクは完了できるはずです。

3. 次のプロンプトを Copilot に送信します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、すべての Issue を一覧表示するコマンドを実行します。
5. Copilot が作成した Issue の一覧と優先順位を確認します。

## 指示ファイルを確認する

コード生成を始める前に、Copilot にコンテキストを与える指示ファイルを確認します。Web サイトへの機能追加の方法を記載した [UI 指示ファイル](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)を使います。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能追加の全体的な指針を確認します。
   - アーキテクチャの概要
   - コンポーネントの設計、テスト容易性、アクセシビリティに関する原則
   - Astro、Tailwind CSS、Drizzle などのファイル向け指示へのリンク

> [!TIP]
> 指示ファイルから、ほかの指示ファイルやプロジェクト内のファイルを参照できます。パスは指示ファイルの場所からの相対パスです。これにより指示を再利用可能な小さなファイルに分け、例を示せます。

## フィルター機能を実装する

フィルター機能には、少なくとも次の 3 つの変更が必要です。

- データ層 (`src/lib/`) のフィルターロジックを追加または調整します。
- フィルター動作用のテストを追加または更新します。
- ゲーム一覧ページにフィルター UI を追加します。

コードベースにマージする前にテストを実行し、成功させる必要があります。Copilot Agent Mode にこの作業を依頼します。

1. 現在の Copilot 会話を続けるか、**New Chat** を選択します。
2. **Add Context**、**Instructions**、**ui** の順に選び、指示ファイルを追加します。

   ![UI 指示ファイルの選択例](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェント選択で **Agent** が選ばれていることを確認します。

   ![Chat ビューのエージェント選択](../../../_images/shared-chat-mode-selector.png)

4. モデルとして **Claude Sonnet 4.5** が選択されていることを確認します。
5. バックログの関連 Issue に基づいて機能を実装するよう、次のプロンプトで依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、データ層、UI、テストの関連ファイルを探し、変更とテストを行う様子を確認します。

   ![Copilot がプロジェクトファイルを調査する画面](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、ファイル変更、テストを順に行います。コードベースの複雑さによっては数分かかる場合があります。作業中にエディターに **Keep** と **Undo** が表示されることがあります。処理中に選択する必要はなく、完了するとすべての変更に対する操作が表示されます。

7. Copilot に求められたら **Continue** を選んでテストを実行します。

   ![テストの実行を確認する Copilot Chat のダイアログ](../../../_images/ex3-agent-mode-run-tests.png)

8. 処理中に一時停止したり、テストが失敗したりすることがあります。Copilot はコード生成とテストを反復し、エラーがないと判断するまで修正します。

   ![Copilot Agent Mode の完了した Chat セッション](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを開いたブラウザーに戻り、新しい機能を確認します。
11. 動作とコードを確認したら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot Agent Mode で Tailspin Toys に機能を追加しました。

- Copilot Agent Mode は UI とデータ層にまたがる機能を実装できます。
- プロジェクトを調査し、関連ファイルを特定して連携した変更を行います。
- コードベースにマージする前に、生成された変更とテストをレビューします。

次は [Playwright MCP サーバーで機能をテストし][next-lesson]、プルリクエストを作成します。

### おまけの演習 - ページネーションを実装する

ゲームの一覧が増えると、ページネーションが必要になります。この演習で学んだことを使い、Copilot にページネーションを依頼します。

- 既存の指示ファイルを使うなど、ベストプラクティスに従います。
- ページサイズをユーザーが選べるようにするか、固定するかを決めます。
- 希望する実装に必要なコンテキストを含めてプロンプトを作成します。
- Copilot に修正を依頼し、コンテキストを追加しながら反復します。

## リソース

- [Copilot の ask、edit、agent モードの違いと使い分け][choose-mode]
- [VS Code のエージェントモード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
