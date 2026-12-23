# Glossary

Plain-English definitions. Platform behaviour changes; check current vendor
documentation before relying on any entry.

- **AEO (answer engine optimization):** Making pages the clearest direct
  answer to specific questions so answer engines can extract and cite them.
- **GEO (generative engine optimization):** Term from Aggarwal et al.
  (arXiv Nov 2023, KDD 2024) for improving visibility inside generated
  answers: being retrieved, named and cited.
- **AI Overviews / AI Mode:** Google Search generative AI features.
  Eligibility: indexed and eligible to show with a snippet; Google states no
  special AI markup or files are required.
- **Query fan-out:** An engine splitting one question into several related
  searches and citing pages that answer the sub-questions.
- **Retrieval / grounding:** The engine searches an index, reads candidate
  pages, and writes an answer citing passages. Distinct from answering from
  model memory with no live search.
- **Citation:** A link/reference from a generated answer to a source page.
  Being named without a link is a mention, not a citation; track separately.
- **Entity:** A distinct thing (business, person, product) engines identify
  and describe from consistent facts across the web.
- **Training crawler:** Collects content that may train models (GPTBot,
  ClaudeBot). Blocking it does not remove a site from AI search answers.
- **AI search crawler:** Indexes pages for AI search answers (OAI-SearchBot,
  Claude-SearchBot, PerplexityBot). Blocking it removes eligibility to be
  shown/cited by that engine.
- **User-fetch agent:** Fetches a page because a user asked (ChatGPT-User,
  Claude-User, Perplexity-User); may not follow robots.txt.
- **Google-Extended:** A robots.txt product token, not a crawler. Controls
  training and grounding in Google AI products outside Search; does not
  affect Google Search inclusion or ranking.
- **llms.txt:** Community-proposed Markdown file summarising a site for AI
  tools. Not a standard; Google Search does not use it; best-supported use
  is documentation for coding agents.
- **E-E-A-T:** Experience, Expertise, Authoritativeness, Trustworthiness —
  Google's quality framing. Not a ranking factor and not a score; trust is
  the most important element.
- **Snippet eligibility:** A page being allowed to show a text snippet in
  Google Search (not blocked by nosnippet/noindex). Gates AI Overviews/AI
  Mode support.
- **Prompt set:** The frozen, versioned list of buyer questions used for
  repeatable manual visibility testing.
- **Share of AI voice:** How often a brand is named/cited across a defined
  prompt set and period — only meaningful with denominators and dates.
- **Not checked:** This pack's honest label for anything unmeasured.
