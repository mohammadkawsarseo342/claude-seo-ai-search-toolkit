---
name: llms-txt-and-ai-files
description: Decide whether to publish llms.txt or similar AI-facing files, and write an accurate one if chosen. Use when the user asks about llms.txt, markdown mirrors, or AI text files.
---

# llms.txt and AI Files

llms.txt is a community proposal (September 2024, llmstxt.org), not a standard. Google
states Search, including AI Overviews and AI Mode, does not use it and that publishing
one neither helps nor harms Google visibility. No major AI search engine has confirmed
using other sites' llms.txt to decide citations.

## When to use it
- The user asks whether llms.txt will improve AI rankings or citations.
- A docs-heavy site wants coding agents and AI tools to find key pages.
- A platform auto-generated an llms.txt the user has not reviewed.

## Inputs needed — do not guess
- Site structure and the pages that genuinely matter, from `data/site.json` and the
  sitemap.
- The owner's goal: documentation discovery, agent support, or ranking (ranking is not a
  supported reason).
- Current llms.txt if one exists, checked for accuracy.
- Anything not supplied and not tested is written as "not checked".

## Steps

### 1. Give the honest status first
State plainly: not a ranking or citation lever on current evidence; Google ignores it
for Search; its best-supported use is software documentation read by coding agents and
tools that choose to fetch it. Publishing is low-cost and harmless for Google, which is
different from effective.

### 2. Decide by use case
Docs/API sites: reasonable to publish. Marketing/local/ecommerce sites expecting
citations: fix retrieval, content and mentions first; llms.txt is optional polish, never
the plan.

### 3. Write it accurately if publishing
Markdown at /llms.txt: site name, one-paragraph summary, then curated links to key pages
with short descriptions, grouped by section. Only real, live URLs; descriptions that
match the pages.

### 4. Keep it maintained or remove it
A stale llms.txt pointing at dead pages misleads the few tools that read it. Tie updates
to site-structure changes, or delete it.

### 5. Do not confuse it with access control
llms.txt cannot allow or block anything. Access decisions belong in robots.txt (ai-
crawler-access); private content needs authentication.

### 6. Check platform-generated files
If a CMS/platform generates llms.txt automatically, review its contents for wrong facts
and dead links, and know how to edit or disable it.

## Output produced
- A clear publish / do-not-publish decision with reasons.
- If publishing: an accurate llms.txt draft with only live URLs.
- A maintenance owner and trigger for updates.

## Quality bar
- Status claims match current evidence; no ranking promises.
- Every linked URL is live and described accurately.
- The file is never presented as access control or an SEO requirement.

## Rules
- Never sell llms.txt as a citation or ranking tactic.
- Do not stuff it with marketing claims engines cannot verify.
- Re-check platform documentation before repeating status claims; this area changes.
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
