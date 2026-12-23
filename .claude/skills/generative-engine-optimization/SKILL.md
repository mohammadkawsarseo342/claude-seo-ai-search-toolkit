---
name: generative-engine-optimization
description: Improve the chance a brand is named and its pages cited inside generated answers from ChatGPT, Perplexity, Claude and Google AI Mode. Use when the user asks about GEO strategy beyond single-page answers.
---

# Generative Engine Optimization (GEO)

GEO, named by Aggarwal et al. (arXiv November 2023, KDD 2024), is the work of being
retrieved, selected and cited by generative engines. It sits on top of classic SEO, not
instead of it: engines search indexes first, then a model chooses what to name.

## When to use it
- The user wants a GEO strategy across engines, not one page fixed.
- Brand is absent from generated answers despite ranking in classic search.
- The user is choosing where to invest: content, mentions, technical access.

## Inputs needed — do not guess
- Baseline from ai-visibility-audit, or state that none exists yet.
- Prompt set and cited-instead list, if measured.
- Site facts from `data/site.json` and crawler-access status.
- Classic SEO state if supplied: indexation, rankings, Bing presence.
- Anything not supplied and not tested is written as "not checked".

## Steps

### 1. Map each engine's retrieval path
Google AI Overviews/AI Mode draw on Google's index and ranked results with query fan-
out. ChatGPT search uses OAI-SearchBot and third-party search providers including Bing.
Perplexity uses PerplexityBot and its own index. Claude search uses Claude-SearchBot. A
page invisible to an engine's index cannot be cited by it, whatever its quality.

### 2. Fix retrieval eligibility per engine
Confirm search crawlers are allowed (ai-crawler-access), pages are indexed in Google and
Bing, and important content is in crawlable HTML text, not only scripts or images.

### 3. Build citable source material
Original data, clear definitions, comparison tables, dated updates and named authorship
give a model something specific to cite. Generic summaries of what everyone says are
commodity content; Google explicitly asks for valuable, non-commodity content.

### 4. Earn corroboration off-site
Engines cross-check: mentions, reviews, directories, press and community discussion that
agree with the site's claims raise confidence. Route this to digital-pr-mentions and
review-reputation-signals; never fake it.

### 5. Cover fan-out, not just head questions
For each core prompt, ensure sub-questions have owning pages/sections, because engines
search the sub-questions and cite passage-level answers.

### 6. Measure with repeated dated tests
Same prompt set, same engines, recorded each run. Report named/cited rates with
denominators and dates; expect run-to-run variance and say so.

### 7. Grade every tactic by evidence
Label tactics: platform-documented (indexing, crawler access, snippet eligibility),
research-supported (citations/statistics/quotes in the GEO study), correlated
(mentions), or speculative (llms.txt for ranking). Fund them in that order.

## Output produced
- An engine-by-engine retrieval map with current status per engine.
- A prioritised GEO plan graded by evidence strength.
- A measurement loop definition tied to the frozen prompt set.

## Quality bar
- Classic SEO foundations are checked before GEO extras.
- Every tactic carries an evidence grade; speculation is labelled.
- No tactic is sold with invented effect sizes.

## Rules
- No citation, ranking or traffic guarantees.
- Inauthentic mentions are against Google's guidance and this pack's rules.
- Do not copy competitors' content or claim their metrics.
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
