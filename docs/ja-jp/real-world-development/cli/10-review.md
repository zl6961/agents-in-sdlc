---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用可能なカスタマイズ、参考資料を振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Tailspin Toys の一連の作業で GitHub Copilot CLI を使いました。

- Codespace を準備し、Copilot CLI をインストールしてプロジェクトを調べ、絞り込み issue を見つけました。
- 星評価を追加し、転送ブラウザーで確認して、最初のプルリクエスト（PR）を手動でマージしました。
- 絞り込み issue から始め、Plan モードで方針を決め、Autopilot モードで実装し、Interactive モードでレビューしました。
- custom instruction でエージェントを導き、既存の `quality-checks` skill をカスタマイズして、unit test、lint、型チェックを実行しました。
- Playwright Model Context Protocol（MCP）server を追加し、実際のブラウザーで絞り込みを確認しました。
- quality assurance（QA）custom agent を作成して選択し、要件、テスト範囲、skill の結果、ブラウザーでの検証結果を確認しました。
- 絞り込みの変更全体をレビューし、PR に Agent Merge を許可しました。
- コンテキスト、モデル、共有、cloud agent への任意の委任に使う slash command を確認しました。

## リリースした内容

ワークショップでは、更新済みの `main` から作成した別々のブランチで、2 つの PR を作成しました。

1. **星評価:** 既存の `starRating` と、未評価であることを示す表示をゲームカードに追加します。
2. **絞り込みと品質ワークフロー:** 絞り込み機能を実装し、instruction を更新して機能に適用し、`quality-checks` のレポートをカスタマイズし、QA プロファイルと関連テストを追加します。

ワークショップを簡潔にするため、絞り込みの計画から PR 作成までは同じ会話とブランチを使い、一つの PR にまとめました。

## 複数の方法で検証する

自動テスト、自分で行うブラウザー確認、MCP を介した Copilot のブラウザー操作でコードを確認しました。`quality-checks` skill は、unit test、lint、型チェックを新しいレポート形式で実行しました。QA agent は、要件とテスト範囲のレビューに結果を加え、PR 作成前に確認しました。

追加のテストは、実際に不足している範囲を補う必要があります。QA の実行で新しいテストが不要と判断される場合もあります。変更を承認する前にコードと検証根拠を確認し、修正後は影響する確認をやり直します。

## ベスト プラクティス

Copilot に渡すコンテキストや tool が、作業の結果を左右します。このワークショップでは instruction を更新し、skill をカスタマイズし、QA プロファイルを作成し、MCP server を設定しました。これらのカスタマイズは会話をまたいで再利用し、チームのニーズに合わせて調整できます。instruction は標準を、skill は繰り返し実行するタスクを、custom agent は専門的な役割を定義し、MCP server は外部 tool に接続します。エージェントの要約だけではなく、変更と tool の実際の結果を確認してください。

タスクに合わせて **モードとモデル**を選びます。実装前の検討には **Plan**、範囲を絞った変更を対話しながら進めるには **Interactive**、十分に範囲が決まったタスクには **Autopilot** を使います。日常的な編集には高速なモデル、複雑な作業には高性能なモデルを選びます。

インフラストラクチャと同様に、コンテキストも重要です。何を、なぜ、どのように作るのかを明確に説明すると、出力が大きく変わります。

## さらに試す

中核となるワークフローを学びました。Copilot CLI の機能として、次のコマンドも確認できます。

- `/review` で code review agent に変更の分析を依頼します。
- `/rubber-duck` で問題を話し合い、別の視点を得ます。
- `/fleet` で独立したサブタスクを並列に調整します。
- `/worktree` で別のタスクを分離します。
- `/delegate` で Copilot cloud agent にタスクを送ります。

## 次のステップ

ツールを上達させるには、使い続けることが大切です。本番コード、趣味のコード、作りたいと思っていた小さなアプリなどで試してください。学びをチームと共有し、ドキュメントも確認しましょう。

ターミナルから Tailspin Toys を拡張する場合は、オプションの [Foundry Backer Concierge シリーズ][foundry]に進みます。ほかの環境と比較するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、[Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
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
