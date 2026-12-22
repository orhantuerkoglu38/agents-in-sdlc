---
title: "レッスン 4 - カスタム指示で Copilot をガイドする"
description: "リポジトリの指示を確認し、ドキュメント標準を追加して、フィルター機能のコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときはコンテキストが重要です。タスクを特定の方法で実行したい場合は、Copilot がその指針を参照できるようにします。[指示ファイル][instruction-files]には、求めるコードだけでなく、コードの構成方法も記述できます。フィルター機能を実装したので、Copilot が参照した指示を確認し、ドキュメント標準を追加して、コードに適用します。

このレッスンでは次のことを行います。

- リポジトリの指示とパスを対象とする指示ファイルがエージェントに適用される方法を確認します。
- コーディング標準が守られるよう指示ファイルを更新します。
- 指示ファイルがコードに与える影響を確認します。

## シナリオ

Tailspin Toys には開発方法に関するガイドラインと要件があります。

- コメントはコードの内容を繰り返すのではなく、意図や分かりにくい判断を説明します。
- `db/` と `src/lib/` のエクスポート関数には、目的、パラメーター、戻り値を説明する TSDoc/JSDoc を記述します。該当する場合は、注入可能な `db` 引数も説明します。
- 再利用可能な Astro コンポーネントには `Props` の契約を記述します。関連コードを変更したときはコメントも最新に保ちます。
- 既存の書式と lint の指針を維持します。

指示ファイルを使って、Copilot がこれらの慣習に沿って作業できるようにします。

## 指示ファイル

カスタム指示でコンテキストや好みを Copilot に伝えると、コーディングスタイルや要件に沿った提案を得られます。リポジトリ全体、または特定のファイル種別向けの指示を作成できます。

指示ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべての**リクエストで Copilot に送られる単一の指示ファイルです。多くのリクエストに共通するプロジェクトレベルの情報を記述します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイル種別、タスク向けの指示を記述します。

> [!NOTE]
> ほかの指示形式とサポート状況は環境によって異なります。特定の形式に依存する前に、[カスタム指示のサポートに関するリファレンス][custom-instructions-support]を確認してください。

### このプロジェクトのカスタム指示ファイルを確認する

スタータープロジェクトには指示ファイルが用意されています。まず、既存のファイルを確認します。

1. Codespace に戻ります。
2. ターミナルではなく Codespaces のエディターで `.github/copilot-instructions.md` を開きます。
3. プロジェクトの概要とコーディング指針を確認します。この指示は、このリポジトリでの Copilot とのすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開き、Astro、Drizzle のデータ層、テストなどの指示ファイルを確認します。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` は、指示を適用するファイルを指定する glob です。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの指示ファイルやプロジェクト内の例へのリンクを確認します。大きな指示を小さく再利用可能なファイルに分け、Copilot に参照先を示せます。

### チームの指針に合わせて指示ファイルを更新する

次は `.github/copilot-instructions.md` を変更し、新しく生成する TypeScript に TSDoc コメントを追加するようにします。

1. `.github/copilot-instructions.md` で **Code formatting guidance** セクションを探します (35 行目付近)。
2. 最後の箇条書きとして、次の内容を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

### 更新した指示を使う

Copilot CLI は会話の開始時にリポジトリの指示を読み込みます。指示を保存したら、フィルター機能の会話を終了して再開します。機能のコンテキストはそのまま維持されます。

1. フィルター機能の会話を開いている場合は `/exit` を実行します。会話は自動保存されます。
2. リポジトリのルートにある `game-filters-cli` ブランチから、保存済みの会話を再開します。

   ```bash
   copilot --resume
   ```

   プロンプトが表示されたらフィルター機能の会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. Copilot に更新した指示を適用するよう依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を実行して変更された TypeScript ファイルを確認します。新しい TSDoc コメントがあり、コードの内容を正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI が指示ファイルからコンテキストを取得する方法を確認し、新しい標準を機能に適用しました。

- リポジトリとパスを対象とする指示ファイルを確認しました。
- チームの指針に合わせて指示を更新しました。
- 更新した指示がコードに与える影響を確認しました。

次は再利用可能な `quality-checks` スキルを[カスタマイズして実行し][next-lesson]、lint とテストを一貫して行います。

## リソース

- [Copilot CLI にカスタム指示を追加する][instruction-files]
- [カスタム指示作成のベストプラクティス][instructions-best-practices]
- [Awesome Copilot — 指示ファイルなどのコレクション][awesome-copilot]

[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
