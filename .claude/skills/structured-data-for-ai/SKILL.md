---
name: structured-data-for-ai
description: Add and fix schema.org markup that matches visible content and supports rich results and entity clarity. Use when markup is missing, wrong, or being sold as an AI-ranking trick.
---

# Structured Data for AI Search

Structured data labels what a page contains. Google is explicit: AI Overviews and AI
Mode need no special schema, and markup makes a page eligible for rich results, never
guaranteed to show. Its value here is accuracy and eligibility, not magic.

## When to use it
- Markup is missing, invalid, or contradicts visible text.
- The user was told schema will get them cited by AI and wants the truth.
- Product, local business, article or organization facts need machine-readable clarity.

## Inputs needed — do not guess
- Visible page facts only: name, price, availability, hours, author, dates — as shown to
  users.
- Current markup if any, and Rich Results Test / validator output if supplied.
- Business facts from `data/site.json` and the entity fact sheet.
- Never mark up facts that are not visible or not true.
- Anything not supplied and not tested is written as "not checked".

## Steps

### 1. Choose types Google still supports
Organization and WebSite for identity, BreadcrumbList, Article with real authors,
Product with real offers, LocalBusiness where customers visit, Event, JobPosting,
VideoObject where they genuinely apply. Check Google's structured data gallery for
current support before adding a type.

### 2. Retire dead expectations
FAQ rich results stopped for all sites on 7 May 2026; HowTo rich results ended in 2023;
sitelinks search box ended in 2024. Existing FAQPage markup is harmless and may help
other tools read Q&A, but do not add it chasing a Google rich result, and never claim it
earns AI citations.

### 3. Match visible content exactly
Every marked-up value appears on the page in the same form. Prices, ratings and reviews
in markup that users cannot see are a manual-action risk and a trust failure.

### 4. Use only real reviews and ratings
AggregateRating only from genuine, visible reviews collected compliantly. Self-serving
ratings for your own business on your own site are ineligible for review rich results.

### 5. Connect the entity graph
Organization with logo, sameAs to official profiles, contact points that are real;
Article author as a Person with a real profile page. Consistency with the entity fact
sheet is the point.

### 6. Validate before and after
Run Rich Results Test for eligibility and a schema validator for syntax; record results
with dates in `data/schema-templates/schema-audit-sheet.md`. Eligibility is not a
promise of display.

### 7. Maintain on change
Price, hours or availability changes update markup in the same deploy. Stale markup is
worse than none: it teaches engines wrong facts confidently.

## Output produced
- A schema plan per page type with exact properties from visible facts.
- Validation results recorded with dates.
- A maintenance rule tying markup updates to fact changes.

## Quality bar
- Markup mirrors visible text value-for-value.
- Only currently supported types are added for Google features.
- No invented ratings, reviews, prices or dates.

## Rules
- Schema does not guarantee rich results, rankings or AI citations.
- Never mark up hidden, fake or borrowed facts.
- Do not sell llms.txt or schema as a citation lever.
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
