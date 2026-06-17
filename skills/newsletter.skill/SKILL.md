---
name: newsletter
description: Generate a recurring vertical-industry newsletter (default topic configurable — FinTech, Web3, AI, real estate, ESG, etc). Reads user config from config/my-config.md to determine topic, sources, language, and output settings. If no config exists, walks the user through first-time setup before generating. Triggers when the user says "do this week's newsletter", "generate the newsletter", "write this week's issue", or similar phrases referencing their recurring newsletter. Notion logging is optional and only runs if configured.
---

# Newsletter Skill (Generic, Configurable)

A reusable Skill for producing a recurring vertical-industry newsletter — fetch sources, draft content, generate a Markdown + HTML + cover image, and (optionally) log to Notion. The topic, sources, language, and output style are all driven by a config file you set up once.

This Skill ships with **FinTech as the example default**, but every part of it is meant to be replaced for your own vertical.

---

## First run: no config found

Before doing anything else, check whether `config/my-config.md` exists in the user's workspace.

**If it does not exist**, do not generate a newsletter yet. Instead, say something like: "Looks like this is your first time — let's set up your newsletter in about 5 minutes," then walk through the 5 setup steps below conversationally (one or two questions at a time, not a giant form). After each answer, confirm understanding before moving to the next step. At the end, write the answers into `config/my-config.md` using the template in `config/my-config.example.md`, then proceed to generate the first issue.

**If it exists**, read it and skip straight to generation.

### Setup Step 1 — Basic info
- Newsletter name (e.g. "拆解 FinTech" / "Decoding FinTech")
- Publishing platform / URL (e.g. a Substack URL) — optional, used only in the footer links
- Target audience (e.g. "founders and investors")

### Setup Step 2 — Industry & scope
- Core industry/topic (default: FinTech — but this can be anything: Web3, AI infrastructure, real estate, ESG investing, climate tech, etc.)
- Geographic focus (global / Asia-first / a specific region)
- Language (Chinese / English / bilingual)

### Setup Step 3 — News sources
- Confirm or edit the default source list (see `config/sources.example.md`). The user can add or remove any site at any time — this list is never fixed.
- Any extra search queries they want included every week (e.g. region-specific or sub-topic queries)

### Setup Step 4 — Output settings
- Cover image accent color (default: orange gradient #FF6B2B → #FF9A00 — fully replaceable)
- Newsletter structure: how many top stories (default 5), whether to include a quick-hits section, whether to include a "one-line takeaway" closer

### Setup Step 5 — Notion (optional)
- Ask: "Do you want each issue logged to a Notion database? (yes/no)"
- If yes: ask for the Notion data source ID and the property names to use (or offer to create a simple database via the Notion tool if connected)
- If no: skip entirely — the Skill will only ever produce files, never touch Notion

Write the finished config to `config/my-config.md`. From this point on, every generation reads from that file.

---

## Trigger phrases (once configured)

- "do this week's newsletter" / "做本週週報"
- "generate the newsletter" / "幫我生成週報"
- "this week's issue" / "出本期週報"
- Any short phrase clearly referring to the recurring newsletter set up in `my-config.md`

---

## Generation steps

### Step 1 — Fetch sources

Read the source list from `config/my-config.md` (falls back to `config/sources.example.md` if the user never edited it). Fetch all listed sources in parallel, plus run the configured supplementary search queries with `web_search`, substituting the current month/year.

If a source 403s or fails, silently skip it and rely on search instead — don't bother the user with fetch errors.

### Step 2 — Select top stories

From everything fetched, select the top N stories (N from config, default 5), prioritized in this order:
1. Industry-shaping impact (regulation, major funding, M&A, new licenses)
2. Clear actionable insight for the target audience
3. Matches the configured geographic focus
4. Freshness (prefer the last 7 days)
5. Coverage diversity — don't let all 5 stories be the same sub-topic

Also pick 4–6 secondary items for a quick-hits section.

### Step 3 — Draft each story

Use this structure per story (language per config):

```
## [emoji] [number]｜[headline]

[2–3 sentences: what happened, key numbers, source]

**Why it matters:**
[2–3 sentences: industry significance, the signal it sends]

**For builders:** [1–2 sentences of concrete, actionable insight for the target audience]
```

Emoji guide (adapt freely to the configured topic):
- 🏦 Core institutions / incumbents
- 🏛️ Regulation / policy / licensing
- 💰 Funding / investment / IPO
- ⚡ Infrastructure / technology
- 🦄 Valuation milestones
- 🤖 AI applied to the topic
- 🌍 Regional/international angle
- 📱 Consumer product angle

### Step 4 — Assemble the full document

```markdown
# [Newsletter name]｜Issue [XX]

**[Date]** · [Cadence] for [target audience]

---

> [2–3 sentence summary tying together the throughline(s) across this week's stories]

---

## [emoji] 01｜[headline]
[content]

---
[... repeat for each top story ...]
---

## 📌 Quick hits

- **[topic]** [one line]
- ...

---

## 📊 One-line takeaway

> **"[one sharp sentence capturing the week's signal]"**

---

*Published [cadence] · Sources: [list configured sources]*

*⚠️ This is informational analysis, not investment advice.*

---

**Enjoyed this issue?** Forward it to one person who'd find it useful.

[Subscribe]([platform URL from config]) · [Past issues]([platform URL from config])

---

#[hashtags from config or derived from topic]
```

### Step 5 — Generate HTML + cover image

Use the existing HTML template and SVG cover-generation approach (see the example outputs in `examples/` for the exact look). The accent color and fonts come from config. Output both an `.html` preview and a `.png` cover (1200×630) alongside the `.md`.

> If creating files, check whether a relevant document/image-generation skill is already loaded in this environment and prefer it over hand-rolling HTML/SVG from scratch.

### Step 6 — Notion logging (only if configured)

If `my-config.md` has Notion enabled, create a page in the configured database with the issue's metadata (date, issue number, headlines, hashtags, theme). If Notion is not configured, skip this step entirely — do not mention Notion at all.

### Step 7 — Output

Filename format: `YYYYMMDD_[NewsletterSlug]_Issue[XX].md` (or the localized equivalent per config).

Output path: wherever the environment's output directory is (e.g. `/mnt/user-data/outputs/`).

Present the `.md`, `.html`, and cover `.png` to the user.

---

## Issue numbering

Look at previously generated filenames or the user's stated issue count to determine the next number. If genuinely ambiguous, ask once: "What issue number is this?" Default to 01 for a brand new newsletter.

---

## Style rules (adapt per config language)

- Tone: knowledgeable friend, not academic
- Be concrete: specific numbers ("15 million users") not vague claims ("a lot of users")
- No filler conclusions ("this matters a lot") without explaining *why*
- Quote no more than ~15 words verbatim from any single source; paraphrase the rest
- Keep each top story to roughly 150–250 words (or the CJK equivalent length)

---

## FAQ

**A source 403s or is unreachable?** Skip it, rely on search, don't mention it to the user.

**Fewer than N good stories this week?** Widen the search window to ~10 days, or add a short trend-analysis item to fill the slot.

**User wants to edit one story after generation?** Edit just that section and re-output the full file under the same filename.

**User wants to add/remove a source or hashtag?** Edit `config/my-config.md` directly — changes apply from the next generation onward.

**User wants to change the topic entirely (e.g. switch from FinTech to climate tech)?** Re-run setup Step 2–3 and update `my-config.md` — nothing else in this Skill needs to change.
