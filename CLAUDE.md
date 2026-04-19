# プロジェクト概要

HTML / Sass(SCSS) / Vanilla JS による静的Webサイト制作のベースコード。
フレームワークは使用しない。

## ファイル構成

```
BEM_base/
├── index.html
└── assets/
    ├── css/style.css        # Sassのコンパイル先（直接編集しない）
    ├── sass/style.scss      # スタイルの編集はここだけ
    ├── js/main.js
    └── img/
```

## CSS設計：BEM

クラス命名はBEMに従う。

```
Block: .block
Element: .block__element
Modifier: .block--modifier または .block__element--modifier
```

- Block名はセクション名や機能名をケバブケースで付ける（例: `.hero`, `.features-card`）
- JSで操作する状態クラスは `.is-active`, `.is-open`, `.is-fixed` などのstateクラスを使う
- JSフックが必要な要素には `.js-` プレフィックスを付ける（例: `.js-accordion`）

## Sass変数（style.scssで定義済み）

### ブレークポイント（モバイルファースト）

```scss
sm: 600px
md: 768px   // スマホ・PCの主な分岐点
lg: 900px
xl: 1230px
```

使い方: `@include mq(md) { ... }`

### レイアウト

```scss
$pc-inner: 1240px
$pc-sidePadding: 100px
$sp-sidePadding: 15px
$sp-inner: 345px
$header-height-sp: 62px
$header-height-pc: 93px
```

### カラー

```scss
$color-text: #333333
$color-main: #2d3a69
$color-bg: #fdfdfd
$accent-color: #ff9e40
```

### フォント

```scss
$ff-ja: "Noto Sans JP", sans-serif
$ff-m: 500
```

## Figmaデザインをコードに変換する際のルール

- Figmaで確認した色・サイズはできる限り既存の変数に対応させる
- 既存変数にない値は新しい変数として `style.scss` の変数セクションに追加してから使う
- FigmaのレイヤーやコンポーネントのNameをBEMのBlock名の参考にする
- スペーシングはFigmaの実測値をそのまま使う（remではなくpxで記述）
- フォントサイズはSP値をベースに記述し、PC値を `@include mq(md)` 内に書く

## JavaScript

- ライブラリ: GSAP（CDN読み込み済み）
- アニメーション・DOM操作はすべて `main.js` に記述
- `DOMContentLoaded` イベント内で処理を書く
- jQuery は使用しない

## コーディング規則

- CSSは `style.scss` の末尾「本題のCSS」コメント以降に追記する
- コンパイルコマンド: `npm run sass:watch`
- HTMLは日本語（lang="ja"）
- 新規セクションを追加する場合はHTMLとSassを同時に作成する
