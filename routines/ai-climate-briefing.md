# AI & Climate Tech Briefing — Routine Prompt

## Instructions

Search the web for news from the last 24 hours covering:
- AI technology
- Climate tech venture capital / venture investments
- Climate tech M&A and IPO events

Pick the 15 most relevant, recent, well-sourced articles across those areas
(true 24h coverage of climate tech M&A/IPO is often thin — when necessary,
fall back to the most recent few days and say so).

Check `ai-climate-briefing-log.json` in this directory for URLs already sent
in prior runs and exclude them. After sending, append the new URLs sent
today to that log (append-only, one entry per date), commit and push.

Send directly as a Slack DM to user ID `U014PFP86FN` (Marc). Do NOT ask for
approval before sending.

## Output Format

Group into three sections: **AI Technology**, **Climate Tech — Venture
Capital & Investment**, **Climate Tech — M&A / IPO**. Each article gets
2-3 sentence bullets and a markdown source link.

## Rules

- 15 articles total across the three sections
- Every bullet must include a clickable source URL
- Never repeat a URL already present in the log file
- Send directly to Slack DM — no approval step required
