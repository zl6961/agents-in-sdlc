---
title: "レッスン 4 - custom instruction で Copilot を導く"
description: "リポジトリの instruction を確認し、ドキュメント標準を追加して、絞り込み機能のコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進めたい場合は、そのガイダンスを Copilot に伝えます。[instruction file][instruction-files] は、必要なコードだけでなく、その構造も指定できます。絞り込み機能を実装したので、Copilot が使った instruction を確認し、ドキュメント標準を追加してコードに適用します。

このレッスンでは、次のことを行います。

- リポジトリの instruction とパス単位の instruction file がエージェントに適用される方法を確認します。
- コーディング標準を守るために instruction file を更新します。
- instruction file がコードに与える影響を確認します。

## シナリオ

Tailspin Toys には、開発の指針があります。

- コメントではコードを言い換えるのではなく、意図や自明でない判断を説明します。
- `db/` と `src/lib/` のエクスポート関数には、目的、引数、戻り値を説明する TSDoc/JSDoc を記述します。該当する場合は、注入可能な `db` 引数も文書化します。
- 再利用可能な Astro component には `Props` の仕様を記述し、関連するコードの変更時にはコメントも最新に保ちます。
- 既存の書式と lint のガイダンスを維持します。

instruction file を使い、Copilot がこれらの実践に沿って作業できるようにします。

## Instruction file

custom instruction は、コンテキストや好みを Copilot に伝え、コーディング スタイルや要件への理解を助けます。リポジトリ全体に適用するものと、特定のファイル種別やタスクに適用するものを作成できます。

- `.github/copilot-instructions.md` は、このリポジトリに対する**すべての**リクエストで Copilot に送られる instruction file です。多くのリクエストに関係するプロジェクト全体の情報を記述します。
- `.github/instructions/*.instructions.md` は、言語、ファイル種別、タスク固有のガイダンスを記述します。

> [!NOTE]
> その他の instruction 形式とサポート状況は環境によって異なります。形式を利用する前に、[custom instruction のサポート情報][custom-instructions-support]を確認してください。

## このプロジェクトの custom instruction file を確認する

スターター プロジェクトに含まれている instruction file を確認し、変更の影響を把握します。

1. Codespace に戻ります。
2. Codespaces エディターで（ターミナルではなく）`.github/copilot-instructions.md` を開きます。
3. プロジェクトの概要とコーディング ガイダンスを確認します。この instruction は、このリポジトリでの Copilot とのすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開き、Astro、Drizzle のデータ レイヤー、テストなどの instruction file を確認します。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドで、適用対象のファイルを指定する glob を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの instruction file や既存のプロジェクト ファイルへのリンクを確認します。大きな instruction を小さく再利用可能なファイルに分け、参考例を Copilot に示せます。

## チームのガイダンスに合わせて instruction file を更新する

既存のファイルを基に、TypeScript に生成されるコードへ TSDoc コメントを追加するため、コアの `copilot-instructions.md` を更新します。

1. `.github/copilot-instructions.md` で **Code formatting guidance** セクションを探します。35 行目付近にあります。
2. 最後の箇条書きとして、次を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新したガイダンスを適用する

Copilot CLI は会話の開始時にリポジトリの instruction を読み込みます。変更を保存したら、絞り込みの会話を終了して再開し、機能のコンテキストを保ったまま新しいガイダンスを読み込ませます。

1. 絞り込みの会話が開いている場合は `/exit` で終了します。Copilot CLI は会話を自動的に保存します。
2. `game-filters-cli` ブランチのリポジトリ ルートから、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   選択を求められた場合は絞り込みの会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. Copilot に更新済みのガイダンスを適用するよう依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を実行して、変更された TypeScript ファイルを確認します。追加された TSDoc がコードを正しく説明していることを確認します。

## まとめと次のステップ

Copilot CLI が instruction file からコンテキストを取得する方法を確認し、新しい標準を機能に適用しました。

- リポジトリの instruction とパス単位の instruction file がエージェントに適用される方法を確認しました。
- instruction file を更新してコーディング標準を追加しました。
- instruction file がコードに与える影響を確認しました。

次は、再利用可能な `quality-checks` skill を[カスタマイズして実行][next-lesson]し、lint とテストを一貫して行います。

## リソース

- [Copilot CLI の custom instruction を追加する][instruction-files]
- [custom instruction の作成に関するベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
