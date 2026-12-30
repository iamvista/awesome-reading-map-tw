# 参与分享

谢谢你愿意让这座书柜更丰富。任何爱读书的网友与作者都可以参与，不需要会写程式。

1. **推荐一本好书**：[开推荐表单](https://github.com/iamvista/awesome-reading-map-tw/issues/new?template=recommend-book.yml)，写书名、作者与一两句推荐理由。
2. **分享你的读书心得**：[开心得表单](https://github.com/iamvista/awesome-reading-map-tw/issues/new?template=share-review.yml)，附上已公开的心得网址。
3. **回报失效连结或错字**：[开 issue](https://github.com/iamvista/awesome-reading-map-tw/issues/new)，或直接开 PR。
4. **不使用 GitHub**：到 https://www.vista.tw/contact 写信寄来同样的资料；出版社请用 https://www.vista.tw/publishers 。

第一次分享的人，维护者会替你建立分享者页面；你的名称、介绍与网站以你提供的为准，日后可随时要求修改或撤下。

## 收录标准

**推荐好书**

- 说得出这本书能帮读者解决什么问题，或适合在什么处境下读。
- 以繁体中文版为主；外文书请附原文书名。
- 不收盗版、不收网路上免费流传的扫描档连结。

**读书心得**

- 心得是你自己写的，公开可读、不用付费或登入就看得到全文。
- 有自己的观点或实践，不是只把目录或书摘复制一遍。
- 出版社邀稿、业配或推荐序都可以收，但要在心得里揭露；地图上会标示「推荐序」。
- 作者自己的著作不列入书架，会放在你的分享者页面并注明是个人著作；欢迎作者多分享读其他书的心得。

我们不依交情决定收谁：符合标准就收。

## 只推荐一本书的填写示范

不用写心得，填两句话就能上架。下面是填写示范，内容仅供参考，不是实际投稿：

- 书名：《原子习惯》
- 原文书名（选填）：Atomic Habits
- 作者：詹姆斯・克利尔
- 推荐理由：把大目标拆成每天两分钟的小动作，适合总是三分钟热度、想养成运动或阅读习惯的人。
- 书架：07 自我成长、习惯与心态
- 你的显示名称：小书虫

目前管理、阅读、人文书架的书较少，这几类的推荐特别欢迎。

## 资料格式

想直接开 PR 的话，资料都在 `data/`，改完跑一次建置。

`data/books.json`：一本书一笔。

```json
{
  "id": "book-kebab-id",
  "title": "书名（不含《》）",
  "subtitle": "副标题，没有就省略",
  "originalTitle": "外文书的原文书名，选填，中文原着省略",
  "isbn": "繁体中文版 ISBN，选填",
  "author": "作者，译本写原作者中文译名",
  "publisher": "繁体中文版出版社，例如 商周出版",
  "shelves": ["growth"],
  "featured": false
}
```

`originalTitle` 与 `isbn` 都是选填：有填就会显示在书架页（书名后的括号是原文书名），没填不影响建置。

`data/reviews.json`：一篇心得或推荐一笔，用 `book` 对应书的 id。

```json
{
  "book": "book-kebab-id",
  "contributor": "分享者 slug",
  "type": "review",
  "url": "https://心得完整网址",
  "date": "2026-12-01",
  "summary": "一句话说明这本书能帮读者什么，40 字内"
}
```

`type` 可用：`review`（读书心得）、`foreword`（推荐序）、`reading-group`（读书会纪录）、`talk`（讲座与访谈）、`excerpt`（书摘）、`recommend`（只推荐、没有心得网址）。

`data/contributors.json`：一位分享者一笔。

```json
{
  "slug": "contributor-slug",
  "name": "显示名称",
  "site": "https://你的网站",
  "siteName": "网站名称",
  "intro": "一两句介绍",
  "ownBooks": [
    { "title": "书名（不含《》）", "url": "https://书籍介绍网址", "paidEbook": true }
  ]
}
```

`siteName` 选填，有填时分享者页面会显示站名并连到 `site`，没填就直接显示网址。

`ownBooks` 选填，个人著作只会出现在分享者页面，不上书架。可以像上面逐本列出书名与网址，付费电子书加上 `"paidEbook": true`，页面会注明，但不写价格；也可以只填一个著作列表的网址（字串）。

书架 id 见 `data/shelves.json`；谈阅读方法、不针对单一本书的文章放 `data/essays.json`。`featured: true` 会排在书架最前面，并可能出现在首页。

## 用字规范

- 正体中文、台湾用语：写「台」不写「台」（书名原文用「台」者照原文），「批次」不写「批量」。
- 中文句子使用全形标点，中英文之间留一个半形空格。
- 一句话介绍写具体收获，不写「神器」「必读」「秒懂」这类夸大用语。

## 本机检查

```bash
npm ci
node scripts/build.mjs          # 由 data/ 产生各页
node scripts/build.mjs --check  # 只比对，CI 用
node scripts/lint-zh.mjs        # 用字检查
```

`shelves/`、`contributors/`、`zh-CN/`、`BOOKS.md`、`AUTHORS.md`、`PUBLISHERS.md`、`CONTRIBUTORS.md`、`ON-READING.md` 与 README 的标记区块都是产生档，请改 `data/` 后重跑，不要手改。
