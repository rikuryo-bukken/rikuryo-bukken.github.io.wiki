# Unityのビルド・テスト方法

Unityで制作したゲームをWebGLとして公開するときの注意点をまとめる。すでにゲームをテストしようとしていて、うまくいっていない場合は、[トラブルシューティング](#トラブルシューティング)を参照。

## ゲームのビルド方法

ゲームの圧縮方法に注意が必要である。詳しくは、[圧縮されたビルドとサーバーの設定（外部サイト）](https://docs.unity3d.com/ja/2020.1/Manual/webgl-deploying.html)も参照すること。

ゲームをビルドする前に、Project Settingsを開き、PlayerからWebGLを選択して下にスクロールし、Publishing Settingsを開く。

以下の画像のようにCompression FormatをDisabledに設定して、再びビルドすると、ゲームがプレイできるようになるはずである。

![設定画面で、Compression FormatがDisabledに設定されている。](HowToBuildAndTestGame-disabled.png)

また、以下の画像のようにDecompression Fallbackのチェックボックスをチェックしてからビルドしても、ゲームがプレイできるようになるはずである。

![設定画面で、Decompression Fallbackがチェックされている。Compression FormatはBrotliに設定されている。](HowToBuildAndTestGame-fallback.png)

![設定画面で、Decompression Fallbackがチェックされている。Compression Formatはgzipに設定されている。](HowToBuildAndTestGame-fallback2.png)

## ゲームのテスト方法

ゲームをテストするためには、localhostでサーバーを立てる必要がある。

詳しい方法は、[ローカルテストサーバーを用意するには（外部サイト）](https://developer.mozilla.org/ja/docs/Learn_web_development/Howto/Tools_and_setup/set_up_a_local_testing_server)を参照するとよい。

VSCodeを使用して、拡張機能を用いる方法が最も簡単だろう。拡張機能は、「Live Preview」や「Preview on Web Server」、「Live Server」がある。

[ゲームのページを作成する方法に戻る](AddNewGamePage)

## トラブルシューティング

ゲームをテストしようとして以下のように表示された場合は、ゲームのテスト方法に誤りがある。[ゲームのテスト方法](#ゲームのテスト方法)を参照すること。

![Failed to download fileと表示されている。](HowToBuildAndTestGame-file.png)

ゲームをテストしたときに以下のように表示された場合は、ゲームのビルド設定を変更する必要がある。[ゲームのビルド方法](#ゲームのビルド方法)を参照すること。

![Unable to parse Buildと表示されている。画像は圧縮形式にBrotliを選択した場合。](HowToBuildAndTestGame-brotli.png)

![Unable to parse Buildと表示されている。画像は圧縮形式にgzipを選択した場合。](HowToBuildAndTestGame-gzip.png)

[ゲームのページを作成する方法に戻る](AddNewGamePage)