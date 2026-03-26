# Daily AI Newsletter

**n8n Workflow ID:** `dfRNKF3wqu6ivGcP`
**Status:** Inactive (must be activated before use)
**Nodes:** 16
**Schedule:** 8:00 AM daily (cron: `0 8 * * *`)
**LLM:** GPT-4o-mini (OpenAI)

---

## Overview

A fully automated morning newsletter that runs every day at 8 AM. It fetches the top 3 articles from 4 AI news RSS feeds in parallel, summarizes each article with GPT-4o-mini, and sends a styled HTML email to a configured recipient.

Zero manual intervention required once configured and activated.

### What it does
1. Triggers automatically at 8:00 AM every morning
2. Fetches top 3 articles from each of 4 RSS feeds simultaneously
3. Tags each article with its source name
4. Merges all 12 articles into a single prompt
5. Sends the full article list to GPT-4o-mini with instructions to write 2–3 sentence summaries and format everything as an HTML email
6. Sends the finished HTML newsletter via Gmail

---

## News Sources

| Source | RSS Feed URL | Coverage |
|--------|-------------|----------|
| **TechCrunch** | `https://techcrunch.com/feed/` | AI startups, funding, product launches |
| **VentureBeat** | `https://venturebeat.com/category/ai/feed/` | Business + technical AI journalism |
| **The Verge** | `https://www.theverge.com/rss/index.xml` | Consumer AI and tech news |
| **ArXiv cs.AI** | `https://arxiv.org/rss/cs.AI` | Latest academic AI research papers |

---

## Architecture

```
[Schedule Trigger — 8am daily]
    ├──→ [RSS TechCrunch] → [Tag TC — limit 3]  ─┐
    ├──→ [RSS VentureBeat] → [Tag VB — limit 3]  ├──→ [Merge TC+VB] ─┐
    ├──→ [RSS The Verge] → [Tag Verge — limit 3] ┤                    ├──→ [Merge All]
    └──→ [RSS ArXiv AI] → [Tag ArXiv — limit 3]  ┘──→ [Merge V+A]  ──┘
                                                              ↓
                                                    [Format Prompt — Code]
                                                              ↓
                                                    [LLM Chain — chainLlm]
                                                       ↑ ai_languageModel
                                                    [OpenAI Chat Model]
                                                              ↓
                                                    [Send Newsletter — Gmail]
```

**Why 3 Merge nodes?** n8n's Merge node supports only 2 inputs per instance. Three chained Merge nodes combine the 4 parallel feeds: Merge 1 joins TC+VB, Merge 2 joins Verge+ArXiv, Merge 3 combines both pairs.

---

## Node Configurations

### 1. Schedule Trigger
| Property | Value |
|----------|-------|
| **Type** | `n8n-nodes-base.scheduleTrigger` |
| **Version** | 1.3 |
| **Cron Expression** | `0 8 * * *` |
| **Human Readable** | Every day at 8:00 AM |

**To change the time:**
Update the cron expression in the node. Examples:
- `0 7 * * 1-5` — 7:00 AM weekdays only
- `0 9 * * *` — 9:00 AM daily
- `0 6 * * 1` — 6:00 AM every Monday

---

### 2–5. RSS Feed Read Nodes (×4)
| Node Name | Feed URL | Version |
|-----------|----------|---------|
| RSS TechCrunch | `https://techcrunch.com/feed/` | 1.2 |
| RSS VentureBeat | `https://venturebeat.com/category/ai/feed/` | 1.2 |
| RSS The Verge | `https://www.theverge.com/rss/index.xml` | 1.2 |
| RSS ArXiv AI | `https://arxiv.org/rss/cs.AI` | 1.2 |

**Type:** `n8n-nodes-base.rssFeedRead`
**No credentials required** — all feeds are public.

**Notes:**
- Each RSS node returns all available items from the feed (often 10–50)
- The subsequent Code (Tag) node slices to the top 3
- RSS feeds are fetched fresh on each execution — you always get today's articles

---

### 6–9. Code Nodes: Tag + Limit (×4)
**Type:** `n8n-nodes-base.code` v2
**Mode:** `runOnceForAllItems`

Each Code node does two things:
1. Adds a `source` field to each article (e.g., `"TechCrunch"`)
2. Slices to the top 3 articles (`.slice(0, 3)`)

**Output fields per article:**
```json
{
  "source": "TechCrunch",
  "title": "Article headline",
  "link": "https://...",
  "description": "Article excerpt or summary"
}
```

**Fallback chain for description:** `contentSnippet` → `content` → `summary` → `""` (handles different RSS feed schemas)

---

### 10–12. Merge Nodes (×3)
| Node Name | Inputs | Version |
|-----------|--------|---------|
| Merge TC-VB | Tag TechCrunch (index 0) + Tag VentureBeat (index 1) | 3.2 |
| Merge Verge-ArXiv | Tag The Verge (index 0) + Tag ArXiv AI (index 1) | 3.2 |
| Merge All | Merge TC-VB (index 0) + Merge Verge-ArXiv (index 1) | 3.2 |

**Mode:** `append` — items are concatenated in order, preserving source tags.

---

### 13. Code: Format Prompt
**Type:** `n8n-nodes-base.code` v2
**Mode:** `runOnceForAllItems`

Aggregates all 12 tagged articles into a single prompt string for the LLM. Output:

```json
{
  "input": "You are a professional tech newsletter writer. Today is Wednesday, March 25, 2026.\n\nBelow are today's top AI news articles...\n\n[1] SOURCE: TechCrunch\nTITLE: ...\nLINK: ...\nSNIPPET: ...\n\n[2] SOURCE: VentureBeat\n..."
}
```

**Why a Code node here?** The LLM Chain reads from `$json.input`. Using a Code node to build the full prompt gives complete control over formatting, article ordering, and prompt wording without relying on template variables.

---

### 14. LLM Chain
| Property | Value |
|----------|-------|
| **Type** | `@n8n/n8n-nodes-langchain.chainLlm` |
| **Version** | 1.9 |
| **Prompt** | `={{ $json.input }}` |

The full prompt instructs GPT to:
- Write 2–3 sentence summaries per article in its own words
- Group articles by source with bold section headings
- Format each article with: bold title as a hyperlink, summary, "Read more →" link
- Use inline CSS (dark header `#1a1a2e`, white body, light gray cards `#f5f5f5`, Arial font)
- Include a footer: "Powered by n8n + OpenAI"
- Output **only** valid HTML — no markdown, no code fences

**Output field:** `text` (the generated HTML email content)

---

### 15. OpenAI Chat Model
| Property | Value |
|----------|-------|
| **Type** | `@n8n/n8n-nodes-langchain.lmChatOpenAi` |
| **Version** | 1.3 |
| **Model** | `gpt-4o-mini` |
| **Responses API** | `false` |
| **Connection** | `ai_languageModel` port on LLM Chain |

---

### 16. Gmail: Send Newsletter
| Property | Value |
|----------|-------|
| **Type** | `n8n-nodes-base.gmail` |
| **Version** | 2.2 |
| **Resource** | `message` |
| **Operation** | `send` |
| **To** | `YOUR_EMAIL@gmail.com` ← **update this** |
| **Subject** | `🤖 Daily AI News — {{ $now.format('MMMM D, YYYY') }}` |
| **Email Type** | `html` |
| **Body** | `={{ $json.text }}` |

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| n8n instance | Self-hosted or cloud, must be running at 8 AM |
| OpenAI API key | For GPT-4o-mini summarization |
| Gmail OAuth2 | To send email |

---

## Setup Instructions

### Step 1 — Set the recipient email
1. Open the `Send Newsletter` (Gmail) node
2. Update the `sendTo` field from `YOUR_EMAIL@gmail.com` to your actual email address

### Step 2 — Add credentials
| Node | Credential Type |
|------|----------------|
| `OpenAI Chat Model` | OpenAI API |
| `Send Newsletter` | Gmail OAuth2 |

To add Gmail OAuth2:
1. In n8n, go to **Settings → Credentials → New**
2. Search for "Gmail OAuth2"
3. Follow the Google OAuth flow to grant n8n access to your Gmail

### Step 3 — Test the workflow
1. Click **"Test workflow"** in the top menu to run it manually
2. Check your inbox for the newsletter email (may take 2–3 minutes due to LLM processing)
3. Verify the HTML renders correctly and articles are properly summarized

### Step 4 — Activate
Toggle the workflow to **Active** — it will now run automatically every morning at 8 AM.

---

## Email Output Example

```html
<!-- Subject: 🤖 Daily AI News — March 25, 2026 -->

[Dark header: "🤖 Daily AI News" + date]

[TechCrunch]
OpenAI Releases GPT-5 with Improved Reasoning
Summary: OpenAI announced GPT-5 today, featuring significantly enhanced...
[Read more →]

[VentureBeat]
...

[Footer: "Powered by n8n + OpenAI"]
```

---

## Customization

### Change the sending time
In the `Schedule Trigger` node, update the cron expression.

### Add or remove news sources
To **add a source:**
1. Add a new `RSS Feed Read` node with the feed URL
2. Add a new `Code (Tag + Limit)` node with the source name
3. Add a new `Merge` node chaining into `Merge All`

To **remove a source:**
1. Delete the RSS + Code nodes for that source
2. Update the affected Merge node to use the remaining inputs

### Change the number of articles per source
In each Tag+Limit Code node, change `.slice(0, 3)` to your desired count (e.g., `.slice(0, 5)` for 5 articles).

### Send to multiple recipients
In the `Send Newsletter` node, add multiple emails to `sendTo` separated by commas:
```
newsletter@company.com, team@company.com
```

### Change the newsletter style
The LLM prompt controls the HTML output. Edit the prompt in the `Format Prompt` Code node to change colors, layout, or tone. The current color scheme:
- Header: `#1a1a2e` (dark navy)
- Body: `#ffffff` (white)
- Cards: `#f5f5f5` (light gray)
- Font: Arial

### Use a different LLM
Replace the `OpenAI Chat Model` sub-node with:
- `lmChatAnthropic` for Claude
- `lmChatGoogleGemini` for Gemini
- `lmChatOllama` for local models (Llama, Mistral, etc.)

---

## Cost Estimate

| Component | Approximate Cost |
|-----------|-----------------|
| GPT-4o-mini (12 articles/day, ~2000 tokens/run) | ~$0.001/day (~$0.30/year) |
| Gmail API | Free |
| RSS feeds | Free |

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| No email received | Check Gmail credential and `sendTo` address; check spam folder |
| Empty newsletter / no articles | One or more RSS feeds may be down — check individually |
| HTML rendering broken | The LLM occasionally adds markdown fences; increase specificity in the prompt: "Output ONLY raw HTML, no backticks, no \`\`\`html" |
| Workflow fails at 8 AM | Ensure n8n is running at that time (use `pm2` or systemd for auto-start) |
| ArXiv articles show technical titles | Acceptable — ArXiv is a research feed. Remove it if you prefer only news sources |
| Rate limit from OpenAI | Reduce article count or upgrade OpenAI API tier |

---

## Keeping n8n Running at 8 AM

For the schedule to work reliably, n8n must be running at 8 AM. Recommended setup for a local machine:

```bash
# Install pm2
npm install -g pm2

# Start n8n with pm2
pm2 start n8n --name n8n

# Save and enable auto-start on boot
pm2 save
pm2 startup
```

---

## Known Limitations

- **n8n must be running** at the scheduled time — no catch-up mechanism for missed runs
- **RSS content quality varies** — some feeds (e.g., The Verge) only provide article excerpts, not full text. The LLM summarizes what's available
- **ArXiv papers** have highly technical titles/abstracts — the LLM will simplify them, but they may still be less accessible than news articles
- **HTML rendering** depends on the LLM's output consistency — occasionally the model may add unwanted wrapping
