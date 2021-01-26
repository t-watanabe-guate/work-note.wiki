# capybara-webkitのインストールでつまづいた件

jpmobileのrails6.1版で不具合があったので(2021-1月第3週)、ちょっと弄ってみようかと思いjpmobileのリポジトリをフォークしてbundle installしてみたけれど、capybara-webkitのインストールで引っかかった。。。

## 問題解決のために参考にしたページ
* https://qiita.com/koki_73/items/312cfa61491241f41a4c
* https://monmon.hatenablog.com/entry/2019/12/24/capybara-webkit-on-macos

brewのリポジトリからコミットをサルベージして、qt@5.5をインストールする、という職人技が必要だった。。。


