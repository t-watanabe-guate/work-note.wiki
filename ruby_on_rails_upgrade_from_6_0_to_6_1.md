# Rails 6.0 から 6.1へのアップグレード
## 1. Rails.config_for の返り値が変わる
## 2. respond_to#anyを使用した際のContent-Typeの値が6.0の時と変わる
## 3. ActiveSupport::Callbacks#halted_callback_hook で第2引数をとる事ができるようになった
## 4. コントローラーのクラスメソッド helper の処理内容が変わった
## 5. http -> httpsへのリダイレクト時のステータスコードが308になった
## 6. Active Storageの画像加工において、mini_magickを直接使用するのではなく、image_processing gemを介して使用するようになった。
* -> ActiveStorageを使用している場合に、修正を意識する必要がある。
