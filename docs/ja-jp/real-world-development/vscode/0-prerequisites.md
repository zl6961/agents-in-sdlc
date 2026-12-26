---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code の演習を始める前に、必要な環境を準備します。Tailspin Toys リポジトリのコピーを作成し、作業用の [Codespace][codespaces] を起動して、エディターで GitHub Copilot Chat が使えることを確認します。

## ラボ用リポジトリを設定する

コード作成用に、[テンプレート リポジトリ][template-repository]のインスタンスを作ります。ラボに必要な file がすべて含まれます。

1. 新しいブラウザー ウィンドウで [Tailspin Toys テンプレート][tailspin-template]を開きます。
2. **このテンプレートを使用**、続いて **新しいリポジトリを作成する**を選択します。

   ![このテンプレートを使用ボタン](../../../_images/ex0-use-template.png)

3. GitHub または Microsoft のイベントで参加している場合は、メンターの案内に従います。それ以外の場合は、GitHub Copilot を利用できる組織にリポジトリを作成します。

   ![リポジトリ テンプレートの設定を入力する画面](../../../_images/ex0-repository-settings.png)

4. 後で参照できるよう、作成したリポジトリのパス（**organization-or-user-name/repository-name**）を控えます。

> [!NOTE]
> **バックログを利用できます**
>
> テンプレートからリポジトリを作ると、GitHub issue のバックログが自動的に作成されます。ワークショップではこの issue を使います。自分で issue を登録する必要はありません。

## Codespace を作成する

Codespace は、ブラウザーでコードを記述、実行、デバッグできるクラウド開発環境です。複数のプログラミング言語、拡張機能、ツールを使える IDE が用意されています。

1. 作成したリポジトリを開きます。
2. 緑色の **Code** ボタンを選択します。

   ![Code ボタンを選択する](../../../_images/ex0-code-button.png)

3. **Codespaces** タブを選び、**+** ボタンを選択して新しい Codespace を作成します。

   ![新しい Codespace を作成する](../../../_images/ex0-create-codespace.png)

Codespace の作成には数分かかります。サービスを手動でインストールするより短時間で済みます。その間に、次に扱う GitHub Copilot の機能を確認してください。

> [!CAUTION]
> 後の演習で Codespace に戻ります。今はブラウザーのタブを開いたままにしてください。

> [!NOTE]
> このワークショップは Codespace またはローカルの [dev container][dev-containers] で実行できます。どちらにも必要な前提条件がインストールされています。ローカルで実行する場合は、clone したリポジトリを VS Code で開き、求められたら **Reopen in Container** を選択します。Codespace と同じ dev container が構築されます。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## GitHub Copilot Chat と agent mode を使う

VS Code で GitHub Copilot Chat agent mode を使うには、IDE に GitHub Copilot Chat 拡張機能をインストールします。GitHub Codespace を使っている場合は、通常すでにインストールされています。

> [!TIP]
> GitHub Copilot Chat 拡張機能がない場合は、[Visual Studio Code Marketplace からインストール][copilot-chat-extension]するか、VS Code の Extensions view で **GitHub Copilot Chat** を検索して **Install** を選択します。

拡張機能を有効にするため、GitHub アカウントで認証が必要な場合があります。

1. Codespace に戻ります。
2. エディター右側に Copilot Chat がない場合は、Codespace 上部の **Copilot Chat** アイコンを選択します。
3. Copilot Chat に `Hello world` のようなメッセージを入力して <kbd>Enter</kbd> を押します。
4. 未認証の場合は GitHub アカウントへのサインインが求められるため、案内に従います。

   ![Copilot Chat の認証画面の例](../../../_images/ex1-copilot-authentication.png)

5. 認証後、Copilot Chat が表示されます。

## まとめ

ラボ用リポジトリを作成し、コードを書くための Codespace の準備を始めました。

## 次のステップ

Copilot に作業を依頼します。[演習 1 - custom instruction][next-lesson]でプロジェクトの規約を伝えます。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces のクイックスタート][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
