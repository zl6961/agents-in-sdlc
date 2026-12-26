---
title: "レッスン 7 - QA agent を作成して使う"
description: "issue の要件、quality-checks skill、Playwright MCP を組み合わせた QA custom agent を作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` skill で自動チェックを実行し、Playwright MCP でブラウザー上の絞り込み機能を確認しました。次は、これらを明確な QA プロセスを持つ custom agent にまとめます。

このレッスンでは、次のことを行います。

- custom agent が instruction、skill、MCP tool と連携する方法を確認します。
- 再利用可能な quality assurance プロファイルを作成して確認します。
- QA agent を選び、絞り込み issue に対する調査結果を確認します。

## シナリオ

Tailspin Toys では、プルリクエスト（PR）を作る前に、要件、コード品質、自動チェック、テスト範囲、ブラウザーでの動作を一貫して確認したいと考えています。custom agent を使うと、QA の手順を調整して、再利用可能なレポートを作成できます。

## custom agent とは

custom agent は、Markdown プロファイルで定義する Copilot の専門的な役割です。プロファイルには目的、instruction、利用できる tool を記述します。このワークショップでは `.github/agents/qa.agent.md` に QA 役割を定義し、Copilot CLI で選択します。

これまでに使ったカスタマイズは、それぞれ役割が異なります。リポジトリ instruction はチームの標準を説明し、`quality-checks` skill は繰り返し実行するチェックをまとめます。Playwright MCP はブラウザー操作を提供します。QA プロファイルは、これらを要件確認と結果報告にどう使うかを Copilot に伝えます。ほかの機能に置き換わるものではなく、別の会話も必要ありません。

## QA プロファイルを作成する

機能の PR を作成する前に、Copilot に再利用可能な QA プロファイルを作らせます。プロファイルには、実施するチェックと守るべき範囲を定義します。

1. Codespace に戻り、絞り込みの会話が Interactive モードであることを確認します。
2. 既定のエージェントに、custom agent を作成するよう依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## プロファイルを確認する

使用する前に、Copilot が QA の手順と制約を正しく設定したことを確認します。

1. `/diff` を実行し、`.github/agents/qa.agent.md` を開きます。
2. frontmatter を確認します。`description` は必須で、`name` は省略可能ですが、含めると表示名が明確になります。
3. 要件から開始し、リポジトリ instruction に従い、`quality-checks` skill と Playwright MCP を使う指示があることを確認します。
4. 根拠を添えて結果を報告し、実装コードの変更前に確認を求め、commit や PR を作成しないことを確認します。
5. 要件や制約が不足していれば、続行前に既定のエージェントへ修正を依頼します。

## issue に対して QA を実行する

Copilot CLI は会話の開始時にプロジェクトの agent を読み込みます。プロファイルを作成した後、同じ絞り込み会話を再開し、issue と計画のコンテキストを利用できる QA を選択します。

1. 次のコマンドで agent を有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> agent を作成した直後は一覧に表示されないことがありますが、上記のコマンドで有効にできます。

2. 次のプロンプトで機能のレビューを依頼します。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA agent が作業を進める様子を確認します。
4. 完了したらレポートを確認します。

## まとめと次のステップ

再利用可能な専門的役割を追加し、その結果を確認しました。

- custom agent と instruction、skill、MCP tool の関係を確認しました。
- QA プロファイルを作成して確認しました。
- QA agent を選択し、issue に基づく結果を確認しました。

実装、skill の更新、QA プロファイル、テスト、検証結果がそろいました。次は[機能の PR を作成して Agent Merge を使います][next-lesson]。

## リソース

- [Copilot CLI 用 custom agent を作成する][create-agents]
- [custom agent の設定][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
