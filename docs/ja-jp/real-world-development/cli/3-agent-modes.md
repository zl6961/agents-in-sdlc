---
title: "レッスン 3 - エージェント モード: Plan と Autopilot"
description: "Plan モードで方針を決め、Autopilot で issue に基づく絞り込み機能を実装し、Interactive モードで結果をレビューします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

最初に小さな機能をプロジェクトに追加しました。より大きな変更には、さらに確かなプロセスが必要です。GitHub Copilot CLI は、組織で使われている既存の開発フローに沿って、適切な方法で必要なものを構築できるように設計されています。このレッスンから、issue を起点に機能を実装し、コードの妥当性と動作を確認して、最終的にプロジェクトへマージする、エージェント主導の開発プロセスを学びます。

> [!NOTE]
> 機能の作業を続ける間は、同じ会話とブランチを使います。通常はファイルの種類ごとにブランチや PR を分けますが、ここでは中心的な概念に集中できるよう、手順を簡略化します。

このレッスンでは、次のことを行います。

- GitHub issue から新しい Copilot 会話を開始します。
- Plan モードで要件を定義します。
- Autopilot モードで新機能を実装します。
- コードをレビューします。
- 転送ブラウザーで機能を手動検証します。

この後、リポジトリの instruction を更新し、既存の `quality-checks` skill をカスタマイズし、MCP による検証と QA agent を追加して、機能の PR を作成します。

## シナリオ

Tailspin Toys のカタログが増え、利用者はカテゴリや発行元でゲームを絞り込む必要があります。バックログの issue には機能が説明されていますが、カテゴリを組み合わせる方法など、実装前に合意しておきたい詳細があります。Plan モードで方針を決め、範囲を限定した実装を Autopilot に任せます。

## 背景

AI コーディング エージェントを開発フローに導入しても、基本は変わりません。多くの開発者は、次のような手順で作業します。

1. 実装内容を説明する issue から始めます。
2. 構築するものを計画します。
3. コードを作成してレビューします。
4. テストを実行して検証します。
5. 新機能を手動で検証します。
6. プルリクエスト（PR）を作成します。
7. コードレビューと継続的インテグレーションが成功したら、変更をマージします。

> [!NOTE]
> チームや組織によって詳細は異なりますが、多くの場合は上記の流れを応用したものです。

この標準的な方法に沿うことで、AI が生成したコードが要件を満たし、手作業で書いたコードと同じ検証を受けるようにできます。

## 会話モード

**会話モード**は、エージェントに与える自律性の程度を制御します。<kbd>Shift</kbd>+<kbd>Tab</kbd> を押すとモードを切り替えられます。

- **Interactive**: エージェントが変更を提案し、次に進む前にユーザーの入力を待ちます。
- **Plan**: エージェントが計画を作成します。プロジェクト ファイルの編集はできません。
- **Autopilot**: エージェントがコードを書き、テストを実行し、タスクが完了するまで自律的に反復します。

まず Plan モードで計画を確認し、その後 Autopilot で実装します。

## issue から開始する

絞り込み作業を始める前に、Codespace に戻り、リポジトリとターミナルを準備します。

1. Codespace に戻ります。停止中の場合は再起動します。
2. 星評価の PR がマージ済みであることを確認します。
3. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>\`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）を押します。
4. `main` を更新し、絞り込み作業用のブランチを作成します。

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Copilot CLI を起動します。

   ```bash
   copilot --yolo
   ```

6. <kbd>Tab</kbd> を 2 回押して **Issues** タブを開きます。
7. <kbd>A</kbd> を押してすべての issue を表示します。
8. 矢印キーで **Allow users to filter games by category and publisher** というタイトルの issue を選択します。
9. <kbd>C</kbd> を押して issue をプロンプトに追加し、**Session** タブに戻ります。

プロンプトが `#7`（または同様の番号）で始まっていることを確認します。`#` を使うと、GitHub の issue やプルリクエストをコンテキストに追加できます。

## 絞り込み機能を計画する

計画を立てると、機能実装やタスク実行の方針を Copilot に任せる前に確認できます。複雑な作業では、少し時間をかけて計画するのがお勧めです。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Plan モードに切り替えます。プロンプトの下に **Plan** と表示されることを確認します。
2. 先ほど追加した issue の参照に続けて、次のプロンプトを入力します。

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot はプロジェクトを調査して実装方針を検討します。

3. 絞り込みの動作について質問された場合は、希望する仕様に基づいて回答します。正解は一つではありません。
4. 計画ができたら、<kbd>Control</kbd>+<kbd>E</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）を押して展開します。
5. 計画を確認します。
6. 決定した内容と異なる部分があれば、修正を依頼します。

## Autopilot を承認する

計画を作成して確認したら、実装に進みます。Autopilot を使うと、Copilot は完了したと判断するまでタスクを反復できます。

1. **Accept plan and build on autopilot (recommended)**、またはインストール済みバージョンで同様のラベルが付いた選択肢を選びます。
2. プロンプトの下に **Autopilot** と表示されることを確認します。
3. Copilot が計画に沿って反復し、コードを生成してテストを実行する様子を確認します。

> [!NOTE]
> 承認すると、すぐに実装が始まる場合があります。先に計画をレビューしてください。依存関係の不足やポートの競合が報告された場合は、チェックが完了したと見なす前にセットアップの問題を解決します。

## 実装をレビューして検証する

生成されたコードは、ほかのコードと同じように、マージ前にレビューします。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Interactive モードにします。モード表示が **Plan** または **Autopilot** ではないことを確認します。
2. `/diff` を実行して、絞り込みの実装とテストを確認します。
3. issue と計画時に決めた内容に照らして、結果を確認します。
4. レビューが終わったら <kbd>Esc</kbd> を押して差分表示を閉じます。
5. プロジェクトのチェック結果を確認し、失敗があれば Copilot に修正を依頼します。

## 新しい機能を試す

コードがよさそうでも、動作することを確認しましょう。前と同じようにアプリを起動し、Codespaces の転送ポートから開きます。

1. Copilot にアプリの起動を依頼します。

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces でポート `4321` が使用可能と表示されたら、**ブラウザーで開く**を選択します。
3. 計画で合意したカテゴリ、発行元、およびその組み合わせで絞り込みます。
4. リセットと該当結果がない場合の動作が、issue と合意した内容に沿っていることを確認します。
5. Codespace に戻り、Copilot が起動した開発サーバーを停止するよう依頼します。

## まとめと次のステップ

異なる会話モードを使って、機能を構築してレビューしました。

- GitHub issue から Copilot 会話を開始しました。
- Plan モードで要件を定義しました。
- Autopilot モードで新機能を実装しました。
- コードをレビューしました。
- 転送ブラウザーで機能を手動検証しました。

次は、[custom instruction を使ってコード生成を導く][next-lesson]方法を確認します。

## リソース

- [GitHub Copilot CLI の Autopilot][autopilot]
- [Copilot CLI コマンド リファレンス][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
