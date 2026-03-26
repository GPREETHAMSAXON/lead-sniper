# Lead Sniper — Logic Log

**Assignment:** Yellow.ai Automation Intern — Assignment 1  
**Candidate:** G. Preetham Saxon  
**Date:** March 26, 2026

---

## Workflow Overview

The Lead Sniper is an automated n8n workflow that monitors GitHub repository stargazers, identifies high-value leads based on follower/repo count, generates AI-powered sales pitches, and sends formatted notifications to Discord.

### Workflow Nodes (6-step pipeline)

1. **Poll Every 5 Minutes** — Schedule trigger that runs the workflow at regular intervals
2. **Fetch Stargazers** — Calls GitHub API to get recent stargazers of the n8n-io/n8n repository
3. **Enrich User Profile** — For each stargazer, fetches their full GitHub profile via /users/{username}
4. **Filter High-Value Leads** — Passes only users with >100 followers OR >50 public repos
5. **Generate AI Sales Pitch** — Uses Groq/Llama 3.3 70B to generate a 1-sentence outreach pitch based on the user's bio and company
6. **Send to Discord** — Posts a rich embed notification to Discord with the lead's details and AI pitch

---

## How I Handled GitHub API Rate Limits

### The Problem

GitHub's REST API enforces rate limits:
- **Unauthenticated requests:** 60 requests per hour (very restrictive)
- **Authenticated requests (with token):** 5,000 requests per hour

For a polling workflow that runs every 5 minutes, each cycle makes 1 stargazer list call + N profile enrichment calls. At 12 cycles/hour with 5 stargazers each, that's ~72 requests/hour — exceeding the unauthenticated limit.

### My Approach

1. **User-Agent Header:** Every GitHub API request includes a `User-Agent: LeadSniper-n8n-Bot` header. GitHub requires this header and may reject requests without it. This is a best practice for API identification.

2. **Pagination Control:** The stargazer fetch uses `per_page=5` to limit results per poll cycle, reducing the number of subsequent enrichment calls. This keeps total API calls per cycle to ~6 (1 list + 5 profiles).

3. **Polling Interval:** Set to 5 minutes rather than continuous polling. This means 12 cycles/hour × 6 calls = ~72 calls/hour, which fits within authenticated limits and stays close to unauthenticated limits.

4. **Accept Header for Starred-At Timestamp:** Using `Accept: application/vnd.github.v3.star+json` returns the `starred_at` timestamp alongside user data. This enables future deduplication — we can track the last seen timestamp and only process new stars, avoiding redundant API calls.

### Recommendations for Production Scale

If this were deployed at production scale, additional measures would include:

- **GitHub Personal Access Token:** Adding an `Authorization: Bearer <token>` header increases the limit to 5,000 requests/hour
- **Conditional Requests:** Using `If-None-Match` with ETags from previous responses — GitHub returns 304 (Not Modified) without consuming rate limit quota
- **Rate Limit Headers:** Monitoring `X-RateLimit-Remaining` and `X-RateLimit-Reset` response headers to dynamically throttle or pause the workflow before hitting limits
- **Deduplication Cache:** Storing processed usernames to avoid re-enriching and re-notifying for users already identified as leads

---

## AI Integration Details

- **Model:** Groq (Llama 3.3 70B Versatile)
- **Purpose:** Analyze user's Bio and Company fields to generate a contextual 1-sentence sales pitch
- **Prompt Strategy:** System message defines the role (sales outreach assistant) with strict output format (one sentence, max 20 words). User message provides the lead's profile data.
- **Fallback:** If AI generation fails, the Discord message displays a default message noting the lead's high follower count as the qualifying signal.

---

*Logic Log prepared as part of the Yellow.ai Automation Intern Assignment 1 submission.*
