---
title: "How to perform an SEO HEIST using Claude/Codex"
type: research-report
created: "2026-07-26"
skill: og-res-video-yt
video_id: "wG2H46AtmxM"
source_url: "https://www.youtube.com/watch?v=wG2H46AtmxM"
source_channel: "Nico | AI Ranking"
vault_topic: "seo-competitor-analysis"
aios_relevance: "HIGH"
---

# How to perform an SEO HEIST using Claude/Codex

**Source:** [Nico | AI Ranking](https://www.youtube.com/watch?v=wG2H46AtmxM)<br>
**Video ID:** `wG2H46AtmxM`<br>
**Vault topic:** `seo-competitor-analysis`<br>
**AIOS relevance:** HIGH

Competitor weaknesses cluster in four auditable areas—on-site fundamentals, content depth, backlink quality, and AI search citations—and can be systematically exposed using Claude Code connected to SEO data APIs. The most overlooked vector is AI citations: answering fan-out queries (the sub-questions AI search engines ask themselves internally) makes a newer, smaller site citable over established competitors with vastly more authority. Ethical execution across all four layers compounds, while shortcuts get patched and cause lasting damage.

### Placement

Vault topic: seo-competitor-analysis. Core four-area SEO competitor audit framework demonstrated with real results using Claude Code and data APIs, directly applicable to Phil's Lane 1 client work and Lane 2 product sites.

- Related: ai-search-citations
- Related: content-strategy
- Related: backlink-building
- Related: on-site-seo
- Related: fan-out-queries

### Findings

- On-site SEO fundamentals (schema, headings, speed, title tags) can outrank older domains with no backlinks.
- Fan-out queries—AI search engines' internal sub-questions—drive AI citation ahead of entrenched larger competitors.
- Backlink quality (recognised entities, page relevance, anchor text context) beats raw backlink count.
- Content supporting transactional pages (FAQs, guides, pillar posts) outranks thin listing pages from large competitors.
- Local citations (Bing, Yelp, GMB, Foursquare) provide high-quality foundational backlinks at zero cost.

### AIOS Relevance: HIGH

Contradictions: The presenter claims to outrank a competitor for their own brand name using only on-site SEO but does not disclose the search volume or competition level of that brand name—results may not replicate for high-competition or well-known brands.

### Skillify Opportunities

- SEO competitor audit skill: given two URLs and a Data for SEO or Datawise API key, run the five-component on-site analysis (title tags, meta, schema, speed, image SEO) and return a scored comparison with a prioritised action list.
- Fan-out query content brief skill: given a seed keyword, retrieve fan-out queries from a connected SEO tool and generate a content brief mapping each query to a supporting blog post or FAQ section linked back to the transactional page.

### Prompt Improvements

- When Phil asks for SEO analysis, default to the four-area competitor audit sequence (fundamentals → content → backlinks → AI citations) before proposing any individual tactics.
- When generating a content strategy, always identify the primary transactional page first, then map all supporting content (FAQs, guides, pillar posts) back to it as authority feeders.

### Full Analysis

This video presents a structured four-area framework for finding and exploiting competitor weaknesses in SEO: on-site fundamentals, content depth, backlink quality, and AI search citations. The presenter demonstrates real results—outranking a decade-old real estate agency for their own brand name, and outranking a global property firm with 80,000+ listings and 400+ backlinks for a transactional keyword with zero backlinks of his own—by systematically executing each layer in sequence before moving to the next.

The on-site audit layer is the most immediately actionable for Phil's Lane 1 client work. Using Claude Code connected to a data API (Data for SEO or Datawise), a scored comparison across title tags, meta descriptions, heading structure, structured data, image SEO, and page speed identifies where a competitor is exposed. The key threshold the presenter names: win four of the five components to establish on-site dominance before pursuing other tactics. One weakness alone is insufficient; it is the accumulation that tips rankings.

The content section reframes informational content as transactional support rather than a standalone traffic play. The method: identify a seed keyword, extract people-also-ask and fan-out questions via a tool like Datawise, then build FAQ sections and pillar blog posts that link back to the core money page. This approach beat a globally recognised property brand whose category page had zero supporting content, demonstrating that topical depth on a focused keyword outweighs brand authority and backlink volume at the page level.

The AI citations section carries the highest signal for AIOS research. Fan-out queries are the internal sub-questions AI search engines (Google AI Overviews, ChatGPT search) ask themselves when decomposing a user query before synthesising an answer. Publishing structured content that directly answers these sub-questions causes the site to be cited in AI-generated responses—an increasingly valuable channel that most competitors are ignoring. The presenter shows a practical loop: find fan-out queries for a seed keyword via Datawise, write content answering each with citations and step guides, then track citation appearances in a brand tracker.

For Phil's context, this four-area framework maps directly onto a productisable Lane 1 service offering: a systematic audit-and-fix workflow that could be delivered to clients as a fixed-scope engagement. It also maps well to a reusable Claude Code skill—input two competitor URLs plus API credentials, output a prioritised action list across all four weakness categories—making it a strong candidate for the AIOS toolkit.

## Vault Capture

**Status:** committed
**Commit:** `d313393`
**Retroactively verified:** 2026-08-05 — this report predates per-page vault-capture tracking; status confirmed directly against vault git history rather than assumed.

**Topics touched:** `ai-search-citations`, `backlink-building`, `content-strategy`, `fan-out-queries`, `on-site-seo`, `seo-competitor-analysis`
