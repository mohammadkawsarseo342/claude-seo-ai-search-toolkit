---
name: entity-brand-optimization
description: Make the brand a clear, consistent entity engines can identify and describe correctly. Use when AI answers describe the business wrongly, confuse it with another, or omit basic facts.
---

# Entity and Brand Optimization

Engines answer from what the web consistently says about an entity. Inconsistent names,
descriptions and facts across the site, profiles and mentions make the model guess — and
it guesses wrong in public.

## When to use it
- AI answers state wrong facts about the business.
- The brand is confused with a similarly named business.
- Basic facts (what it does, where, for whom) differ across profiles.

## Inputs needed — do not guess
- Canonical facts from the user: legal/trading name, what it does in one sentence,
  locations, founding facts only if confirmed, official profiles.
- Current site About/home text and Organization schema if present.
- The wrong statements observed, with engine and date, from the audit log.
- Never invent founding dates, awards, credentials or locations.
- Anything not supplied and not tested is written as "not checked".

## Steps

### 1. Write the canonical fact sheet
One source of truth in `data/ai-visibility-templates/entity-fact-sheet.md`: name
variants, one-sentence description, offers, locations, contact, official URLs, logo.
Every other surface is corrected toward this sheet, not the reverse.

### 2. Audit surfaces against the sheet
Site home/about/contact, Google Business Profile, social profiles, directories, review
sites, press boilerplates. List each mismatch with the surface and the wrong value.

### 3. Fix the site's own signals first
Clear About page naming who the business is and is not, consistent name usage,
Organization/LocalBusiness schema matching visible text, sameAs links to official
profiles only.

### 4. Disambiguate from namesakes
Where confusion exists, add distinguishing facts engines can use: location, category,
founder name if public, and explicit "not affiliated with" only where true and needed.

### 5. Correct third-party errors at the source
Claim and fix directory/profile listings; ask publishers to correct factual errors with
evidence. Do not edit community content deceptively.

### 6. Re-test the wrong-fact prompts
After corrections have had time to be crawled, re-run the exact prompts that produced
wrong facts and record whether the error persists, with dates. Memory-path errors change
slowly; say so.

## Output produced
- A canonical entity fact sheet.
- A mismatch list per surface with the correction needed.
- A re-test plan for the prompts that produced wrong facts.

## Quality bar
- One fact sheet wins every conflict; no surface keeps its own version.
- Schema matches visible text exactly.
- Corrections are factual and evidenced, never promotional edits disguised as fixes.

## Rules
- Never invent entity facts to look more established.
- No fake profiles, reviews or mentions to manufacture corroboration.
- Wrong-fact fixes are not guaranteed to change model memory on any schedule.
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
