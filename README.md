# newsletter-skill

A configurable Claude Skill for producing a recurring vertical-industry newsletter — any topic, any language, any output. Built and battle-tested over 19+ weekly issues of a real Chinese-language FinTech newsletter, then generalized so anyone can point it at their own industry.

一個可設定的 Claude Skill，用來產製任何垂直產業的定期週報——任何主題、任何語言、任何輸出格式。經過 19 期以上中文 FinTech 週報的實戰打磨後，重新設計成任何人都可以套用到自己產業的通用框架。

**See it in action / 實際範例：** [fintechinsight.substack.com/p/fintech-01](https://fintechinsight.substack.com/p/fintech-01)

---

## What this does / 這個 Skill 做什麼

Tell Claude "do this week's newsletter" and it will:
1. Fetch your configured news sources + run supplementary searches
2. Pick the top stories by your own priority rules
3. Draft a full issue in your chosen language and structure
4. Generate a Markdown file, an HTML preview, and a 1200×630 cover image
5. *(optional)* Log the issue to a Notion database

跟 Claude 說「做本週週報」，它就會：
1. 抓取你設定的新聞來源 + 執行補充搜索
2. 依你的優先順序規則篩選出最重要的新聞
3. 用你選擇的語言和結構撰寫完整一期內容
4. 產出 Markdown 檔案、HTML 預覽、以及 1200×630 封面圖
5. *（可選）* 把這期記錄到 Notion 資料庫

**The topic is never hardcoded.** This repo ships with FinTech as the working example, but the Skill itself has no opinion about your industry — Web3, AI infrastructure, climate tech, real estate, ESG investing, anything works.

**主題從不寫死在 Skill 裡。** 這個 repo 用 FinTech 作為範例展示，但 Skill 本身對你的產業沒有任何預設立場——Web3、AI 基礎設施、氣候科技、房地產、ESG 投資，什麼主題都可以套用。

---

## Quick start / 快速開始

1. Download `skills/newsletter.skill` and install it in your Claude environment (Claude Code, Claude Desktop, or wherever Skills are supported in your setup).
2. Say "do this week's newsletter" (or your language's equivalent) for the first time.
3. The Skill notices you have no config yet and walks you through 5 short setup questions — newsletter name, topic, sources, output style, and whether you want Notion logging. Takes about 5 minutes.
4. From then on, just trigger it weekly and it reads your saved config.

1. 下載 `skills/newsletter.skill` 並安裝到你的 Claude 環境（Claude Code、Claude Desktop，或任何支援 Skills 的設定）。
2. 第一次說「做本週週報」（或你語言中對應的說法）。
3. Skill 會發現你還沒有設定，引導你完成 5 個簡短的設定問題——週報名稱、主題、新聞來源、輸出風格，以及是否要記錄到 Notion。大約 5 分鐘。
4. 之後每週直接觸發即可，Skill 會讀取你已儲存的設定。

No Notion account? No problem — just say no at setup, and the Skill will only ever produce files.

沒有 Notion 帳號？沒問題——設定時回答「不要」即可，Skill 就只會單純產出檔案。

---

## Repo structure

```
newsletter-skill/
├── README.md
├── LICENSE
├── CHANGELOG.md
├── skills/
│   └── newsletter.skill/SKILL.md   # the Skill itself
├── config/
│   ├── setup.md                    # what setup asks, for reference
│   ├── my-config.example.md        # copy this and fill in your own
│   └── sources.example.md          # editable source list — add/remove freely
├── docs/
│   ├── GUIDE.md
│   └── FAQ.md
└── examples/
    ├── covers/                     # issue 01 and issue 18 covers — see the evolution
    └── newsletters/                # issue 01 and issue 18 full markdown
```

---

## Customizing sources / 自訂新聞來源

`config/sources.example.md` is just a Markdown table — add a row, delete a row, point it at any site. Nothing is fixed. See the file for an example of swapping FinTech sources for climate-tech sources in two minutes.

`config/sources.example.md` 就是一個 Markdown 表格——新增一行、刪除一行、指向任何網站都可以。沒有任何來源是固定的。檔案裡有把 FinTech 來源換成氣候科技來源的範例，兩分鐘就能改完。

---

## License

MIT — use it, fork it, adapt it for your own newsletter. See `LICENSE`.

MIT 授權——歡迎使用、fork、改作成你自己的週報。詳見 `LICENSE`。

---

## Credits

Built by Kenneth, a Web3 consultant based in Singapore, while running [拆解 FinTech](https://fintechinsight.substack.com), a twice-weekly Chinese-language FinTech newsletter.
