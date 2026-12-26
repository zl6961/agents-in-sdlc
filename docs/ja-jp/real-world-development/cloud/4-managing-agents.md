---
title: "演習 4 - agent の監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

これまでの演習で、ユーザー体験の向上や機能追加を目的に、Copilot cloud agent へ 3 つのタスクを割り当てました。非同期かつ自律的に作業する agent でも、進行状況を監視することが重要です。

GitHub.com の [agents ページ][agents-page]など、cloud agent のタスクを管理するツールがあります。ここでは、open PR のある agent タスクを確認し、操作内容を調べ、進行中のセッションに指示を追加できます。

このレッスンでは、次のことを行います。

- agents ページで cloud agent のタスクを監視します。
- 実行中のセッションに機能追加を依頼します。

## シナリオ

ハイコントラスト モードの作業が始まった後、チームはライト モードも必要だと気付きました。スタイルと切り替え機能を変更中なので、同じ作業に含めるのが自然です。ハイコントラストに加えてライト モードも実装するよう agent を誘導します。

## Copilot cloud agent のタスクを確認する

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メイン ペインと左側に表示されるタスク一覧を確認します。割り当てたコード ドキュメントの更新、ゲーム変更 API の生成、ハイコントラスト モードの追加などが表示されます。
3. 実行中のタスクを選択し、Copilot が行った操作を確認します。リポジトリの checkout、環境の作成、MCP server の設定、タスクを完了する手順などが表示されます。

> [!NOTE]
> 表示される手順は、作業の状態や Copilot が選んだ方法によって異なります。

4. 右側の PR ペインで、PR と変更ファイルを確認します。

## cloud agent に追加指示を送る

1. ハイコントラスト モードのセッションを選択します。タイトルは Copilot が付けた名前や作業状況によって異なります。

   ![mission control のアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業が始まるまで数分待ちます。
3. **Steer active session while Copilot is working** ダイアログに次の prompt を入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![cloud agent のタスク画面で、実行中のセッションへの指示入力欄が強調表示されている](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押して送信します。
5. Copilot が指示を受け取り、作業に加えたことを確認します。

## Copilot の作業を待つ

Copilot は更新されたタスクに取り組みます。送信時に進めていた手順を終えた後、新しい依頼を作業に反映します。

完了まで数分かかることがあります。その間に、これまでに学んだことを振り返ってください。

## まとめと次のステップ

Copilot agents ページは、GitHub Copilot cloud agent のタスクを監視・誘導する中心的な画面です。進行中と完了済みのタスクを追跡し、作業を確認し、実行中のタスクに追加指示を送れます。

- agents ページで cloud agent のタスクを監視しました。
- 実行中のセッションに機能追加を依頼しました。

次は、Copilot が作成したプルリクエストを[反復して改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [custom agent について][custom-agents]

---

| [← 前のレッスン: custom agent][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
