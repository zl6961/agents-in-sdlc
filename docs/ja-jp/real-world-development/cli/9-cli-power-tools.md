---
title: "レッスン 9 - GitHub Copilot CLI の slash command"
description: "コンテキスト管理、モデル選択、セッション共有、クラウドへの任意の委任に使う slash command を確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

GitHub Copilot CLI には多くの slash command があり、高度な機能、内部状態の確認、追加設定に利用できます。これまでに `/diff`、`/mcp`、`/skills`、`/agent`、`/pr` を使いました。ここでは、ほかの便利なコマンドを確認します。

このレッスンでは、次のことを行います。

- `/context` と `/compact` で会話のコンテキスト管理を確認します。
- `/model` で利用できるモデルを調べます。
- `/share` でセッションをエクスポートまたは共有する方法を確認します。
- 並列作業、worktree、cloud agent への委任に使う任意のコマンドを確認します。

## シナリオ

CLI の中核となるワークフローは完了しました。ここからは、コンテキスト管理、モデルの切り替え、セッション共有、[Copilot cloud agent][about-cloud-agent] への任意の委任を見ていきます。

## Copilot CLI のコンテキストを確認する

大きなタスクや複雑なタスクでは、モデルのコンテキスト ウィンドウの上限に近づくことがあります。Copilot CLI は必要に応じて自動的に会話を compact します。slash command を使って、状態を確認したり手動で compact したりできます。

1. Codespace に戻り、まだ起動していなければリポジトリのルートから Copilot CLI を起動します。
2. 次を実行します。

   ```plaintext
   /context
   ```

3. モデル、現在の token 使用量、システム instruction、tool、メッセージ、空き領域の内訳を確認します。
4. 会話を compact します。

   ```plaintext
   /compact
   ```

5. もう一度 `/context` を実行して結果を比較します。会話が短い場合は大きな変化がないこともあります。

> [!NOTE]
> コンテキスト ウィンドウがいっぱいになると、Copilot CLI が自動的に compact します。タイミングを選びたい場合は `/compact` を使います。無関係なタスクに切り替えて会話を新しくしたい場合は `/clear` または `/new` を使います。

## モデルを選択する

モデルごとに強みが異なり、開発者によって好みも異なります。Copilot CLI ではモデルを一覧表示して選択できます。

1. 次を実行します。

   ```plaintext
   /model
   ```

2. 利用できるモデルと使用状況の情報を確認します。
3. 現在のモデルを使うか、別のモデルを選ぶか、<kbd>Esc</kbd> を押して一覧を閉じます。

## セッションを共有する

チームで学びを共有すると、AI ツールの活用方法を改善できます。`/share` はセッションを Markdown または HTML ファイルにエクスポートし、共有リンクを作成したり GitHub gist として公開したりできます。

1. `/help` を実行し、インストール済みのバージョンで `/share` が提供する選択肢を確認します。
2. 共有する場合は、ローカルへの Markdown 出力に使う `/share file` など、目的に合う方法を選びます。
3. 共有や公開の前に、エクスポート内容を確認します。プロンプト、応答、プロジェクトの詳細が含まれることがあります。

リンクや gist の公開は任意です。チームが共有を意図していないリポジトリや会話の内容を公開しないでください。

## 任意: 作業を拡張または委任する

このワークショップの中心的な内容は完了しました。Copilot CLI には、大きなタスクに役立つコマンドもあります。

- `/fleet` は独立したサブタスクを分割し、サブエージェントで並列実行できます。
- `/worktree` は別のタスク向けに独立した Git worktree を作成できます。
- `/delegate` はタスクを Copilot cloud agent に送り、非同期で作業させます。完了時にプルリクエストが作成されることがあります。

これらのコマンドは追加の worktree やリモート作業を発生させる可能性があるため、任意です。試す前に範囲を明確にした新しいタスクを開始し、通常のワークフローで結果をレビューしてください。非同期エージェントの作業を詳しく知りたい場合は、[cloud agent ワークショップ][cloud-workshop]に進みます。

## まとめと次のステップ

slash command を使うと、Copilot CLI の設定、セッション共有、内部状態の確認ができます。

- `/context` と `/compact` でコンテキスト管理を確認しました。
- `/model` で利用可能なモデルを調べました。
- `/share` でセッションをエクスポートまたは共有する方法を確認しました。
- 並列作業、worktree、cloud agent への委任に使う任意のコマンドを確認しました。

ほかにも slash command があります。最後に[学んだ内容を振り返り][next-lesson]、次の学習方法を確認しましょう。

## リソース

- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI のコンテキスト管理][context-management]
- [Copilot cloud agent について][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
