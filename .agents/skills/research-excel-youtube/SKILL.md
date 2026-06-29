---
name: research-excel-youtube
description: Research and rank popular YouTube channels and the top 10 most popular Excel-related videos published within the last 7 days. Use when Codex needs to find the top Excel-related YouTube channels, find the most popular new Excel videos from the past week for current trends, scan TikTok, Facebook, and Threads for current short-form trend patterns, verify that source links are real and live, save the full report as a markdown file, fact-check feature availability, draft detailed short-form video scripts, or render those scripts into short videos with Remotion.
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
     - cross-platform trend signals from TikTok, Facebook, and Threads
     - ranked recommendation table
     - 10 short-form scripts adapted for YouTube Shorts, Facebook Reels, and TikTok based on these weekly videos
     - saved markdown report file
     - one rendered short video per final script
     - a dated output folder containing the full artifact set

2. Browse first, then rank:
   - Always browse the web for channel, video, and social media post discovery. Do not answer from memory.
   - Start with YouTube search, channel pages, LinkedIn creator profiles/posts (e.g. Excel Dictionary, The FP&A Guy), TikTok posts/accounts, Facebook pages/videos/reels (e.g. Miss Excel), and Threads posts/accounts. Use additional sources to validate or fill gaps.
   - Build a candidate list larger than the final output before ranking:
     - 30 to 40 channels and professional social profiles
     - 20 to 30 Excel videos/posts published in the last 7 days
     - 15 to 25 short-form trend signals from TikTok, Facebook, and Threads published or active within the last 7 days when possible
   - Keep the discovery longlist separate from the final output list until every final URL has passed link validation.

3. Read [references/trend-adaptation.md](references/trend-adaptation.md) before turning social trends into short-form recommendations:
   - Treat trend research as a required input, not an optional add-on.
   - Extract hook patterns, pacing, framing, and repeated creative structures rather than copying wording.
   - Prefer public posts/pages you can validate end-to-end. If a platform blocks identity behind login, keep the pattern only when it is corroborated elsewhere and mark it as an inference.

4. Read [references/research-rubric.md](references/research-rubric.md) before scoring:
   - Use the channel rubric to cut the longlist to 20 channels.
   - Use the video rubric to cut the longlist to 10 videos.
   - If a ranking depends on incomplete data, state the missing field and continue with the best evidence available.

5. Treat "best" as "best for repeatable content inspiration":
   - Do not rank by views alone.
   - Favor videos that are clear, specific, still relevant, and easy to adapt into original short-form content.
   - Favor trend patterns that already match educational or office-work content without feeling forced.
   - Penalize topics that depend on obsolete UI, deprecated add-ins, or Excel behavior that differs materially across versions.
   - Penalize trend angles that depend on irrelevant memes, copyrighted audio, or platform-native jokes that do not translate well to Excel education.

6. Fact-check every Excel claim and verify all URLs:
   - Read [references/fact-check-checklist.md](references/fact-check-checklist.md) before writing conclusions or scripts.
   - Read [references/link-validation.md](references/link-validation.md) before accepting any channel, video, social profile, or documentation URL into the final answer.
   - Use primary sources for Excel behavior whenever possible, especially Microsoft support and Microsoft Learn.
   - Verify every URL (including YouTube videos, LinkedIn posts, Facebook pages, and Microsoft Support articles) with a two-stage check:
     - use search or page-reading tools to confirm the URL is plausible and matches the intended resource
     - use Playwright or equivalent browser automation to open the exact URL and confirm it resolves to the intended live page rather than a 404, login wall, placeholder, generic homepage, removed post, or broken redirect
   - Prefer the `playwright` skill when it is available, because this validation depends on a real browser rather than a lightweight fetch.
   - Treat browser automation as the final gate for URLs that will appear in the answer. If Playwright is unavailable or blocked, say so explicitly and exclude any URL you could not verify end-to-end.
   - Close every Chrome tab or browser page opened by Playwright for this task after validation is complete. Do not leave Playwright-opened tabs behind when the task ends.
   - Drop or replace any URL that fails browser validation. Do not include "likely correct" links.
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

7. Separate evidence from recommendation:
   - Evidence: subscriber count, recent upload cadence, recurring Excel focus, representative videos, feature/version sources.
   - Trend evidence: repeated hook shapes, creator patterns, visible traction signals, public comments/reposts when available, and platform-native packaging styles.
   - Recommendation: which channels, videos, and short-form angles are most useful for the user's likely audience and easiest to adapt into original short-form content.
   - Never present recommendation scores as objective fact; present them as scored editorial judgments.
   - Never present a trend pattern as "the trend" if it only appeared once.

8. Read [references/output-templates.md](references/output-templates.md) and [references/markdown-export.md](references/markdown-export.md) before drafting the final answer:
   - Save the full deliverable to a markdown file, not only the chat response.
   - Return the channel table.
   - Return the cross-platform trend table.
   - Return the top-10 video table.
   - Return short-form scripts that are original, concise, and adapted for fast vertical video.
   - Include a fact-check note for each script when a formula, feature, or version caveat matters.
   - Include a short note describing the link-validation method and any URLs that were excluded because they failed validation.

9. After the scripts are finalized, use the `remotion` skill to render one short video per selected script:
   - Treat video rendering as required output, not an optional extra.
   - Prefer a parameterized Remotion composition so one template can render multiple scripts safely and consistently.
   - Render vertical short-form video by default unless the user asked for another format.
   - Use concise, filmable beats from the script as the scene plan. Keep text readable and timing tight.
   - Save each rendered video into the same dated output folder as the markdown report.
   - Use stable filenames that sort cleanly, for example:
     - `01-xlookup-short.mp4`
     - `02-power-query-cleanup.mp4`
   - If a script cannot be rendered because required assets, voiceover, or project setup are missing, say so explicitly and still save the rest of the artifact set.

## Research Standards

- Prefer current channel pages, video pages, social media profiles (LinkedIn, Facebook), and official Excel documentation over summaries from aggregator sites.
- Prefer public TikTok, Facebook Reels, and Threads posts/pages that clearly expose the hook or format pattern you are analyzing.
- Prefer canonical URLs from the platform itself after validation, not search-result redirect URLs, share-sheet placeholders, or tracking links.
- Include prominent LinkedIn and Facebook Excel creators, newsletters, and pages as valid sources of trends and tips.
- Treat TikTok, Facebook, and Threads as trend-sensing surfaces for hook, pacing, framing, and packaging style.
- Use third-party popularity sites only as secondary evidence and say so.
- Exclude channels/profiles that are broad tech channels unless Excel is a sustained, meaningful part of their catalog.
- Prefer channels/profiles with visible evidence of ongoing relevance, not only legacy popularity.
- When a channel/profile covers multiple spreadsheet tools, keep it only if Excel remains a core theme.
- If the user asks for the "most popular" channels, rank by a weighted view of popularity and usefulness, not raw subscribers alone.

## Output Rules

- When rendering with Remotion, keep the visual system reusable across the whole batch instead of designing a completely different video treatment for each script.

- Write all detailed scripts (including Hook, Narration, On-screen text, Caption, CTA) in Vietnamese (Tiếng Việt) to suit a Vietnamese-speaking audience, while keeping technical Excel function names in English (e.g., XLOOKUP, VSTACK).
- Produce original scripts. Do not mimic or paraphrase the creator's wording too closely.
- Adapt trend patterns, not exact phrasing. Borrow the structure of a hook or format only when the resulting Excel video still feels native and factual.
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
- If a source page exists only behind a login wall or geo wall, say so and use a different verifiable source for the final linked citation.
- Save the completed report and rendered videos into the dated output folder before ending the task, then mention those saved paths in the final response.

## Deliverable Shape

Unless the user requests a different format, return these sections in order:

1. "Method" with a short note on search date and scoring approach for videos published in the last 7 days
2. "Cross-Platform Trend Signals" table
3. "Top 20 Channels" table
4. "Top 10 Videos (Past 7 Days)" table
5. "Best 10 Short-Form Opportunities" table
6. "Detailed Scripts" with one subsection per short video
7. "Fact-Check Notes" with version/platform caveats and source links
8. "Artifact Files" with the saved markdown path and rendered video paths

## References

- Use [references/research-rubric.md](references/research-rubric.md) for scoring.
- Use [references/fact-check-checklist.md](references/fact-check-checklist.md) for version and platform verification.
- Use [references/link-validation.md](references/link-validation.md) for browser-based URL validation.
- Use [references/trend-adaptation.md](references/trend-adaptation.md) for TikTok, Facebook, and Threads trend analysis.
- Use [references/markdown-export.md](references/markdown-export.md) for markdown save behavior.
- Use [references/output-templates.md](references/output-templates.md) for final response structure.
