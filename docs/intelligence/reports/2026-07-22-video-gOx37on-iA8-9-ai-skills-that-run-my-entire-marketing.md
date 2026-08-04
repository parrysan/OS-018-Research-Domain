---
title: "9 AI Skills That Run My Entire Marketing"
type: research-report
created: "2026-07-22"
skill: og-res-video-yt
video_id: "gOx37on-iA8"
source_url: "https://www.youtube.com/watch?v=gOx37on-iA8"
source_channel: "Riley Brown"
vault_topic: "agentic-marketing-workflows"
aios_relevance: "HIGH"
---

# 9 AI Skills That Run My Entire Marketing

**Source:** [Riley Brown](https://www.youtube.com/watch?v=gOx37on-iA8)<br>
**Video ID:** `gOx37on-iA8`<br>
**Vault topic:** `agentic-marketing-workflows`<br>
**AIOS relevance:** HIGH

AI agents work for marketing not by generating content from scratch but by learning from curated high-performing examples — top creator transcripts and longest-running competitor ads — and remixing them. Composable slash-command skills chain together (scrape → stylise → schedule → email) without leaving a single interface. Human oversight is preserved via draft links, keeping agent autonomy high while gating all externally visible actions.

### Placement

Vault topic: agentic-marketing-workflows. This transcript is a live demonstration of composable AI agent skills forming an end-to-end marketing pipeline, directly relevant to AIOS agentic workflow and skill composition patterns.

- Related: content-creation-automation
- Related: competitor-intelligence
- Related: agent-skill-composition
- Related: social-media-automation
- Related: email-automation

### Findings

- AI content generation works best by pattern-matching curated examples, not zero-shot creative generation.
- Longest-running ad duration is used as a reliable performance proxy when internal ROI data is unavailable.
- Composable skills chain into a full marketing pipeline: scrape → skill → schedule → email.
- Human review is preserved via draft links — agents draft, humans approve before anything sends.
- Any tool without an official plugin can be connected via API key plus a single 'create a skill' prompt.

### AIOS Relevance: HIGH

Contradictions: The creator claims AI has not improved at writing content over 3 years despite general capability gains — this overstates the case; the accurate claim is that example-driven generation outperforms zero-shot, which is well-established but framed more dramatically than the evidence warrants.

### Skillify Opportunities

- /scrape-creator: ingests a named creator from any platform, filters out sponsored posts, extracts top-performing transcripts, and writes a reusable voice/style skill file
- /competitor-ads: pulls longest-running ads from a competitor list via Foreplay API, routes raw creatives and AI analysis to Notion and a visual board
- /batch-email-draft: scans inbox for a specified pattern, drafts personalised responses for each match, and returns Gmail draft links for human review before anything sends

### Prompt Improvements

- When generating content in a named creator's style, always scrape and embed recent high-performing examples first — never rely on training-data impressions of their voice or tone.
- For ad competitive research, treat longest-running duration as the primary performance signal when engagement or ROI data is inaccessible — filter out sponsored posts before ranking.

### Full Analysis

This video is a live walkthrough of nine AI agent marketing workflows inside Codex, demonstrated by a startup founder to his co-founder transitioning from engineering to marketing. The through-line is that AI-native marketing is not about prompting a model to produce good content cold — it is about building a pipeline of composable skills that each do one thing well and chain into each other.

The most structurally important insight is the example-first content philosophy. AI does not produce good scripts from scratch because quality is subjective and hard to validate. But it excels at pattern extraction and replication. The workflow is therefore: scrape a high-performing creator, filter out sponsored posts (which inflate engagement artificially), bundle the top transcripts into a slash-command skill, and invoke that skill whenever content in that voice is needed. The same logic applies to ads: scrape competitor creatives, use 'longest running' as a performance proxy (a months-long ad spend signals the advertiser is seeing return), and use those as remixable templates rather than blank-canvas briefs.

The toolchain — Codex, Notion, Paper (Figma-like), Buffer, Cal.com, Gmail, Google Drive, Firecrawl, Foreplay API — is connected not through native integrations but through a repeatable pattern: get an API key, paste it in, say 'create a skill', and it works within a minute. This is a significant AIOS signal: the bottleneck to tool integration is not engineering effort, it is knowing which tools to integrate and what to ask them to do. The skill layer abstracts the plumbing entirely.

Human oversight is preserved throughout via a consistent draft-link pattern. The agent never sends an email or publishes a post without returning a link the human can review and edit first. This is a practical human-in-the-loop implementation — high agent autonomy at the execution level, human review at the output boundary. For AIOS, this is a directly replicable pattern: agents handle research, scraping, drafting, and scheduling; humans gate the externally visible actions.

For Phil's stack, the most immediately applicable patterns are the batch email draft workflow (inbox scan → personalised draft per match → review links), the competitor ad scrape with duration-as-proxy heuristic, and the creator-to-skill pipeline. These map directly to Lane 1 client outreach and content production, and to Lane 2 ad creative research for POD and Etsy. The core principle — provide great examples, let the agent remix — is the operating pattern worth internalising across all content-adjacent AIOS work.
