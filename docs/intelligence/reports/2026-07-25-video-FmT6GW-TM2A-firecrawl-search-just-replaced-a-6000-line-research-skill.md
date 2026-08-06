---
title: "Firecrawl Search Just Replaced a 6000 Line Research Skill"
type: research-report
created: "2026-07-25"
skill: og-res-video-yt
video_id: "FmT6GW-TM2A"
source_url: "https://www.youtube.com/watch?v=FmT6GW-TM2A"
source_channel: "Firecrawl"
vault_topic: "web-research-skills"
aios_relevance: "HIGH"
---

# Firecrawl Search Just Replaced a 6000 Line Research Skill

**Source:** [Firecrawl](https://www.youtube.com/watch?v=FmT6GW-TM2A)<br>
**Video ID:** `FmT6GW-TM2A`<br>
**Vault topic:** `web-research-skills`<br>
**AIOS relevance:** HIGH

Firecrawl search returns full page Markdown content alongside URLs — unlike standard search tools that return links only. This makes it a powerful single-call research primitive that can replace multi-step scrape-after-search pipelines, and can be composed with specialised APIs (Hacker News Algolia, GitHub Search) run in parallel to produce grounded, signal-rich summaries.

### Placement

Vault topic: web-research-skills. This video demonstrates building a reusable agent research skill using Firecrawl search, directly relevant to AIOS skill design and web research tooling.

- Related: agent-tools
- Related: skill-creation
- Related: parallel-search
- Related: data-sources
- Related: community-signals

### Findings

- Firecrawl search returns full Markdown page contents, not just URLs, in one call.
- Works without an API key; free credits available — low barrier for AIOS skills.
- Parallel execution across Firecrawl, Hacker News, and GitHub reduces latency significantly.
- Time-based recency filtering (days → TBS value) enables fresh, scoped research queries.
- Social signals (HN points/comments, GitHub stars) can be captured as grounding metadata.

### AIOS Relevance: HIGH

Contradictions: The author explicitly notes the demo is not a replacement for the full Last 30 Days skill (6,000 lines, 85 modules), which includes BM25 relevance scoring, de-duplication, and browser-auth social scraping not replicated here.

### Skillify Opportunities

- Build a `research-firecrawl` AIOS skill that accepts a topic + days argument, runs Firecrawl search + HN Algolia + GitHub in parallel, and returns a grounded Markdown summary with citations — replicating the core of this demo as an installable Claude Code skill.
- Extend the existing `last30days` skill to optionally swap its default search engine for Firecrawl search, providing richer page content without requiring Brave or Perplexity API keys.

### Prompt Improvements

- When instructing AIOS to research a topic, specify: 'Use Firecrawl search (not scrape) to retrieve full page content in one step; supplement with Hacker News Algolia and GitHub Search APIs for community signal and recency.'
- Add a system prompt note that Firecrawl search supports a `tbs` (time-based search) parameter convertible from a plain 'last N days' instruction, enabling precise recency scoping without post-filtering.

### Full Analysis

This video demonstrates how Firecrawl's search feature — which returns full scraped Markdown content alongside results, not just URLs — can be used as the backbone of a lightweight agent research skill. The author rebuilds the core behaviour of the popular 'Last 30 Days' skill (by Matt Van Horn) in a fraction of the code, using a simple Bun/TypeScript project invoked via NPX or BunX with no installation required.

The architecture is instructive for AIOS skill design. Rather than a monolithic pipeline, the skill composes three parallel searches: Firecrawl (for general web), Hacker News via the Algolia API (for community discussion and points/comments signals), and GitHub Search API (for repository activity and star counts). All three run concurrently before results are flattened and handed to the model for summarisation. This pattern — parallel heterogeneous sources, normalised output shape, social signals as metadata — is directly reusable in AIOS research skills.

A key practical insight is that Firecrawl search works without an API key at a free tier, making it an accessible default for AIOS research tooling that doesn't require Brave or Perplexity API keys. The `--scrape-options mainContent:true` flag strips headers and footers, keeping context windows lean. Time-based filtering is handled by converting a plain 'last N days' argument into a TBS query parameter, enabling scoped recency without post-hoc filtering.

The author is candid about limits: the demo does not replicate BM25 relevance scoring, de-duplication, or the browser-cookie-based social media scraping that gives Last 30 Days access to gated content like X/Twitter. For AIOS, this suggests Firecrawl search is best positioned as a fast, clean research primitive for open-web sources, complemented by specialised APIs for community platforms rather than browser-auth scraping.

For AIOS skill builders, the takeaway is clear: Firecrawl search collapses the search-then-scrape two-step into a single call, parallel source composition is a low-effort latency win, and social engagement numbers (stars, upvotes, comment counts) make for richer grounding metadata than URL lists alone.

## Vault Capture

**Status:** committed
**Commit:** `f98a9ee`
**Retroactively verified:** 2026-08-05 — this report predates per-page vault-capture tracking; status confirmed directly against vault git history rather than assumed.

**Topics touched:** `agent-tools`, `community-signals`, `data-sources`, `parallel-search`, `skill-creation`, `web-research-skills`
