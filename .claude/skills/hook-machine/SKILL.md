---
name: hook-machine
description: Study top-performing videos, extract their hooks, classify the patterns, and write new hook variations in the user's own voice. Use when the user asks for hooks, video openers, "hook ideas", "rewrite my hook", or wants to learn from viral videos' first lines.
---

# Hook Machine

Maintain `.claude/content-lab/hooks-library.md` and write new hooks against `.claude/content-lab/voice.md`.

## 0. Preconditions

- Read `.claude/content-lab/audience.md` if it exists. Use its viewer and top topics. If missing, ask for the topic and viewer in one question.
- If `.claude/content-lab/voice.md` is missing, build it: ask the user for 3–5 of their own scripts or posts, then record sentence length, vocabulary, what they never say, and one example opener. Show it and get approval before saving.

## 1. Collect hooks

Take video URLs from the user, or the top videos in `audience.md`. Fetch transcripts with a connected tool (vidIQ transcript, a YouTube transcript skill, or user-pasted text). Never invent a transcript.

For each video capture the hook: the first sentence or the first 3–5 seconds of the spoken or on-screen opener, copied verbatim, with the video title and view count.

## 2. Classify

Tag every hook with one pattern, for example: contrarian claim, specific result, curiosity gap, mistake warning, "stop doing X", before and after, direct question, story drop-in. Add a one-line note on why it works. Append rows to the library (hook, source, pattern, why). Skip duplicates.

## 3. Write variations

Ask for the topic if not given. Write 5 variations per requested pattern, each:

- In the user's voice per `voice.md`, not the source creator's wording
- Under about 15 spoken words unless the platform suits longer
- Specific to the topic, with a concrete number or claim, never generic

Return the variations grouped by pattern, with the pattern named and the source hook each one is modeled on. Recommend the top 2 and say why.

## Rules

- Never copy a source hook verbatim into a variation. Change the claim, not only the words.
- Do not write the full script. Stop at hooks unless asked.
- The user picks and edits; say so when handing over.
