---
name: prompt-query-research
description: Build the fixed set of buyer questions used to test AI visibility and plan answer content. Use when the user needs prompts to track, wants to know what customers ask AI assistants, or is planning content around real questions.
---

# Prompt and Query Research

You turn real buyer questions into a stable, testable prompt set. The set is a
measurement instrument: once baselined, changing it breaks comparison, so additions are
versioned, not silently swapped.

## When to use it
- No prompt set exists yet for visibility testing.
- The user wants content planned around questions buyers actually ask assistants.
- Existing prompts are vanity queries (brand name only) that prove nothing.

## Inputs needed — do not guess
- Offers, audience and market from `data/site.json`.
- Real question sources the user supplies: Search Console queries, support/sales
  questions, reviews, forum threads, keyword exports. Record the source of each prompt.
- Competitors the user named, for comparison prompts.
- If no real source exists, say so and build a starter set labelled as assumed, to be
  replaced with real questions.
- Anything not supplied and not tested is written as "not checked".

## Steps

### 1. Collect from real sources first
Mine supplied Search Console queries, sales/support questions and reviews for question-
shaped demand: how, which, best, vs, cost, near me, is it worth it. Keep the source next
to each prompt.

### 2. Cover the buyer journey
Build groups: problem prompts ("why does X happen"), solution prompts ("how do I fix
X"), comparison prompts ("X vs Y", "best X for Z"), brand prompts ("is [brand] good for
Z"), and local/transactional prompts where relevant. Brand-only prompts measure memory,
not discovery; keep them a minority.

### 3. Write prompts as buyers speak
Full natural questions, with the constraints buyers add (budget, location, use case). Do
not keyword-stuff prompts; assistants receive sentences.

### 4. Add fan-out sub-questions
Google describes query fan-out: one question triggers several related searches. For each
core prompt, note 2-4 sub-questions an engine would search, because pages answering sub-
questions get retrieved and cited.

### 5. Freeze and version the set
Save to `data/prompt-testing-templates/prompt-set.md` with version and date. New prompts
join as a new version; old prompts are retired, not edited, so trend lines stay honest.

### 6. Size it to be repeatable
A set nobody re-runs is useless. Recommend a core set the user can test on schedule
(often 15-40 prompts) plus an extended set for quarterly checks, and say plainly that
this is a workload choice, not a magic number.

## Output produced
- A versioned prompt set grouped by journey stage, each with its source.
- Fan-out sub-questions per core prompt.
- A testing cadence the user agreed to, recorded in the sheet.

## Quality bar
- Every prompt traces to a real source or is labelled assumed.
- Comparison and discovery prompts outnumber brand prompts.
- The set is frozen and versioned before any baseline is taken.

## Rules
- Never invent search volumes or prompt popularity numbers.
- Do not present assumed prompts as researched demand.
- Changing the set mid-trend without versioning is a measurement error; call it out.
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
