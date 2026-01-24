# /default.css の説明

```css
body {
    font-family: 'Noto Sans JP', 'BIZ UDGothic', 'メイリオ', 'Meiryo', 'Meiryo UI', sans-serif;
    color: #333333;
    line-height: 1.5;
}

:root {
    interpolate-size: allow-keywords;
}

img {
    object-fit: contain;
    max-width: 100%;
}

button, input, textarea {
    font-family: inherit;
    color: inherit;
    font-size: inherit;
}

button, details summary {
    cursor: pointer;
}

:fullscreen {
    background-color: white;
}
```

## body

### font-family

フォントを設定する。

基本的には一番最初に記述したNoto Sans JPが使用されるが、デバイスにフォントがインストールされていない場合は、記述された順に別のフォントを使用する。最後の`sans-serif`はサンセリフ体（ゴシック体）を意味し、記述されたフォントが全てインストールされていなかった場合、サンセリフ体を使用することを意味する。

### color

文字色を設定する。

文字色は真っ黒ではなく、少し薄い色を用いることが推奨されている。ファイルでは`#333333`を指定している。

### line-height

行間を設定する。

狭すぎると読みづらくなる。デフォルトよりはやや広めかもしれない。

## :root

### interpolate-size

これを`allow-keywords`に設定すると、`transition`などで内在サイズ（Intrinsic size）やパーセント値を用いたアニメーションができる。（内在サイズは`auto`など。）

2025年2月現在、主要なブラウザーでも対応していないところがあるので、使用する際には注意。

## img

### object-fit

ページに画像を挿入し、cssで高さや幅を設定した際、画像のアスペクト比を変更せず、画像全体が表示されるように設定している。

### max-width

画像が画面からはみ出すことがないよう、最大幅を指定している。これにより、画像がはみ出しそうになると、画像が縮小される。

## button, input, textarea

`<button>`タグ、`<input>`タグ、`<textarea>`タグでは、最初の設定のままではフォント設定が継承されない（`<body>`タグに対して設定したフォント通りにならない）ので、継承するように設定している。

## button, details summary

### cursor

カーソルを`<button>`タグ上や`<summary>`タグ上にのせたとき、カーソルの形状が変化するようにしている。設定を戻す場合は、`auto`を設定しなおすとよい。

## :fullscreen

### background-color

要素をフルスクリーンで表示したとき、デフォルトでは背景が黒色になるので、白色に設定している。

[ファイル構造に戻る](FileStructure)