---
title: "How I Built INSANE WordPress Websites In 20 Minutes (Claude Code)"
type: research-report
created: "2026-07-28"
skill: og-res-video-yt
video_id: "Gt8tT-xf6g4"
request_id: "Gt8tT-xf6g4-ff3cce1eb07c"
start_seconds: 0
source_url: "https://www.youtube.com/watch?v=Gt8tT-xf6g4"
source_channel: "Jono Catliff"
vault_topic: "vibe-coding"
aios_relevance: "HIGH"
---

# How I Built INSANE WordPress Websites In 20 Minutes (Claude Code)

**Source:** [Jono Catliff](https://www.youtube.com/watch?v=Gt8tT-xf6g4)<br>
**Video ID:** `Gt8tT-xf6g4`<br>
**Vault topic:** `vibe-coding`<br>
**AIOS relevance:** HIGH

This video demonstrates a complete Claude Code → WordPress production pipeline: design extraction via Claude Design, brand-consistent page generation in custom PHP, and editable block-builder pages — all orchestrated through conversational prompts. The Nova Mira plugin acts as the WordPress action bridge, filling the role an MCP server would in a more mature agentic stack. Injecting personal tone/humor .md files into the Claude context is a practical pattern for preventing AI-generic output at scale.

### Placement

- Primary: vibe-coding — The core workflow is building complete WordPress sites through conversational prompts to Claude Code — no manual coding, just intent expressed in plain language.
- Related: mcp-tool-orchestration — Nova Mira acts as a WordPress bridge plugin enabling Claude Code to take actions inside WordPress — structurally analogous to an MCP tool connector.
- Related: ai-copywriting-workflow — Tone and humor .md context files injected into Claude encode personal voice to prevent AI slop — a repeatable pattern for voice-consistent AI writing.
- Related: on-site-seo — Claude Code is used to fully automate on-page SEO tasks — internal links, external links, keyword density — collapsing what was manual hours into a single prompt.
- Related: agentic-coding — Claude Code acts as the senior engineer throughout, installing plugins, writing custom PHP, updating themes, and building editable Gutenberg/Elementor pages from a single prompt.

### Findings

- Claude Design extracts brand kits from screenshots, replicating colors, typography, and spacing across all future pages.
- Nova Mira plugin bridges Claude Code to WordPress, enabling programmatic page, post, and plugin management.
- Custom PHP approach yields pixel-perfect 10/10 sites; Gutenberg/Elementor yields editable but lower-quality pages.
- Tone and humor .md context files injected into Claude prevent AI slop by encoding personal writing voice.
- Claude Code automates on-page SEO — internal links, external links, keyword optimization — in a single prompt.

### AIOS Relevance: HIGH

Contradictions: The presenter claims Elementor-built pages score '6.5–7/10' quality but acknowledges he one-shotted without iteration — the floor/ceiling framing may understate Elementor's ceiling with proper prompting. Nova Mira is described as one-directional (Claude → WordPress only), which limits read-back confirmation loops that more mature agentic tool integrations would require.

### Skillify Opportunities

- wordpress-page-builder skill: wraps the Nova Mira connection setup, Claude Design brand-kit extraction, and page generation into a single guided workflow — accepts a Dribbble screenshot URL + existing site screenshots and outputs a deployed WordPress page.
- blog-post-voice-injector skill: takes sample writing (emails, LinkedIn posts, past blogs) and outputs a structured tone.md + humor.md context file pair ready to inject into any Claude Code blog-post generation prompt.

### Prompt Improvements

- Add a 'WordPress agentic stack' section to AIOS context noting Nova Mira as the current best bridge between Claude Code and WordPress, with its one-directional limitation flagged — so future agents know to build confirmation loops via page-fetch rather than relying on write acknowledgement alone.
- Add guidance that .md context files (tone, humor, opinions) are the AIOS pattern for encoding personal voice in AI-generated content — agents should proactively offer to create these files when asked to write anything requiring a consistent human voice.

### Full Analysis

This video presents a full-stack Claude Code → WordPress workflow that compresses what was historically a 5–10 hour design and build process into under 30 minutes. The pipeline has three distinct phases: (1) brand extraction using Claude Design, which ingests screenshots of an existing site and outputs a design system capturing colors, typography, spacing, and UI components; (2) visual layout sourcing from Dribbble, where a preferred layout screenshot is attached to guide the page structure; and (3) code generation and deployment via Claude Code, which writes the page and pushes it live into WordPress through the Nova Mira plugin bridge.

The Nova Mira integration is the critical infrastructure piece. It is a WordPress plugin that accepts instructions from Claude Code and executes them inside WordPress — creating pages, installing plugins, updating themes, modifying navigation bars and footers. In AIOS terms it functions as a domain-specific tool connector, filling the role an MCP server would in a more formal agentic architecture. Its one-directional nature (write-only, no read-back) is a current limitation: agents cannot confirm the rendered state, only that the write was accepted.

A key design decision surfaced in the video is the quality–editability trade-off: custom PHP output achieves pixel-perfect 10/10 fidelity but requires Claude Code for all subsequent edits; Gutenberg and Elementor output is natively editable by non-technical users but caps around 6–7/10 visual quality. For AIOS this maps directly to the autopilot/copilot framing — the custom PHP path is autopilot (agent owns the artefact), the block-builder path is copilot (human retains edit control).

The voice-injection pattern is the most transferable AIOS insight. The presenter creates tone.md and humor.md files from sample writing — existing blog posts, emails, LinkedIn content — and instructs Claude to decode the style into reusable heuristics. These files are then referenced in every subsequent content generation prompt, preventing AI-generic output. This is a lightweight, file-based approach to persistent voice that any AIOS content workflow could adopt immediately without needing a vector store or fine-tuning.

Finally, the on-page SEO automation section demonstrates that Claude Code can collapse a multi-hour manual SEO pass — internal linking, external linking, keyword placement, readability — into a single prompt appended to any content generation request. Combined with the voice injection pattern, this creates a viable one-prompt → publish-ready, voice-consistent, SEO-optimised blog post workflow that scales to high publishing volume without quality degradation.


## Vault Capture

**Status:** committed
**Commit:** `2b72ee78fd9fb2affa432c34d3d839b42d1e4cc5`
**Raw source:** `/Users/snoopdog/OG/vault/raw/2026-07-28_Gt8tT-xf6g4_ff3cce1eb07c_vibe-coding.md`

### vibe-coding
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/vibe-coding.md`  
**Why here:** The core workflow is building complete WordPress sites through conversational prompts to Claude Code — no manual coding, just intent expressed in plain language.

- Claude Design extracts brand kits from screenshots, replicating colors, typography, and spacing across all future pages.
- Nova Mira plugin bridges Claude Code to WordPress, enabling programmatic page, post, and plugin management.
- Custom PHP approach yields pixel-perfect 10/10 sites; Gutenberg/Elementor yields editable but lower-quality pages.

### mcp-tool-orchestration
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/mcp-tool-orchestration.md`  
**Why here:** Nova Mira acts as a WordPress bridge plugin enabling Claude Code to take actions inside WordPress — structurally analogous to an MCP tool connector.

- Nova Mira plugin bridges Claude Code to WordPress, enabling programmatic page, post, and plugin management.

### ai-copywriting-workflow
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/ai-copywriting-workflow.md`  
**Why here:** Tone and humor .md context files injected into Claude encode personal voice to prevent AI slop — a repeatable pattern for voice-consistent AI writing.

- Tone and humor .md context files injected into Claude prevent AI slop by encoding personal writing voice.

### on-site-seo
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/on-site-seo.md`  
**Why here:** Claude Code is used to fully automate on-page SEO tasks — internal links, external links, keyword density — collapsing what was manual hours into a single prompt.

- Claude Code automates on-page SEO — internal links, external links, keyword optimization — in a single prompt.

### agentic-coding
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/agentic-coding.md`  
**Why here:** Claude Code acts as the senior engineer throughout, installing plugins, writing custom PHP, updating themes, and building editable Gutenberg/Elementor pages from a single prompt.

- Claude Design extracts brand kits from screenshots, replicating colors, typography, and spacing across all future pages.
- Nova Mira plugin bridges Claude Code to WordPress, enabling programmatic page, post, and plugin management.
- Custom PHP approach yields pixel-perfect 10/10 sites; Gutenberg/Elementor yields editable but lower-quality pages.
