# Android Studio: コマンドラインからエミュレーター起動

ある日突然エミュレーターからアプリが正しく動作しなくなった -> ネットに繋がらない。

下記のようにコマンドラインからエミュレーターを起動する事で問題解消した。

```
$cd [Android sdkへのパス]/emulator (~/Library/Android/sdk/emulator/とか)
$./emulator -avd Pixel_3a_API_29 -dns-server 8.8.8.8
```