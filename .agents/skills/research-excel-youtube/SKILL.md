---
name: research-excel-youtube
description: Research and rank popular YouTube channels and the top 10 most popular Excel-related videos published within the last 7 days. Use when Codex needs to find the top Excel-related YouTube channels, find the most popular new Excel videos from the past week for current trends, fact-check feature availability, or draft detailed short-form video scripts.
---

# Research Excel YouTube

## Overview

Use this skill to turn the broad prompt "find the best Excel channels and videos" into a repeatable research workflow with current evidence, explicit scoring, and platform-safe content ideas. Treat "popular" and "best" as ranked judgments backed by sourced data, not intuition.

## Workflow

1. Confirm scope only when the user already narrowed it:
   - Default to global YouTube channels unless the user asks for a language or geography filter.
   - Default to Excel-adjacent topics that matter to working users: formulas, functions, dashboards, Power Query, PivotTables, Power Pivot, VBA, automation, data cleaning, and reporting.
   - Default deliverables:
     - top 20 channels
     - top 10 most popular Excel videos published within the last 7 days (1 week)
     - ranked recommendation table
     - 10 short-form scripts adapted for YouTube Shorts, Facebook Reels, and TikTok based on these weekly videos

2. Browse first, then rank:
   - Always browse the web for channel, video, and social media post discovery. Do not answer from memory.
   - Start with YouTube search, channel pages, LinkedIn creator profiles/posts (e.g. Excel Dictionary, The FP&A Guy), and Facebook pages/videos (e.g. Miss Excel). Use additional sources to validate or fill gaps.
   - Build a candidate list larger than the final output before ranking:
     - 30 to 40 channels and professional social profiles
     - 20 to 30 Excel videos/posts published in the last 7 days

3. Read [references/research-rubric.md](references/research-rubric.md) before scoring:
   - Use the channel rubric to cut the longlist to 20 channels.
   - Use the video rubric to cut the longlist to 10 videos.
   - If a ranking depends on incomplete data, state the missing field and continue with the best evidence available.

4. Treat "best" as "best for repeatable content inspiration":
   - Do not rank by views alone.
   - Favor videos that are clear, specific, still relevant, and easy to adapt into original short-form content.
   - Penalize topics that depend on obsolete UI, deprecated add-ins, or Excel behavior that differs materially across versions.

5. Fact-check every Excel claim and verify all URLs:
   - Read [references/fact-check-checklist.md](references/fact-check-checklist.md) before writing conclusions or scripts.
   - Use primary sources for Excel behavior whenever possible, especially Microsoft support and Microsoft Learn.
   - Verify every URL (including YouTube videos, LinkedIn posts, Facebook pages, and Microsoft Support articles) using a web reading tool (such as `read_url_content` or a web search tool) to confirm it is live and returns a valid page (not a 404, page-not-found, or generic placeholder link).
   - Verify exact product scope when a feature claim appears:
     - Excel for Microsoft 365
     - Excel 2024
     - Excel 2021
     - Excel 2019
     - Excel for Web
     - Excel for Mac
     - Excel for Windows
   - Include exact dates when citing "latest", release timing, or recent feature rollouts.
   - Clearly mark any inference that is not stated directly by a source.

6. Separate evidence from recommendation:
   - Evidence: subscriber count, recent upload cadence, recurring Excel focus, representative videos, feature/version sources.
   - Recommendation: which channels and videos are most useful for the user's likely audience and easiest to adapt into original short-form content.
   - Never present recommendation scores as objective fact; present them as scored editorial judgments.

7. Read [references/output-templates.md](references/output-templates.md) before drafting the final answer:
   - Return the channel table.
   - Return the top-10 video table.
   - Return short-form scripts that are original, concise, and adapted for fast vertical video.
   - Include a fact-check note for each script when a formula, feature, or version caveat matters.

## Research Standards

- Prefer current channel pages, video pages, social media profiles (LinkedIn, Facebook), and official Excel documentation over summaries from aggregator sites.
- Include prominent LinkedIn and Facebook Excel creators, newsletters, and pages as valid sources of trends and tips.
- Use third-party popularity sites only as secondary evidence and say so.
- Exclude channels/profiles that are broad tech channels unless Excel is a sustained, meaningful part of their catalog.
- Prefer channels/profiles with visible evidence of ongoing relevance, not only legacy popularity.
- When a channel/profile covers multiple spreadsheet tools, keep it only if Excel remains a core theme.
- If the user asks for the "most popular" channels, rank by a weighted view of popularity and usefulness, not raw subscribers alone.

## Output Rules

- Write all detailed scripts (including Hook, Narration, On-screen text, Caption, CTA) in Vietnamese (Tiếng Việt) to suit a Vietnamese-speaking audience, while keeping technical Excel function names in English (e.g., XLOOKUP, VSTACK).
- Produce original scripts. Do not mimic or paraphrase the creator's wording too closely.
- When adapting a long-form video idea into a short:
  - isolate one narrow payoff
  - open with the pain point or surprise
  - show the action in 2 to 4 beats
  - close with one practical outcome
- Keep each short-form script platform-neutral first, then note optional hook or caption tweaks for:
  - YouTube Shorts
  - Facebook Reels
  - TikTok
- If uncertainty remains about a feature or version, say so directly and narrow the claim instead of guessing.

## Deliverable Shape

Unless the user requests a different format, return these sections in order:

1. "Method" with a short note on search date and scoring approach for videos published in the last 7 days
2. "Top 20 Channels" table
3. "Top 10 Videos (Past 7 Days)" table
4. "Best 10 Short-Form Opportunities" table
5. "Detailed Scripts" with one subsection per short video
6. "Fact-Check Notes" with version/platform caveats and source links

## References

- Use [references/research-rubric.md](references/research-rubric.md) for scoring.
- Use [references/fact-check-checklist.md](references/fact-check-checklist.md) for version and platform verification.
- Use [references/output-templates.md](references/output-templates.md) for final response structure.
