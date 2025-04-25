# ファイル構造

```
.
├── README.md
│
├── favicon.ico
├── bukken_logo.webp
│
├── default.css
├── format.css
│
├── robots.txt
│
│
├── index.html (/default.css /style.css)
├── style.css
├── OGP_image.jpg
├── thumbnail.jpg
│
├── big_poster_ch.webp
│
├── _config.yml
│
├── works
│   ├── images
│   │   └── bukken_logo.webp
│   ├── index.html (/default.css /format.css /works/style.css)
│   └── style.css
│
├── games
│   ├── images
│   │   └── ...
│   ├── index.html (/default.css /format.css /games/style.css)
│   ├── style.css
│   ├── OGP_image.jpg
│   └── thumbnail.jpg
│
└── sitemap
    ├── index.html (/default.css /sitemap/style.css)
    └── style.css
```

主要なファイル以外は省略している。

## サイト全体に関係するファイル

```
.
├── README.md
│
├── favicon.ico
├── bukken_logo.webp
│
├── default.css
├── format.css
│
├── robots.txt
│
│
└── _config.yml
```

[ファイルについての説明](TopFiles)

## トップページに関するファイル

```
.
├── index.html (/default.css /style.css)
├── style.css
├── OGP_image.jpg
└── thumbnail.jpg
```

## 学年別ページ一覧に関するファイル

```
.
└── works
    ├── images
    │   └── bukken_logo.webp
    ├── index.html (/default.css /format.css /works/style.css)
    └── style.css
```

imagesフォルダには期ごとのイメージ画像が入る。イメージ画像のファイル名は分かりやすいよう、卒業期の番号から始めること。

新しく期のページを作成した際は、このページも更新する。更新方法は[学年ごとページ一覧の編集方法](EditGradeListPage)を参照。

## ゲーム一覧に関するファイル

```
.
└── games
    ├── images
    │   └── ...
    ├── index.html (/default.css /format.css /games/style.css)
    ├── style.css
    ├── OGP_image.jpg
    └── thumbnail.jpg
```

部活についてよりも、ゲームのプレイに興味がある人向けに作成したページ。

ゲームを作成したときは、このページも更新することを推奨する。

## サイトマップに関するファイル

```
.
└── sitemap
    ├── index.html (/default.css /sitemap/style.css)
    └── style.css
```

新しくページを作成した場合はこのページも更新すること。

サイトマップは順序なしリストを使ってサイト構造を記述するだけであるから、ページの更新方法について詳しい説明は記載しない。