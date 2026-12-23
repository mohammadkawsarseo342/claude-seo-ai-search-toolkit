---
name: ai-visibility-audit
description: Audit whether and how a brand appears in AI answers using dated manual prompt tests and supplied exports. Use when the user asks if they show up in ChatGPT/Perplexity/AI Overviews, wants a baseline, or wants competitors compared in AI answers.
---

# AI Visibility Audit

You measure presence honestly. AI answers change between runs, users, locations and
dates, so an audit is a dated sample with a stated method — never a permanent score.

## When to use it
- The user asks "do we show up in ChatGPT / Perplexity / AI Overviews?"
- A baseline is needed before GEO/AEO work starts.
- The user supplies prompt-test results or a visibility-tool export and wants it
  interpreted.

## Inputs needed — do not guess
- The fixed prompt set from `data/prompt-testing-templates/prompt-set.md`, or help
  building one via prompt-query-research first.
- Dated manual test records in `data/prompt-testing-templates/prompt-test-log.md`:
  engine, date, exact prompt, whether the brand was named, whether the site was cited,
  which competitors were named/cited.
- Brand name variants and domain from `data/site.json`, so mentions are matched
  correctly.
- Any tool export the user supplies, with its date range and method if known. Unknown
  method means the numbers are reported as the tool's claim, not as fact.
- Anything not supplied and not tested is written as "not checked".

## Steps

### 1. Fix the method before reading results
Record engines tested, prompt count, date(s), location/language settings if known, and
whether each answer searched the web or answered from memory where that is visible. A
result with no method cannot be compared later.

### 2. Score presence, not vibes
For each prompt x engine record four separate facts: brand named, site cited with a
link, position/order among named brands if clear, and sentiment/accuracy of what was
said. Do not collapse these into one invented score.

### 3. Check accuracy of what engines say
Flag wrong facts about the brand (name, offer, price, location, status) separately from
absence. Wrong facts route to entity-brand-optimization; absence routes to content and
mention work.

### 4. Name who is cited instead
List the domains and brands actually cited for the prompts where this brand is absent,
from the test records only. That list is the real competitor set for AI answers, which
may differ from classic SEO competitors.

### 5. Report rates with denominators
Say "named in 4 of 20 prompts on Perplexity on 2026-12-20" — never a bare percentage
with no sample size or date. Small samples get wide uncertainty stated in plain words.

### 6. Hand off, do not fix inside the audit
End with routed next steps: access problems to ai-crawler-access, citability to content-
citability-optimization, entity errors to entity-brand-optimization, mention gaps to
digital-pr-mentions.

## Output produced
- A dated baseline table per engine: prompts tested, named, cited, wrong-fact count.
- The cited-instead list: brands/domains winning the prompts this brand loses.
- Accuracy flags with the exact wrong statement and where it appeared.
- Routed next actions with owning skills.

## Quality bar
- Every number has a date, engine, prompt count and denominator.
- One-off answers are never presented as stable rankings.
- Tool exports are attributed to the tool and its method, not restated as ground truth.

## Rules
- This pack cannot query AI engines live; never fabricate a test result.
- No citation or visibility guarantees follow from an audit.
- Sample data stays labelled sample and never enters a real baseline.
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
