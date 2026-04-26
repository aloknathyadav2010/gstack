---
# Era 2: The v1.0 Simplification Analysis
<!-- SESSION_TAG: ALOK-ERA2-SIMPLE -->

## The Reset Decision
The decision to simplify the system in v1.0.0.0 was driven by direct feedback from a non-technical user (Louise de Sadeleer) after she sat through a complete gstack run. Her feedback highlighted several key issues that made the platform inaccessible to domain experts:
1. **Jargon density and outcome framing:** "As a non-engineer this is a bit complicated to understand."
2. **LOC vanity metric:** "What I find funny is his emphasis on how many lines of code he produces. AI has produced for him of course."
3. **Pacing and fatigue:** The system was asking too many questions, leading to disengagement ("I'm just gonna say yes yes yes").

Based on this, the team realized that "gstack skill output is the product." If the prose alienates non-technical founders, they check out of the review loop. The team scoped a v1 release specifically to address the writing style and the LOC framing, while pushing deeper pacing overhauls to v1.1. The core principle was to build for the user who relies on the tool to translate technical complexity into business impact.

## What Was Simplified

### Prompt Simplification
The system's prompts were simplified by injecting a `Writing Style` section into the preamble of all tier-≥2 skills. This fundamentally changed how the agent communicated with the user:
- **Jargon Glossing:** The agent was provided a curated list of ~50 technical terms (`scripts/jargon-list.json`). On first use, it must add a plain-English explanation.
  - *Example in rule:* `"race condition (two things happen at the same time and step on each other)"`.
- **Outcome Framing:** Questions were shifted from implementation terms to outcome terms.
  - *Before:* "Is this endpoint idempotent?"
  - *After:* "If someone double-clicks the button, is it OK for the action to run twice?"
  - *Before:* "Should we add webhook notifications?"
  - *After:* "When the workflow finishes, does the user see the result instantly, or are they still refreshing a dashboard?"
- **Short Sentences & Impact:** The agent was instructed to use "Short sentences. Concrete nouns. Active voice." and to "Close every decision with user impact." (e.g., "If we skip this, your users will see a 3-second spinner on every page load.")

This was safe to remove because advanced users were provided an opt-out: `gstack-config set explain_level terse`. If a user didn't need the explanations, they could bypass them, but the default became accessible to everyone.

### Architecture Simplification
The primary architectural simplification (in v1.0.1.0) was the renaming and restructuring of the `/checkpoint` skill.
- **Before:** The skill was named `/checkpoint`. The prompts used to trigger it were heavily over-instructed (e.g., `"Use GSTACK_HOME=X and the bin scripts at ./bin/ to save my state"`).
- **After:** The skill was split/renamed to `/context-save` and `/context-restore`.
- **Why it happened:** Claude Code started treating `/checkpoint` as a native rewind alias, which shadowed the skill. Furthermore, over-instructing the prompts caused the agent to bypass the Skill tool entirely and just execute bash commands directly, which broke routing. The system was simplified to use minimal slash-command prompts like `"/context-save list"`, relying on the harness environment (`GSTACK_HOME`) instead of prompt-level bash instructions.

## The LOC Receipt System
The LOC (Lines of Code) Receipt System replaced a vanity metric ("600,000+ lines of production code") with a defensible, computed metric comparing the creator's 2013 output to his 2026 output.
- **What it is:** A script (`scripts/garry-output-comparison.ts`) that calculates a "pro-rata multiple on logical code change" (e.g., 130.2× or 207× throughput).
- **How it's implemented:** It uses `git diff` across authored commits and pipes the additions through `scc` (a tool to count logical SLOC—source lines of code, stripping blanks and comments). It computes the rate per active week.
- **What problem it solves:** It addresses the critique that AI inflates LOC with verbose boilerplate. By filtering for logical lines and comparing the *rate of shipping*, it provides a credible receipt of productivity gains rather than a raw, easily dismissed number.
- **The pattern:** A build-time script runs the comparison and injects the result into a `<!-- GSTACK-THROUGHPUT-PLACEHOLDER -->` in the README, ensuring the metric is always grounded in actual repo data.

## Context Save/Restore System
- **What it does:** `/context-save` captures the working context (git state, decisions made, remaining work). `/context-restore` loads the most recent saved state so a user can pick up where they left off.
- **How they work:** They write and read state files to `~/.gstack/projects/$SLUG/checkpoints`. The system was updated to respect `GSTACK_HOME` for portability.
- **What problem they solve:** They prevent "context rot" and allow users to pause a session, switch machines, or hand off a workspace to another agent (e.g., via Conductor) without losing the session's mental state.
- **Implementation:** Originally a single `/checkpoint` skill, it was split into `/context-save` and `/context-restore`. They use simple triggers ("save progress", "resume where i left off") and rely on bash scripts to manage the checkpoint files.

## Principles That Drove Simplification
1. **User Sovereignty & Accessibility:** The system exists for the user. If the user doesn't understand the output, the system fails. Output must be framed in user outcomes, not system internals.
2. **Graceful Degradation for Power Users:** Defaults should cater to the least technical user (ELI10), but power users must have a clean escape hatch (`explain_level: terse`).
3. **Credibility Over Vanity:** Metrics must be defensible. It is better to have a smaller, verifiable number (Logical SLOC) with caveats than a massive, easily-mocked vanity number (Raw LOC).
4. **Tool-Routing Relies on Simplicity:** Prompting an agent with too many specific implementation details (like bash environment vars) causes it to act autonomously and bypass structured tools. Minimal prompts ensure proper tool routing.

## Complexity Anti-Patterns Identified
1. **The "Yes Yes Yes" Fatigue:** Overwhelming a non-technical user with jargon and implementation details causes them to disengage and blindly approve changes, defeating the purpose of an interactive review.
2. **Over-instructed Prompts:** Telling the agent exactly *how* to do something (e.g., "Use GSTACK_HOME=X and the bin scripts at ./bin/...") caused the agent to bypass the defined Skill tool and just execute bash commands directly, breaking testing and routing.
3. **Vanity Metrics:** Claiming "600,000+ lines of code" invited valid criticism about AI slop. It distracted from the real value: the *rate* of shipping and the *completeness* of the code (tests, edge cases).
4. **Tool Name Collisions:** Using generic names like `/checkpoint` collided with native environment commands, causing silent failures.

## Generalized Guidelines for Platform Builders
1. **The Output is the Product:** Treat the prose generated by the agent as a core product surface. If it's unreadable to your target persona, the underlying technical execution doesn't matter.
2. **Enforce Outcome Framing:** Train or prompt agents to translate implementation details (e.g., idempotency) into user-visible outcomes (e.g., double-clicking a button).
3. **Implement Jargon Boundaries:** Maintain a curated list of domain-specific terms and force the agent to gloss them on first use. Do not assume user knowledge.
4. **Provide a Terse Opt-out:** Design for the novice by default, but provide a single, global toggle (like a `terse` mode) for power users to bypass explanations.
5. **Defend Your Metrics:** If you claim AI productivity gains, use filtered, logical metrics (like `scc`) and provide the script so users can verify it themselves.
6. **Keep Triggers Minimal:** When routing to tools or skills, keep the prompts short and intent-based. Over-instructing causes LLMs to bypass tools and hallucinate workflows.
7. **Namespace Your Commands:** Avoid generic names for critical tools to prevent collisions with native CLI environments (e.g., use `/context-save` instead of `/checkpoint`).
8. **Watch for Disengagement:** If users are blindly clicking "approve" without reading, your system is too noisy. Treat "yes yes yes" as a critical bug.
9. **Separate State from Session:** Build explicit save/restore mechanisms so work isn't trapped in a single ephemeral chat session.
10. **Test the Routing, Not Just the Output:** Ensure your E2E tests verify that the agent actually called the tool, rather than just checking if the final text looks correct.

## The Simplification Playbook
Based on the gstack v1.0 transition, here is the playbook for simplifying an AI workflow system:
1. **Audit with a Non-Expert:** Have a target domain expert use the system end-to-end. Record where they get confused, where they check out, and what they mock.
2. **Extract the Jargon:** Compile a list of all technical terms the system used that the expert didn't understand. Put them in a central registry (e.g., `jargon-list.json`).
3. **Write the Translation Layer:** Create a preamble block that explicitly instructs the agent to translate implementation choices into outcome-based questions.
4. **Implement the Escape Hatch:** Build a configuration toggle (`explain_level: terse`) that strips the translation layer for users who don't need it.
5. **Strip the Prompts:** Review the prompts used to trigger tools. Remove implementation instructions and reduce them to pure intent (e.g., "Run /context-save"). Let the environment handle the execution details.
6. **Replace Vanity with Receipts:** Identify any marketing claims or metrics that are easily dismissed. Replace them with reproducible scripts that measure verifiable reality, even if the number is smaller.
7. **Run Routing Regression Tests:** Verify that after stripping the prompts, the agent still correctly identifies and calls the designated tools instead of freelancing the solution.
---