# 參與分享

謝謝你願意讓這座書櫃更豐富。任何愛讀書的網友與作者都可以參與，不需要會寫程式。

1. **推薦一本好書**：[開推薦表單](https://github.com/iamvista/awesome-reading-map-tw/issues/new?template=recommend-book.yml)，寫書名、作者與一兩句推薦理由。
2. **分享你的讀書心得**：[開心得表單](https://github.com/iamvista/awesome-reading-map-tw/issues/new?template=share-review.yml)，附上已公開的心得網址。
3. **回報失效連結或錯字**：[開 issue](https://github.com/iamvista/awesome-reading-map-tw/issues/new)，或直接開 PR。
4. **不使用 GitHub**：到 https://www.vista.tw/contact 寫信寄來同樣的資料；出版社請用 https://www.vista.tw/publishers 。

第一次分享的人，維護者會替你建立分享者頁面；你的名稱、介紹與網站以你提供的為準，日後可隨時要求修改或撤下。

## 收錄標準

**推薦好書**

- 說得出這本書能幫讀者解決什麼問題，或適合在什麼處境下讀。
- 以繁體中文版為主；外文書請附原文書名。
- 不收盜版、不收網路上免費流傳的掃描檔連結。

**讀書心得**

- 心得是你自己寫的，公開可讀、不用付費或登入就看得到全文。
- 有自己的觀點或實踐，不是只把目錄或書摘複製一遍。
- 出版社邀稿、業配或推薦序都可以收，但要在心得裡揭露；地圖上會標示「推薦序」。
- 作者自己的著作不列入書架，會放在你的分享者頁面並註明是個人著作；歡迎作者多分享讀其他書的心得。

我們不依交情決定收誰：符合標準就收。

## 只推薦一本書的填寫示範

不用寫心得，填兩句話就能上架。下面是填寫示範，內容僅供參考，不是實際投稿：

- 書名：《原子習慣》
- 原文書名（選填）：Atomic Habits
- 作者：詹姆斯・克利爾
- 推薦理由：把大目標拆成每天兩分鐘的小動作，適合總是三分鐘熱度、想養成運動或閱讀習慣的人。
- 書架：07 自我成長、習慣與心態
- 你的顯示名稱：小書蟲

目前管理、閱讀、人文書架的書較少，這幾類的推薦特別歡迎。

## 資料格式

想直接開 PR 的話，資料都在 `data/`，改完跑一次建置。

`data/books.json`：一本書一筆。

```json
{
  "id": "book-kebab-id",
  "title": "書名（不含《》）",
  "subtitle": "副標題，沒有就省略",
  "originalTitle": "外文書的原文書名，選填，中文原著省略",
  "isbn": "繁體中文版 ISBN，選填",
  "author": "作者，譯本寫原作者中文譯名",
  "publisher": "繁體中文版出版社，例如 商周出版",
  "shelves": ["growth"],
  "featured": false
}
```

`originalTitle` 與 `isbn` 都是選填：有填就會顯示在書架頁（書名後的括號是原文書名），沒填不影響建置。

`data/reviews.json`：一篇心得或推薦一筆，用 `book` 對應書的 id。

```json
{
  "book": "book-kebab-id",
  "contributor": "分享者 slug",
  "type": "review",
  "url": "https://心得完整網址",
  "date": "2026-12-01",
  "summary": "一句話說明這本書能幫讀者什麼，40 字內"
}
```

`type` 可用：`review`（讀書心得）、`foreword`（推薦序）、`reading-group`（讀書會紀錄）、`talk`（講座與訪談）、`excerpt`（書摘）、`recommend`（只推薦、沒有心得網址）。

`data/contributors.json`：一位分享者一筆。

```json
{
  "slug": "contributor-slug",
  "name": "顯示名稱",
  "site": "https://你的網站",
  "siteName": "網站名稱",
  "intro": "一兩句介紹",
  "ownBooks": [
    { "title": "書名（不含《》）", "url": "https://書籍介紹網址", "paidEbook": true }
  ]
}
```

`siteName` 選填，有填時分享者頁面會顯示站名並連到 `site`，沒填就直接顯示網址。

`ownBooks` 選填，個人著作只會出現在分享者頁面，不上書架。可以像上面逐本列出書名與網址，付費電子書加上 `"paidEbook": true`，頁面會註明，但不寫價格；也可以只填一個著作列表的網址（字串）。

書架 id 見 `data/shelves.json`；談閱讀方法、不針對單一本書的文章放 `data/essays.json`。`featured: true` 會排在書架最前面，並可能出現在首頁。

## 用字規範

- 正體中文、臺灣用語：寫「臺」不寫「台」（書名原文用「台」者照原文），「批次」不寫「批量」。
- 中文句子使用全形標點，中英文之間留一個半形空格。
- 一句話介紹寫具體收穫，不寫「神器」「必讀」「秒懂」這類誇大用語。

## 本機檢查

```bash
npm ci
node scripts/build.mjs          # 由 data/ 產生各頁
node scripts/build.mjs --check  # 只比對，CI 用
node scripts/lint-zh.mjs        # 用字檢查
```

`shelves/`、`contributors/`、`zh-CN/`、`BOOKS.md`、`AUTHORS.md`、`PUBLISHERS.md`、`CONTRIBUTORS.md`、`ON-READING.md` 與 README 的標記區塊都是產生檔，請改 `data/` 後重跑，不要手改。
