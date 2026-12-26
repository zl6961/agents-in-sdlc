---
title: "演習 2 - Copilot Agent Mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

小さなアプリ更新でも、複数 file の変更や test 実行が必要になる場合があります。関連 file を探し、変更し、test を実行し、問題をデバッグし、漏れていた file を見つけて修正する作業が続きます。Copilot Agent Mode は、IDE 内でより自律的に作業します。既存のプロジェクト構造を調べ、必要な file を更新し、test を実行して、見つかった問題を修正します。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる体験向けです。agent mode は IDE 内で実行され、すばやく対話しながら進めます。cloud agent はチームの一員のように非同期で動作し、issue とプルリクエストを介してやり取りします。

この演習では、次の方法を学びます。

- Copilot Agent Mode で project を調べ、関連 file を見つけ、複数の変更を調整します。
- UI とデータ レイヤーにまたがる機能を実装します。
- codebase にマージする前に、変更と test をレビューします。

## シナリオ

ゲーム一覧が増えてきたため、カテゴリと発行元で絞り込めるようにします。前の演習では publishers helper を追加しました。Copilot Agent Mode でデータ レイヤー、UI、test の残りを完成させます。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、現在の機能を確認します。Tailspin Toys は、ボードゲームを一覧表示して詳細を見せる、開発者向けテーマのクラウドファンディング サイトです。単一の Astro app で、build 時に静的 HTML を生成します。page は frontmatter で Drizzle ORM を使ってローカル SQLite database に直接問い合わせます。別の backend API や client-side UI framework はありません。再利用可能なデータアクセス helper は `src/lib/` に置き、interactivity は標準 DOM API を使う小さな Astro `<script>` で実装します。

### Web サイトを起動する

`npm run dev` で Astro dev server を起動します。

1. 前の演習後に `main` に戻っている Codespace を開きます。
2. <kbd>Control</kbd>+<kbd>`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）で terminal を開きます。
3. 絞り込み作業の branch を作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Web サイトを起動します。

   ```bash
   npm run dev
   ```

   server が起動すると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くダイアログが表示されたら、**x** を選んで閉じます。

5. terminal で Astro server の URL `http://localhost:4321` を <kbd>Command</kbd>（Mac）または <kbd>Ctrl</kbd>（Windows/Linux）を押しながら選択します。

> [!NOTE]
> Codespace terminal で localhost のリンクを選ぶと、`https://<your-codespace-name>-4321.app.github.dev/` に転送されます。これは Codespace 上の Web server につながる private tunnel です。

### Web サイトを確認する

- **ホームページ**には、ゲームのタイトル、画像、説明が表示されます。
- ゲームを選ぶと、タイトル、説明、発行元、カテゴリなどがある **ゲーム詳細ページ**が開きます。

## Copilot でバックログを確認する

template から作成した project には GitHub issue のバックログがあります。Copilot に項目を表示させます。

1. Copilot Chat の agent dropdown で **Agent** を選びます。Agent は project 全体の変更を計画・実装し、terminal command や tool を実行できます。

   ![Chat view の agent picker を示す画面](../../../_images/shared-chat-mode-selector.png)

2. 使用可能な model から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> この workshop が特定の model を推奨するという意味ではありません。作成時に Claude Sonnet 4.5 を使ったため、指示に含めています。LLM は確率的に動作するため、提案が異なる場合がありますが、これは想定どおりです。

> [!NOTE]
> Copilot が別の MCP command を使う場合もありますが、同じタスクを完了できるはずです。

3. 次の prompt でバックログの表示を依頼します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. issue 一覧を取得する command を実行するため **Continue** を選びます。
5. issue の一覧と優先順位を確認します。

## instruction file を確認する

コードを生成する前に、作業に必要なコンテキストを提供する `.github/instructions/ui.instructions.md` を確認します。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. architecture の概要、component の設計、testability と accessibility の原則、Astro・Tailwind CSS・Drizzle など各 file type 向け instruction へのリンクを確認します。

> [!TIP]
> instruction file からほかの instruction や project file を参照できます。相対 path を使うことで、再利用しやすい小さな instruction に分割し、Copilot に例を示せます。

## 絞り込み機能を実装する

絞り込みには、データ レイヤー (`src/lib/`) のロジック、test、一覧ページの UI 変更が必要です。変更を実装して test が通るよう、Copilot Agent Mode に依頼します。

1. 現在の会話を続けるか、**New Chat** で新しい会話を始めます。
2. **Add Context**、**Instructions**、**ui** を選択します。

   ![UI instruction file を選択する画面の例](../../../_images/ex3-select-instructions-file.png)

3. Chat view の agent dropdown で **Agent** が選択されていることを確認します。

   ![Chat view の agent picker を示す画面](../../../_images/shared-chat-mode-selector.png)

4. **Claude Sonnet 4.5** が選択されていることを確認します。
5. バックログ issue に基づき、次の依頼を送ります。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot が project を調べ、data helper、UI、test を見つけて更新する様子を確認します。

   ![Copilot が project file を調査する画面](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> file の調査や変更、test の実行には数分かかる場合があります。作業中に editor に **Keep** と **Undo** が表示されても、処理中に選ぶ必要はありません。完了時にすべての変更を採用または取り消せます。

7. Copilot に求められたら **Continue** を選択して test を実行します。

   ![Copilot Chat で test 実行の確認を求める画面](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に test が失敗することがあります。Copilot は code generation と test を反復し、error がない状態を目指します。

   ![Copilot Agent Mode の完了した Chat session](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成された code に問題がないか確認します。

> [!CAUTION]
> Copilot などの AI tool が生成した code は必ずレビューしてください。

10. Web サイトを開いたブラウザーに戻り、新しい機能を試します。
11. code をレビューし、正しく動作すると確認できたら Copilot Chat で **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot Agent Mode で Tailspin Toys に機能を追加しました。

- UI とデータ レイヤーにまたがる機能を実装しました。
- project を調べ、関連 file を見つけて変更を調整しました。
- code と test をレビューしました。

次は [Playwright MCP server で機能をテストし][next-lesson]、PR を作成します。

### 追加の演習 — ページネーションを実装する

ゲームが増えた場合に備えてページネーションを追加します。既存 instruction に従い、page size を選択可能にするか固定するか決め、必要なコンテキストを prompt に含めてください。希望する実装になるまで Copilot と反復します。

## リソース

- [Copilot の ask、edit、agent mode の違いと使い分け][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
