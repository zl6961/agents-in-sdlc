---
title: "演習 5: GitHub Copilot の作業を反復して改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: agent の管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー体験を向上し、機能を追加する複数のタスクを GitHub Copilot に依頼しました。コードへのドキュメント追加、デザイン チームが改善を検討するための関連ゲーム機能、ハイコントラストとライト モードを含むアクセシビリティ機能です。変更を確認し、必要なら Copilot にフィードバックを送って改善します。

### シナリオ

生成 AI を使っても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスを進めます。チームによるレビューを有効にする前に、ドキュメント、関連ゲーム、アクセシビリティ機能に関する提案を確認します。

## GitHub Copilot cloud agent のセキュリティ

Copilot cloud agent は非同期で、監視されずにタスクを実行します。安全性を保つために、次の制約があります。

- Copilot はリポジトリの読み取り権限を持ち、書き込みできるのは自身が使うブランチだけです。
- Cloud agent は GitHub Actions の一時的な独立環境で実行されます。
- GitHub Actions workflow は、人間が承認してから実行されます。
- [外部リソースへのアクセスは既定で制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。MCP server も対象です。

## 生成されたドキュメントをレビューする

最初に、Copilot cloud agent が作成した、コードへのドキュメント追加 PR を GitHub.com の標準的な PR 画面で確認します。

> [!NOTE]
> PR に Copilot が firewall によってブロックされたという警告が表示される場合があります。外部 MCP server への呼び出しなど、外部リソースへのアクセスは既定で制限されているため、これは**想定どおり**です。必要に応じて [Copilot cloud agent の firewall][agent-firewall]をカスタマイズまたは無効化できます。

1. github.com のリポジトリを開きます。
2. **Pull Requests** タブを選択します。
3. **Add missing documentation** などのタイトルが付いた PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR には **[WIP]** が表示されます。完了するまで待ちます。数分かかる場合があるため、休憩したり、学んだ内容を振り返ったりしてください。

4. 準備ができたら **Files changed** タブを選び、変更をレビューします。

   ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 追加された TSDoc doc comment などを確認します。正確な変更内容は異なることがあります。Exercise 2 で確認した custom instruction に由来する TSDoc、TypeScript 規約、コメント ヘッダーを探します。
6. レビューが終わったら **Conversation** タブに戻って下へスクロールします。
7. workflow の承認待ちを示す表示があるか確認します。
8. 承認待ちの場合は **Approve and run workflows** を選択します。

   ![workflow を承認して実行する](../../../_images/shared-approve-workflows.png)

9. PR のチェック欄に workflow が追加されたことを確認します。単一 Astro app のチェックがすべて成功するまで待ちます。数分かかることがあります。

## GitHub Copilot に変更を依頼する

PR のコメントやコードへのインライン コメントで **@copilot** に呼びかけ、追加の変更を依頼できます。Copilot はコメントを受け取ると、それに対応する新しいセッションを開始します。出力は一定ではないため、定型文ではなく、たとえば次の変更を依頼できます。

- 各コード file の先頭に、役割を説明するコメント ヘッダーを追加します。
- TypeScript と Astro file に TSDoc doc comment を追加します。
- Astro app の構造を説明する README を作成します。

1. **@copilot** をメンバーと同じようにタグ付けし、生成されたドキュメントの変更をコメントで依頼します。
2. **View Session** を選択し、Copilot が新しいセッションで作業する様子を確認します。
3. **Back to pull request** で PR に戻ります。

   ![プルリクエストに戻る](../../../_images/ex7-back-to-pr.png)

4. Copilot が変更を終えると、PR に新しい commit が追加されます。
5. **Files changed** タブで変更をレビューします。納得できるまで反復できます。問題がなければ PR を review-ready にし、`main` にマージします。

![PR をレビュー可能な状態にする](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する issue について、Copilot が作成した PR を確認します。

1. GitHub.com のリポジトリで **Pull Requests** タブを開きます。
2. **Show related games on the game details page** などのタイトルの PR を選び、**Files changed** を確認します。
3. 変更をレビューしたら **Conversation** に戻り、workflow の承認待ちがあれば **Approve and run workflows** を選びます。

   ![workflow を承認して実行する](../../../_images/shared-approve-workflows.png)

4. 単一 Astro app のチェックが成功するまで待ちます。
5. **任意:** Codespace で Copilot が作成したブランチに切り替え、手動で機能を試します。`<branch-name>` を実際のブランチ名（例: **copilot/fix-8**）に置き換えます。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot にコメントで改善を依頼することもできます。例として、関連ゲームの表示件数を変更したり、コメント ヘッダーと TSDoc doc comment を追加したりします（この issue を割り当てたのは instruction の更新前です）。**Conversation** タブでコメントを追加すると、Copilot が新しいセッションを始めます。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ custom agent が作成した機能を確認します。この PR には、Exercise 3 で割り当てたハイコントラスト モードと、Exercise 4 で追加したライト モードが含まれます。

1. GitHub.com のリポジトリで **Pull Requests** タブを開き、**Add high contrast mode to website** などのタイトルの PR を選びます。
2. Copilot が作業中で **[WIP]** が付いている場合は、完了まで待ちます。
3. **Files changed** でコードをレビューし、次を確認します。
   - 表示モードを切り替える UI component
   - ユーザー設定を保持する local storage
   - ハイコントラストとライト モードの CSS または style
   - ARIA label、keyboard navigation などのアクセシビリティ属性
   - モード切り替えを管理する JavaScript/TypeScript
4. **Conversation** に戻り、workflow 承認待ちが表示されたら **Approve and run workflows** を選びます。

   ![workflow を承認して実行する](../../../_images/shared-approve-workflows.png)

5. 単一 Astro app のチェックが成功するまで確認します。
6. **任意:** Codespace で Copilot が作成したブランチに切り替えます。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

アプリを起動し、ハイコントラストとライト モードの切り替えが動作し、ページ再読み込み後も設定が保持されることをブラウザーで確認します。アクセシビリティ上の改善が必要な場合は、ほかの PR と同様にコメントで **@copilot** に依頼します。

## 任意の演習 — 追加の作業を委任する

cloud agent には、バックログの実際の issue を割り当てて別の作業に集中すると効果的です。リポジトリに issue を追加して、Copilot に割り当ててみてください。

- ゲーム詳細ページに支援者の関心フォームを追加します。
- ゲーム一覧にページネーションを実装します。
- データアクセス helper に入力検証とエラー処理を追加します。

## まとめ

Cloud agent ハーネスを完了しました。

- リポジトリ付属の custom instruction file を確認し、cloud agent の出力への影響を理解しました。
- issue を Copilot cloud agent に割り当て、環境の準備、計画、非同期の実行を確認しました。
- アクセシビリティ向け custom agent を作成して使い、ハイコントラストとライト モードを追加しました。
- Copilot agents ページを mission control として使い、実行中のセッションを監視して誘導しました。
- Copilot の PR をレビューして反復し、`@copilot` に変更を依頼して workflow を承認しました。

## レビューと次のステップ

Cloud agent ハーネスは完了です。ほかのハーネスでは、ここで学んだ内容を別の環境で実践できます。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE で Copilot Chat の agent mode と MCP integration を試します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan と Autopilot、agent skill、QA custom agent、Playwright MCP、Agent Merge、任意の `/delegate` を使い、ターミナルから 2 つの変更をレビューしてリリースします。

自分のリポジトリでは、次のような内容も試せます。

- リファクタリングやテスト範囲に関する issue を cloud agent に割り当てます。
- 別の専門分野向けの custom agent を作成します。
- 別の stack 用に `copilot-setup-steps.yml` を設定します。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ workflow のベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent firewall を設定する][agent-firewall]

---

| [← 前のレッスン: agent の管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
