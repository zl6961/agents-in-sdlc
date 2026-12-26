---
title: "演習 1 - custom instruction (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進めたい場合や、Copilot に背景情報を伝えたい場合は、その情報を利用できるようにします。[instruction file][instruction-files] は、コード生成についてのガイダンスを伝える方法の一つです。

この演習では、次のことを行います。

- リポジトリの custom instruction とパス単位の instruction file を使って、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot に伝わる方法を確認します。
- 現在の instruction を使って、絞り込み機能の最初のデータ スライスとなる publishers helper を作成します。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加します。
- 同じ prompt を再実行し、生成コードに新しい標準が反映されることを確認します。
- instruction と絞り込み用の変更を `main` に commit し、次の演習で更新したガイダンスを利用できるようにします。

> [!CAUTION]
> 生成コードが設定した標準から外れる場合があります。Copilot は非決定的です。目的は instruction の更新によって出力の傾向がどう変わるか確認することであり、結果を一字一句一致させることではありません。

## Instruction file

### シナリオ

Tailspin Toys の開発プラクティスには、次のガイドラインがあります。

- データ レイヤーには常に unit test が必要です。
- UI はダーク モードで、モダンな印象にします。
- コードには TSDoc の doc comment でドキュメントを追加します。
- 各 file の先頭に、その file の役割を説明するコメント ブロックを追加します。

instruction file を使って、Copilot がこれらの実践に沿えるようにします。

### Custom instruction

custom instruction は、コーディング スタイルや要件を Copilot に理解させるコンテキストや設定を提供します。コーディング規約、利用するライブラリ、含めるコメントの種類などを指定できます。リポジトリ全体、または特定の file 種別に適用できます。

- `.github/copilot-instructions.md` は、リポジトリへの**すべての**リクエストで Copilot に送信されます。技術スタック、プロジェクトの概要、ベスト プラクティスなど、プロジェクト全体に関係する情報を記述します。
- `.github/instructions/*.instructions.md` は、言語や file 種別、UI component や unit test 作成などのタスク向けのガイドラインを記述します。

> [!NOTE]
> IDE では instruction file は Copilot Chat のコード生成に使われ、コード補完や next-edit suggestion には使われません。Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルと `applyTo` frontmatter 付きの instruction file の両方を使います。Copilot は AGENTS.md や CLAUDE.md など、[ほかの標準の instruction file][custom-instructions-support]もサポートしています。

### Instruction file を管理するためのベスト プラクティス

instruction file の作成方法について詳しく説明することは、このワークショップの範囲外です。サンプル プロジェクトでは、次のような方法を紹介しています。

- `copilot-instructions.md` は、プロジェクトの説明、構造、全体に適用するコーディング標準などに集中させます。
- `*.instructions.md` は、unit test、Astro component、データ レイヤーなどの file 種別や特定のタスクに使います。
- 自然な言葉で簡潔に説明し、望ましいコードと望ましくないコードの例を示します。

instruction file の作成方法や AI の使い方に唯一の正解はありません。試行錯誤してプロジェクトに合う方法を見つけてください。

> [!TIP]
> GitHub Copilot を使う各プロジェクトには、充実した instruction file が役立ちます。このプロジェクトには [UI 更新][ui-instructions]や [Astro][astro-instructions]などの task 向けの file があります。Copilot に instruction file を生成させることもできます。VS Code では **Configure Chat → Generate Agent Instructions**、Copilot CLI では `/init` など、surface によって操作が異なります。[awesome-copilot][awesome-copilot] は template や参考資料になります。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトの custom instruction file を確認する

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 内の **GitHub Actions Workflows** に関するガイダンスも確認してください。
3. `.github/instructions` を開き、Astro、Drizzle のデータ レイヤー、テストなどの instruction file を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` で適用対象を指定する glob を確認します。この例では `**/*.test.ts` に一致する TypeScript test file が対象です。
5. unit test 作成に関する指示を確認します。
6. `.github/instructions/drizzle.instructions.md` の末尾にある、ほかの instruction file や既存 file へのリンクを確認します。リンク先のパスは instruction file からの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** にはコーディング標準がありますが、コード内のドキュメントはまだ必須ではありません。次の手順で TSDoc と file comment header の規則を追加します。

## instruction を更新する*前に* Copilot Chat を使う

変更前後の違いを確認するため、現在の instruction を使って最初に prompt を送信します。

1. 前の演習の Codespace に戻り、<kbd>Control</kbd>+<kbd>`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）で terminal を開きます。
2. 作業用ブランチを作成します。

   ```bash
   git checkout -b custom-instructions
   ```

3. Copilot Chat を開いて **New Chat** を選びます。前の演習の editor tab は閉じます。
4. `src/lib/publishers.ts` を開き、Copilot が helper の配置先を認識できるようにします。
5. Chat view の agent dropdown で **Agent** を選びます。

   ![Chat view の agent picker を示す画面](../../../_images/shared-chat-mode-selector.png)

6. 次の prompt を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

7. Copilot がプロジェクトを調査して変更を適用する様子を確認します。helper は `db` client を第 1 引数に取り、型付き publisher 配列を返す関数になります。これは `.github/instructions/drizzle.instructions.md` が `src/lib/*.ts` に適用されるためです。
8. 生成されたコードに TSDoc doc comment と file-level comment header が**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、instruction がなくても doc comment を追加する場合があります。その場合も問題ありません。instruction 更新後に一貫性が向上することが重要です。

## リポジトリ全体の標準を追加する

1. `.github/copilot-instructions.md` を再び開きます。
2. **Code formatting requirements** セクションで、コード内ドキュメントの規則がないことを確認します。
3. 既存の標準の下に次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> リポジトリ全体のガイダンスは `.github/copilot-instructions.md` に、言語、file 種別、task 固有の指示は `*.instructions.md` に置きます。

## prompt を再実行して違いを確認する

1. Copilot Chat で **New Chat** を選び、コンテキストをクリアします。
2. `src/lib/publishers.ts` を開きます。
3. 変更前と**同じ prompt**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案された file の先頭に、次のような comment block があることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 関数に、次のような TSDoc comment があることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

次の演習で土台として使うため、更新した file はそのまま残します。

## instruction と branch を commit して push する

1. terminal を開き、`git status` で変更を確認します。
2. instruction と helper を stage します。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   ```

   test などの追加変更が表示された場合は、その file も stage します。

3. 変更を commit します。

   ```bash
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. branch を push します。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

branch を push した後、バックログのドキュメント標準 issue に関連付けた PR を作成します。Copilot に issue を探し、現在の branch から PR を作成してマージするよう依頼します。

1. github.com で現在の branch から `main` への PR を作成し、instruction の更新と publishers helper の基盤の両方を説明します。
2. Copilot Chat を開き、agent picker で **Agent** を選び、次の prompt を送信します。

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

3. issue の検索と PR 作成を許可する前に、要求される操作を確認します。GitHub tool を初めて使うときは GitHub への認証が必要な場合があります。
4. PR が作成されたら、次の prompt でマージし、ローカル branch を `main` に戻します。

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

5. GitHub 操作と shell command の許可を求められたら、内容を確認してから承認します。

## まとめと次のステップ

Copilot が instruction file からコンテキストを取得する方法を確認し、Copilot Chat を使って次のことを行いました。

- 既存 instruction を使って code generation prompt を送りました。
- `.github/copilot-instructions.md` に新しい標準を追加しました。
- 同じ prompt を再実行し、提案コードに新しい標準が反映されることを確認しました。
- instruction と helper の基盤を `main` に commit しました。

次は、Copilot が codebase 全体に機能を追加する[agent mode][next-lesson]で、この instruction を使います。

## リソース

- [GitHub Copilot の instruction file][instruction-files]
- [custom instruction 作成のベスト プラクティス][instructions-best-practices]
- [Copilot 向けの custom instruction を改善する 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用 custom instruction][personal-instructions]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
