# Link Validation

Use this file before allowing any URL into the final answer.

## Goal

Confirm that every cited link is the exact intended page and is still reachable in a real browser session.

## Required Validation Flow

1. Collect the candidate URL from search, page reading, or the platform itself.
2. Normalize it to a canonical page URL when possible:
   - prefer the direct YouTube watch URL or channel URL
   - prefer the direct TikTok video or profile URL
   - prefer the direct LinkedIn post or profile URL
   - prefer the direct Facebook page, reel, post, or video URL
   - prefer the direct Threads post or profile URL
   - prefer the official Microsoft support or Learn URL
3. Check that the URL text itself looks plausible before opening it.
4. Open the exact URL in Playwright or equivalent browser automation.
5. Confirm that the final page is the intended resource, not just any live page.
6. Keep the URL only if it passes the rules below.

## Pass Rules

A URL passes only when all of these are true:

- the page loads without a browser-level failure
- the destination is the intended entity or document
- the page is not a 404, "page not found", removed-post message, empty shell, or broken redirect
- the page is not a generic homepage that lost the target resource during redirect
- the page is viewable enough to verify identity, even if some platform chrome or sign-in prompts appear

## Fail Rules

Drop the URL from the final answer when any of these happen:

- the browser shows 404, unavailable, removed, or similar failure text
- the URL redirects to a generic search page, homepage, feed, or unrelated profile
- the page requires login before you can even verify the target identity
- the URL is a placeholder, tracking wrapper, or copied share link that does not resolve cleanly
- the page content contradicts the claimed creator, video, or document

## Platform Notes

### YouTube

- Prefer canonical watch URLs and channel URLs.
- Verify the video title or channel identity in the loaded page.
- Reject playlist, Shorts shelf, or search-result URLs when the final answer intends to cite a specific video.

### LinkedIn

- Prefer canonical post or profile URLs.
- Some pages may show a sign-in prompt; keep the link only if the visible page still clearly identifies the intended post or profile.
- Reject links that collapse to the LinkedIn feed, login page, or a generic member shell.

### TikTok

- Prefer canonical video and profile URLs.
- Keep the link only if the loaded page still exposes the intended creator or post identity.
- Reject links that collapse to a generic app-install screen, homepage, or unavailable-content page.

### Facebook

- Expect redirects and regional variants.
- Keep the link only if the final loaded page still clearly matches the intended page, reel, post, or video.
- Reject links that land on a generic watch page, homepage, or unavailable-content screen.

### Threads

- Prefer canonical post and profile URLs.
- Keep the link only if the visible page still identifies the intended account or post.
- Reject links that collapse to login-first shells, feed pages, or unrelated profile pages.

### Microsoft Documentation

- Prefer `support.microsoft.com` and `learn.microsoft.com`.
- Confirm the article title matches the cited feature or version claim.

## Playwright Guidance

- Prefer the `playwright` skill when it is available.
- Use Playwright for the final URL gate, not only for difficult cases.
- Capture the final resolved URL and the visible page identity while validating.
- Re-open the page once if the first load looks transiently broken.
- Track every Chrome tab or browser page opened by Playwright during validation and close those tabs before ending the task.
- If Playwright is unavailable, blocked, or the platform cannot be verified in browser automation, say so and omit the URL from the final deliverable.

## Output Rule

Never include an unverified URL in:

- channel tables
- video tables
- short-form opportunity tables
- detailed scripts
- fact-check notes
