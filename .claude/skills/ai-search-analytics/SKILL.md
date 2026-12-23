---
name: ai-search-analytics
description: Measure AI-search impact from Search Console, Bing, analytics referrals and prompt tests without inventing attribution. Use when the user wants to know if GEO/AEO work is doing anything.
---

# AI Search Analytics

AI visibility measurement is partial by nature. Combine what platforms report, what
analytics shows, and dated prompt tests — and label each source's limits instead of
blending them into a fake total.

## When to use it
- The user asks whether AI search sends traffic or customers.
- Reports mix AI visibility claims with no source or date.
- A before/after read is needed on GEO/AEO work.

## Inputs needed — do not guess
- Search Console access/exports, including generative AI reporting where available in
  the property.
- Bing Webmaster Tools data if supplied (Copilot/ChatGPT-adjacent visibility runs
  through Bing).
- Analytics referral data for chatgpt.com, perplexity.ai and similar, as supplied.
- Prompt-test log with dates and denominators.
- Anything not supplied and not tested is written as "not checked".

## Steps

### 1. Use platform reports for what they are
Google's Search Console generative AI reporting shows AI-feature performance for the
property where available; record exactly which report, date range and metrics were read.
Bing Webmaster Tools similarly reports its own surfaces. Neither measures ChatGPT or
Perplexity citations.

### 2. Read referrals as a floor, not a total
Analytics referrers from AI assistants undercount (apps, stripped referrers, copied
links). Report them as observed sessions with source/medium, never as total AI
influence.

### 3. Keep prompt tests as the visibility measure
Named/cited rates from the frozen prompt set, per engine, with dates and denominators,
are the comparable trend. Expect variance; use repeated runs, not single snapshots.

### 4. Separate correlation from cause
Traffic moving after GEO work is correlation. State concurrent changes (seasonality,
classic SEO, ads, PR) before attributing anything.

### 5. Track classic search alongside
AI answers sit on classic indexes: indexation, impressions and rankings for target
questions explain much of citation change. Report them in the same view, clearly
labelled.

### 6. Define the dashboard honestly
One sheet (`data/reporting-templates/ai-search-dashboard.md`): metric, source, date
range, value, limit. Any metric without a source does not enter the dashboard.

## Output produced
- A sourced metrics sheet with limits stated per metric.
- Prompt-test trend per engine with denominators.
- A plain-language read: what changed, what might explain it, what is unknown.

## Quality bar
- Every metric names its source, range and limit.
- Referrals are reported as a floor, prompt tests as samples.
- No blended AI score is invented.

## Rules
- Never fabricate AI traffic, citations or attribution.
- Tool estimates are labelled as the tool's, with method if known.
- Correlation is never reported as proven cause.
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
