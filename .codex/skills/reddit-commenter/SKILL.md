---
name: reddit-commenter
description: Automate authentic Reddit commenting with Playwright MCP, including single-comment workflows, personalization review, lead logging, and activity tracking. Use when asked to write Reddit comments, fill daily quotas, or run batch community engagement.
---

# Reddit Commenter (Codex Skill)

Use this skill to write authentic Reddit comments in a consistent personal voice, post them via Playwright MCP, and track activity/leads.

## Required Tools

Use Playwright MCP for browser automation.

Primary MCP tools:
- `browser_navigate`
- `browser_snapshot`
- `browser_click`
- `browser_type`
- `browser_wait_for`

### Playwright MCP guardrails
- Minimize tokens when calling MCP tools: pass only the essential instruction for that action.
- Navigate directly to URLs with `browser_navigate` instead of clicking posts.
- Use `browser_snapshot` for verification; do not use screenshots.

## References

Read files only when needed:
- `references/subreddits.md`: Choose subreddits and respect rules.
- `references/personalization_reddit.md`: Review comment style against the checklist.
- `references/product.md`: Evaluate lead relevance and product fit.
- `references/batch.md`: Run batch mode for daily quota completion.

## Single-Comment Workflow

### 1) Check activity and select subreddit
1. Open `tracking/reddit/YYYY-MM-DD.md` for today; create from `tracking/reddit/template.md` if missing.
2. Review per-subreddit counts and last comment times.
3. Pick a subreddit under quota (default: 3/day) with the oldest activity.
4. Read `references/subreddits.md` to align on rules, tone, and good topics.

### 2) Explore posts
1. Navigate to `https://www.reddit.com/r/{subreddit}/new/` or `/rising/`.
2. Capture `browser_snapshot`.
3. Choose a post you have not commented on today.
   - Cross-check post URLs listed in today’s tracking file.
   - Avoid posts with very high comment counts.
4. Record the selected post URL and navigate directly to it next.

### 3) Analyze post content and comments
1. Navigate directly to the post URL and capture `browser_snapshot`.
2. Identify the post intent (question, discussion, humor, feedback request, etc.).
3. Scan existing comments to gauge tone and expectations.
4. Decide whether feedback requires site verification.
   - If the post requests feedback on a linked site/app, visit the link and verify before writing.

### 4) Draft comment
1. Draft a concise comment that matches the post intent and subreddit tone.
2. Focus on 1–2 useful points, not a full essay.

### 5) Personalization review
1. Read `references/personalization_reddit.md`.
2. Check all 16 personalization checklist items.
3. If any item fails, revise and re-check from the top.

### 6) Post comment
1. Click the comment input box.
2. Type the reviewed comment.
3. Click post.
4. Capture the comment permalink.

### 7) Lead judgment (optional)
1. Re-evaluate the post for real product-fit signals.
2. If qualified, update `leads/reddit.md` with username, link, summary, and rationale.

### 8) Update tracking
1. Update the per-subreddit table (count + timestamp).
2. Append a log entry with post link, summary, comment link, and full comment text.
3. Record any leads discovered.

## Batch Mode

When asked to “Fill today’s quota” or similar, follow `references/batch.md` and loop the single-comment workflow until quotas are met or stop conditions occur.
