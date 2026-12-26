---
title: "レッスン 8 - 機能の PR を作成してマージする"
description: "絞り込み機能、instruction、skill、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

絞り込み機能、instruction の更新、skill の更新、quality assurance（QA）プロファイル、テストが、一つのブランチに保存されています。まとめてレビューし、プルリクエストを作成しましょう。最初の星評価の PR は自分でマージしましたが、今回は **Agent Merge** にマージの処理を任せます。

> [!NOTE]
> 通常は機能、instruction、skill、QA agent を複数の PR に分けます。このワークショップでは手順を簡潔にするため、絞り込みと品質向上の作業を同じ会話とブランチで行い、一つの PR にまとめました。

このレッスンでは、次のことを行います。

- Agent Merge と、マージのライフサイクルを自動化する方法を学びます。
- 機能全体の変更と検証結果を確認します。
- 絞り込みの PR を作成します。
- レビュー後に Agent Merge を有効にし、PR がマージされたことを確認します。

## シナリオ

絞り込み機能の作業を通して、Copilot で計画、実装、検証を行いました。Tailspin Toys では、マージの承認を開発者が管理しながら、残りの PR 作業を自動化したいと考えています。

## Agent Merge の概要

**Agent Merge** は、プルリクエストをマージするまでの残りの作業を自動化します。有効にすると、Copilot は失敗した継続的インテグレーション（CI）チェックの修正、レビューコメントへの対応、必要な場合の rebase など、PR を妨げている問題に取り組みます。その後、リポジトリで許可されていれば GitHub の auto-merge を有効にします。

これまでは自分で **プルリクエストをマージ**を選択していました。Agent Merge にその作業を任せる場合も、有効にする前に内容をレビューし、マージしてよい状態か判断してください。

## Agent Merge で PR を管理する

コードがそろったら、レビューして PR を作成し、残りの処理を Agent Merge に任せます。

1. Codespace に戻ります。
2. `/agent` を実行して agent の選択画面を開きます。
3. **Default** を選んで <kbd>Enter</kbd> を押します。
4. `/pr create` を実行して PR を作成します。
5. `/pr agentmerge` を実行して Agent Merge を有効にします。
6. Copilot が PR の CI を確認し、すべて成功した後にマージすることを確認します。
7. `PR #14 was squash-merged successfully.` のような完了メッセージを確認します。

> [!IMPORTANT]
> Agent Merge は、必須レビュー、ブランチ保護、マージ キュー、リポジトリ設定、権限の不足を回避しません。処理が止まった場合は、報告された理由を確認し、許可されていればレビュー済みの PR を手動でマージしてください。

## まとめと次のステップ

コード生成、テスト、検証に続けて、プルリクエストの処理も自動化しました。

- Agent Merge と、マージのライフサイクルを自動化する方法を学びました。
- 機能全体の変更と検証結果を確認しました。
- 絞り込みの PR を作成しました。
- レビュー後に Agent Merge を有効にし、PR がマージされたことを確認しました。

次は、コンテキスト、モデル、共有、クラウドへの任意の委任に便利な [Copilot CLI の slash command][next-lesson]を確認します。

## リソース

- [Copilot CLI でプルリクエストを管理する][manage-prs]
- [Copilot CLI コマンド リファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
