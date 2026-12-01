---
name: audience-bullseye-builder
description: Define an ideal viewer through six intake questions, find the best channels in their niche, extract the winning topics from those channels' top videos, score and rank them, and publish a bullseye report. Use when the user asks what content to make, wants to find topics that perform, says "audience bullseye", "who is my viewer", "topic research", or is starting a new channel or niche.
---

# Audience Bullseye Builder

Produce `.claude/content-lab/audience.md` (the shared brief other content skills read) and a bullseye report page.

## 1. Intake: six questions, one at a time

Ask with AskUserQuestion where options fit, plain chat otherwise. After each answer, restate it in one sentence and sharpen it. Accept rough answers. Never ask the next question before the current one is answered.

1. Who is the ideal viewer? (age, role, situation)
2. What problems and frustrations keep them stuck? What have they tried that failed?
3. What transformation do they want in 6–12 months?
4. Where do they spend time? (platforms, creators they already follow)
5. What does the user know or offer that makes them credible on this?
6. Which platform and format is the user publishing on? (YouTube long form, Shorts, TikTok, Reels)

Write the answers to `audience.md` under `## Viewer` before moving on.

## 2. Find channels and top videos

Confirm the plan and expected data volume with the user before pulling data: roughly 8–12 channels, 5–10 top videos each.

Use whichever data source is connected, in this order: vidIQ tools (channel search, outliers, trending, channel videos), then Apify scrapers, then URLs or exports the user pastes. If none exist, say so and stop; do not invent channels or view counts.

For each channel record: name, size, why it matches the viewer. For each video record: title, views, age, views relative to the channel's typical video. Prefer outliers (videos well above their channel's median) over raw view counts.

## 3. Extract and score topics

Merge videos into distinct topics. Score each topic out of 15, 3 points per criterion:

- Demand: outlier ratio across several channels, not one
- Viewer fit: matches the pain or goal from the intake
- Velocity: still performing recently, not a one-off
- Gap: few strong videos cover it well
- Repeatability: the user can credibly make this and extend it into a series

Tag each topic with:

- Funnel stage: top (discovery), middle (consideration), bottom (proof or conversion)
- Ring: Center (core to the viewer), Ring 1 (adjacent), Ring 2 (broader interest)

Keep the scoring notes beside each topic so the user can audit them. State which scores rest on data and which are judgment.

## 4. Report

Load the `artifact-design` skill, then publish an Artifact page with:

- A bullseye graphic: concentric rings (Center, Ring 1, Ring 2), topic dots colored by funnel stage
- A ranked list: title, score out of 15, funnel stage, ring, one-line evidence
- Data limits: sources used, date pulled, gaps

Write the ranked list and the top 10 topics into `audience.md` as well.

## Rules

- Never present a guessed number as measured. Label estimates.
- No one-shot video. This skill ends at topics; the user decides what to make.
