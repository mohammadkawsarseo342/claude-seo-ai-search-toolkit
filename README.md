# Claude SEO Skills for AI Search

Better Data. Better Skills. Better Visibility.

Classic SEO gets pages ranked. AI search — Google AI Overviews and AI Mode,
ChatGPT search, Perplexity, Claude — decides which brands get named and which
pages get cited inside generated answers. This pack covers both: 16 Claude
skills for GEO (generative engine optimization), AEO (answer engine
optimization) and the classic foundations underneath them, plus a `data/`
folder holding your site's real facts and dated test records.

What this pack will not do is pretend. Claude cannot query ChatGPT, Perplexity
or Google live from inside this pack, so visibility evidence comes from dated
manual prompt testing and exports you supply. Google states there are no
additional requirements or special optimizations to appear in AI Overviews or
AI Mode beyond being indexed and eligible to show with a snippet, and that
llms.txt and special AI markup are not used by Google Search. This pack is
built on that reality: retrieval first, citable content second, corroboration
third, measurement always.

The honesty rule runs through everything: **Claude never invents the data.**
No invented citations, visibility percentages, traffic, reviews, prices or
rankings. Untested means "not checked". Sample data is labelled sample. And
no skill here guarantees rankings, citations, mentions or traffic — engines
decide what to retrieve and cite. "Better Visibility" is a direction of work,
not a promised outcome.

## The 16 skills

| # | Skill | What it does |
| --- | --- | --- |
| 1 | `ai-search-master` | AI Search Master |
| 2 | `ai-visibility-audit` | AI Visibility Audit |
| 3 | `prompt-query-research` | Prompt and Query Research |
| 4 | `answer-engine-optimization` | Answer Engine Optimization (AEO) |
| 5 | `generative-engine-optimization` | Generative Engine Optimization (GEO) |
| 6 | `entity-brand-optimization` | Entity and Brand Optimization |
| 7 | `content-citability-optimization` | Content Citability Optimization |
| 8 | `structured-data-for-ai` | Structured Data for AI Search |
| 9 | `ai-crawler-access` | AI Crawler Access |
| 10 | `llms-txt-and-ai-files` | llms.txt and AI Files |
| 11 | `digital-pr-mentions` | Digital PR and Brand Mentions |
| 12 | `review-reputation-signals` | Review and Reputation Signals |
| 13 | `local-ai-search` | Local AI Search |
| 14 | `ecommerce-ai-search` | Ecommerce AI Search |
| 15 | `ai-search-analytics` | AI Search Analytics |
| 16 | `ai-search-reporting` | AI Search Reporting |

## Architecture

```
claude-seo-ai-search-toolkit/
  .claude/skills/
    ai-search-master/SKILL.md
    ai-visibility-audit/SKILL.md
    prompt-query-research/SKILL.md
    answer-engine-optimization/SKILL.md
    generative-engine-optimization/SKILL.md
    entity-brand-optimization/SKILL.md
    content-citability-optimization/SKILL.md
    structured-data-for-ai/SKILL.md
    ai-crawler-access/SKILL.md
    llms-txt-and-ai-files/SKILL.md
    digital-pr-mentions/SKILL.md
    review-reputation-signals/SKILL.md
    local-ai-search/SKILL.md
    ecommerce-ai-search/SKILL.md
    ai-search-analytics/SKILL.md
    ai-search-reporting/SKILL.md
  data/
    site.json
    site-example.json
    ai-visibility-templates/
    prompt-testing-templates/
    audit-templates/
    reporting-templates/
    schema-templates/
  examples/
    claude-seo-ai-search-toolkit-example.md
  WORKFLOW.md
  GLOSSARY.md
  README.md
  LICENSE
```

## How to use

### 1. Clone or copy the pack into a project
Copy the whole folder into your project so `.claude/skills/` sits at the
project root. With Claude Code the skills load directly; keep `data/` beside
them — the skills read it. One pack copy per site/client, so data never leaks
between brands.

### 2. Or use it as a Claude.ai Project
Create a Project, upload the SKILL.md files you need plus your filled `data/`
sheets as project knowledge, and paste the relevant skill's instructions at
the start of a chat when you want that workflow followed exactly. What does
not travel automatically is file access: you attach exports yourself and save
updated sheets back to your copy.

### 3. Fill the data first — with real facts
Fill `data/site.json` (see labelled `data/site-example.json` for shape),
build the frozen prompt set in `data/prompt-testing-templates/prompt-set.md`,
and record dated manual tests in `prompt-test-log.md`. Empty fields mean
ask, never invent.

### 4. Start with ai-search-master
It audits data completeness, checks retrieval eligibility before content,
separates retrieval / memory / classic-search findings, and routes each
problem to the specialist skill in evidence order.

## Rules

1. **Real data only.** Every number and fact comes from supplied data, a
   dated test, or a named primary source.
2. **"Not checked" is a valid answer.** Never fill gaps with plausible values.
3. **No guarantees.** Rankings, citations and traffic are decided by engines.
4. **No live querying claims.** This pack cannot query AI engines; manual
   prompt testing is recorded with engine, date and denominator.
5. **Classic foundations first.** Crawlable, indexed, snippet-eligible,
   helpful content before AI-specific extras.
6. **No inauthentic signals.** No fake reviews, mentions, accounts or
   undisclosed paid placement. Google explicitly warns against inauthentic
   mentions.
7. **Owner decides crawler policy.** Training vs AI-search access is a
   business/rights choice; skills explain consequences, owners choose.
8. **Consistent entity facts.** One fact sheet wins every conflict across
   site, profiles, directories and schema.
9. **Evidence-graded tactics.** Platform-documented before
   research-supported before correlated before speculative (llms.txt).

## FAQ

### Will this get me cited by ChatGPT / Perplexity / AI Overviews?
No pack can promise that. This one fixes the things that block citation
(crawler access, indexation, snippet eligibility), builds citable content and
genuine corroboration, and measures with dated prompt tests so you can see
change honestly instead of guessing.

### Do I need Claude Code?
No. Skills are plain Markdown: use them in a Claude.ai Project or paste one
into any Claude chat with your data. You cannot skip the data either way.

### Can I use this for clients?
Yes, MIT-licensed, including commercially. Keep one `data/` copy per client
and report under the same honesty rules.

### Should I publish llms.txt?
Optional. It is a community proposal, not a standard. Google says Search
(including AI Overviews/AI Mode) does not use it and publishing neither helps
nor harms Google visibility; no major AI search engine has confirmed using
it for citations. Its best-supported use is documentation read by coding
agents. The llms-txt-and-ai-files skill walks through the decision.

### Should I block AI crawlers?
That is the owner's choice, made per purpose: training crawlers (GPTBot,
ClaudeBot), AI search crawlers (OAI-SearchBot, Claude-SearchBot,
PerplexityBot) and user-fetch agents are separate switches. Blocking search
crawlers removes you from AI answers; blocking training does not. The
ai-crawler-access skill lays out consequences before you decide.

### How long until results?
Access and factual fixes can show in retrieval quickly once crawled; content
and mention work compounds over weeks to months; model-memory change is
slowest and unscheduled. Anyone giving you a date is guessing. Measure with
the frozen prompt set on a schedule.

## Licence
MIT — see `LICENSE`. © 2026 Mohammad Kawsar.
