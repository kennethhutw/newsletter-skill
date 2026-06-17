# Setup Guide / 設定指南

This Skill walks you through setup automatically the first time you use it — you don't need to read this file to get started. It's here for reference if you want to understand or manually edit your config.

此 Skill 會在你第一次使用時自動引導你完成設定——不需要先讀這份文件才能開始用。這份文件是給想要理解或手動編輯設定的人參考。

---

## What gets asked

| Step | What it covers | Example answer |
|---|---|---|
| 1. Basic info | Newsletter name, platform URL, audience, cadence | "拆解 FinTech", weekly, founders & investors |
| 2. Industry & scope | Topic, geography, language | FinTech, Asia-first, Chinese |
| 3. Sources | Which sites to fetch, extra search queries | See `sources.example.md` |
| 4. Output | Cover color, story count, structure | Orange gradient, 5 stories |
| 5. Notion (optional) | Whether to log issues to a database | Yes/No + data source ID |

---

## Editing your config later

Just open `config/my-config.md` and edit directly — no need to re-run the whole setup conversation. Common edits:

- **Add a news source**: add a row to the sources table
- **Change the topic entirely**: rewrite section 2 and the sources list — everything else (structure, output format) carries over
- **Turn Notion on/off**: flip the "Enabled" field in section 5
- **Switch language**: change section 2's language field; the Skill will draft in that language going forward

---

## Notion setup (if you want it)

If you enable Notion logging, you'll need:
1. A Notion database (the Skill can help you create one via the Notion connector if it's available in your environment)
2. The data source ID for that database
3. Property names you want populated (date, issue number, headlines, hashtags, etc.)

If you don't want this, just answer "no" at setup — the Skill will never touch Notion and will only ever produce the `.md`, `.html`, and cover image files.
