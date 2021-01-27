# Rails 6.1.1へのアップグレード作業で発生したこと

* jpmobileを使用しているプロジェクト

## Jpmobileの不具合で起動できない
* Jpmobile::ViewSelectorがないと怒られていた。
* githubのリポジトリを見たら、6.1へのアップグレードでjpmobile::ViewSelectorを別ファイルに切り出そうとしたらしい。
  * しかし、切り出し元のファイルからは実装が削除されていたが、切り出し先のファイルが存在しなかった。。。
  * とりあえず、ローカルにjpmobileのリポジトリを落としてきて、修正し、Gemfileのpathを仮の方に暫定的に変更して対応した。
## Specを実行したところ、factory_botで、fixture_file_uploadを使用している箇所でエラーになっていた。
* 6.0.3.4と6.1.1のコードを比較対象したところ、`action_dispatch/testing/test_process.rb` の実装が変わっていた。
  * エラーで言われている通り、確かに`file_fixture_path`は使用されているが、定義されていない。。。
* `spec/rails_helper`に `ActiveSupport::Testing::FileFixtures` をインクルードすることで問題を解決した。。。
## DatabaseRewinderがまだRails6.1に対応していない(2021/01)
* すでに6.1対応のプルリクは投げられているので、マージ待ちか。
* Rspec実行の最中にワーニングがドバドバ出るけれども、動かないことはない。-> 動作はしそう。