# FAQ

**Q: Do I need a Notion account?**
No. Notion logging is fully optional — answer "no" during setup (or leave `Enabled: No` in your config) and the Skill will never attempt to use it.

**Q: 我需要 Notion 帳號嗎？**
不需要。Notion 記錄完全是可選的——設定時回答「不要」即可（或在你的設定檔裡保持 `Enabled: No`），Skill 就永遠不會嘗試使用它。

---

**Q: Can I use this for a non-FinTech newsletter?**
Yes — the example in this repo happens to be FinTech because that's what it was built for originally, but nothing in the Skill itself references FinTech. Topic, sources, and language all come from your config.

**Q: 可以用在非 FinTech 的週報嗎？**
可以——這個 repo 用 FinTech 作範例只是因為它最初是為此而建的，但 Skill 本身完全沒有寫死任何 FinTech 相關內容。主題、來源、語言全部來自你的設定檔。

---

**Q: What if a source site blocks fetching (403, paywall, etc.)?**
The Skill silently skips it and relies on `web_search` to fill the gap. You don't need to do anything, though you may want to eventually remove a consistently-blocked source from your list.

**Q: 如果某個來源網站擋住抓取怎麼辦（403、付費牆等）？**
Skill 會安靜地跳過，並用 `web_search` 補上空隙。你不需要做任何事，不過如果某個來源持續被擋，你可能想之後把它從清單移除。

---

**Q: How do I change the issue numbering if I'm starting mid-series (e.g. importing an existing newsletter)?**
Edit the "Issue tracking" table at the bottom of your `my-config.md` to reflect your actual last issue number — the Skill reads from there.

**Q: 如果我是從現有週報中途開始用這個 Skill，怎�么調整期數？**
編輯你的 `my-config.md` 底部的「期數追蹤」表格，填入你實際的最後一期期數——Skill 會從那裡讀取。

---

**Q: Can multiple people share one config?**
Yes, if you're collaborating on the same newsletter — just share the `config/my-config.md` file (e.g. via a shared repo or drive) so everyone's instance reads the same settings.

**Q: 多人可以共用一份設定嗎？**
可以，如果你們在合作同一份週報——只要共享 `config/my-config.md` 檔案（例如透過共用 repo 或雲端硬碟），讓每個人的實例都讀取同一份設定即可。
