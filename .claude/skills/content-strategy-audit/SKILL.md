---
name: content-strategy-audit
description: Audit the user's own channel to find which topics, formats, and script-writing tactics perform best and uncover hidden patterns. Use when the user asks for a content audit, "what's working on my channel", "why did this video do better", a channel review, or a plan for the next batch of videos.
---

# Content Strategy Audit

Analyze the user's own channel data and write `.claude/content-lab/strategy-audit.md`.

## 1. Get the data

Ask which channel and platform, and the time window (default: last 90 days or the last 30 videos). Pull video lists and stats with a connected tool (vidIQ channel videos and analytics, platform exports, or a CSV the user supplies). Fetch transcripts for the top 5 and bottom 5 videos only.

If no data source is available, say so and ask for an export. Never estimate performance numbers.

## 2. Compare top against bottom

Rank videos by views relative to the channel's median, not raw views. Take the top 20% and bottom 20%, then compare:

- **Topics:** recurring subjects among winners versus losers
- **Formats:** length, structure, series versus one-off, thumbnail or title style
- **Script tactics:** hook type, pacing, where the payoff lands, call to action, use of stories or specific numbers
- **Publishing:** day, cadence, only if the sample supports a claim

Report a pattern only when it appears in at least 3 videos. Mark anything weaker as a hypothesis.

## 3. Report

Write the audit with:

1. Three findings, each with the evidence (video titles, numbers)
2. What to repeat, what to stop, what to test next, at most 3 each
3. Hidden patterns the user is unlikely to have noticed, labeled hypothesis or confirmed
4. Data limits: sample size, window, missing signals such as retention or watch time

If `.claude/content-lab/audience.md` exists, check each finding against the viewer's goals and flag mismatches. Suggest the next skill to run: `audience-bullseye-builder` for new topics, `hook-machine` for openers.

## Rules

- Correlation is not cause; say so when sample sizes are small.
- Recommend, do not decide. The user keeps taste and final calls.
