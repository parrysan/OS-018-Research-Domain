---
title: "L8 Principal's Agentic Engineering Setup (just copy him)"
type: research-report
created: "2026-07-18"
skill: og-res-video-yt
video_id: "8ZgpAXe5V5w"
source_url: "https://youtu.be/8ZgpAXe5V5w?is=XExJeaZQbZEn1avJ"
source_channel: "David Ondrej"
vault_topic: "agentic-engineering-setup"
aios_relevance: "HIGH"
---

# L8 Principal's Agentic Engineering Setup (just copy him)

## Source

**Video:** https://youtu.be/8ZgpAXe5V5w?is=XExJeaZQbZEn1avJ
**Channel:** David Ondrej
**Speaker:** "Kun" — former L8 Principal Engineer at Meta, Microsoft, Atlassian; now solo builder
**Analysis basis:** transcript-first. No substance inferred from title, thumbnails, channel reputation, or prior knowledge.

---

## Executive Summary

- Kun runs a single orchestrating agent ("First Mate") that coordinates all other sub-agents, eliminating the cognitive overhead of juggling 20–30 parallel sessions manually.
- His primary bottleneck has shifted from writing code to validating AI-generated code; he solved this with an adversarial review pipeline ("No Mistakes") that auto-fixes bugs, updates docs, runs tests, and babysits CI before presenting a PR for merge.
- He has developed and open-sourced a set of agent-optimised CLI/tool standards (axi.md) and built concrete wrappers (GitHub axi, Chrome DevTools axi, Lavish, quota axi) that reduce token cost and increase task success rates versus naive MCP or standard CLI usage.
- Model selection is driven by subscription quota, not raw capability: he routes tasks to whichever model has quota remaining, using a rules file inside First Mate to specify model + reasoning effort per task type.
- His core operating mode is "brain dump to First Mate, deal only with genuinely ambiguous decisions" — everything else is delegated.

---

## Instructions Captured from the Video

### Terminal / Session Setup

- **Instruction:** Use a frameless terminal window via Wezterm.
  - **How / details:** Configure Wezterm to remove the window border entirely; add background blur. "I like it to look good — when I work I can look at a pleasing experience."
  - **Why / rationale:** Aesthetic calm reduces friction; keeps hands on keyboard.
  - **Status:** explicit

- **Instruction:** Use Herder (transcript spelling) as the terminal multiplexer instead of tmux or Zellij.
  - **How / details:** Herder is described as "a modern version of tmux." It exposes a Spaces concept (workspaces per project) and an Agents panel showing running agent sessions and their working/idle status. Previous tools (tmux, Zellij) are explicitly described as not understanding what an agent is.
  - **Why / rationale:** Agent-aware status display means you never have to switch into a sub-session just to check whether it is still working or waiting on you.
  - **Status:** explicit

- **Instruction:** Run everything on a Mac Mini; connect from phone via SSH to the same Herder session.
  - **How / details:** SSH into Mac Mini → the exact same terminal session appears on the phone. GUI-based multiplexers do not support this cleanly.
  - **Why / rationale:** Single compute node; remote access without losing state.
  - **Status:** explicit

### Orchestration: First Mate

- **Instruction:** Build or adopt a single orchestrating agent ("First Mate") as your only direct interlocutor for day-to-day work.
  - **How / details:** First Mate is defined by an `agents.md` file and a set of bash scripts in a `bin/` folder in its working directory. The bash scripts handle deterministic steps so First Mate does not spend tokens on them. Both files are in the current directory, so First Mate can self-modify when it hits a bug.
  - **Why / rationale:** Eliminates the need to hold 20–30 agent sessions in your head. You talk to one agent; it routes everything.
  - **Status:** explicit

- **Instruction:** First Mate delegates tasks to "crew mates" (sub-agents) rather than executing them directly.
  - **How / details:** When you ask First Mate something, it spawns a crew mate for that task rather than handling it itself. This keeps First Mate available for new prompts while the crew mate works in the background.
  - **Why / rationale:** If First Mate handles the task itself, it is blocked for the duration and you cannot submit new thoughts.
  - **Status:** explicit

- **Instruction:** Write a rules file that tells First Mate which model and reasoning effort to use per task type.
  - **How / details:** The speaker shows a file of routing rules, e.g. "for any high-complexity technical design and product design, use [model name] in Claude Code. By default use GPT-5.6 Soul." First Mate reads this file when dispatching crew mates.
  - **Why / rationale:** Quota management — the most capable model is reserved for tasks that genuinely need it.
  - **Status:** explicit

- **Instruction:** Invest time upfront to define when First Mate should escalate back to you versus act autonomously.
  - **How / details:** Speaker describes writing explicit instructions to First Mate specifying conditions for escalation. Getting this wrong in either direction (too much autonomy vs. too many interruptions) is the main tuning challenge.
  - **Why / rationale:** "Agents going wild and doing the wrong thing" is the failure mode of over-autonomy; constant interruptions defeat the purpose.
  - **Status:** explicit

- **Instruction:** Trust builds incrementally — start with First Mate as a prototype, observe, then extend autonomy as it proves itself.
  - **How / details:** Speaker says he initially had many routing problems (wrong crew mate assigned, conflicting tasks). He optimised iteratively until mistakes became rare.
  - **Why / rationale:** Delegating too much too early causes compound errors that are expensive to unwind.
  - **Status:** explicit

### Working Mode / Brain Dump

- **Instruction:** Operate in "brain dump" mode — send every thought to First Mate and let it determine next steps.
  - **How / details:** "Everything I want to do I just tell First Mate I want to do that and then I can forget about it. It will either get done or it will come back to me as a decision to be made."
  - **Why / rationale:** Keeps cognitive load at "ambiguous decisions only."
  - **Status:** explicit

- **Instruction:** The only things that should consume your attention are genuinely ambiguous decisions — everything else should be delegated.
  - **How / details:** Speaker contrasts this with the old mode of tab-switching and context-holding. With First Mate, he is only pulled in when First Mate cannot determine the answer itself.
  - **Why / rationale:** Deep work and focus are protected when routine tasks are fully delegated.
  - **Status:** explicit

- **Instruction:** Use voice input for prompts; type only for URLs, file paths, or copy-paste inputs.
  - **How / details:** Speaker uses voice input as the default prompting method. He was typing during the demo only because his microphone was interfering with the recording setup.
  - **Why / rationale:** Voice is faster for natural-language prompting; typing reserved for precise strings that are error-prone to speak aloud.
  - **Status:** explicit

### Interactive Design Review (Lavish)

- **Instruction:** For complex technical or product decisions with many trade-offs, ask First Mate to generate a Lavish HTML artifact instead of discussing in plain text.
  - **How / details:** First Mate calls Lavish via its axi interface to produce an interactive HTML page — including Excalidraw whiteboard diagrams — that visualises the options, trade-offs, and open questions. The human can move boxes on the whiteboard and send feedback back to the agent.
  - **Why / rationale:** "A long wall of text" in the terminal makes it hard to grasp structural relationships. An interactive visual artifact externalises complexity and speeds up decision-making.
  - **Status:** explicit

- **Instruction:** After reviewing the artifact, cue your decision and send it back to the agent to proceed.
  - **How / details:** The artifact lists open questions and approaches. The speaker picks one approach, states the decision, and the agent proceeds to implementation.
  - **Why / rationale:** Keeps a clear record of the decision rationale in the agent session.
  - **Status:** explicit

### Code Review: No Mistakes Pipeline

- **Instruction:** Do not manually review large AI-generated diffs. Instead, pipe them through the No Mistakes (nm) pipeline.
  - **How / details:** Run `nm -y` (or equivalent shorthand) from the project directory. No Mistakes: (1) creates a branch and commit with all current changes; (2) analyzes the intent by reading the agent session that produced the change; (3) rebases on latest remote main; (4) performs adversarial review using a separate model (GPT-5.6 Soul on Medium was shown); (5) auto-fixes obvious bugs; (6) escalates to the human for approval if a fix has product implications; (7) runs tests and produces visible evidence; (8) updates documentation; (9) runs linting; (10) pushes a PR and babysits CI until green; (11) notifies the human.
  - **Why / rationale:** The bottleneck is no longer writing code but validating it. Without automated review, the amount of reviewable code caps the total throughput.
  - **Status:** explicit

- **Instruction:** Apply No Mistakes selectively — not every change warrants the full pipeline.
  - **How / details:** Simple, high-confidence fixes can be merged directly. The pipeline is reserved for complex or large AI-generated changes where the human cannot quickly verify correctness.
  - **Why / rationale:** The pipeline consumes quota. The trade-off is: inevitable quality cost of skipping review vs. quota cost of running it. Match the investment to the production impact of the project.
  - **Status:** explicit

- **Instruction:** When No Mistakes is running, don't watch it — go do something else.
  - **How / details:** "Usually when I launch No Mistakes I don't look at this view, I just go away and do something else."
  - **Why / rationale:** The pipeline runs autonomously to completion; watching it adds no value.
  - **Status:** explicit

- **Instruction:** Have No Mistakes derive intent from the original agent session, not from the diff.
  - **How / details:** The first step in the pipeline reads the conversation/session where the code was produced to understand what the human originally asked for. This is used as the ground-truth requirements during adversarial review.
  - **Why / rationale:** The diff shows what changed, not why. Intent-anchored review catches cases where the agent drifted from the original goal.
  - **Status:** explicit

- **Instruction:** Use GPT models for adversarial review, specifically because they are thorough at catching edge cases.
  - **How / details:** Speaker compared several models and found GPT (5.5+) the most thorough reviewer. "It's really good at identifying edge cases that can happen in a rare scenario but will happen."
  - **Why / rationale:** Different models have different strengths; review and generation need not use the same model.
  - **Status:** explicit

- **Instruction:** Track No Mistakes statistics (total changes reviewed, % catching a mistake, fixes by pipeline step) to understand your quality baseline.
  - **How / details:** Speaker shows a stats view with counters per step. Across 1,000 changes on 59 repos, 63% had at least one mistake caught. The review step caught the most; documentation updates were the second biggest category.
  - **Why / rationale:** Measurement reveals which steps deliver the most value and informs whether to invest in more or less pipeline depth per project.
  - **Status:** explicit

### Model and Quota Management

- **Instruction:** Track quota usage continuously; don't let yourself exhaust a model's allocation before the reset.
  - **How / details:** Speaker shows a custom "baby menu" menu-bar widget that displays Claude quota, OpenAI/Codex quota, GitHub stats, CPU, and memory simultaneously. He monitors pace against the reset date.
  - **Why / rationale:** Running out of the best model mid-week forces degraded routing.
  - **Status:** explicit

- **Instruction:** Reserve the most capable model for tasks that genuinely need it; use mid-tier models at lower reasoning effort for everything else.
  - **How / details:** Speaker uses GPT-5.6 Soul at Extra High as the default crew mate model. He uses his highest-capability model only for the most complex design tasks and only when quota permits.
  - **Why / rationale:** "Extra High does not burn tokens that fast and is actually pretty fast." Running max reasoning on a less capable model wastes tokens: the model thinks hard but cannot solve the problem, burning cost without progress.
  - **Status:** explicit

- **Instruction:** Avoid "Ultra" or "Max" reasoning levels on mid-tier models.
  - **How / details:** Speaker cites benchmark data (deepu benchmark) showing that Sonnet 5 at Max becomes the most expensive model on the chart, exceeding the cost of the highest-capability model, because it wastes cycles on problems it cannot resolve.
  - **Why / rationale:** The cost/intelligence curve has a sharp efficiency cliff for mid-tier models at maximum reasoning.
  - **Status:** explicit

- **Instruction:** For fast, latency-sensitive tasks (e.g. home automation), use a fast lightweight model; reserve top models for reasoning-heavy tasks.
  - **How / details:** Speaker uses a smaller/faster model (Luna) for home assistant light control; uses more capable models for code generation and design.
  - **Why / rationale:** Latency matters more than depth for reactive tasks.
  - **Status:** explicit

- **Instruction:** Prefer subscription tiers over API pricing for high-volume agentic work.
  - **How / details:** Speaker estimates his actual API usage over a typical month would exceed $10,000 at pay-per-token rates. Subscriptions cap the cost.
  - **Why / rationale:** API pricing is not sustainable at the token volumes that heavy agentic workflows generate.
  - **Status:** explicit

### Harness Selection

- **Instruction:** Use Claude Code when working with Anthropic models; use PI harness when working with OpenAI models.
  - **How / details:** "If I use Anthropic's models, I use Claude Code because they ban everything else. If I use GPT-5.6, I use that in PI." Codex CLI ("codec COI") is described as lacking the bells and whistles for smooth background-process management.
  - **Why / rationale:** Claude Code is the only supported harness for Claude. PI (transcript spelling) is chosen over Codex CLI for GPT models because it is highly customisable via plugins.
  - **Status:** explicit

- **Instruction:** Choose harnesses by customizability, not just capability.
  - **How / details:** PI is preferred over Codex CLI for GPT work because "everything I want to achieve I can pretty much just build a plugin to achieve that." Grok Build (harness for Grok models) is used for X/Twitter search tasks because it provides free X API access within the harness.
  - **Why / rationale:** As workflows become bespoke, off-the-shelf harnesses hit ceilings; plugin extensibility extends the ceiling indefinitely.
  - **Status:** explicit

### Agent-Optimised CLIs (Axi Framework)

- **Instruction:** Prefer agent-optimised CLI interfaces (axi) over MCP servers for common tools, especially GitHub.
  - **How / details:** Speaker benchmarked GitHub MCP server vs. GitHub CLI vs. his own GitHub axi. The MCP server was slower, used more turns, and cost more tokens for identical tasks. The GitHub CLI was faster because "LLM training data already has a lot of examples for how to use it efficiently."
  - **Why / rationale:** MCP servers are often built with human-style output (verbose JSON, full schema, no token discipline) that is inefficient for agents to consume.
  - **Status:** explicit

- **Instruction:** When building agent tools, follow the axi principles — token-efficient output and minimal default schema.
  - **How / details:** Two principles are explicitly named: (1) use token-efficient output format rather than full JSON when the consumer is an LLM (it only needs to understand content/semantics, not parse structured data); (2) return minimal default schema — do not dump every field by default.
  - **Why / rationale:** Following these two principles alone consistently reduces average cost by 20%+ and improves latency in the speaker's benchmarks.
  - **Status:** explicit

- **Instruction:** Wrappers that change only the interface (not the underlying functionality) can yield significant efficiency gains.
  - **How / details:** The Chrome DevTools axi is a wrapper of the Chrome DevTools MCP server — same functionality, different interface. Average cost reduced by over 20%; latency also improved.
  - **Why / rationale:** The interface is the bottleneck, not the underlying capability.
  - **Status:** explicit

### Tooling Balance / When Not to Over-Engineer

- **Instruction:** Build tooling only when you hit a real problem; do not build tooling speculatively.
  - **How / details:** Speaker says he "didn't initially want to build any of these tools" and only built each one after running into a concrete friction that had no good existing solution.
  - **Why / rationale:** Tooling that doesn't solve an actual problem consumes time without payoff.
  - **Status:** explicit

- **Instruction:** If you find yourself spending most of your time on tooling rather than products, use First Mate (or equivalent orchestration) to absorb the mundane tooling maintenance.
  - **How / details:** Speaker describes a period where he was mostly fixing tooling bugs rather than building products. After First Mate was in place, routine bug fixes were delegated to it, pulling his attention back to product development.
  - **Why / rationale:** Tooling maintenance is a trap that can absorb all available time if left unmanaged.
  - **Status:** explicit

- **Instruction:** Skip the heavy review pipeline for weekend demos or low-stakes projects.
  - **How / details:** "For a weekend showcase it doesn't really matter — in those cases we can probably skip running this kind of heavy validation pipeline."
  - **Why / rationale:** The pipeline cost (quota, latency) should be proportional to the production impact of the project.
  - **Status:** explicit

### Self-Modifying Software

- **Instruction:** Place agent configuration files (agents.md, bash scripts) inside the agent's working directory so it can self-modify.
  - **How / details:** First Mate's own `agents.md` and `bin/` scripts are in its working directory. When First Mate encounters a bug in its own scripts, it works around or fixes the bug autonomously.
  - **Why / rationale:** Eliminates the hard failure mode of traditional software where a bug stops execution entirely. The agent finds a path around any single point of failure.
  - **Status:** explicit

- **Instruction:** Use self-modifying patterns for personal tooling (e.g. a menu-bar widget that updates itself based on what you ask for).
  - **How / details:** "Baby Menu" started empty and accumulated features through conversation — GitHub stats, CPU/memory, model quota — over time. No product would ship this combination; it is personal.
  - **Why / rationale:** Personal tools have idiosyncratic requirements. Self-modification via conversation is more efficient than manually coding bespoke combinations.
  - **Status:** explicit

---

## Step-by-Step Workflow

The following is the practical end-to-end daily workflow described in the transcript.

1. **Open terminal:** Launch Wezterm (frameless, blur). A Herder session is already running on the Mac Mini. If on phone, SSH in — the same session is present.

2. **Glance at the Agents panel in Herder:** Check which crew mates are active/idle. No need to inspect sub-sessions; Herder shows working status inline.

3. **Brain dump to First Mate:** Speak (via voice input) or type everything you want done. Do not sequence or prioritise — just dump. First Mate routes to crew mates per its rules file.

4. **Deal with decisions:** First Mate escalates back only when it cannot determine the answer. This is where the human's attention lives.
   - For simple answers: reply via voice.
   - For complex design trade-offs: ask First Mate to produce a Lavish HTML artifact. Review the interactive diagram. Pick an approach. Send the decision back.

5. **Monitor quota (Baby Menu widget):** Keep an eye on model quota pace. If a preferred model is low, routing rules will redirect to alternatives automatically.

6. **Review AI-generated code changes:** When a change batch is ready, run the No Mistakes pipeline (`nm -y`). Walk away. Return when First Mate reports the PR is ready for merge.

7. **Review No Mistakes stats periodically:** Check which pipeline steps are catching the most problems. Adjust pipeline depth per project based on production risk.

8. **Occasionally jump into a sub-agent session (rare):** In Herder, navigate directly to a crew mate session if you want to understand why something is slow or to bypass First Mate for efficiency. Treat this like a manager going directly to a direct report — use sparingly.

---

## Tools Mentioned

### Terminal & Session Management

- **Wezterm** — frameless terminal emulator; highly customisable. Used as the primary terminal window with border removed and background blur enabled.
- **Herder** — described as "a modern version of tmux." Terminal multiplexer with agent-awareness: shows working/idle status per agent session, organises sessions into Spaces (workspaces). Distinct from tmux and Zellij (transcript name: "Zelage"), which are cited as the previous generation. Note: name may be a transcription artifact — see Transcript-Grounding Notes.
- **tmux** (transcript: "T-Max") — prior multiplexer the speaker used for 10+ years; now replaced by Herder.
- **Zellij** (transcript: "Zelage") — cited as a comparator to Herder; described as not understanding agents.

### Agent Harnesses

- **Claude Code** — used as the harness for all Anthropic model work ("they ban everything else").
- **PI** (transcript spelling) — used as the harness for OpenAI GPT models; chosen for deep customisability via plugins. Note: name may be a transcription artifact — see Transcript-Grounding Notes.
- **Codex CLI** (transcript: "codec COI") — OpenAI's Codex command-line harness; described as lacking background-process management and "bells and whistles" relative to PI.
- **Grok Build** (transcript: "Grock Build") — harness for Grok models; provides free X (Twitter) API access for search/read/post operations within the harness; cited as fast-improving.
- **Open Code** — another harness; described as having a smooth TUI experience but less deeply customisable than PI. Speaker has been using PI for more things over time.
- **CMUX** — mentioned in passing as a GUI-framed agent orchestration tool with terminal panes inside; contrasted with Herder's fully-in-terminal approach.

### Custom Tools (Speaker-Built)

- **First Mate** — the speaker's custom orchestrating agent. Defined by an `agents.md` file + bash scripts in a `bin/` folder. Coordinates all sub-agents ("crew mates"), manages project context across 20–30 GitHub repos, and self-modifies to work around bugs.
- **No Mistakes** (shorthand: `nm`) — adversarial code review and validation pipeline. Steps: branch creation, intent extraction from agent session, rebase, adversarial review, auto-fix or escalation, testing, documentation, linting, PR push, CI babysitting, human notification.
- **Baby Menu** — self-modifying macOS menu-bar widget. Shows GitHub stats, CPU/memory, model quota. Grew via conversation; not pre-designed.
- **HiBit** (transcript: "high bit") — an AI harness being built for children to learn to use agents. Used in the demo as the project whose diff was run through No Mistakes.

### Models

- **GPT-5.6 Soul** — the speaker's default crew-mate model at Extra High reasoning effort. Described as fast despite Extra High setting.
- **GPT-5.6 Luna** — a taller-curve model; cited as slow and token-hungry on hard problems; used only for latency-sensitive home-assistant tasks (fast mode).
- **GPT Terra** — mentioned; speaker sees little reason to use it when Soul can be dialled down to equivalent cost/intelligence.
- **Claude "Fable"** (transcript spelling) — described as the most capable, most creative Anthropic model; reserved for high-complexity design tasks. Name likely a codename or transcription artifact.
- **Claude "Sonnet 5"** (transcript: "solid five" / "clock solid five") — cited in a benchmark comparison showing escalating cost at Max reasoning.
- **Grok 4.5** (transcript: "Grock 4.5") — described as "Opus but on fast mode"; not available in EU.

### Agent-Optimised CLI / Interface Framework

- **Axi.md** — the speaker's public standard and catalog for agent-ergonomic CLI/tool interfaces. Ten published principles. Website: axi.md.
- **GitHub Axi** — an axi-compliant wrapper for GitHub operations; benchmarked as cheaper and faster than both GitHub CLI and GitHub MCP server.
- **Chrome DevTools Axi** — axi-compliant wrapper of the Chrome DevTools MCP server; same functionality, different interface; 20%+ cost reduction shown in benchmarks.
- **Lavish** — an axi tool that generates interactive HTML artifacts including Excalidraw whiteboards from agent conversations. Used for design review and trade-off visualisation.
- **Quota Axi** — an axi tool that exposes model subscription quota data to agents, enabling First Mate to route around depleted subscriptions.
- **GitHub MCP Server** — explicitly called out as inefficient; more expensive and slower than the GitHub CLI for the same tasks.
- **Chrome DevTools MCP** — wrapped by Chrome DevTools Axi; underlying functionality unchanged, interface optimised.

### Code Review

- **CodeRabbit** — sponsored segment. Automated code review tool that connects to a repo, pulls in issue/doc context, runs 40+ linters and security scanners, surfaces findings in one format, and learns review preferences over time. One-click AI fix available.

### Benchmarks and Measurement

- **DeepU benchmark** — described as the benchmark the speaker currently trusts most because it is new enough not to be in training data. Used to compare model intelligence/cost curves across reasoning levels.

### Platforms / Services

- **GitHub** — used for all open-source repos (20–30 repos); issues and PRs managed via First Mate.
- **Apple App Store** — speaker has an iOS app submitted for review; First Mate checks review status on request.
- **X (Twitter)** — accessed via Grok Build's free X API integration.
- **Home Assistant** — the speaker runs a home assistant that controls lights and music; uses a fast model for latency-sensitive commands.
- **OpenAI Codex** — mentioned as the image-generation integration point in the Codex CLI; otherwise not preferred as a harness.

---

## Reusable AIOS Patterns

- **Single-orchestrator pattern:** Route all work through one high-context orchestrating agent. Sub-agents are spawned per task so the orchestrator stays available. This maps directly to AIOS's First Mate concept and avoids the mental overhead of session-juggling.

- **Intent-anchored review:** When reviewing AI-generated changes, derive the requirements from the original agent session (what the human asked), not from the diff. This prevents the review from accepting drift as intentional.

- **Rules file for model routing:** Maintain a plaintext file that specifies model + reasoning effort per task type. The orchestrating agent reads this when dispatching. Centralises quota strategy and makes it auditable.

- **Self-modifying config in working directory:** Place agents.md and helper scripts inside the agent's working directory so it can patch its own bugs and configuration without human intervention.

- **Axi interface principle:** When choosing or building tools for agents, prefer token-efficient output over JSON and minimal default schema. Apply this to MCP server evaluation and to any CLI built for agentic use.

- **Brain dump mode:** Treat the primary agent as an always-on thought-capture system. Say everything; let routing and filtering happen downstream. This protects deep work by reducing the human's context-switching.

- **Selective pipeline depth:** Calibrate the validation pipeline depth to the production risk of each project. Weekend demos skip the pipeline; production with paying customers get the full pipeline.

- **Measurement as a first-class output:** Track pipeline statistics (mistakes caught, fixes by step, per-repo breakdown) as part of the workflow, not as an afterthought. This is only feasible with agents and yields insight that human code review cannot surface.

---

## Caveats and Tradeoffs

- **Quota is the primary constraint.** The entire model-routing strategy is driven by subscription quota limits, not capability preferences. At API pricing, the speaker estimates his monthly usage would exceed $10,000 — subscriptions are the only viable economic model at this usage level. Higher-tier subscription plans are not yet available (as of the recording).

- **Trust in the orchestrator takes time.** First Mate required several months of iterative refinement before reaching a "sweet spot." Early mistakes included wrong task routing and conflicting crew mates. The speaker explicitly warns against delegating too much too fast.

- **Pipeline cost is real.** The No Mistakes pipeline consumes significant quota per run. The trade-off is explicitly framed as "inevitable quality cost" vs. "token cost." The speaker acknowledges this may not be appropriate for all projects.

- **Self-modifying software is resilient but less predictable.** First Mate can work around its own bugs, which eliminates hard failures but means the agent's behaviour may diverge from the documented spec if scripts are patched silently.

- **Voice input has limitations.** URLs, file paths, and copy-paste strings are better typed. Voice input can interfere with recording setups (noted by the speaker during the demo).

- **Open-source maintenance was an unintended consequence.** Building and open-sourcing tooling created a maintenance burden (issues, PRs) that competes with product development time.

- **The Grok 4.5 advantage is EU-unavailable.** Speaker rates Grok 4.5 as "Opus but on fast mode" but notes it is banned in the EU, limiting applicability for Europe-based operators.

---

## Skillify Opportunities

- **`nm` / No Mistakes pipeline as a reusable skill:** The No Mistakes workflow (branch → intent extraction → rebase → adversarial review → auto-fix → test → doc → lint → PR → CI babysit → notify) is a concrete, repeatable procedure that maps well to a AIOS skill. Phil's existing `og-plan-eng-review` and `superpowers:verification-before-completion` are adjacent; this adds the automated CI-babysitting and adversarial-review-with-escalation step.

- **Axi interface audit skill:** Given a tool or MCP server, benchmark it against the axi principles (token-efficient output, minimal default schema, CLI vs. MCP comparison). This could be a lightweight audit skill triggered when evaluating new tools.

- **First Mate orchestration template:** The `agents.md` + `bin/` script pattern, combined with the routing rules file, is a reusable scaffold for any multi-agent orchestration setup. A skill could template this out for a new project.

- **Model routing rules template:** A skill that generates or audits the routing rules file based on current subscription quotas and task taxonomy.

---

## Transcript-Grounding Notes

- **"Herder"** — almost certainly a speech-to-text mishearing. The description matches a modern terminal multiplexer with agent-awareness (spaces, per-session status). "Herder" is used consistently throughout and does not match any known tool name at time of writing. Possible candidates: Zed, Ghostty, or a new unreleased tool. Treat all "Herder" references as referring to this tool as-described, identity unclear.

- **"Western"** — speech rendering of "Wezterm."

- **"T-Max" / "Zelage"** — speech renderings of "tmux" and "Zellij."

- **"PI" (harness)** — speech rendering of an agent harness name. Likely "Pied Piper", "Piper", or a tool with a short name like "Py" or similar. Identity unclear from transcript.

- **"Fable"** — Anthropic model codename. Described as "the most capable, most creative" Anthropic model; used in Claude Code. Likely refers to a top-tier Claude model (Opus-class). Exact identity unclear from transcript.

- **"Clock solid five" / "solid five"** — speech rendering of "Claude Sonnet 5."

- **"COI"** — used throughout to mean CLI (command-line interface). "Codec COI" = Codex CLI.

- **"Grock"** — speech rendering of "Grok" (xAI's model).

- **"Lavish"** — name of the HTML artifact / Excalidraw whiteboard tool. Plausible spelling but unverified; could be "Lovish" or another name.

- **"Deepu" benchmark** — exact name unclear. Could be "Deepy", "DeepEval", or another benchmark. Described as "new enough that training data does not contain it."

- **"axi"** — the speaker's own standard; website axi.md (cited in the transcript). Likely accurate as a proper name since the speaker is the author.

- **No timestamps in transcript.** Cannot correlate claims to specific moments in the video.

- **"L8 Principal"** — Level 8 Principal Engineer (FAANG seniority). The speaker identifies as having worked at Meta, Microsoft, and Atlassian at senior levels.
