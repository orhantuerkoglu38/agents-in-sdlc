---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: エージェントモード][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

エージェントモードでフィルター機能を作成しました。プルリクエストを開く前に、ブラウザーで実際に動作することを確認します。自分でアプリを操作する代わりに、**Playwright MCP サーバー**を接続して、Copilot にブラウザーからテストさせます。その後、ブランチを公開して PR を作成します。

この演習では次のことを行います。

- Model Context Protocol (MCP) と、MCP サーバーが Copilot にツールを追加する仕組みを学びます。
- Playwright MCP サーバーをワークスペースに追加します。
- Copilot にブラウザーでフィルター機能を手動テストさせます。
- ブランチを公開し、フィルター機能のプルリクエストを作成します。

## Model Context Protocol (MCP) とは

エージェントモードは、エディターの外にある機能を使うと、さらに便利になります。Copilot が外部ツールやサービスと通信する標準の方法が Model Context Protocol (MCP) です。

![エージェントモードとコンテキスト、LLM、MCP サーバーや VS Code 拡張機能のツールとの関係を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) を使うと、AI エージェントは外部のツールやサービスと通信できます。リソースから最新の情報を取得し、ツールを使ってユーザーに代わって操作を行えます。

MCP サーバーは、AI エージェントと外部ツールやサービスをつなぐ橋渡しをします。サーバーは、既存 API や NPM パッケージなどのローカルツールとの通信を管理し、エージェントが利用できるツールやリソースを提供します。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリの管理 API を提供します。リポジトリの作成や更新、Issue とプルリクエストの管理などができます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright によるブラウザー自動化を提供します。Web ページの表示、フォームへの入力、ボタンの選択などを行えます。

ほかにもさまざまな MCP サーバーがあります。GitHub はエコシステムの発見と貢献を促進するため、[MCP レジストリ](https://github.com/mcp)をホストしています。

> [!CAUTION]
> セキュリティの観点から、MCP サーバーもほかの依存関係と同様に扱ってください。使用前にソースコードと公開元を確認し、セキュリティへの影響を考慮します。信頼できる MCP サーバーのみを使用し、機密情報や操作へのアクセスを許可する場合は慎重に判断してください。

## MCP の構成を確認する

`.vscode/mcp.json` は、VS Code ワークスペースで利用する MCP サーバーを構成します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. すでに `github` サーバーが設定されています。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

この `github` エントリはプロジェクトテンプレートに含まれているため、前の演習で Copilot がバックログの Issue を読み取れました。[リモート GitHub MCP サーバー][remote-github-mcp-server]を使うのでローカルへのインストールは不要です。VS Code は HTTP で接続し、Copilot が初めてツールを使うときに GitHub で認証します。

## Playwright MCP サーバーを追加する

次に 2 つ目のサーバーを追加します。[Playwright MCP サーバー][playwright-mcp-server]は Copilot が操作できるブラウザーを提供します。

1. `.vscode/mcp.json` で、`github` と同じ階層に `playwright` エントリを追加します。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. ファイルを保存します。

リモートの `github` サーバーとは異なり、`playwright` は**ローカル**サーバーです。VS Code は `npx @playwright/mcp@latest` を実行して起動します。`--headless` を指定すると、Codespace には表示用のデスクトップがないため、ブラウザーをウィンドウなしで実行します。

> [!NOTE]
> Tailspin Toys ではエンドツーエンドテストに Playwright を使うため、ブラウザーは通常すでにインストールされています。ブラウザーが見つからないと Copilot が報告した場合は、`npx playwright install chromium` を実行して再度試します。

## サーバーを起動して信頼する

VS Code は必要に応じて MCP サーバーを起動します。Copilot がサーバーのツールを初めて必要としたとき、VS Code がサーバーを起動し、信頼するか確認します。

1. `.vscode/mcp.json` の `playwright` エントリの上にある **Start** を選択し、サーバーを起動して構成が正しいことを確認します。
2. サーバーを信頼するよう VS Code に求められたら、構成を確認し、信頼する選択肢を選びます。

手動での起動は任意です。省略した場合は、次の手順で Copilot がツールを必要としたときに VS Code が起動し、信頼するか確認します。

## フィルター機能をテストする

[Playwright MCP サーバー][playwright-mcp-server]で Copilot が実際のブラウザーを操作できます。ページを開き、移動し、フィルターを適用して結果を読み取り、確認結果を報告できます。会話を離れずに機能が期待どおりに動作するか確認できます。

Playwright MCP サーバーはスクリーンショットではなく、ページの[アクセシビリティツリー][playwright-mcp-server]を使います。エージェントは支援技術と同じように、ボタン、リンク、リスト項目などの構造化されたラベル付き要素を扱います。機能確認を簡単なアクセシビリティ確認にも活用できます。

サーバーを接続し、アプリを起動した状態で、次のプロンプトを Copilot に送信します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP サーバーを通じてブラウザーを起動し、手順を実行して結果を報告します。Issue の受け入れ条件と照らして報告を確認してください。問題がある場合は、プルリクエストを作成する前に質問をしたり、コードを修正するよう依頼したりします。

> [!NOTE]
> テストには `http://localhost:4321` でアプリを実行しておく必要があります。開発サーバーを停止した場合は、プロンプトを送信する前に再起動します。Copilot が Playwright MCP サーバーを初めて使うときは、ブラウザーをダウンロードする場合があります。見つからない場合は `npx playwright install chromium` を実行して再度試します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプルリクエストを作成する

機能を確認できたので、チームがレビューできるようプルリクエスト (PR) を作成します。まず `filtering-vscode` ブランチを公開します。

1. Codespace の **Source Control** パネルを開き、Copilot が変更したファイルを確認します。
2. **+** アイコンを選択して変更をステージします。
3. **Sparkle** ボタンでコミットメッセージを生成します。

   ![Copilot が変更したファイルを表示する Source Control パネル](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してブランチをリポジトリにプッシュします。

## プルリクエストを作成する

github.com や GitHub CLI など、複数の方法で PR を作成できます。ここでは GitHub のツールを利用できる Copilot に依頼します。関連する Issue を探し、PR と関連付けてもらいます。

1. Copilot Chat パネルに移動し、**New Chat** を選択して新しいセッションを開始します。
2. エージェント選択で **Agent** が選ばれていることを確認します。
3. 次のプロンプトで PR の作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 必要に応じて **Continue** を選択し、Copilot に情報収集や操作を許可します。GitHub ツールを初めて使うときは GitHub 認証を求められる場合があります。画面の指示に従います。
5. Copilot が Issue を検索して適切なものを見つけ、PR を作成したことを確認します。
6. Copilot が生成したリンクを選択して PR をレビューします。まだ**マージしないでください**。

## まとめと次のステップ

- Model Context Protocol と、MCP サーバーが Copilot にツールを追加する仕組みを学びました。
- Playwright MCP サーバーをワークスペースに追加しました。
- ブラウザーでフィルター機能を手動テストしました。
- ブランチを公開し、フィルター機能の PR を作成しました。

機能のテストに MCP サーバーを使いましたが、MCP は Copilot を拡張する方法の 1 つにすぎません。次はアクセシビリティレビューなどのタスクを効率化する[カスタムエージェントを作成します][next-lesson]。

## リソース

- [MCP とは何か、なぜ話題なのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
