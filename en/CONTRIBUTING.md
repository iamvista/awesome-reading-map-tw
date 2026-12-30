# Contributing

Thank you for helping make this bookshelf richer. Any reader or author who loves books can take part, and no coding is required.

1. **Recommend a good book**: [open the recommendation form](https://github.com/iamvista/awesome-reading-map-tw/issues/new?template=recommend-book.yml) and give the title, the author and a sentence or two on why you recommend it.
2. **Share your book review**: [open the review form](https://github.com/iamvista/awesome-reading-map-tw/issues/new?template=share-review.yml) with the link to your published review.
3. **Report a broken link or typo**: [open an issue](https://github.com/iamvista/awesome-reading-map-tw/issues/new), or send a pull request directly.
4. **Not on GitHub?** Email the same information via https://www.vista.tw/contact ; publishers can use https://www.vista.tw/en/publishers .

For first-time contributors, the maintainer will create your contributor page. Your name, introduction and website follow what you provide, and you can ask for changes or removal at any time.

The map is maintained in Traditional Chinese, and the English pages are translated from it. Submissions in English are welcome; the maintainer will add the Chinese entry.

## Inclusion criteria

**Recommending a book**

- You can say what problem the book helps readers solve, or in what situation it is worth reading.
- Traditional Chinese editions are preferred; for books translated from another language, please include the original title.
- No pirated copies and no links to scanned copies circulating online.

**Book reviews**

- You wrote the review yourself, and the full text is publicly readable without payment or login.
- It contains your own perspective or practice, not just a copy of the table of contents or excerpts.
- Reviews commissioned by publishers, sponsored posts and forewords are all welcome, but this must be disclosed in the review; the map labels forewords as "Foreword".
- An author's own books are not placed on the shelves; they are listed on your contributor page and marked as your own work. Authors are encouraged to share reviews of other books.

We don't decide what to include based on personal connections: if a submission meets the criteria, it goes in.

## Example: recommending just one book

No review needed; two sentences are enough. This is an example of how to fill in the form, not a real submission:

- Title: 《原子習慣》
- Original title (optional): Atomic Habits
- Author: 詹姆斯・克利爾 (James Clear)
- Why: It breaks big goals into two-minute daily actions, good for people who start strong and quit early and want to build an exercise or reading habit.
- Shelf: 07 Self-growth, habits and mindset
- Display name: a nickname is fine

The management, reading and humanities shelves are the thinnest right now, so recommendations in those areas are especially welcome.

## Data format

If you want to open a pull request directly, all data lives in `data/`. Run the build once after editing.

`data/books.json`: one entry per book.

```json
{
  "id": "book-kebab-id",
  "title": "Book title (without 《》)",
  "subtitle": "Subtitle, omit if none",
  "originalTitle": "Original title of a translated book, optional",
  "isbn": "ISBN of the Traditional Chinese edition, optional",
  "author": "Author; for translated books, the original author's name as rendered in Chinese",
  "publisher": "Publisher of the Traditional Chinese edition, e.g. 商周出版",
  "shelves": ["growth"],
  "featured": false
}
```

`originalTitle` and `isbn` are optional: when present they are shown on the Traditional Chinese shelf pages (the original title in parentheses after the title); when absent nothing changes and the build does not complain.

`data/reviews.json`: one entry per review or recommendation, linked to a book by its `book` id.

```json
{
  "book": "book-kebab-id",
  "contributor": "contributor slug",
  "type": "review",
  "url": "https://full-url-of-the-review",
  "date": "2026-12-01",
  "summary": "One sentence on what the book does for readers, within 40 Chinese characters"
}
```

Available `type` values: `review` (book review), `foreword` (foreword), `reading-group` (book club notes), `talk` (talk or interview), `excerpt` (excerpt), `recommend` (recommendation only, no review link).

`data/contributors.json`: one entry per contributor.

```json
{
  "slug": "contributor-slug",
  "name": "Display name in Chinese",
  "site": "https://your-website",
  "siteName": "Your site name",
  "intro": "One or two sentences in Chinese",
  "ownBooks": [
    { "title": "Book title without 《》", "url": "https://book-page", "paidEbook": true }
  ]
}
```

`siteName` is optional. When provided, the contributor page shows the site name linked to `site`; otherwise it shows the URL itself.

`ownBooks` is optional. A contributor's own books appear only on the contributor page, never on the shelves. List each book with its title and link as above, adding `"paidEbook": true` for a paid e-book (the page says so, but prices are not shown), or give a single URL string that points to a list of your books. Translated titles go in `ownBookTitles` in `i18n/contributors.en.json`, keyed by the book's URL.

Shelf ids are in `data/shelves.json`; articles about reading methods that are not about a single book go in `data/essays.json`. Books with `featured: true` are listed first on their shelf and may appear on the front page.

English translations live in `i18n/*.en.json` (shelves, contributors, book titles, review summaries and essays) and `i18n/README.en.md`. Missing translations only produce a warning, and the Chinese text is used instead.

## Style rules (for the Chinese data)

- Traditional Chinese with Taiwanese usage: write 「臺」 rather than 「台」 (keep 「台」 where a book's own title uses it), and 「批次」 rather than 「批量」.
- Use full-width punctuation in Chinese sentences, with a half-width space between Chinese and Latin text.
- One-line takeaways describe concrete benefits; avoid hype words such as 「神器」, 「必讀」 or 「秒懂」.

For English text, write plain, natural English and avoid hype in the same spirit.

## Local checks

```bash
npm ci
node scripts/build.mjs          # generate all pages from data/
node scripts/build.mjs --check  # compare only, used in CI
node scripts/lint-zh.mjs        # Chinese wording check
```

`shelves/`, `contributors/`, `zh-CN/`, the generated pages in `en/` and `ja/`, `BOOKS.md`, `AUTHORS.md`, `PUBLISHERS.md`, `CONTRIBUTORS.md`, `ON-READING.md` and the marked blocks in the READMEs are generated files. Edit `data/` or `i18n/` and rebuild instead of editing them by hand.
