# 数学の解法ノート

初期版です。解法一覧・検索・フラッシュカード・確認テストを実装しています。

## 解法データの追加
`data/methods.json` の `categories` に分類を追加し、その中の `methods` に解法を追加します。各解法は `name`（名前）、`steps`（手順の配列）、`notes`（注意点）、`typical`（典型問題）を持ちます。

## GitHub Pagesで公開
1. GitHubでPublicリポジトリを作成。
2. ZIPの中身をリポジトリ直下にアップロード。
3. Settings → Pages → Deploy from a branch を選び、`main` と `/(root)` を指定してSave。
4. 表示されたURLで閲覧できます。
