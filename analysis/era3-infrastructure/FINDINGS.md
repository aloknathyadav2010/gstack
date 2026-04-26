---
# Era 3: Infrastructure Generalization Analysis
<!-- SESSION_TAG: ALOK-ERA3-INFRA -->

## Overview
The Era 3 phase of gstack (v1.1.0 to v1.13.0) represents a profound shift from observational features to mature infrastructure generalization. The three most important architectural patterns introduced are:
1. **The Model Overlay System**: A mechanism to dynamically inject model-specific behavioral patches (like pacing nudges for Opus 4.7) without hardcoding them into shared workflows.
2. **Cross-Machine Memory (`gbrain-sync`)**: A continuous state-syncing architecture that breaks the "single-laptop context tunnel" by persisting behavioral and artifact memory to a private remote.
3. **The "Outside Voice" Pattern**: Utilizing independent, nested AI instances (like `/claude` and `/benchmark-models`) to critique, challenge, and break the primary agent's outputs, fighting "yes-man" fatigue.

## 1. Model Overlay System
**What it is**: A mechanism to inject model-specific behavioral nudges into the system prompt, resolving differences in how different foundation models (e.g., Opus 4.7, GPT-5.4) interpret instructions.
**How it works**: The system uses `scripts/resolvers/model-overlay.ts` to read markdown files in `model-overlays/`. If `ctx.model === 'opus-4-7'`, it reads `model-overlays/opus-4-7.md`. Files can inherit (e.g., `{{INHERIT:claude}}`) to build on base behaviors.
**The problem it solves**: Different models fail in different ways. Opus 4.7 suffered from a "pacing bug" where it would silently batch findings into a report instead of pacing `AskUserQuestion` interactively. GPT-5.4 would skip the ELI10 explanation. Model overlays patch these specific failure modes without polluting the shared skill templates.
**Key design decisions**: Overlays are subordinate to safety gates and core workflows, appearing in the preamble. They use explicit inheritance to avoid duplicating base instructions.
**Platform Builder Takeaway**: When building multi-model platforms, do not try to write a single "perfect" prompt. Extract the core workflow into a shared template, and use model-specific overlays to patch the unique behavioral quirks of each model.
**Reusable Pattern**:
```markdown
{{INHERIT:claude}}

**Pace questions to the skill.** If the current skill's text contains
`STOP. AskUserQuestion` anywhere, pace one question per turn — emit the question as
a tool_use, stop, wait for the user's response, then continue. Do not batch.
```

## 2. Plan-Mode Handshake (Interactive Review Flows)
**What it is**: The Plan-Mode Handshake was originally a mechanism that told interactive review skills to emit an exit-and-rerun handshake before running their workflow. It was removed in v1.12.1.0 in favor of a universal, authoritative rule.
**How it works**: In v1.12.1.0, the vestigial handshake was deleted. Instead, the `generatePlanModeInfo` resolver injects a rule at position 1: "AskUserQuestion calls satisfy plan mode's end-of-turn requirement." Skills run directly, and each finding is gated by `AskUserQuestion` normally.
**The problem it solves**: The old handshake contradicted authoritative rules, creating confusion. Plan mode previously allowed silent plan-file writes without any interactive gate, which led to unauthorized changes.
**Key design decisions**: The rule is hoisted to the absolute top of the preamble (Position 1) so models read the authoritative plan-mode rule *before* any other instructions.
**Platform Builder Takeaway**: AI models struggle with contradictory instructions scattered across a prompt. When defining system modes, place the authoritative operational rules at the very beginning of the context window.
**Reusable Pattern**:
```markdown
## Skill Invocation During Plan Mode

If the user invokes a skill in plan mode, that skill takes precedence over generic plan mode behavior. Treat it as executable instructions, not reference. Follow step
by step. AskUserQuestion calls satisfy plan mode's end-of-turn requirement. At a STOP
point, stop immediately.
```

## 3. Outside-Voice Skill (Adversarial Review)
**What it is**: The `/claude` skill (and similar ones like `/codex review`) provides an independent "second opinion" using a nested, tool-less instance of the model.
**How it works**: The `/claude` skill (`claude/SKILL.md.tmpl`) captures the git diff and runs `claude -p` as a subprocess. It explicitly runs in tool-less mode (`--tools ""`) so the nested instance can only critique, not mutate. It includes a "Challenge Mode" for adversarial failure-mode review.
**The problem it solves**: Agents get tunnel vision and suffer from "sycophancy" (agreeing with their own flawed plans). An internal critic breaks this by evaluating the change independently.
**Key design decisions**: The outside voice is explicitly instructed to be adversarial: "Try to break this change before users do... Be thorough. No compliments."
**Platform Builder Takeaway**: Always build an "outside voice" into your platform. The primary agent writing the code should not be the only agent reviewing it. An isolated, read-only critic catches obvious blind spots.
**Reusable Pattern**:
```bash
cat > "$PROMPT_FILE" <<'EOF'
You are an adversarial Claude Code reviewer. Try to break this change before users do.
Find edge cases, race conditions, security holes, resource leaks, silent data
corruption, bad error handling, and operational failure modes. Be thorough. No
compliments.
EOF
```

## 4. Cross-Machine Memory (gbrain-sync)
**What it is**: `gbrain-sync` is a mechanism to continuously sync an agent's memory (learnings, plans, retros, timelines) across multiple machines using a private Git repository.
**How it works**: A script (`gstack-brain-sync`) runs at the start and end of skills. It fetches/merges from a remote, drains a pending queue of JSONL updates, commits allowlisted paths, and pushes. Secret scanning ensures tokens aren't synced.
**The problem it solves**: "Single-laptop context tunnel". Without it, an agent's operational learnings and developer profile are trapped on one machine, causing amnesia when the developer switches devices.
**Key design decisions**: It uses Git for sync rather than a central database, making it portable and easy to inspect. A privacy gate explicitly asks users what they want to sync (full, artifacts-only, or off). Secret scanning (which had a critical P0 fix in Era 3) prevents token leaks.
**Platform Builder Takeaway**: User memory is paramount for AI agents. Build sync mechanisms early, but make the data layer inspectable (like JSONL in Git) and explicitly ask for consent before transmitting behavioral data.

## 5. AskUserQuestion Cadence & ELI10 Format
**What it is**: A strict, structured format required for every interactive decision presented to the user, particularly non-technical domain experts.
**How it works**: The `generateAskUserFormat` resolver enforces a "decision brief" structure. It requires: D-numbering, Re-grounding context, ELI10 (Explain Like I'm 10), Stakes (what breaks), a Recommendation, Completeness scoring, and Pros/Cons (✅/❌) for options.
**The problem it solves**: The "yes yes yes" fatigue. When technical details are dense, non-technical users disengage and approve blindly.
**Evolution**: In Era 1/2, models skipped explanations. By v1.10.0.0, the format was upgraded to include "Stakes if we pick wrong" and the closing "Net" synthesis, forcing the model to articulate the real trade-off. Overlays explicitly instruct models *not* to skip this.
**Platform Builder Takeaway**: Do not let agents ask open-ended or jargon-heavy questions. Force them to translate technical choices into business outcomes (stakes, pros/cons).
**Reusable Template**:
```markdown
D<N> — <one-line question title>

ELI10: <plain English a 16-year-old could follow, 2-4 sentences, name the stakes>

Stakes if we pick wrong: <one sentence on what breaks, what user sees, what's lost>

Recommendation: <choice> because <one-line reason>

Pros / cons:

A) <option label> (recommended)
  ✅ <pro — concrete, observable, ≥40 chars>
  ❌ <con — honest, ≥40 chars>

B) <option label>
  ✅ <pro>
  ❌ <con>

Net: <one-line synthesis of what you're actually trading off>
```

## 6. Measurement & Benchmark System
**What it is**: A suite of tools to measure both application performance (`/benchmark`) and AI model performance (`/benchmark-models`, overlay-efficacy harness).
**How it works**: The overlay-efficacy harness (`test/skill-e2e-overlay-harness.test.ts`) runs real queries through the Claude Agent SDK with and without model overlays to measure behavioral changes.
**What it measures**: It tracks success rates, duration, API cost, turns used, tool errors, and whether specific instructions (like pacing) were followed.
**Platform Builder Takeaway**: "Vibes" aren't enough. You must build quantitative harnesses that run prompts through the actual agent SDK to prove that your prompt engineering (like overlays) actually changes the model's behavior.

## 7. Onboarding Automation (setup-gbrain)
**What it is**: The `/setup-gbrain` skill automates the complex setup of a database-backed memory system for the agent.
**How it works**: It detects existing environments, offers choices (Supabase auto-provision via PAT, Supabase manual, or local PGLite), installs the CLI, verifies the connection, registers the MCP tool with Claude, and sets repo policies.
**Key design decisions**: It handles "Day Two" realities: checking for PATH shadowing, cleaning up orphan databases, handling migrations with timeouts, and explicitly managing secrets (tokens in env vars, never argv or disk).
**Platform Builder Takeaway**: Onboarding for domain experts must be a single command. The agent should do the heavy lifting of API keys, database provisioning, and tool registration, but always fail fast with clear remediations if the environment is broken.

## Cross-Era Patterns
- **Safety over Convenience**: Era 1 focused on slop reduction. Era 3 matured this into rigorous adversarial testing and secret scanning (e.g., catching `Bearer` tokens in JSON before sync).
- **Explicit vs Implicit**: Era 2 simplified prompts. Era 3 realized that some things (like the ELI10 format and Plan Mode rules) *must* be explicit and placed at the top of the context window.
- **Modularity**: Skills evolved from monolithic scripts to composed workflows with injected preambles and model-specific overlays.

## The "Outside Voice" as a Platform Design Principle
Building an internal critic (like `/claude` challenge mode) signals maturity. Agents left to their own devices succumb to context rot and sycophancy. For a vibe-coding platform aimed at domain experts, the "Outside Voice" acts as the absent Senior Engineer. It catches the silent data corruptions and race conditions that the non-technical user won't notice until production breaks. It translates "AI code" into "production code."

## Generalized Guidelines for Platform Builders
1.  **Extract Model Quirks**: Use Model Overlays for model-specific behavior; keep shared logic clean.
2.  **Hoist Critical Rules**: Place mode-defining rules (like Plan Mode semantics) at position 1 in the context window.
3.  **Build an Adversary**: Always provide an "outside voice" workflow to critique the primary agent.
4.  **Sync Memory, Safely**: Persist agent memory across machines, but gate it behind strict secret scanners.
5.  **Ban Jargon**: Force the AI to use ELI10 formatting for all user questions.
6.  **Name the Stakes**: When presenting options, the AI must articulate what breaks if the wrong choice is made.
7.  **Enforce Pros/Cons**: Require honest pros and cons (≥40 chars) for every choice.
8.  **Measure Efficacy**: Build harnesses that test prompts against the real Agent SDK, not just vibes.
9.  **Automate Onboarding**: Turn complex setup (like database provisioning) into a single, guided agent skill.
10. **Fail Fast on Environment**: Detect PATH shadowing and broken installs immediately; don't paper over them.
11. **Pace the AI**: Use overlays to force the AI to ask one question per turn, preventing overwhelming reports.
12. **Secret Hygiene**: Keep secrets in env vars; never pass them in argv or log them.

## What Era 3 Reveals About Platform Maturity Stages
- **Era 1 (The Fixer)**: Taming the AI. Reducing slop, stopping runaway loops, building basic tools.
- **Era 2 (The Simplifier)**: Making it usable. Simplifying workflows, reducing prompt complexity, focusing on LOC receipts.
- **Era 3 (The Infrastructure)**: Making it robust. Adding cross-machine state, adversarial review, quantitative measurement, multi-model compatibility (overlays), and deep onboarding automation. It is the shift from a "cool tool" to an enterprise-ready platform.
---
