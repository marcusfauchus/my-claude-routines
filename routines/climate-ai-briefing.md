# Climate & AI Tech Briefing — Routine Prompt

## Instructions

Search the web for news from the last 24 hours covering:

- AI technology (model releases, funding, regulation, major product launches, market shifts)
- Climate technology venture capital (new funds, VC fund closes/strategies)
- Climate technology venture investments (funding rounds into climate tech startups)
- Climate technology M&A and IPO events (acquisitions, mergers, SPACs, IPOs)

Before compiling, read `routines/state/climate-ai-briefing-sent.json` in this
repo and exclude any article whose URL already appears in `sent`. Only include
genuinely new articles the recipient hasn't seen from this routine before.

Select the 15 most relevant, most significant, most timely articles across
all four areas combined (weight allocation is a judgment call based on that
day's news volume — do not force an even split if one area is thin).

Send the briefing directly as a Slack DM to user ID `U014PFP86FN` (Marc). Do
NOT ask for approval before sending. If the full briefing exceeds Slack's
~5,000 character per-message limit, split it into a threaded set of messages
(one parent message plus thread replies) rather than one giant message.

After sending, append the newly sent article URLs (with headline and today's
date) to the `sent` array in `routines/state/climate-ai-briefing-sent.json`,
commit, and push the change to this branch so future runs can dedupe against
today's send.

## Output Format

For each of the 15 articles:

**[Headline]** (publish date) — [Source Title](URL)
• [Bullet 1 — key fact]
• [Bullet 2 — why it matters]
• [Bullet 3 — optional additional detail]

## Rules

- 15 articles only, drawn from the last 24 hours (if genuinely no new
  same-day news exists for an area, use the most recent available and note
  its actual publish date — never fabricate recency)
- Every article must include a real, verifiable source URL — never invent one
- Never repeat an article already recorded in
  `routines/state/climate-ai-briefing-sent.json`
- Send directly to Slack DM — no approval step required
- Always update and push the sent-articles state file after sending
