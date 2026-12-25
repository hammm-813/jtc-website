# 株式会社JTC コーポレートサイト（リニューアル試作版）

プレビュー：https://hammm-813.github.io/jtc-website/

## お知らせの更新方法

お知らせは `news.json` に書いてあり、保存すると1〜2分でサイトに反映されます。

1. GitHubでこのリポジトリを開き、`news.json` を開く
2. 右上の鉛筆マーク（Edit this file）を押す
3. 先頭の `[` のすぐ下に、次の5行をコピーして貼り付け、中身を書き換える

```
  {
    "date": "2027-01-10",
    "category": "お知らせ",
    "title": "ここにタイトル",
    "body": "ここに本文",
    "url": ""
  },
```

4. 右上の「Commit changes」を押す

- `date`：日付（年-月-日）。新しい順に自動で並びます
- `category`：お知らせ／VENIHANA／HOT CHICKEN GANG／バズりの窓口／SATSUMA ISHIN PROJECT など
- `url`：詳しいページがあればURL、なければ `""` のまま
- 消すときは、そのお知らせの `{` から `},` までを削除します
- 文字はすべて `"` で囲み、お知らせ同士は `,` で区切ります。間違えるとお知らせが表示されなくなるので、保存後にサイトを確認してください

## ファイル

- `index.html`：トップページ
- `venihana.html` `hotchicken.html` `buzz.html` `satsuma.html`：事業ごとのページ
- `news.json`：お知らせ
- `img/`：写真・ロゴ　`video/`：動画
