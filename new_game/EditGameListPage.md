# ゲーム集の編集方法

ゲーム集（/games/）に、新しくゲームを追加する方法を説明する。

## 新しくタグを挿入する

`<dl>`と`</dl>`で囲まれた部分の一番上に、以下のコードを挿入する。

```html
<dt>{game title}</dt>
<dd><a href="/{grade}/{new_game}" aria-label="{game title}をプレイ"><img src="images/{grade}/{new_game}.webp" alt="{game title}のプレイ画面"></a></dd>
<dd>ゲームの説明</dd>
<dd class="weak">ゲーム制作についてなど追加の説明があれば</dd>
<dd>推奨環境などあれば</dd>
<dd class="link"><a href="/{grade}/{new_game}">{game title}をプレイ</a></dd>
```

`{game title}`にはゲームのタイトルを、`<dd>`タグは適宜追加したり削除したりしながらゲームの説明を、`<a>`タグの`/{grade}/{new_game}`にはゲームのページへのリンクをそれぞれ入力する。

また、ゲームのプレイ画面などを表示する場合は、1つ目の`<dd>`タグの`images/{grade}/{new_game}.webp`の部分に画像へのパスを入力する。画像を表示しない場合はこの`<dd>`タグは削除する。

[ゲームのページを作成する方法に戻る](AddNewGamePage)