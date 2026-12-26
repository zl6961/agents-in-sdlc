---
title: "演習 4 - custom agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## custom agent とは

GitHub Copilot の [custom agent][custom-agents-concept] を使うと、開発ワークフローの特定のタスクや領域に合わせた AI アシスタントを作成できます。リポジトリの `.github/agents` にある Markdown file で agent を定義し、専門的な instruction、ベスト プラクティス、コーディング パターン、ドメイン知識を提供します。たとえば、[WCAG][wcag] に基づくアクセシビリティ agent、安全なコーディングを確認するセキュリティ agent、一貫した test pattern を保つ testing agent などを作成できます。

custom agent はプロジェクトの `.github/agents`、またはグローバルな `~/.copilot/agents` の Markdown file で定義します。各 file には `name` と `description` を含む YAML frontmatter と、agent の動作、専門性、instruction を説明する Markdown prompt を記述します。

### custom agent と agent skill の比較

custom agent と [agent skill][agent-skills-concept] は、どちらも主に Markdown file で定義し、AI に作業方法を伝えます。分かりやすく区別すると、**custom agent** は作業者、**skill** はツールです。

custom agent は独自の context window を持ち、skill やほかの agent と連携します。このラボのアクセシビリティ agent は、ガイドラインに沿ってサイトをレビューし、変更できます。その際に PR workflow や test 管理用の skill を使う場合があります。

> [!NOTE]
> custom agent の作成方法に唯一の正解はありません。自分の環境とシナリオに合うように試して改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

この演習では、既存のアクセシビリティ agent を確認し、Copilot Chat でハイコントラスト モードを実装します。

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらずすべての人がクラウドファンディング サイトを利用できるようにしたいと考えています。現在のダーク テーマは文字と背景のコントラストが十分でなく、読みにくいという意見が届いています。デザイン チームは、利用者が切り替えられるハイコントラスト モードを求めています。

## アクセシビリティ custom agent を確認する

1. Codespace に戻り、新しいブランチを `main` から作成します。Exercise 3 の絞り込み PR とは別に作業します。

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. `.github/agents/accessibility.md` を開き、`name` と `description` を含む YAML frontmatter を確認します。

> [!CAUTION]
> `name` と `description` を含む frontmatter は custom agent に必須です。

3. アクセシブルなサイトのコードを生成する際の責務、ベスト プラクティス、HTML・CSS・JavaScript の例、一般的な落とし穴を確認します。

## Copilot Chat で custom agent を使う

VS Code は `.github/agents` に定義された agent を Copilot Chat の下部にある agent dropdown に表示します。agent を選ぶと、会話で使う instruction と tool がその agent に合わせられます。

1. Copilot Chat view を開いて **New Chat** を選択します。
2. agent dropdown で **Agent** を選択し、再び dropdown を開きます。
3. **Accessibility agent** を選択します。
4. 次の prompt を送信します。

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot Chat がコードベースを調べ、変更を提案して file を編集します。各編集は file path と差分とともに表示されます。
6. agent が変更した file 数を示す **Files changed** の表示を確認します。

> [!NOTE]
> 処理には数分かかる場合があります。Copilot は Astro component、CSS、関連 test などを編集します。次の演習では、進行中の作業を確認して追加指示を送ります。

## まとめと次のステップ

custom agent は、特定のタスクや領域に合わせた専門的な AI アシスタントです。チームの専門知識や標準を再利用可能な agent にできます。

- custom agent の定義方法を確認しました。
- Copilot Chat agent mode で custom agent を使いました。

次は[agent の作業を監視して誘導し][next-lesson]、進行中のセッションにライト モードの追加を依頼します。

## リソース

- [custom agent について][custom-agents]
- [IDE で custom agent を作成する][creating-custom-agents-ide]
- [VS Code の custom agent][custom-agents-vscode]
- [custom agent の設定][custom-agents-config]
- [awesome-copilot の custom agent][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP で機能をテストする][previous-lesson] | [次のレッスン: agent の監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
