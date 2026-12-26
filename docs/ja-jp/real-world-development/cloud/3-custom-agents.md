---
title: "演習 3 - custom agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## custom agent とは

GitHub Copilot の [custom agent][custom-agents-concept] を使うと、開発ワークフローの特定のタスクや領域に合わせた専門的な AI アシスタントを作成できます。リポジトリの `.github/agents` にある Markdown file で agent を定義し、対象作業に合わせた instruction、ベスト プラクティス、コーディング パターン、ドメイン知識を与えます。たとえば、[WCAG][wcag] 準拠を確認するアクセシビリティ agent、安全なコーディングを確認するセキュリティ agent、一貫した test pattern を保つ testing agent などを作れます。

custom agent はプロジェクトの `.github/agents`、またはグローバルな `~/.copilot/agents` にある Markdown file で定義します。各 file には `name` と `description` を含む YAML frontmatter と、動作、専門知識、instruction を定義する Markdown prompt を記述します。

### custom agent と agent skill の比較

custom agent と [agent skill][agent-skills-concept] には共通点があります。どちらも主に Markdown file で定義し、AI に作業方法を伝えます。分かりやすく言うと、**custom agent** は作業者で、**skill** はツールです。

custom agent は独自の context window を持ち、skill や別の agent を調整しながら作業します。この演習では、アクセシビリティ agent がガイドラインに沿ってサイトをレビューし、更新します。その際に PR ワークフローや test 管理の skill を呼び出すことがあります。

> [!NOTE]
> custom agent の作成方法に唯一の正解はありません。環境やシナリオに合うように、試して改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

この演習では、custom agent の定義方法とタスクの割り当て方を学びます。

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべての人が利用できるクラウドファンディング プラットフォームを目指しています。現在のダーク テーマは文字と背景のコントラストが低く、読みにくいという利用者の声が届きました。デザイン チームは、切り替え可能なハイコントラスト モードを求めています。重要なアクセシビリティ機能を速やかに実装するため、custom agent に機能の生成を依頼します。

## アクセシビリティ custom agent を確認する

アクセシビリティ用 custom agent はすでに用意されています。Copilot をどのように導くか確認します。

1. Codespace に戻り、`.github/agents/accessibility.md` を開きます。
2. `name` と `description` を含む YAML frontmatter を確認します。

> [!CAUTION]
> `name` と `description` を含む frontmatter は custom agent に必須です。

3. 続くセクションで、アクセシブルな Web サイトのコードを生成するときの責務、アクセシビリティのベスト プラクティス、HTML・CSS・JavaScript の例、よくある落とし穴を確認します。

## issue を作成して割り当てる

mission control から Copilot cloud agent にタスクを割り当て、監視し、追加の指示を送れます。ハイコントラスト モードの作成を依頼します。

1. リポジトリを開き、**Issues**、**New issue**、**Blank issue** の順に選択します。
2. **Title** に `Add high contrast mode to website` と入力します。
3. **Description** に次を入力します。

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

4. **Create** を選択します。
5. 右側の **Assign to Copilot** を開き、一覧から **Accessibility agent** を選びます。

   ![custom agent と Accessibility agent が強調表示された cloud agent の割り当て画面](../../../_images/ex5-select-custom-agent.png)

6. **Assign** を選択します。Copilot がバックグラウンドで作業を始めます。

## まとめと次のステップ

GitHub Copilot の [custom agent][custom-agents] は、特定のタスクや領域に合わせた専門的な AI アシスタントです。チームの知識や標準を再利用できる agent にまとめられます。

- custom agent の定義方法を確認しました。
- タスクを agent に割り当てました。

Copilot がハイコントラスト モードを実装している間に、mission control で[agent セッションを監視して誘導します][next-lesson]。

## リソース

- [custom agent について][custom-agents]
- [組織で custom agent を使う準備][org-custom-agents]
- [Enterprise で custom agent を使う準備][enterprise-custom-agents]

---

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: agent の監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
