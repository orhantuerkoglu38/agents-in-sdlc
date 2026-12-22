---
title: "レッスン 10 - 振り返りと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用可能なカスタマイズ、関連リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使い、Tailspin Toys の一連のワークフローに取り組みました。

- Codespace を準備し、Copilot CLI をインストールしてプロジェクトを確認し、用意されたフィルター機能の Issue を見つけました。
- 星評価を追加し、転送したブラウザーで結果を確認して、最初のプルリクエスト (PR) を手動でマージしました。
- フィルター機能の Issue から始め、Plan モードで方針を決め、Autopilot モードで構築し、Interactive モードでレビューしました。
- カスタム指示でエージェントをガイドし、既存の `quality-checks` スキルをカスタマイズして、ユニットテスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルター機能を確認しました。
- 品質保証 (QA) カスタムエージェントを作成して選択し、要件、テスト範囲、スキルの結果、ブラウザーで確認した証拠を評価しました。
- フィルター機能全体をレビューし、その PR で Agent Merge を承認しました。
- コンテキスト、モデル、共有、任意のクラウド委任に使うスラッシュコマンドを確認しました。

## 提供した変更

ワークショップでは、更新した `main` から各自のブランチを作成し、2 つの PR を作ります。

1. **星評価:** 既存の `starRating` と評価がない状態をゲームカードに表示します。
2. **フィルターと品質ワークフロー:** フィルター機能を実装し、指示を更新して機能に適用します。`quality-checks` のレポートをカスタマイズし、QA プロファイルと関連テストを追加します。

フィルター機能の計画から PR の作成までは同じ会話とブランチを使いました。ワークショップを簡潔にするため、関連する作業を 1 つの PR にまとめています。

## 検証の方法

自動テスト、ブラウザーでの手動確認、MCP を使った Copilot のブラウザー操作でコードを検証しました。`quality-checks` スキルは、新しい形式でユニットテスト、lint、型チェックを実行して報告しました。QA は PR 作成前に、それらの結果と要件およびテスト範囲のレビューをまとめました。

テストを追加するのは、実際にテストの不足がある場合です。QA の実行時にテストを追加しなくても、適切な場合があります。マージを承認する前にコードと検証結果を確認します。変更後は関連する検証を再実行してください。

## ベストプラクティス

Copilot に与えるコンテキストとツールが、作業の方向を決めます。このワークショップでは、指示を更新し、スキルをカスタマイズし、QA プロファイルを作成し、MCP サーバーを構成しました。これらのカスタマイズを会話間で再利用し、チームの必要に合わせて調整できます。指示は標準を設定し、スキルは繰り返し実行するタスクを説明し、カスタムエージェントは専門的な役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、変更とツールの結果を確認してください。

タスクに合わせて**モードとモデル**を選びます。構築前に方針を考えるには **Plan**、範囲を絞った変更を対話しながら進めるには **Interactive**、十分に範囲が定まったタスクには **Autopilot** を使います。定型的な編集には高速なモデル、複雑な作業にはより高性能なモデルを選びます。

コンテキストは、インフラストラクチャと同様に重要です。何を、なぜ、どのように構築するかを明確に説明すると、結果が大きく変わります。

## さらに試す

中心的なワークフローは完了しました。Copilot CLI の次の機能も試してみてください。

- `/review` でコードレビューエージェントに変更を分析させます。
- `/rubber-duck` で問題について対話し、別の視点を得ます。
- `/fleet` で独立したサブタスクを並列に調整します。
- `/worktree` で別のタスクを分離します。
- `/delegate` で Copilot cloud agent にタスクを送ります。

## 次のステップ

ツールを上達させるには、実際に使い続けることが大切です。本番コード、趣味のコード、長年作ろうと思っていた小さなアプリなどで試してください。学んだことをチームと共有し、ほかの人からも学びましょう。ドキュメントも引き続き確認してください。

ターミナルから Tailspin Toys を拡張する場合は、オプションの [Foundry Backer Concierge シリーズ][foundry]に進みます。ほかの環境と比較するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI のカスタマイズ][customize-cli]
- [Copilot CLI でプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
