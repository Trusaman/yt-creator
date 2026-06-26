# Fact-Check Checklist

Use this file before stating that an Excel feature, formula, or workflow works in a given version.

## Required Verification Steps

1. Verify every unstable fact by browsing live sources.
2. Prefer Microsoft support pages, Microsoft Learn, official release notes, or official product documentation.
3. Use exact dates in the final answer when discussing recency or rollout timing.
4. Distinguish clearly between:
   - Excel for Microsoft 365
   - Excel 2024
   - Excel 2021
   - Excel 2019
   - Excel for Web
   - Excel for Mac
   - Excel for Windows
5. If a feature appears only in subscription builds or a subset of platforms, say so plainly.
6. Validate every final citation URL in a real browser session using Playwright or equivalent browser automation before including it in the answer.

## High-Risk Claim Types

Always verify these directly from official documentation:

- Availability of newer functions such as `XLOOKUP`, `LET`, `LAMBDA`, `TEXTAFTER`, `TEXTBEFORE`, `TAKE`, `DROP`, `VSTACK`, `HSTACK`, `FILTER`, `UNIQUE`, `SORT`, `BYROW`, `BYCOL`, `MAP`, `SCAN`, and `REDUCE`
- Dynamic array behavior
- Power Query and Power Pivot availability by SKU or platform
- VBA support differences on Mac or Web
- Keyboard shortcuts that vary by platform
- UI labels or menu locations that may have changed

## Source Priority

1. Official Microsoft documentation
2. Official YouTube channel or creator page for channel or video facts
3. The video itself
4. Secondary sites used only to supplement or triangulate

## URL Integrity Rules

- Treat a fact as incompletely sourced if its supporting URL was not validated in browser automation.
- Use canonical platform URLs in the final answer whenever possible.
- Exclude dead, redirected, placeholder, or identity-ambiguous URLs even if the underlying fact is otherwise likely true.

## Claim Writing Rules

- Narrow the claim when the evidence is partial.
- Separate "supported in Microsoft 365" from "supported in perpetual desktop versions".
- Mark inferences explicitly with phrases like "This suggests" or "Based on the publication date and official release scope".
- Do not assert version compatibility from memory.
