# OSM payment:* タグジェネレーター

日本の店舗で利用できる支払い方法を選び、OpenStreetMap（OSM）で使う
`payment:*`タグを生成するブラウザー向けツールです。

各支払いタグの詳しい説明は[Key:payment:*](https://wiki.openstreetmap.org/wiki/JA:Key:payment:*)
を、日本のキャッシュレス決済については[日本のキャッシュレス決済](https://wiki.openstreetmap.org/wiki/JA:日本のキャッシュレス決済)
を参照してください。

## 使い方

1. 支払い方法のボタンを押して、対応状況を選択します。ボタンを押すたびに「yes」、
   「no」、未選択の順に切り替わります。
2. 必要に応じてプリセットや出力オプションを選びます。
3. 画面下部の「タグをコピー」を押し、生成されたタグをコピーします。

## 主な機能

- 現金、カード、交通系IC、電子マネー、QR・バーコード決済に対応
- よく使う支払い方法をまとめて選べるプリセット
- クレジットカードの個別ブランドを選んだとき、`payment:credit_cards=yes`を
  自動で追加するオプション
- `payment:others=no`を出力に追加するオプション

公衆電話向けに`payment:telephone_cards`も選択できます。このタグは`amenity=telephone`
の公衆電話に追加するものです。詳しくは[公衆電話のタグ付け](https://wiki.openstreetmap.org/wiki/JA:Tag:amenity=telephone)
を参照してください。

生成されたタグをOpenStreetMapに登録する前に、店舗の実際の対応状況と
タグの内容が正しいことを確認してください。

## 実行方法

このツールは静的なWebページです。インストールやビルドは不要で、
`index.html`をブラウザーで開くと利用できます。クリップボードへのコピーは、
ブラウザーの制限によりHTTPSで開いたページで利用できる場合があります。

## ライセンス

MIT License。詳細は[`LICENSE`](LICENSE)を参照してください。
