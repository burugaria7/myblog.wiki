
## ブランチ

* 記事を書くときは、[Article](https://github.com/burugaria7/myblog/tree/Article) ブランチにチェックアウトして作業する。
* 開発を行うときは、[Dev](https://github.com/burugaria7/myblog/tree/Dev) ブランチにチェックアウトして作業する。

## ビルド

hugo が任意のコンソールにインストールしておく。もしくはhugoクライアントを使用する。

ローカルでビルドするコマンド: `hugo server`

ドラフトを含めたビルドコマンド: `hugo server -D`

## 新しい記事の作成

[Article](https://github.com/burugaria7/myblog/tree/Article) ブランチにいることを確認する。

`hugo new post/hoge.md` コマンドで作成。

## PUSH & MERGE

1. ローカルでのビルドで問題なければ、originにプッシュ。
1. 変更を行ったブランチから [master](https://github.com/burugaria7/myblog) ブランチへのプルリクを作成。
1. 問題なければマージ。
1. Netlifyのコンソールで確認。

