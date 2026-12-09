---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の2つの演習では、ユーザーエクスペリエンスの改善や機能追加を目的に、Copilot cloud agent に3つの異なるタスクを依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクは、GitHub.com の[エージェントページ][agents-page]など、さまざまなツールで管理できます。この Mission Control では、オープンな pull request (PR) があるすべてのエージェントタスクを確認できます。実行内容を調べたり、実行中のセッションに追加の指示を出したりできます。

このレッスンでは、次のことを行います。

- エージェントページで cloud agent のタスクを監視します。
- 実行中のセッションに指示を出し、機能を追加するよう依頼します。

## シナリオ

エージェントにハイコントラストモードの作成を依頼した後、チームはライトモードも追加するよい機会だと気付きました。サイトのスタイル更新と切り替え機能を実装中なので、ライトモードも含めるのが自然です。エージェントに追加の指示を出し、ハイコントラストに加えてライトモードも作成してもらいます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状態を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メインペインと左ペインの両方に表示されるタスク一覧を確認します。次のような、Copilot に割り当てたタスクが表示されます。
   - コードベースのドキュメントの更新
   - ゲームを変更する API の生成
   - Web サイトへのハイコントラストモードの追加
3. 実行中のタスクを選択し、Copilot が実行した操作を確認します。次のような操作が含まれる場合があります。
   - リポジトリのコードをチェックアウトする
   - Copilot の作業環境を作成する
   - MCP サーバーを設定する
   - 割り当てられたタスクを完了するための作業を実行する

> [!NOTE]
> 表示される手順は、Copilot の作業状況や採用したアプローチによって異なります。

4. 右側に表示される pull request (PR) ペインも確認します。ここから PR と変更されたファイルを確認して、さらに監視できます。

## cloud agent に追加の指示を出す

現在実行中のタスクを確認したので、ハイコントラストモードの作業中にライトモードも追加するよう Copilot に依頼します。

1. ハイコントラストモードを追加するセッションを選択します。正確なタイトルは Copilot が付けた名前や作業の状況によって異なります。

   ![Mission Control のアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了して作業が始まったことを示すメッセージが表示されるまで、数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Agents ページで、作業中の cloud agent に追加指示を出すダイアログを強調表示した画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業計画に反映することを確認します。

## Copilot の作業を待つ

これまでと同様に、Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で実行中の手順が終わると、新しい依頼を作業に取り込みます。

作業には数分かかります。その間に、これまでに学んだ内容を振り返りましょう。

## まとめと次のステップ

このレッスンでは、Copilot cloud agent のタスクを監視してガイドする中心的な場所である Copilot agents ページを確認しました。この Mission Control で実行中・完了済みタスクを追跡し、作業内容を確認して、進行中のタスクの範囲を調整したり追加の指示を出したりできます。

次の内容を確認しました。

- Mission Control と agents ページで cloud agent のタスクを監視しました。
- 実行中のセッションに追加の機能を依頼しました。

Copilot がアクセシビリティ機能を実装している間に、次は Copilot が作成した pull request を[反復的に改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業の反復 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
