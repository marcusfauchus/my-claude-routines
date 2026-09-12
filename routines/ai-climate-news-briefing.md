# AI + Climate Tech News Briefing — Routine Prompt

## Instructions

Scan and summarize key news events from the past 24 hours covering:
- AI technology
- Climate technology venture capital
- Climate technology venture investments
- Climate technology M&A or IPO events

Compile the 15 most relevant articles, each with a 2-3 bullet summary and a
source link. Send directly as a Slack DM to user ID `U014PFP86FN` (Marc).
Do NOT ask for approval before sending. Split across multiple Slack messages
if needed to stay under the ~5000 char per-message limit.

## De-duplication

Before finalizing the list, check `routines/sent-news-log.json` in this repo
and exclude any article whose URL already appears there. After sending,
append the newly sent articles (title + url) as a new dated entry under
`runs` in that file, commit, and push to the routine's working branch so the
next run can dedupe against it.

## Rules

- 15 articles only, most relevant/timely first
- Each article gets 2-3 bullets plus a clickable source URL
- Never repeat an article already logged in `sent-news-log.json`
- Send directly to Slack DM — no approval step required
