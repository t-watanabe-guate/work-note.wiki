# capybara-webkitのインストールでつまづいた件

jpmobileのrails6.1.1版で不具合があったので(2021-1月第3週)、ちょっと弄ってみようかと思いjpmobileのリポジトリをフォークしてbundle installしてみたけれど、capybara-webkitのインストールで引っかかった。。。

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

## bundle install のコンソールログ

```
$ bundle install
Warning: the running version of Bundler (2.1.4) is older than the version that created the lockfile (2.2.3). We suggest you to upgrade to the version that created the lockfile by running `gem install bundler:2.2.3`.
Fetching gem metadata from https://rubygems.org/.........
Using rake 13.0.1
Using concurrent-ruby 1.1.7
Using i18n 1.8.5
Using minitest 5.14.2
Using tzinfo 2.0.3
Using zeitwerk 2.4.2
Using activesupport 6.1.0
Using builder 3.2.4
Using erubi 1.10.0
Using mini_portile2 2.4.0
Using nokogiri 1.10.10
Using rails-dom-testing 2.0.3
Using crass 1.0.6
Using loofah 2.8.0
Using rails-html-sanitizer 1.3.0
Using actionview 6.1.0
Using rack 2.2.3
Using rack-test 1.1.0
Using actionpack 6.1.0
Using nio4r 2.5.4
Using websocket-extensions 0.1.5
Using websocket-driver 0.7.3
Using actioncable 6.1.0
Using globalid 0.4.2
Using activejob 6.1.0
Using activemodel 6.1.0
Using activerecord 6.1.0
Using mimemagic 0.3.5
Using marcel 0.3.3
Using activestorage 6.1.0
Using mini_mime 1.0.2
Using mail 2.7.1
Using actionmailbox 6.1.0
Using actionmailer 6.1.0
Using actiontext 6.1.0
Using public_suffix 4.0.6
Using addressable 2.7.0
Using ast 2.4.1
Using bundler 2.1.4
Using regexp_parser 1.8.2
Using xpath 3.2.0
Using capybara 3.34.0
Using json 2.3.1
Fetching capybara-webkit 1.15.1
Installing capybara-webkit 1.15.1 with native extensions
Fetching coderay 1.1.3
Installing coderay 1.1.3
Fetching diff-lcs 1.4.4
Installing diff-lcs 1.4.4
Fetching geokit 1.13.1
Installing geokit 1.13.1
Fetching rchardet 1.8.0
Installing rchardet 1.8.0
Fetching git 1.7.0
Installing git 1.7.0
Fetching hpricot 0.8.6
Installing hpricot 0.8.6 with native extensions
Fetching rexml 3.2.4
Installing rexml 3.2.4
Fetching scanf 1.0.0
Installing scanf 1.0.0
Using jpmobile 6.1.1 from source at `.`
Fetching method_source 1.0.0
Installing method_source 1.0.0
Fetching parallel 1.20.1
Installing parallel 1.20.1
Fetching parser 3.0.0.0
Installing parser 3.0.0.0
Fetching pry 0.13.1
Installing pry 0.13.1
Fetching thor 1.0.1
Installing thor 1.0.1
Fetching railties 6.1.0
Installing railties 6.1.0
Fetching sprockets 4.0.2
Installing sprockets 4.0.2
Fetching sprockets-rails 3.2.2
Installing sprockets-rails 3.2.2
Fetching rails 6.1.0
Installing rails 6.1.0
Fetching rainbow 3.0.0
Installing rainbow 3.0.0
Fetching rspec-support 3.10.0
Installing rspec-support 3.10.0
Fetching rspec-core 3.10.0
Installing rspec-core 3.10.0
Fetching rspec-expectations 3.10.0
Installing rspec-expectations 3.10.0
Fetching rspec-mocks 3.10.0
Installing rspec-mocks 3.10.0
Fetching rspec 3.10.0
Installing rspec 3.10.0
Fetching rspec-its 1.3.0
Installing rspec-its 1.3.0
Fetching rspec-rails 4.0.1
Installing rspec-rails 4.0.1
Fetching rubocop-ast 1.3.0
Installing rubocop-ast 1.3.0
Fetching ruby-progressbar 1.10.1
Installing ruby-progressbar 1.10.1
Fetching unicode-display_width 1.7.0
Installing unicode-display_width 1.7.0
Fetching rubocop 1.7.0
Installing rubocop 1.7.0
Fetching rubocop-performance 1.5.2
Installing rubocop-performance 1.5.2
Fetching sqlite3 1.4.2
Installing sqlite3 1.4.2 with native extensions
Fetching sqlite3-ruby 1.3.3
Installing sqlite3-ruby 1.3.3
Bundle complete! 13 Gemfile dependencies, 77 gems now installed.
Use `bundle info [gemname]` to see where a bundled gem is installed.
Post-install message from sqlite3-ruby:

#######################################################

Hello! The sqlite3-ruby gem has changed it's name to just sqlite3.  Rather than
installing `sqlite3-ruby`, you should install `sqlite3`.  Please update your
dependencies accordingly.

Thanks from the Ruby sqlite3 team!

<3 <3 <3 <3

#######################################################

```


