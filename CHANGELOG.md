# Changelog

## v1.0.0 — 2026-06-17

Initial public release.

- Generalized the topic-specific FinTech newsletter Skill into a configurable framework
- Added 5-step guided setup (basic info, scope, sources, output, optional Notion)
- Made Notion logging fully optional — Skill never touches Notion unless explicitly configured
- Made the source list user-editable via `config/sources.example.md`
- Added bilingual (EN/ZH) README and docs
- Included two real example issues (issue 01 and issue 18) showing the output's evolution over ~2 months of weekly use, including the addition of Asia-focused sources between those two issues

---

## Origin

This Skill started as a private tool generating a twice-weekly Chinese-language FinTech newsletter, [拆解 FinTech](https://fintechinsight.substack.com). After 19+ issues, it was generalized for public release so other people running their own vertical newsletters could use the same workflow.
