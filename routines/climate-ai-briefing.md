# Climate & AI News Briefing — Routine Prompt

## Instructions

Search the web for key news from the last 24 hours covering:
- AI technology
- Climate technology venture capital and investment
- Climate technology M&A or IPO events

Summarize the 15 most relevant articles, 2-3 bullet points each, with a
clickable source link per article. Send the digest as a Slack DM to user ID
`U014PFP86FN` (Marc). Do NOT ask for approval before sending.

Before compiling, read `routines/state/climate-ai-briefing-sent.json` and
exclude any article whose URL (or the same underlying story) was already
sent in a prior run. After sending, append the newly sent articles (title,
url, date sent) to that file and commit/push the update so future runs can
dedupe against it.

## Output Format

Send as a threaded Slack message (main message + thread replies if the
digest exceeds ~2500 characters per message) grouped by section:

**Climate & AI News Briefing — {today's date}**

*🤖 AI TECHNOLOGY*
*N. [Headline]*
• [2-3 sentence bullet]
• [2-3 sentence bullet]
[Source Title](URL)

*🌎 CLIMATE TECH VC & INVESTMENT*
(same bullet format)

*🤝 CLIMATE TECH M&A / IPO*
(same bullet format)

## Rules

- 15 articles total, spread across the three focus areas based on what's
  genuinely newsworthy that day (don't force an even split)
- Each article needs a clickable source URL; verify surprising or
  consequential claims against a second reputable source before including
  them
- Prefer stories from the last 24-48 hours; note in the intro when
  VC/M&A trackers only publish weekly roundups and the freshest available
  cycle is being used
- Never repeat a story already recorded in the sent-articles log
- Send directly to Slack DM — no approval step required
