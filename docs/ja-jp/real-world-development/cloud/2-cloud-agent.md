---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: custom instruction][previous-lesson] |
|:--|

多くの組織は、未解決のセキュリティ問題、更新が必要なレガシー コード、実装の時間が取れずにバックログに残っている機能要求など、技術的負債を抱えています。GitHub Copilot cloud agent は、コードの更新や機能追加などを自律的に行います。完了すると、人間がレビューできる draft PR を作成します。時間のかかる作業を委任できるため、開発者はより大きな課題に集中できます。

この演習では、Copilot cloud agent を使って次のことを行います。

- コード生成用の環境をカスタマイズします。
- 操作を安全に行う方法を確認します。
- issue の範囲を明確にする重要性を学びます。
- issue を Copilot に割り当てます。

## シナリオ

Tailspin Toys には解消したい技術的負債があります。最初のサイトを作成した開発者はドキュメントをほとんど残していません。まず、アプリケーションのエクスポート関数に TSDoc の doc comment を追加します。

また、デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリに属する関連ゲームを表示し、閲覧を続けられるようにします。まず UX の受け入れテストに使える実装があればよく、ほかの優先度の高い issue より後回しになっているタスクです。

このような後回しにされやすい作業は、Copilot cloud agent に適しています。非同期で作業させれば、別の仕事をしながら、後から成果をレビューできます。

## GitHub Copilot cloud agent の概要

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同じようにバックグラウンドで作業します。[GitHub issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)方法などがあります。割り当てると、Copilot は進行状況を追跡する draft PR を作成し、環境を設定してタスクに取りかかります。作業中でも完了後でもセッションを確認できます。提案された解決策をレビューできる状態になると、プルリクエストで通知されます。

## 範囲を明確にした指示の重要性

GitHub Copilot を使っても、考える作業を省略できるわけではありません。一見簡単な作業にも複雑さがあります。[Copilot cloud agent に依頼する作業範囲][cloud-agent-best-practices]を慎重に定めてください。AI pair programmer として段階的に進め、学び、試し、必要に応じて調整します。生成 AI を使っても、ソフトウェア開発の基本は変わりません。

## このリポジトリの custom instruction

これまでの演習で custom instruction を確認しました。まだ `.github/copilot-instructions.md` を見ていない場合は、cloud agent に作業を割り当てる前に、既存の instruction file を読み取り専用で確認してください。

- `.github/copilot-instructions.md`: **Code standards**、特に TypeScript の規約と TSDoc doc comment を確認します。
- `.github/instructions/unit-tests.instructions.md`: `applyTo` frontmatter が `**/*.test.ts` に適用されることを確認します。

次の手順で `Code lacks documentation` issue を割り当てた後、生成された PR に TSDoc、TypeScript 規約、コメント ヘッダーが含まれるか確認します。

## Copilot cloud agent の開発環境を設定する

Copilot にタスクを割り当てるときも、開発者が行う場合と同様に、必要な環境とセットアップが重要です。

cloud agent は [GitHub Actions][github-actions] を使って実行環境を準備します。`.github/workflows/copilot-setup-steps.yml` に [セットアップ workflow][setup-workflow] を作成すると、開発ツールや依存関係を利用できるようになります。このラボでは、単一の Astro app に必要な Node.js、依存関係、end-to-end テスト用のブラウザー、マイグレーションと seed 済みの SQLite database を利用できるよう、事前に設定されています。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます。
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 自分の手順に必要な最小限の権限を設定します。Copilot の操作には専用の token が付与されます。
    permissions:
      # 依存関係のインストールなどでセットアップ手順中に repository を clone する場合は、`contents: read` 権限が必要です。clone しない場合は、手順の完了後に Copilot が自動で実行します。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / app のセットアップ - Node.js (app 全体を Astro + Drizzle/libSQL に移行済み)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # build と test で使えるよう、ローカル SQLite database を migrate して seed します。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub workflow と同じ形式ですが、次の点を確認してください。

- `copilot-setup-steps` という job が一つあります。Copilot が PR の作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` によって、リポジトリの **Actions** タブから手動で実行できます。Copilot が実行するのを待たずに workflow をテストできます。

## ドキュメントを追加する

多くのプロジェクトでは、ドキュメントが古かったり不足したりしています。保守や新しい開発者の参加を難しくする技術的負債ですが、Copilot cloud agent に依頼すればバックグラウンドでドキュメントを作成できます。後の演習で成果をレビューします。

1. 新しいブラウザー タブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue**、次に **Blank issue** を選択します。
4. **Title** に `Code lacks documentation` と入力します。
5. **Description** に次の内容を入力します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

6. **Create** を選択します。
7. 右側の **Assign to Copilot** を選択し、割り当て画面で **Assign** を選択します。

   ![issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

   ![Copilot の割り当て詳細](../../../_images/ex4-assign-copilot-details.png)

8. **Pull Requests** タブを選び、`[WIP]: Code lacks documentation` のようなタイトルの PR を開きます。見つからない場合は少し待ってからブラウザーを更新します。
9. 数分後に Copilot が作成した todo list を確認します。表示まで数分かかる場合があります。Copilot は環境を作成し、プロジェクトを分析して、作業方針を決めています。
10. 実行するタスクを確認し、PR のタイムラインで作業開始の通知を探します。
11. **View session** を選択します。

   ![Copilot のセッションを表示する](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 状態を更新するには、ブラウザーを再読み込みする必要がある場合があります。

12. ライブ セッションを確認します。Copilot がコードを調べ、状態を理解し、方針を検討して、コードを作成する様子が表示されます。

処理には数分かかることがあります。cloud agent の利点は、非同期に作業している間に別の仕事を続けられることです。もう一つのタスクも cloud agent に割り当て、その間にアプリケーションの機能追加に取り組みます。

## ゲーム詳細ページに関連ゲームを追加する

作業を分担できることも cloud agent の利点です。デザイン チーム向けの関連ゲーム機能を依頼し、その間に別の作業を進めます。

1. github.com のリポジトリで **Issues**、**New issue**、**Blank issue** の順に選択します。
2. **Title** に `Show related games on the game details page` と入力します。
3. **Description** に次を入力します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

4. **Create** を選択し、右側の **Assign to Copilot** から **Assign** を選びます。

   ![issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

まもなく issue の最初のコメントに 👀 が表示され、Copilot が作業を開始したことが分かります。

![目の絵文字で Copilot が issue に取り組んでいることを示す画面](../../../_images/ex4-issue-eyes-emoji.png)

cloud agent はソフトウェア エンジニアのように作業します。常に監視する必要はありませんが、完了後に成果をレビューしてください。次は custom agent を作成して使います。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents] に issue を割り当て、非同期で実行できることを確認しました。技術的負債の解消、新機能の追加、framework の移行などに利用できます。

- コード生成用の環境をカスタマイズしました。
- 操作を安全に行う方法を確認しました。
- issue の範囲を明確にする重要性を学びました。
- issue を Copilot に割り当てました。

cloud agent がバックグラウンドで作業している間に、[custom agent を作成して使います][next-lesson]。[cloud agent は MCP server も利用でき][cloud-agent-mcp]、前の演習で確認した custom instruction も使います。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ workflow のベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: custom agent →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
