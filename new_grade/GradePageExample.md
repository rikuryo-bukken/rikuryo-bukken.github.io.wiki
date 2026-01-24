# 期のページの例

期のトップページの作成例を以下に説明する。ページ作成の際に参考にしてもよいし、全然違うデザインにしてもよい。

以下に示したサイトの構成は、[サイトのテンプレート（GitHub）](https://github.com/rikuryo-bukken/site-template)にあるので、同じ構成にする場合は利用するとよい。

下部ページを作る際には、[format.css](FormatCss)を用いてデザインが揃ったページを作ることができる。

## index.html
```html
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{grade}期 | 北野高校物理研究部</title>
    <link rel="icon" href="/favicon.ico">
    <meta name="description" content="北野高校物理研究部{grade}期公式サイトです。当サイトでは、物理研究部{grade}期の活動内容や制作物を公開しています。物理研究部は、ゲーム制作など、プログラミングを中心に、情報に関連する制作を自由に行っています。">
    <link rel="stylesheet" href="./default.css">
    <link rel="stylesheet" href="./format.css">
    <link rel="stylesheet" href="./style.css">
</head>
<body>
    <div id="main_contents">
        <div id="contents">
            <h1>{grade}期</h1>
            <ul>
                <li>
                    <details name="works">
                        <summary class="toggleButton">コンテンツ名</summary>
                        <div>
                            <section>
                                <p>説明</p>
                            </section>
                            <a class="to_nextPage" href="ページのパス">
                                <p>Go to Page</p>
                            </a>
                        </div>
                    </details>
                    <div class="moving_img">
                        <img src="画像のパス" alt="">
                    </div>
                </li>
            </ul>
        </div>
    </div>
    <div id="sub_contents">
        <nav id="pager">
            <ol>
                <li><a href="/">トップページ</a></li>
                <li><a href="/works/">期ごと一覧</a></li>
            </ol>
            <ul>
                <li><a href="/games/">ゲーム集</a></li>
                <li><a href="/sitemap/">サイトマップ</a></li>
            </ul>
        </nav>
    </div>
</body>
</html>
```

`{grade}`は卒業期の番号に置き換える。

`<ul>`タグ内は、以下の要素を複製して挿入する。コンテンツ名、説明、ページのパス、画像のパス、`alt`属性は適切なものに置き換える。

```html
<li>
    <details name="works">
        <summary class="toggleButton">コンテンツ名</summary>
        <div>
            <section>
                <p>説明</p>
            </section>
            <a class="to_nextPage" href="ページのパス">
                <p>Go to Page</p>
            </a>
        </div>
    </details>
    <div class="moving_img">
        <img src="画像のパス" alt="">
    </div>
</li>
```

## default.css
(/default.cssをコピー)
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

## format.css
(/format.cssをコピー)
```css
body {
    margin: 0;
    background-color: darkcyan;

    display: flex;
    flex-direction: row;
    flex-wrap: nowrap;
}
#main_contents {
    flex: 7;

    background-color: white;
}
#sub_contents {
    flex: 2;
    height: 100%;

    position: sticky;
    top: 0;
    z-index: 2;

    background-color: darkcyan;
}

#contents {
    margin: 2% 3%;
    padding: 3em;
    background-color: #dcffff;
    border-radius: 20px;
}

#pager {
    background-color: inherit;
    box-sizing: border-box;
    width: 100%;
    height: 100vh;
    padding: 10% 2em;
}

#pager ul, #pager ol {
    background-color: azure;
    border-radius: 10px;
    margin-top: 0;
    margin-bottom: 10%;
    list-style: none;
    padding: 0.1px 0;
    padding-left: 0;
}
#pager ul:last-child, #pager ol:last-child {
    margin-bottom: 0;
}

#pager ul li, #pager ol li {
    margin: 7px 0;
}

#pager ul li a, #pager ol li a {
    padding: 3px 5px;
    text-decoration: none;
}
#pager ul li a:link, #pager ol li a:link {
    color: #33007b;
}
#pager ul li a:visited, #pager ol li a:visited {
    color: #33007b;
}
#pager ul li a:active, #pager ol li a:active {
    color: #7b0000;
}


@media screen and (max-width: 959px) {
	body {
        display: flex;
        flex-direction: column;
    }

    #main_contents {
        flex: none;
    }
    #sub_contents {
        flex: none;
        height: auto;
    
        position: static;
    }
    #pager {
        height: auto;
        padding: 1.2em 2em;
    }
    #pager ul, #pager ol {
        margin-bottom: 15px;
    }

    #contents {
        padding: 5%;
    }
}
@media screen and (max-width: 480px) {
	#contents {
        padding: 2%;
    }
}
```

## style.css

```css
body {
    height: 100%;
    font-size: large;
}

ul {
    list-style: none;
    padding-left: 0;
}

body {
    overflow-x: hidden;
}
#main_contents {
    overflow: hidden;
}

@media (hover: hover) {
    #contents li details .toggleButton:hover {
        background-color: rgb(141, 235, 238);
        color: #000000;
        transition: 0.2s 0s all;
        transition-timing-function: ease-in;
    }

    #contents li details[open] .toggleButton:hover {
        background-color: #517C8A;
        color: #ffffff;
        transition: 0.2s 0s all;
        transition-timing-function: ease-in;
    }
}

#contents li details {
    background-color: #517C8A;
    margin-bottom: 3em;
    padding: 0.4em;
    border-width: 4px;
    width: 60%;
    height: 3em;
    border-color: #000000;
    transition: 0.2s 0s height;
    transition-timing-function: ease-in;
}

#contents li details summary {
    border: none;
    text-align: left;
    color: #ffffff;
    font-size: large;
    padding: 0.7em 4px;
    list-style: none;

    overflow: hidden;
    white-space: nowrap;
    text-overflow: ellipsis;

    cursor: pointer;
}

#contents li details[open] {
    background-color: rgb(141, 235, 238);

    height: auto;
    padding: 0.4em;
    border-width: 4px;
    width: 60%;
    border-color: #000000;
    transition: 0.2s 0s height;
    transition-timing-function: ease-in;
}

#contents li details[open] summary {
    color: #000000;
}

#contents li a {
    font: inherit;
    color: inherit;
    text-decoration: inherit;
}

#contents li p{
    margin-top: 0;
    margin-bottom: 0;
    
}

#contents li :hover p button {
    background-color: #8debee;
}

#contents li details div {
    background-color: #ffffff;
    display: flex;
    align-items: stretch;
}

#contents li details div section {
    flex: 7;

    padding: 5px;
    overflow-y: auto;
}

#contents li details div p {
    overflow: wrap;
}

#contents li details div a {
    flex: 3;
    background-image: linear-gradient(to right, rgba(0, 0, 0, 0) 50%, rgba(49, 170, 226, 0.9) 50%);
    background-position: 3px 0;
    background-size: 200% auto;
    transition: .3s;
    display: flex;
    align-items: center;
    justify-content: center;
}

#contents li details div a p {
    font-size: larger;
    text-align: center;
    color: #333333;
}

#contents li details div a:hover {
    background-position: -100% 0;
}

#contents li details div a:hover p {
    color: #ffffff;
}



.moving_img {
    z-index: 1;
    position: fixed;
    top: 0;
    bottom: 0;
    height: fit-content;
    margin: auto 0;
    left: calc((100vw * (7 / 9) * 0.03) + 3em + ((100vw * (7 / 9) * 0.96 - 6em) * 0.6) + 1rem);
}

.moving_img img {
    max-height: 60vh;
    object-fit: contain;
}

details ~ .moving_img img {
    transform: translateX(15vw);
    opacity: 0.0;
    transition: all 0.5s ease-in;
}
details[open] ~ .moving_img img {
    transform: translateX(0vw);
    opacity: 1.0;
    transition: all 0.5s ease-out;
}

#c0_pic {
    width: 40vw;
}


.weak {
    font-size: 0.8em;
    color: #808080;
}


@media screen and (max-width: 959px) {
    #sub_contents {
        flex: 1;
    }

    .moving_img {
        left: calc((100vw * 0.03) + (100vw * 0.96 * 0.05) + ((100vw * 0.96 - (100vw * 0.96 * 0.05) * 2) * 0.6) + 1rem);
    }
}

@media screen and (max-width: 480px) {
    #contents li details div {
        display: flex;
        flex-direction: column;
    }

    #contents li details div a {
        border-top: 2px solid #31aae2e6;
    }

    .moving_img {
        left: calc((100vw * 0.03) + (100vw * 0.96 * 0.02) + ((100vw * 0.96 - (100vw * 0.96 * 0.02) * 2) * 0.6) + 1rem);
    }
}
```

[期のページを作成する方法に戻る](AddNewGradePage)