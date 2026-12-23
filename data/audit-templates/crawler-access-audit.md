# Crawler Access Audit

Current robots.txt rules sorted by job: training, AI search, user fetch. Record the live
file, not the intended one.

| Token | Vendor | Job (training / search / user fetch) | Current rule | Owner decision | Consequence understood? | Date verified live |
| --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |

## Notes
- Training: GPTBot, ClaudeBot, CCBot, Google-Extended, Applebot-Extended. AI search:
  OAI-SearchBot, Claude-SearchBot, PerplexityBot, Googlebot, Bingbot. User fetch:
  ChatGPT-User, Claude-User, Perplexity-User.
- Google-Extended is a product token, not a crawler, and does not affect Google Search
  inclusion.
- A named group replaces the * group for that crawler: repeat private-path disallows in
  allowed groups.
