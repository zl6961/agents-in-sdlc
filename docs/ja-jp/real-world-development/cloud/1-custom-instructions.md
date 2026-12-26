---
title: "演習 1 - custom instruction (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進めたい場合や、Copilot に背景情報を伝えたい場合は、そのコンテキストを利用できるようにします。[instruction file][instruction-files] を使うと、Copilot に「何を」してほしいかだけでなく、「どのように」行うかも伝えられます。

この演習では、次のことを行います。

- リポジトリの custom instruction とパス単位の instruction file を使って、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot に伝わる方法を確認します。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加します。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、ここでは変更前後のプロンプトを比較しません。Copilot cloud agent は GitHub issue 上で非同期に作業するため、リアルタイムで差を見せにくいためです。このハーネスの後半で、cloud agent が作成した PR をレビューするときに instruction の影響を確認します。

## Instruction file

### シナリオ

Tailspin Toys には開発のガイドラインがあります。

- データ レイヤーには常に unit test が必要です。
- UI はダーク モードで、モダンな印象にします。
- コードには TSDoc の doc comment でドキュメントを追加します。
- 各ファイルの先頭に、そのファイルの役割を説明するコメント ブロックを追加します。

instruction file を使うと、Copilot がこれらの実践に沿って作業するために必要な情報を渡せます。

### Custom instruction

custom instruction は、コーディング スタイルや要件を Copilot に理解させるためのコンテキストや設定を提供します。コーディング規約、利用するライブラリ、含めるコメントの種類などを指定できます。リポジトリ全体、または特定のファイル種別に適用できます。

- `.github/copilot-instructions.md` は、リポジトリへの**すべての**リクエストで Copilot に送信する instruction file です。多くの chat や CLI リクエストに関係する技術スタック、プロジェクトの概要、ベスト プラクティスなどを記述します。
- `.github/instructions/*.instructions.md` は、言語やファイル種別、UI component や unit test の作成など、特定のタスク向けのガイドラインを記述します。

> [!NOTE]
> IDE では instruction file は Copilot Chat のコード生成に使われます。コード補完や next-edit suggestion には使われません。Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルと `applyTo` frontmatter 付きの `*.instructions.md` の両方を使います。Copilot は AGENTS.md や CLAUDE.md など、[ほかの標準の instruction file][custom-instructions-support]もサポートしています。

### Instruction file を管理するためのベスト プラクティス

instruction file の作成方法について詳しく説明することは、このワークショップの範囲外です。サンプル プロジェクトの例は、代表的な方法を示しています。

- `copilot-instructions.md` は、プロジェクトの説明、構造、全体に適用するコーディング標準などに集中させます。
- `*.instructions.md` は、unit test、Astro component、データ レイヤーなどのファイル種別やタスク固有の指示に使います。
- 自然な言葉で簡潔に説明し、望ましいコードと望ましくないコードの例を示します。

instruction file の作成方法や AI の使い方に唯一の正解はありません。試行錯誤してプロジェクトに合う方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、充実した instruction file があると役立ちます。このプロジェクトには [UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けのファイルがあります。Copilot に instruction file を生成させることもできます。VS Code では **Configure Chat → Generate Agent Instructions**、Copilot CLI では `/init` など、surface によって操作が異なります。[awesome-copilot][awesome-copilot] にはテンプレートや参考リソースがあります。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトの custom instruction file を確認する

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 内の **GitHub Actions Workflows** に関するガイダンスも確認してください。これらは Copilot とのやり取りに適用されます。
3. `.github/instructions` を開き、Astro、Drizzle のデータ レイヤー、テストなどに関する instruction file を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` は、リポジトリ ルートからの glob で適用対象を定義します。この例では `**/*.test.ts` に一致する TypeScript test file が対象です。
5. このプロジェクトの unit test 作成に関する指示を確認します。
6. `.github/instructions/drizzle.instructions.md` の末尾にある、ほかの instruction file や既存ファイルへのリンクを確認します。これらのパスはリポジトリ ルートではなく、instruction file からの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** にはコーディング標準がありますが、コード内のドキュメントはまだ必須ではありません。次の手順で TSDoc とファイル ヘッダーの規則を追加します。

## リポジトリ全体の標準を追加する

この演習では、コードに TSDoc の doc comment とファイル レベルのコメント ヘッダーを加えるプロジェクト全体の規則を追加します。後の演習で issue を割り当てると、cloud agent はこの規則を読み込みます。

1. Codespace のターミナルで新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. `.github/copilot-instructions.md` を開き、**Code formatting requirements** セクションを探します。
3. 既存の標準の下に、次の行を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> リポジトリ全体の標準には `.github/copilot-instructions.md` を、特定の言語、ファイル種別、タスクの指示には `*.instructions.md` を使います。

## instruction の変更を commit、push、マージする

issue を Copilot に割り当てると、cloud agent は `main` からブランチを作成します。次の演習で新しい instruction を使えるように、変更を `main` にマージします。

1. 変更を stage して commit します。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチを push します。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` への PR を作成し、マージします。

> [!TIP]
> ワークショップでは `main` に直接 commit してもかまいません。ブランチ手順は実際のプロジェクトの方法を体験するために含まれています。

## まとめと次のステップ

プロジェクト内の instruction file が Copilot にコンテキストを渡す方法を確認し、リポジトリ全体に適用する標準を `.github/copilot-instructions.md` に追加しました。以降の演習で cloud agent の PR をレビューするときに、この標準が使われていることを確認します。

次は、[最初の issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot の instruction file][instruction-files]
- [custom instruction 作成のベスト プラクティス][instructions-best-practices]
- [Copilot 向けの custom instruction を改善する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
