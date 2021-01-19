# Paperclip から ActiveStorageへの移行に関して
## 参考：
* 1)[PaperclipからActiveStorageへの移行ガイド by thoughtbot（翻訳）](https://techracho.bpsinc.jp/hachi8833/2018_05_21/56668)
* 2)[Qiita: PaperclipからActiveStorageに移行する（AWS）](https://qiita.com/tomomomo1217/items/3e0ca3410f9e916d8ca3)
* 3)[Blog: PaperclipからActive Storageに移行した](https://takatoshiono.hatenablog.com/entry/2018/05/13/013606)
## 手順
### 1)より
1. ActiveStorageのデータベースマイグレーションを適用する
1. ストレージを設定する
1. データベースのデータをコピーする
1. ファイルをコピーする
1. アプリのテストを更新する
1. アプリのビューを更新する
1. アプリのコントローラーを更新する
1. アプリのモデルを更新する
### 2)より
1. ActiveStorageのインストールとストレージの設定
1. mini_magicのgem追加
1. paperclipのgemを外す
1. モデルにActiveStorageの設定をする
1. 元データをActiveStorageのレコードに再登録する
1. Viewの更新
1. default_url対応(active_storageにはdefault_urlが無いので...)
