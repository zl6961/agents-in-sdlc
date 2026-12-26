---
title: "演習 3 - Playwright MCP server で機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Agent mode][previous-lesson] · [次のレッスン: custom agent →][next-lesson]

agent mode で絞り込み機能を実装しました。PR を作成する前に、ブラウザーで動作を確認します。アプリを手動で操作する代わりに、**Playwright MCP server** を接続して、Copilot にブラウザーから機能をテストさせます。その後、branch を公開して PR を作成します。

この演習では、次のことを行います。

- Model Context Protocol（MCP）と、MCP server が Copilot に tool を追加する仕組みを学びます。
- Playwright MCP server を workspace に追加します。
- Copilot に browser test を依頼します。
- branch を公開し、絞り込み機能の PR を作成します。

## Model Context Protocol (MCP) とは

agent mode は、editor の外の tool に接続すると機能が広がります。Model Context Protocol（MCP）は、agent が外部 tool やサービスと通信するための標準的な方法です。

![context、LLM、tool（MCP server や VS Code 拡張機能から提供される tool を含む）と agent mode の関係を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) を使うと、AI agent は外部 tool やサービスとリアルタイムに通信し、最新情報（resources）にアクセスしたり、代わりに操作を実行したりできます。

MCP server は agent と外部 tool の間をつなぎ、既存 API や NPM package のようなローカル tool との通信を管理します。各 MCP server は agent が利用できる tool と resource のセットを提供します。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub repository、issue、pull request を管理する API を提供します。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright による browser automation を提供します。ページ移動、フォーム入力、button の選択などを行えます。

さまざまな MCP server が利用できます。GitHub はエコシステムの発見と貢献を促すため、[MCP registry](https://github.com/mcp) を公開しています。

> [!CAUTION]
> MCP server はプロジェクトのほかの依存関係と同じように扱ってください。利用前に source code を注意深く確認し、公開元とセキュリティへの影響を検討します。信頼できる server のみを使い、機密 resource や操作へのアクセスを慎重に許可してください。

## MCP の設定を確認する

`.vscode/mcp.json` で、この VS Code workspace が利用できる MCP server を設定します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. GitHub server がすでに設定されています。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

この `github` entry は project template に含まれています。リモート [GitHub MCP server][remote-github-mcp-server] を使い、VS Code は HTTP で接続します。Copilot が初めて tool を使うときに GitHub 認証が必要です。

## Playwright MCP server を追加する

[Playwright MCP server][playwright-mcp-server] は、Copilot が操作できる browser を提供します。これを使って機能をテストします。

1. `.vscode/mcp.json` の `github` と並べて `playwright` entry を追加します。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. file を保存します。

`github` は remote server ですが、`playwright` は **local** server です。VS Code が `npx @playwright/mcp@latest` を実行して起動します。`--headless` は画面を表示せずに browser を実行する指定で、desktop のない Codespace で必要です。

> [!NOTE]
> Tailspin Toys は end-to-end test でも Playwright を使うため、browser は通常すでにインストールされています。見つからないと Copilot が報告した場合は `npx playwright install chromium` を実行して再試行します。

## server を起動して信頼する

VS Code は必要に応じて MCP server を起動します。初めて tool が必要になったときに server を起動し、信頼するか確認します。

1. `.vscode/mcp.json` の `playwright` entry の上にある **Start** を選択し、設定を確認します。
2. server を信頼する確認が表示されたら、設定を確認してから信頼します。

手動での起動は任意です。次の手順で Copilot が tool を使う際に、VS Code が起動して信頼の確認を表示します。

## 絞り込み機能をテストする

Playwright MCP server を使うと、agent は実際の browser を開き、ページを移動し、filter を適用して結果を読み取り、確認内容を要約できます。画面の screenshot ではなく、ページの [accessibility tree][playwright-mcp-server] を使って、button、link、list item などの構造化された label を確認します。機能確認と簡単なアクセシビリティ確認を同時に行えます。

server を接続し、アプリを実行した状態で、次の prompt を Copilot に送ります。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP server 経由で browser を起動して各手順を試し、結果を報告します。報告を issue の受け入れ条件と比較し、問題があれば質問するか、PR を作成する前に修正を依頼します。

> [!NOTE]
> この test では `http://localhost:4321` でアプリを実行しておく必要があります。dev server を停止していたら再起動します。Playwright MCP server の初回利用時に browser の download が必要なことがあります。browser がないと報告された場合は `npx playwright install chromium` を実行します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## branch を公開してプルリクエストを作成する

機能が動作することを確認したら、チームのレビュー用に `filtering-vscode` branch を公開します。

1. Codespace の **Source Control** panel で Copilot が変更した file を確認します。
2. **+** icon を選択して変更を stage します。
3. **Sparkle** button で commit message を生成します。

   ![変更された file が表示された Source Control panel](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択して branch を repository に push します。

## プルリクエストを作成する

PR は github.com や GitHub CLI から作成できます。ここでは Copilot に関連 issue を探させ、PR と issue を関連付けます。

1. Copilot Chat で **New Chat** を選びます。
2. agent dropdown で **Agent** を選択します。
3. 次の prompt を送ります。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 必要に応じて **Continue** を選び、Copilot が情報を取得して操作を実行できるようにします。GitHub tool の初回利用時は認証が必要な場合があります。
5. Copilot が issue を検索し、正しいものを選んで PR を作成したことを確認します。
6. Copilot が作成した link から PR を開きます。まだマージしないでください。

## まとめと次のステップ

- MCP と MCP server が Copilot に tool を追加する仕組みを学びました。
- Playwright MCP server を workspace に追加しました。
- browser で絞り込み機能をテストしました。
- branch を公開して PR を作成しました。

MCP server を使って機能をテストしましたが、Copilot を拡張する方法はほかにもあります。次はアクセシビリティ review などの作業を効率化する[custom agent を作成します][next-lesson]。

## リソース

- [MCP が注目されている理由][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP server][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
