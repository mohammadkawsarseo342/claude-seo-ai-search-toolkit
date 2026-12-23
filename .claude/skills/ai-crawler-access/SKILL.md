---
name: ai-crawler-access
description: Decide and implement robots.txt rules for AI training, AI search and user-fetch crawlers. Use when the site blocks bots by accident, wants training opt-out without losing AI search, or is auditing crawler rules.
---

# AI Crawler Access

AI access is three separate switches per vendor: training crawlers, search-index
crawlers, and user-triggered fetchers. Blocking the wrong one removes the site from AI
answers while leaving training untouched, or the reverse.

## When to use it
- The site copied a block-everything robots.txt and vanished from AI answers.
- The owner wants no training use but still wants AI search visibility.
- Nobody knows what the current robots.txt actually allows.

## Inputs needed — do not guess
- Current robots.txt exactly as served.
- The owner's decision per purpose: training allowed or not, AI search allowed or not.
  This is a business/rights choice; present trade-offs, do not decide for them.
- Server log evidence of crawler visits if supplied.
- Sitemap URL and any paths that must stay private regardless of AI policy.
- Anything not supplied and not tested is written as "not checked".

## Steps

### 1. Sort tokens by job
Training: GPTBot (OpenAI), ClaudeBot (Anthropic), CCBot, Google-Extended and Applebot-
Extended (product tokens, not crawlers). AI search: OAI-SearchBot, Claude-SearchBot,
PerplexityBot, plus Googlebot/Bingbot for Google/Bing indexes. User fetch: ChatGPT-User,
Claude-User, Perplexity-User, which generally may not follow robots.txt because a person
asked for the page.

### 2. Explain the Google special case
Google-Extended does not crawl and does not affect Google Search inclusion or ranking;
it controls training and grounding in Google AI products outside Search. AI Overviews/AI
Mode are part of Search: eligibility there is indexation plus snippet eligibility, and
Google provides a Search generative AI control in Search Console. Blocking Googlebot to
stop AI also removes classic search — almost never intended.

### 3. Write explicit groups
A named crawler group replaces the * group for that crawler, so repeat private-path
disallows inside each allowed group. State the sitemap. Keep rules minimal and commented
with the owner's decision and date.

### 4. Offer the common patterns honestly
No-training/yes-AI-search, allow-all, and block-all-AI are all legitimate owner choices.
For each, state the consequence: e.g. disallowing OAI-SearchBot means the site will not
be shown in ChatGPT search answers; disallowing GPTBot only opts out of training.

### 5. Verify what is actually served
Fetch the live robots.txt after deploy, test key URLs per token, and record the check
date. CDN or CMS layers sometimes serve a different file than the one edited.

### 6. Watch logs, verify bots
Use published IP ranges (e.g. OpenAI, Anthropic, Perplexity publish theirs) before
trusting a user-agent string in logs. robots.txt is a request honest crawlers follow,
not access control; truly private content needs authentication.

## Output produced
- A token-by-token access table with the owner's decision per purpose.
- A ready-to-deploy robots.txt with comments and date.
- A verification record: live file checked, key URLs tested.

## Quality bar
- Training, search and user-fetch decisions are separate and explicit.
- Private paths stay disallowed in every allowed group.
- Consequences of each block are stated before deployment.

## Rules
- Never block search crawlers by accident while aiming at training.
- robots.txt is not security; do not present it as protection for private data.
- The allow/block choice belongs to the site owner, not the pack.
- Real data only: every number, quote and fact comes from supplied data, a dated test,
  or a named primary source. Nothing is estimated into existence.
- "Not checked" is a valid answer. Unmeasured means say so; never fill gaps with
  plausible values.
- No guarantees: no skill in this pack guarantees rankings, citations, mentions or
  traffic. Engines decide.
- This pack cannot query AI engines live. Visibility evidence is dated manual prompt
  testing or user-supplied exports only.
- Sample data is labelled sample wherever it appears and never presented as real
  results.
- No inauthentic mentions, fake reviews, fake accounts or undisclosed paid placement.
- Classic SEO foundations (crawlable, indexed, snippet-eligible, helpful content) come
  before AI-specific extras; Google states no special AI markup or files are required
  for AI Overviews/AI Mode.
