---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェントモード →][next-lesson]

生成 AI を使うときはコンテキストが重要です。タスクを特定の方法で実行したい場合や、Copilot に知っておいてほしい背景情報がある場合は、その情報を参照できるようにします。[指示ファイル][instruction-files]は、コード生成について Copilot にガイダンスを伝える方法の 1 つです。

この演習では次のことを行います。

- リポジトリのカスタム指示とパスを対象とする指示ファイルが、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準を Copilot に伝える方法を確認します。
- 現在の指示を使って、フィルター機能の最初のデータ層 (発行元ヘルパー) を作成します。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加します。
- 同じプロンプトを再実行し、生成されたコードに新しい標準が適用されることを確認します。
- 指示の更新とフィルター機能の一部を `main` にコミットし、次の演習で Copilot が更新後の指示を使えるようにします。

> [!CAUTION]
> 生成コードは設定した標準から外れることがあります。Copilot は確率的に動作します。この演習では出力を一字一句同じにするのではなく、指示を更新した後の傾向の変化を確認します。

## 指示ファイル

### シナリオ

Tailspin Toys には開発方法に関するガイドラインと要件があります。

- データ層には必ずユニットテストを用意します。
- UI はダークモードにして、現代的な見た目にします。
- TSDoc のドキュメントコメントをコードに追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメントブロックを追加します。

指示ファイルを使って、Copilot がこれらの方針に沿って作業できるようにします。

### カスタム指示

### シナリオ

Tailspin Toys には開発方法に関するガイドラインと要件があります。

- データ層には必ずユニットテストを用意します。
- UI はダークモードにして、現代的な見た目にします。
- TSDoc のドキュメントコメントをコードに追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメントブロックを追加します。

指示ファイルを使って、Copilot がこれらの方針に沿って作業できるようにします。

### カスタム指示

カスタム指示を使うと、コーディングスタイルや要件などのコンテキストを Copilot に伝え、より適切な提案やコード生成を促せます。リポジトリ全体、または特定のファイル種別に適用する指示を作成できます。

指示ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべての**リクエストで Copilot に渡される単一の指示ファイルです。技術スタック、構築しているものの概要、ベストプラクティス、全体的な指針などを記述します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別に適用します。TypeScript や Astro などの言語や、UI コンポーネント、ユニットテストなどのタスク向けの指示を記述できます。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にだけ使われます。コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリレベルの指示ファイルと `applyTo` frontmatter を持つ `*.instructions.md` ファイルを使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの標準の指示ファイルも[サポートしています][custom-instructions-support]。

### 指示ファイルを管理するためのベストプラクティス

指示ファイルの作成について詳しく扱うことは、このワークショップの範囲外です。サンプルプロジェクトでは代表的な方法を示しています。

- `copilot-instructions.md` には、構築しているもの、プロジェクト構成、全体的なコーディング標準など、プロジェクト全体に関わる内容を記述します。
- `*.instructions.md` は、ユニットテスト、Astro コンポーネント、データ層などのファイル種別や、特定のタスクに関する指示に使います。
- 自然な言葉で明確に書き、コードの良い例と悪い例を示します。

指示ファイルの使い方に唯一の正解はありません。試行を重ねて、プロジェクトに合う方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、充実した指示ファイルを用意することをお勧めします。このプロジェクトには [UI 更新][ui-instructions]や [Astro][astro-instructions] などの指示ファイルがあります。
>
> Copilot に指示ファイルを作成してもらうこともできます。VS Code の **Configure Chat → Generate Agent Instructions** や Copilot CLI の `/init` など、操作方法は利用環境によって異なります。
>
> テンプレートを探す場合は、指示ファイル、カスタムエージェントなどを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリには、中心となる `copilot-instructions.md` と、タスク別の `*.instructions.md` が用意されています。エディターまたは GitHub Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下には **GitHub Actions Workflows** の指針もあります。これらは Copilot とのやり取り全般に適用されます。
3. `.github/instructions` フォルダーを開き、Astro、Drizzle のデータ層、テストなどの指示ファイルを確認します。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` は、リポジトリを基準にして指示を適用するファイルを指定する glob です。たとえば `**/*.test.ts` に一致する TypeScript テストファイルが対象になります。
5. このプロジェクトのユニットテスト作成に関する指示を確認します。
6. `.github/instructions/drizzle.instructions.md` の末尾を開き、`unit-tests.instructions.md` などの指示ファイルやプロジェクト内のファイルへのリンクを確認します。大きな指示を再利用できる小さなファイルに分け、例を Copilot に示せます。パスは指示ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** にはプロジェクトの標準が記載されていますが、コード内のドキュメント化はまだ求めていません。次の手順で TSDoc コメントとファイルコメントの規則を追加します。

## 変更用のブランチを作成する

変更用のブランチを作成します。

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押してターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択します。モードとモデルの指定は演習によって異なります。必要な場合は各手順で説明します。

カスタム指示の影響を確認するため、最初に現在の指示を使ってプロンプトを送信します。後で指示を更新し、同じプロンプトをもう一度送信します。

1. 前の演習で開いたエディタータブを閉じ、Copilot に必要なコンテキストだけを与えます。
2. `src/lib/publishers.ts` を開き、ヘルパーの配置先を Copilot に示します。
3. Chat ビューのエージェント選択から **Agent** を選び、ファイル変更ができるようにします。

   ![Chat ビューのエージェント選択](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot がプロジェクトを調査し、ヘルパーファイルやテストなどに変更を加えます。
6. 提案されたヘルパーが `db` クライアントを最初の引数として受け取り、型付きの発行元配列を返す関数であることを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` の慣習によるものです。
7. 提案されたコードに TSDoc コメントとファイルコメントが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくてもコメントを追加する場合があります。それでも、指示の更新後に一貫性が改善するかを確認することが目的です。

## リポジトリ全体に適用する標準を追加する

`.github/copilot-instructions.md` にプロジェクトレベルの標準を追加して、Copilot の提案を改善します。

1. `.github/copilot-instructions.md` を開きます。
2. 27 行目付近の **Code formatting requirements** セクションを探します。既存の標準はありますが、コード内のドキュメント化の規則はありません。
3. 既存の標準の直下に、ファイルコメントと TSDoc コメントを追加する次の Markdown を挿入します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 指示ファイルはリポジトリ全体向け (`.github/copilot-instructions.md`) にも、言語やタスク向け (`*.instructions.md`) にも作成できます。今回追加するようなプロジェクト全体の標準には、リポジトリレベルのファイルが適しています。

## プロンプトを再実行して違いを確認する

1. Copilot Chat に戻り、**New Chat** を選択して会話を新しくします。
2. `src/lib/publishers.ts` を開き、Copilot の対象ファイルを指定します。
3. 先ほどと**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメントブロックが追加されたことを確認します。

   ```typescript
   /**
    * Tailspin Toys クラウドファンディングプラットフォーム用の発行元データアクセスヘルパーです。
    * データベースから発行元情報を取得する関数を提供します。
    */
   ```

5. 関数に次のような TSDoc コメントが追加されたことを確認します。

   ```typescript
   /**
    * すべての発行元の ID と名前の一覧を返します。
    *
    * @param db - Drizzle データベースクライアントです。
    * @returns 発行元オブジェクトの配列に解決される Promise です。
    */
   ```

新しい標準を Copilot に伝え、次の演習で使うコードに適用しました。

## 指示とブランチをコミットしてプッシュする

指示ファイルもほかのファイルと同様に、ソース管理で管理します。

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押してターミナルを開きます。
2. 次のコマンドで指示とヘルパーの変更を確認します。

   ```bash
   git status
   ```

3. 指示ファイルと、ヘルパーの基盤として Copilot が変更したファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # If git status shows additional supporting updates (for example tests), add those files too.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしたら、バックログのドキュメント標準に関する Issue と関連付けたプルリクエストを作成します。GitHub ツールが接続されているため、Copilot に Issue を探して PR を作成し、マージするよう依頼できます。

> [!NOTE]
> Copilot に GitHub 上の操作を依頼するのは、この演習が初めてです。プロジェクトのテンプレートでは GitHub のツールが設定済みです。Copilot が初めてツールを使うとき、VS Code で GitHub へのサインインを求められることがあります。画面の指示に従ってください。後の演習では、この接続で使われる Model Context Protocol について確認します。

1. Codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェント選択で **Agent** を選びます。
3. 指示ファイルの更新と発行元ヘルパーの基盤の両方を説明し、現在のブランチから PR を作成するよう依頼します。

   ```text
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が Issue を探して PR を作成します。
5. Copilot に GitHub 操作の許可を求められたら、コマンドを確認して適切な場合に **Allow** を選択します。
6. PR 作成後、PR を `main` にマージしてローカルブランチを戻すよう、次のプロンプトを送信します。

   ```text
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. GitHub 操作やシェルコマンドの実行を許可するよう求められたら、コマンドを確認して適切な場合に **Allow** を選択します。

これで GitHub Copilot の支援を使ってプルリクエストを作成し、マージできました。

## まとめと次のステップ

指示ファイルが Copilot にコンテキストを与える方法を確認し、VS Code の Copilot Chat を使って次の作業を行いました。

- 既存の指示でコード生成プロンプトを送信しました。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。
- 同じプロンプトを再実行し、新しい標準が提案コードに反映されることを確認しました。
- 指示の更新とヘルパーの基盤を `main` にマージし、次の演習で使えるようにしました。

次は[エージェントモード][next-lesson]で指示を活用し、コードベース全体にわたる機能を追加します。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [カスタム指示作成のベストプラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善する 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム指示][personal-instructions]
- [Awesome Copilot — 指示ファイルなどのコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
