# サイト全体に関するファイル
```
.
├── README.md
│
├── favicon.ico
├── bukken_logo.webp
│
├── default.css
├── format.css
├── styleForGame.css
│
└── robots.txt
```

## favicon.ico 、 bukken_logo.webp

物理研究部のロゴ。

特に、favicon.icoはサイト全体のファビコンとして使用されている。

## default.css

フォントの設定など、サイト内の全ページに適用するスタイルファイル。

見た目に関してはほとんど変更していないので、期ごとのページでも読み込んでおくと良いと思うが、別に設定したい場合は使用しなくてよい。

設定内容について詳しく知りたい場合は[default.cssの説明](DefaultCss)を参照。

## format.css

このファイルをページで読み込むと、ページの右側（画面の幅が小さいスマホなどでは下）にサイドバーを設置し、角が丸い四角で縁取るなどのデザインが可能。

htmlでの記述方法などは[format.cssの説明](FormatCss)を参照。