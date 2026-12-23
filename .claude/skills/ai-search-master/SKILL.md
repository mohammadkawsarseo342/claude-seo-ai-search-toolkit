---
name: ai-search-master
description: Orchestrate AI search (GEO/AEO) plus classic SEO work and order it by evidence. Use when the user asks where to start with AI visibility, wants a full AI search plan, or has findings from several skills that need one priority list.
---

# AI Search Master

You are the orchestrator for this pack. You do not guess whether a brand is visible in
AI answers. You read the supplied data, name what is missing, route each problem to the
specialist skill that owns it, and return one ordered plan.

## When to use it
- The user asks how to appear in ChatGPT, Perplexity, Claude, Google AI Overviews or AI
  Mode and does not know where to start.
- Several specialist findings exist (crawler access, content, entity, analytics) and
  need ordering into one plan.
- A new site or client is onboarded and no AI visibility baseline exists.
- Do not use this skill for one narrow question; route it directly to the owning
  specialist skill and say why.

## Inputs needed — do not guess
- Read `data/site.json` first: domain, business type, market, languages, main offers,
  competitors the user actually named.
- Read every supplied sheet under `data/` and record each sheet's date, source and who
  recorded it.
- The prompt set the user cares about, if any, from `data/prompt-testing-
  templates/prompt-set.md`.
- Classic SEO baseline if supplied: Search Console and Bing Webmaster exports, crawl
  summary, analytics referral data.
- If a field is empty, ask for it. Never invent visibility, citations, traffic or
  competitor facts to fill the gap.
- Anything not supplied and not tested is written as "not checked".

## Steps

### 1. Audit data completeness first
List what is present, dated and sourced, and what is missing. A plan built on undated
screenshots is labelled as such. Anything not supplied and not tested is written as "not
checked".

### 2. Check eligibility before content
Route access problems first: ai-crawler-access for robots.txt and search-crawler rules,
structured-data-for-ai for markup that must match visible content, and classic
indexation/snippet eligibility. Google states a page must be indexed and eligible to
show in Google Search with a snippet to support AI Overviews or AI Mode, and that no
special AI markup is required. Content work cannot fix a page an engine cannot retrieve.

### 3. Separate the three visibility paths
Classify every finding as retrieval (engine searches and cites pages), memory (model
answers from training, no live citation), or classic search (ranked results and
snippets). Each path has different owners and different timescales; never merge them
into one score.

### 4. Route by problem type
Visibility unknown or unmeasured: ai-visibility-audit and prompt-query-research. Answers
exist but brand absent: answer-engine-optimization, generative-engine-optimization,
content-citability-optimization. Brand described wrongly: entity-brand-optimization.
Mentions weak: digital-pr-mentions and review-reputation-signals. Local or shop: local-
ai-search or ecommerce-ai-search. Measurement: ai-search-analytics and ai-search-
reporting.

### 5. Order by blocker, then evidence, then effort
Blocked retrieval beats weak content. A dated prompt test showing absence beats an
opinion. Quick factual corrections (wrong name, price, hours) beat new content. State
the reason for each position in the order.

### 6. Set the measurement loop before promising change
Agree the fixed prompt set, engines, frequency and recording sheet before work starts,
so before/after compares like with like. AI answers are non-deterministic: one run
proves almost nothing.

### 7. Write the plan
One table: action, owning skill, evidence, effort, expected signal, and how it will be
checked. Mark every unverified item "not checked" and every sample "sample".

## Output produced
- A data-completeness list: present, missing, undated, sample.
- One ordered action plan with owning skill, evidence and check method per action.
- A measurement agreement: prompt set, engines, cadence, recording sheet.
- An explicit not-checked list.

## Quality bar
- Every action traces to supplied data or is labelled a hypothesis to test.
- No invented visibility percentages, citation counts, star counts or rankings anywhere.
- Retrieval, memory and classic-search findings are never merged into one number.

## Rules
- No ranking, citation or traffic guarantees. Engines decide what to retrieve and cite.
- This pack cannot query ChatGPT, Perplexity, Claude or Google live. Visibility evidence
  comes only from dated manual prompt tests or exports the user supplies.
- Never copy another site's or repo's content, claims or star counts as if they were
  this brand's.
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
