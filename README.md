# APA 7th Citation Skill for Claude Code

A Claude Code skill (`/apa7`) that formats academic citations following **APA 7th Edition** rules, adapted for **Traditional Chinese (zh-TW)** academic writing with the **NTU Library Chinese edition** (台大圖書館 APA 7th 中文版).

## Features

- Bilingual support: English + Traditional Chinese citations
- Covers all major reference types: journals, books, book chapters, theses, websites, videos, social media, conference papers
- In-text citation formatting (narrative & parenthetical)
- Flags missing required fields (DOI, page numbers, etc.)
- Follows NTU Library / 林雍智 APA 7th Chinese adaptation
- Integrates with the `zhtw-mcp` proofreading tool

## Installation

Copy `SKILL.md` to your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/apa7
cp SKILL.md ~/.claude/skills/apa7/
```

Restart Claude Code, then invoke with `/apa7`.

## Usage

Invoke `/apa7` and provide the paper information:

```
/apa7

Wood, D., Bruner, J. S., & Ross, G., 1976, The Role of Tutoring in Problem Solving,
Journal of Child Psychology and Psychiatry, vol 17, issue 2, pages 89-100
```

Claude will return:

```
【參考書目格式】
Wood, D., Bruner, J. S., & Ross, G. (1976). The role of tutoring in problem solving.
Journal of Child Psychology and Psychiatry, 17(2), 89–100.

【文內引用格式】
敘述型：Wood 等人（1976）
括號型：(Wood et al., 1976)

【缺少資訊】
- DOI（若有，請補上）
```

## Reference Types Supported

| Type | Language |
|------|----------|
| Journal article | EN / ZH |
| Book (single/multi-author) | EN / ZH |
| Book chapter with editor | EN / ZH |
| Translated book | ZH |
| Thesis (unpublished) | EN / ZH |
| Conference paper / poster | EN / ZH |
| Webpage / website | EN / ZH |
| YouTube / video | EN / ZH |
| Social media post | EN / ZH |
| Podcast | ZH |

## APA 7th Key Rules (Quick Reference)

**English**
- Journal name & volume: *italics*
- Article title: sentence case (only first word + proper nouns capitalized)
- DOI: `https://doi.org/` prefix required
- 21+ authors: list first 19, `…`, then last author
- No "Retrieved from" for stable URLs

**Traditional Chinese (台大圖書館版)**
- Full-width punctuation: （年份）。標題。
- Author separator: 、（middle dot for Chinese names）
- 3+ authors in-text: 第一作者等（年份）
- Book chapters: `載於 編者（編），書名（頁X–X）`
- Translated works: `（原著出版年：XXXX）`
- Unpublished thesis: `［未出版之碩士論文］`

## Source

Style rules extracted from:
- *APA Publication Manual* (7th ed., 2020)
- 台灣大學圖書館《APA 7th 中文版 ntulib》（2024年2月修訂）
- 林雍智《教育學門論文寫作格式指引：APA格式第七版之應用》

## License

MIT License — free to use, adapt, and share.
