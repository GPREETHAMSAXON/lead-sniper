# 🎯 Lead Sniper — GitHub High-Value Lead Tracker

**Yellow.ai — Automation Intern Assignment 1**

An automated n8n workflow that monitors GitHub repository stargazers, identifies high-value leads, generates AI-powered sales pitches, and sends rich notifications to Discord.

---

## 🏗️ Workflow Architecture

```
┌──────────────┐    ┌──────────────────┐    ┌────────────────────┐
│  Poll Every  │───▶│ Fetch Stargazers  │───▶│ Enrich User Profile│
│  5 Minutes   │    │ (GitHub API)      │    │ (/users/{username})│
└──────────────┘    └──────────────────┘    └─────────┬──────────┘
                                                      │
                                                      ▼
┌──────────────┐    ┌──────────────────┐    ┌────────────────────┐
│   Send to    │◀───│ Generate AI Sales │◀───│ Filter High-Value  │
│   Discord    │    │ Pitch (Groq/Llama)│    │ Leads (>100 / >50) │
└──────────────┘    └──────────────────┘    └────────────────────┘
```

### Node-by-Node Breakdown

| # | Node | Purpose |
|---|------|---------|
| 1 | **Poll Every 5 Minutes** | Schedule trigger that kicks off the workflow at regular intervals |
| 2 | **Fetch Stargazers** | Calls GitHub API to get recent stargazers of `n8n-io/n8n` repo |
| 3 | **Enrich User Profile** | For each stargazer, fetches full profile via `/users/{username}` |
| 4 | **Filter High-Value Leads** | Passes only users with >100 followers OR >50 public repos |
| 5 | **Generate AI Sales Pitch** | Uses Groq/Llama 3.3 70B to create a 1-sentence outreach pitch |
| 6 | **Send to Discord** | Posts a rich embed notification with lead details and AI pitch |

---

## 🚀 Quick Start

### Prerequisites

- **n8n** (Cloud or Desktop) → [n8n.io](https://n8n.io)
- **Groq API Key** (free) → [console.groq.com](https://console.groq.com)
- **Discord Webhook URL** → Channel Settings → Integrations → Webhooks

### Setup

1. Open n8n → Import `workflow.json`
2. In **"Generate AI Sales Pitch"** node → Replace `YOUR_GROQ_API_KEY_HERE` with your Groq API key
3. In **"Send to Discord"** node → Replace `YOUR_DISCORD_WEBHOOK_URL_HERE` with your Discord webhook URL
4. Click **Test Workflow** to run

---

## 🔍 Filter Logic

The workflow identifies "High-Value Leads" using two criteria (OR logic):

- **Followers > 100** — Indicates influence and reach in the developer community
- **Public Repos > 50** — Indicates active contribution and technical depth

Users meeting either threshold are passed to the AI pitch generator. All others are filtered out.

---

## 🤖 AI Sales Pitch Generation

The workflow uses **Groq (Llama 3.3 70B Versatile)** to analyze each lead's Bio and Company fields and generate a contextual 1-sentence sales pitch.

**Prompt strategy:**
- System message defines the role (sales outreach assistant) with strict output format
- User message provides the lead's profile data (name, bio, company, followers, repos)
- Temperature set to 0.7 for creative but focused output
- Fallback message used if AI generation fails

---

## 🛡️ GitHub API Rate Limit Handling

### Strategies Implemented

1. **User-Agent Header**: Every request includes `User-Agent: LeadSniper-n8n-Bot` as required by GitHub
2. **Pagination Control**: `per_page=5` limits results per cycle, keeping total calls to ~6 per run
3. **Polling Interval**: 5-minute intervals = ~72 calls/hour, within unauthenticated limits
4. **Accept Header**: `application/vnd.github.v3.star+json` returns `starred_at` timestamps for future deduplication

### Production Recommendations

- Add GitHub Personal Access Token (5,000 requests/hour)
- Use conditional requests with ETags (`If-None-Match` header)
- Monitor `X-RateLimit-Remaining` headers for dynamic throttling
- Implement deduplication cache for processed usernames

---

## 📸 Sample Discord Output

The Discord notification includes:
- User avatar thumbnail
- Name and company
- Follower and repo stats
- Bio
- AI-generated sales pitch
- Direct link to GitHub profile

---

## 📄 Files

| File | Description |
|------|-------------|
| `workflow.json` | n8n workflow (importable) — replace API keys before use |
| `LOGIC_LOG.md` | Detailed documentation on rate limit handling |
| `README.md` | This file |

---

## 📄 License

MIT
