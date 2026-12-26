---
title: "レッスン 6 - Playwright MCP で機能を検証する"
description: "Copilot CLI で Playwright MCP を確認または設定し、ブラウザーで絞り込み機能を試します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

コードを書くこと以外にも、データや外部サービスを扱い、Copilot に追加の自動化機能を提供する必要があります。MCP server を使うと、Copilot CLI に組み込まれていないツールやサービスも利用できます。

このレッスンでは、次のことを行います。

- Model Context Protocol（MCP）と Copilot CLI での利用方法を確認します。
- Playwright MCP server がまだなければ追加します。
- エージェントにブラウザーを操作させ、絞り込み機能を確認します。

## シナリオ

単体テストや end-to-end テストは重要ですが、UI の変更を検証するには実際に操作する必要があります。Copilot が利用者と同じように Web サイトを使えるようにし、変更が期待どおり動くかを確認します。

## Model Context Protocol (MCP) とは

[Model Context Protocol (MCP)][mcp-blog-post] は、AI エージェントが外部ツールやサービスと通信する仕組みです。MCP を使うと、最新情報にアクセスしたり、代わりに操作を実行したりできます。

MCP server はエージェントと外部ツールの間をつなぐ役割を持ちます。各 server は、エージェントが利用できるツールとリソースのセットを提供します。

- **[GitHub MCP Server][github-mcp]**: GitHub リポジトリ、issue、プルリクエストを管理する API を利用できます。
- **[Playwright MCP Server][playwright-mcp-server]**: Playwright によるブラウザー自動化機能を利用できます。

ほかにも多くの MCP server があります。GitHub はエコシステムでの発見と貢献を促すため、[MCP registry][mcp-registry] を公開しています。

> [!CAUTION]
> MCP server は、プロジェクト内のほかの依存関係と同じように扱ってください。利用前にソースコードを確認し、公開元を検証して、セキュリティへの影響を検討します。

## Playwright MCP server を追加する

Playwright MCP server がまだ利用できない場合は、Copilot が利用者と同じように Web サイトを操作できるよう追加します。

> [!NOTE]
> Copilot CLI に Playwright MCP がすでに設定されている場合は、セットアップをスキップして次へ進みます。

1. Codespace に戻ります。
2. Copilot CLI で次のコマンドを実行し、MCP server の追加画面を開きます。

   ```plaintext
   /mcp add
   ```

3. 名前に `playwright` を入力して <kbd>Tab</kbd> を押します。
4. <kbd>Enter</kbd> を押して server type を **STDIO** にし、<kbd>Tab</kbd> を押します。
5. **Command** に次を入力します。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>S</kbd>（Windows/Linux）を押して新しい MCP server を保存します。
7. <kbd>Esc</kbd> を押して MCP 画面を閉じます。

## Playwright を使って機能を確認する

Copilot に Playwright MCP server を使って機能を検証するよう依頼します。

1. 次のプロンプトを送信します。

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> Copilot は通常、MCP server を自動で判断しますが、利用する server を明示すると、より安定して適切なツールを選べます。

2. Copilot がブラウザー上で機能を確認する手順を見ます。
3. 結果を読み、期待どおりに動作していることを確認します。

Copilot はアプリを起動し、Playwright で操作して、サーバーを停止した後に結果を報告します。

## まとめと次のステップ

Copilot CLI から Playwright MCP server を使って、実際のブラウザーで機能を確認しました。

- MCP と Copilot CLI での使い方を確認しました。
- Playwright MCP server がなければ追加しました。
- エージェントにブラウザーを操作させ、絞り込み機能を調べました。

次は、skill とブラウザー ツールを組み合わせる [QA custom agent を作成します][next-lesson]。

## リソース

- [MCP が注目されている理由][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [Copilot CLI に MCP server を追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
