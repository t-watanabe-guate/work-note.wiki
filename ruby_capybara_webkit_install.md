# capybara-webkitのインストールでつまづいた件

jpmobileのrails6.1版で不具合があったので(2021-1月第3週)、ちょっと弄ってみようかと思いjpmobileのリポジトリをフォークしてbundle installしてみたけれど、capybara-webkitのインストールで引っかかった。。。

## 問題解決のために参考にしたページ
* https://qiita.com/koki_73/items/312cfa61491241f41a4c
* https://monmon.hatenablog.com/entry/2019/12/24/capybara-webkit-on-macos

brewのリポジトリからコミットをサルベージして、qt@5.5をインストールする、という職人技が必要だった。。。

## 手順

```
$ brew update
$ cd $( brew --prefix )/Homebrew/Library/Taps/homebrew/homebrew-core
-> コミットをサルベージ
$git checkout 9ba3d6ef8891e5c15dbdc9333f857b13711d4e97 Formula/qt@5.5.rb
qt@5.5.rbの一部の記述を修正-> depends_on :macos => :mountain_lion の記述をコメントアウト
$ brew install qt@5.5
-> インストールできた
$ cd [jpmobileのリポジトリ]
$ bundle install
-> bundle install成功!
```


