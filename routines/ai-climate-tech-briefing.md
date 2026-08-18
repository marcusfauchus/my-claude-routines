# AI & Climate Tech Briefing — Routine Prompt

## Instructions

Search the web for news from the last 24 hours covering:
- AI technology
- Climate technology venture capital
- Climate technology venture investments
- Climate technology M&A and IPO events

Summarize the 15 most relevant articles (2-3 bullets each, with source links) and
send them directly as a Slack DM to user ID `U014PFP86FN` (Marc). Do NOT ask for
approval before sending.

## Deduplication

Before finalizing the briefing, check `routines/logs/ai-climate-briefing-sent.md`
for URLs already sent. Never repeat a previously sent article. After sending,
append the new run's article URLs to that log under a dated heading, commit, and
push so future runs can dedupe against them.

## Output Format

Send as two Slack messages (main message + threaded reply) to stay under Slack's
5000-character-per-message limit — first message covers AI Technology, threaded
reply covers Climate Tech VC/Investments and M&A/IPO.

Each bullet: **[Headline]** (date) — 2-3 sentence summary — [Source Title](URL)

## Rules

- 15 articles total, most significant/timely first
- Each article must include a clickable source URL
- Prioritize: funding rounds, M&A, IPOs, model releases, major product launches
- Never repeat articles already logged in `routines/logs/ai-climate-briefing-sent.md`
- Send directly to Slack DM — no approval step required
