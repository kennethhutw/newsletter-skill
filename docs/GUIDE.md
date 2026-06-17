# Guide / 使用指南

## What you get each issue / 每期會產出什麼

- A `.md` file — the source-of-truth draft, ready to paste into Substack, Ghost, or any Markdown-based publishing tool
- An `.html` file — a styled preview you can open directly in a browser
- A `.png` cover image (1200×630) — sized for social sharing and Substack's cover slot
- *(optional)* A new page in your configured Notion database, logging the issue's metadata

每期會產出：
- 一個 `.md` 檔案——可直接貼到 Substack、Ghost 或任何支援 Markdown 的發布工具
- 一個 `.html` 檔案——可在瀏覽器直接打開預覽的排版版本
- 一張 1200×630 封面 PNG——適合社群分享和 Substack 的封面欄位
- *（可選）* 在你設定的 Notion 資料庫新增一筆記錄

---

## Changing topics later / 之後更換主題

Say you've been running a FinTech newsletter and want to pivot to AI infrastructure. You don't need a new Skill — just tell Claude you want to update your config, and walk through Setup Steps 2–3 again (topic, scope, sources). Steps 1, 4, and 5 (basic info, output style, Notion) usually don't need to change.

假設你一直在做 FinTech 週報，現在想轉向 AI 基礎設施。你不需要新的 Skill——只需要跟 Claude 說你想更新設定，重新走一次 Step 2–3（主題、範圍、來源）。Step 1、4、5（基本資料、輸出風格、Notion）通常不需要改。

---

## Tips for good source lists / 挑選新聞來源的建議

- Mix general industry trade press with region-specific outlets — this is what made the biggest visible quality jump in the original FinTech newsletter (see issue 01 vs. issue 18 in `examples/`)
- Prefer sources that publish frequently (daily or near-daily) over ones that publish monthly roundups — your supplementary search queries can catch the gaps
- If a source consistently 403s or returns stale results, just remove it — the Skill will quietly fall back to search either way

- 混合通用產業媒體和區域性媒體——這是原始 FinTech 週報最大的可見品質躍升來源（比較 `examples/` 裡的第 01 期和第 18 期）
- 優先選擇更新頻率高（每日或近乎每日）的來源，而不是月度彙整類的媒體——你的補充搜索查詢可以補上空隙
- 如果某個來源持續 403 或回傳過時內容，直接移除即可——Skill 無論如何都會安靜地用搜索補上

---

## Working with the Notion integration / 使用 Notion 整合

If you enable Notion logging, decide upfront what properties matter to you. The original FinTech newsletter logged: issue number, publish date, the 5 headlines, hashtags, a one-line theme summary, the filename, and a status field (draft → published). You don't need all of these — start minimal and add properties later if you find yourself wanting them.

如果你啟用 Notion 記錄，先想清楚哪些屬性對你重要。原始 FinTech 週報記錄的欄位是：期數、發布日期、5 大標題、Hashtag、一句話主題摘要、檔名、以及狀態欄位（草稿→已發布）。你不需要全部都要，可以先從最簡單的開始，之後想要再加。
