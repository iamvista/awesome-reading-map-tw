# 参加と共有のしかた

この本棚をより豊かにしようと思ってくださり、ありがとうございます。本好きの方や著者の方なら、どなたでも参加できます。プログラミングの知識は必要ありません。

1. **良書を推薦する**：[推薦フォームを開き](https://github.com/iamvista/awesome-reading-map-tw/issues/new?template=recommend-book.yml)、書名、著者、一言二言の推薦理由を書いてください。
2. **読書感想を共有する**：[感想フォームを開き](https://github.com/iamvista/awesome-reading-map-tw/issues/new?template=share-review.yml)、公開済みの感想の URL を添えてください。
3. **リンク切れや誤字を報告する**：[issue を作成する](https://github.com/iamvista/awesome-reading-map-tw/issues/new)か、直接 PR を送ってください。
4. **GitHub を使わない場合**：同じ内容を https://www.vista.tw/contact からメールでお送りください。出版社の方は https://www.vista.tw/ja/publishers をご利用ください。

初めて共有してくださった方には、管理者が投稿者ページを作成します。お名前、紹介文、サイトはご本人から提供いただいた内容に従い、あとからいつでも修正や削除を依頼できます。

## 掲載基準

**良書の推薦**

- その本が読者のどんな問題を解決するのか、どんな状況で読むとよいのかを説明できること。
- 繁体字中国語版を基本とします。外国語の本は原書名を添えてください。
- 海賊版や、ネット上で無料で出回っているスキャンデータへのリンクは掲載しません。

**読書感想**

- ご自身が書いた感想で、有料登録やログインなしで全文を読めるものに限ります。
- 自分なりの視点や実践が含まれていること。目次や抜き書きを写しただけのものは掲載しません。
- 出版社からの依頼原稿、タイアップ記事、推薦文も掲載できますが、感想の中でその旨を開示してください。マップ上では「推薦文」と表示します。
- 著者ご自身の著作は本棚には載せず、投稿者ページに本人の著作であることを明記して掲載します。ほかの本の感想もぜひ共有してください。

付き合いの深さで掲載を決めることはありません。基準を満たしていれば掲載します。

## データ形式

直接 PR を送る場合、データはすべて `data/` にあります。編集後にビルドを一度実行してください。

`data/books.json`：一冊につき一件。

```json
{
  "id": "book-kebab-id",
  "title": "書名（《》は付けない）",
  "subtitle": "副題。なければ省略",
  "author": "著者。翻訳書は原著者の中国語表記",
  "publisher": "繁体字中国語版の出版社（例：商周出版）",
  "shelves": ["growth"],
  "featured": false
}
```

`data/reviews.json`：感想または推薦一件につき一件。`book` で本の id と対応させます。

```json
{
  "book": "book-kebab-id",
  "contributor": "投稿者の slug",
  "type": "review",
  "url": "https://感想の完全なURL",
  "date": "2026-12-01",
  "summary": "この本が読者の何に役立つかを一文で。40字以内"
}
```

`type` に使える値：`review`（読書感想）、`foreword`（推薦文）、`reading-group`（読書会レポート）、`talk`（講演・インタビュー）、`excerpt`（抜き書き）、`recommend`（推薦のみで感想の URL なし）。

本棚の id は `data/shelves.json`、投稿者のデータは `data/contributors.json` にあります。読書の方法を語り、特定の一冊を扱わない記事は `data/essays.json` に入れます。`featured: true` の本は本棚の先頭に並び、トップページに表示されることもあります。

`data/` の中身は中国語で書きます。日本語の書名、著者名、一言の要約は `i18n/*.ja.json` にあり、日本語版のページはそこから生成されます。

## 用字の決まり（中国語データ）

- 正体字中国語、台湾の用語を使います。「台」ではなく「臺」と書きます（原題が「台」の書名はそのまま）。「批量」ではなく「批次」と書きます。
- 中国語の文には全角の句読点を使い、中国語と英数字の間には半角スペースを一つ入れます。
- 一言の要約には具体的に得られることを書き、「神器」「必読」「秒でわかる」のような大げさな言葉は使いません。

## ローカルでの確認

```bash
npm ci
node scripts/build.mjs          # data/ から各ページを生成
node scripts/build.mjs --check  # 比較のみ（CI 用）
node scripts/lint-zh.mjs        # 用字チェック
```

`shelves/`、`contributors/`、`zh-CN/`、`en/` と `ja/` の生成ページ、`BOOKS.md`、`AUTHORS.md`、`PUBLISHERS.md`、`CONTRIBUTORS.md`、`ON-READING.md`、README のマーカー区間はすべて生成ファイルです。直接編集せず、`data/` や `i18n/` を編集してから再実行してください。
