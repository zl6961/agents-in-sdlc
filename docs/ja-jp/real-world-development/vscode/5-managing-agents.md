---
title: "演習 5 - agent の監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: custom agent][previous-lesson] |
|:--|

Copilot を agent mode で使うと、コードベースを調べ、変更を提案し、file を編集し、コマンドを実行します。VS Code の Copilot Chat では、tool の呼び出しや file 編集をリアルタイムで確認できます。差分を確認して個別の変更を採用または取り消し、追加 prompt で agent を誘導できます。

この演習では、次のことを行います。

- アクセシビリティ agent の作業をリアルタイムで確認します。
- 提案された file 編集をレビューして採用します。
- 実行中の agent にライト モードの追加を依頼します。

## シナリオ

[演習 4][previous-lesson]で使用したアクセシビリティ custom agent は、ハイコントラスト モードを実装しています。作業中に、既定のテーマが暗すぎる利用者向けにライト モードも追加してほしいと、デザイン チームから依頼がありました。新しい会話を始めるのではなく、進行中のセッションに追加指示を送ります。

## Copilot の進行状況を確認する

Copilot Chat view には、agent が調べた file、実行したコマンド、提案した編集が表示されます。file の編集は差分と **Keep** / **Undo** の操作とともに表示されます。

1. 演習 4 で使った Copilot Chat view に戻ります。
2. agent が使う tool を確認します。file の読み取りや編集、実行許可を求める terminal command などが表示されます。
3. file の編集案が表示されたら、次の操作を使います。
   - **Keep** を選択すると変更を採用します。
   - **Undo** を選択すると変更を元に戻し、agent に再度作業させます。
4. Chat 上部の **Files changed** から、セッション中に変更された file 全体を確認します。

> [!NOTE]
> terminal command などの許可が必要な tool を実行する場合、agent は **Allow** の確認を表示して待機します。内容を確認し、許可してよい command のみ承認します。

5. agent がハイコントラスト モードの実装を終え、変更内容の要約を表示するまで待ちます。

## agent にライト モードを追加するよう依頼する

同じ会話を続けると、agent は変更済み component、style、local storage の方法など、前の作業のコンテキストを引き継げます。

1. Copilot Chat の入力欄に次の prompt を送信します。

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. agent が前の変更を調べ、ライト モードの追加を提案する様子を確認します。
3. 差分ごとに **Keep** または **Undo** を選択します。
4. 意図しない方向に進む場合は入力欄の **Stop** で停止し、追加説明を送信します。

> [!TIP]
> 新しい会話を始めるより、進行中のセッションを誘導する方が速く済みます。たとえば「CSS を簡潔にして selector の重複を避ける」「3 つ目の toggle を作らず設定 panel に組み込む」「両方の toggle に keyboard shortcut を追加する」など、修正や範囲の追加を依頼できます。

## 変更された file をレビューする

commit 前に agent が変更した内容を確認します。

1. VS Code の **Source Control** view を開きます。
2. Astro component、style、関連 test など、変更された file の一覧を確認します。
3. file の差分を確認し、ARIA 属性、keyboard navigation、semantic HTML、local storage による保存など、アクセシビリティのパターンが使われていることを確認します。
4. 問題がなければ Source Control panel から変更を stage して commit します。次のレッスンで公開します。

## まとめと次のステップ

Copilot Chat agent mode で実行中のセッションを監視・誘導しました。file 編集ごとに確認し、変更を採用または取り消し、コンテキストを保ったまま追加 prompt を送信しました。

- agent の作業をリアルタイムで監視しました。
- file 編集を個別に採用または取り消しました。
- 追加 prompt で進行中のセッションを誘導しました。

次は、[アクセシビリティの作業を PR として公開し][next-lesson]、ラボで local custom agent が行った変更をレビューします。

## リソース

- [VS Code の Copilot Chat][copilot-chat-vscode]
- [agent mode を使う][agent-mode]

---

| [← 前のレッスン: custom agent][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
