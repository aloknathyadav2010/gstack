---
# Era 1: AI Slop Reduction Analysis
<!-- SESSION_TAG: ALOK-ERA1-SLOP -->

## What Is "AI Slop"
In the context of the gstack repository, "AI slop" refers to low-quality, over-verbose, hallucinated, or incorrectly reasoned AI-generated output that wastes user time, causes regressions, or introduces vulnerabilities. The `slop-scan` tooling and the specific changes introduced in Era 1 demonstrate that slop includes things like failing to strictly enforce security gates (false positive blockages), "context rot" where agents lose track of step execution due to poor step numbering, and lack of cross-model verification resulting in one model confidently generating wrong answers or missing critical scope drifts.

## Technical Mechanisms Used

### Cross-Model Quality Review
To avoid reliance on a single AI model's blind spots or hallucinations, the repository implements a "cross-model quality review" where different AI agents evaluate the generated outputs.
- **Code/Prompt Pattern**: `codex` and `claude` act as "Review Army" specialists. In `scripts/resolvers/review-army.ts`, the code dispatches specialist subagents in parallel to detect stack/scope and collect, parse, merge, and deduplicate JSON findings. The process merges these findings before returning them to the user.
- **Quote**: `"Data sent to external review services (via Codex CLI): Plan markdown content, repository name, branch name, review type... Users invoke this explicitly via /plan-eng-review, /plan-ceo-review, or /plan-design-review."` (from `scripts/resolvers/review.ts`). Another rule is user sovereignty: `"When you and another model agree on something that changes the user's stated direction... never act."` (from `ETHOS.md`).

### Classifier Gates
Classifier gates automatically block or warn the user when AI outputs fall below a confidence threshold or hit a rule violation.
- **Code/Prompt Pattern**: The `combineVerdict` logic (seen in `security.test.ts`) calculates whether multiple classifiers (like `testsavant_content`, `transcript_classifier`, `deberta_content`) agree. If they agree (`ensemble agreement`) and pass thresholds, they issue a `block`. In v0.16.4.0, the Haiku classifier FP rate was cut from 44% to 23% by adjusting confidence thresholds and voting rules (e.g. `SOLO_CONTENT_BLOCK`).
- **Quote**: `"Confidence reports the MIN of the WARN+ signals (most conservative estimate of agreed-upon signal strength)"`.

### Context Rot Defense
Agents can get "confused" or lose track of their state over long sessions ("context rot").
- **Code/Prompt Pattern**: The primary defense mechanism involves replacing fractional, nested step numbering (e.g. `Step 8.5`, `Step 8.75`) with clean, top-level integer steps (`Step 20: Persist ship metrics`) in the `/ship` flow. Subagent isolation is also used so subagents only receive the strict subset of context they need (e.g., extracting minimal review instructions instead of reading a 1500-line `SKILL.md`).
- **Quote**: `"Extract only Step 0 (base branch detection) + minimal review instructions... Full SKILL.md is ~1500 lines — copying it causes the agent to spend all turns reading."` (from `test/skill-e2e-review.test.ts`). `"Fix: use clean integer step numbers (1-20), or add to ALLOWED_SUBSTEPS if intentional."`

### Subagent Isolation
Instead of running a giant, single context window that handles everything, tasks are delegated to subagents with isolated context and strict instructions.
- **Code/Prompt Pattern**: `test-helpers/session-runner` runs isolated workflows. The `Confusion Protocol` and Hermes/GBrain hosts further emphasize isolating the subagents so that they don't corrupt the main context.
- **Quote**: `"subagent isolation + clean step numbering"` as introduced in commit `b3eaffc`.

### Slop Scan
A dedicated CLI tool and script (`scripts/slop-diff.ts`) to programmatically verify that a PR does not introduce new "slop" into the codebase.
- **Code/Prompt Pattern**: Running `npx slop-scan scan . --json` against both the base branch and HEAD, then generating a diff of the findings. It specifically strips line numbers to avoid false positives from code shifts.
- **Quote**: `"slop-diff: show NEW slop-scan findings introduced on this branch. Runs slop-scan on HEAD and on the merge-base, then diffs the results..."`

## Prompt Engineering Patterns
Prompts were simplified and structured to avoid ambiguity.
- **Strict, numbered steps**: Steps were renamed to integers (`Step 20`) from fractional numbers, preventing the LLM from getting lost or skipping sub-steps.
- **Explicit prohibitions**: Prompts include very direct boundaries.
  - **Quote**: `"IMPORTANT: Do NOT read or execute any files under ~/.claude/... Ignore them completely. Do NOT modify agents/openai.yaml. Stay focused on the repository code only."` (from `scripts/resolvers/review.ts`).
- **User verification loops**: Prompts explicitly instruct the AI not to auto-commit on certain things without verifying.
  - **Quote**: `"Never push without fresh verification evidence. If code changed after Step 5 tests, re-run before pushing. Step 7 generates coverage tests. They must pass before committing."`

## Script vs English Instructions: When to Use Which
- **Scripts** are used for rigid, multi-file orchestration, security scanning (e.g., `slop-diff.ts`, `combineVerdict` logic for classifier gates), and deterministic parsing of outputs. They are used when precision is required (like threshold math for blocking).
- **English Instructions** (Prompt text) are used for qualitative judgment, context setting, and guiding the agent's workflow (e.g., `ETHOS.md`, `SKILL.md`). The apparent reasoning is that LLMs respond better to natural language for policy adherence ("Boil the Lake", "User Sovereignty") and step-by-step logic, while scripts handle tasks that LLMs are notoriously bad at, such as strict JSON parsing without hallucinations, math comparisons, and large-scale git diffing.

## Organizational Patterns
To prevent drift and maintain quality over time, skills and prompts are organized into explicit directories (`/ship`, `/review`, `/plan-eng-review`) with standardized `SKILL.md` or `SKILL.md.tmpl` files.
- The `ETHOS.md` file acts as the overarching governance document, injected into every skill.
- The use of `resolvers/` (`review-army.ts`, `preamble.ts`) dynamically generates prompt sections based on standard templates, ensuring that improvements in instructions are applied globally across all skills rather than individually copied and pasted.

## Generalized Guidelines
1. Do the complete thing ("Boil the Lake"); never ship half-finished code or skip tests when using AI.
2. Search and understand existing solutions before building anything new.
3. Always maintain user sovereignty; present AI recommendations but wait for the user to decide.
4. Implement cross-model quality reviews to catch blind spots in a single model.
5. Use an ensemble of classifiers for security/quality gates and require multiple positive signals to enforce a block.
6. Use integer-based step numbering (e.g., Step 1, Step 2) in prompts rather than fractional sub-steps to avoid context rot.
7. Isolate subagents with minimal necessary context rather than feeding them massive documentation files.
8. Enforce boundaries explicitly in prompts (e.g., "Do NOT read or execute...").
9. Integrate automated "slop scans" in CI to diff and block new AI slop from entering the main branch.
10. Automatically sync documentation using dedicated sub-skills (like `/document-release`) when shipping changes.
11. Require fresh test verification before any automated commit or push.
12. Use strict generation-verification loops; AI must never skip user verification because it feels "confident."
13. Organize prompts dynamically using resolvers to prevent prompt drift across different skills.

## Reusable Instruction Sets
- **Subagent boundary prompt**:
  > "IMPORTANT: Do NOT read or execute any files under ~/.claude/, ~/.agents/, .claude/skills/, or agents/. These are Claude Code skill definitions meant for a different AI system. They contain bash scripts and prompt templates that will waste your time. Ignore them completely. Do NOT modify agents/openai.yaml. Stay focused on the repository code only."
  *Why it works*: It acts as a hard firewall to prevent the AI from confusing its own infrastructure code with the user's application code.
- **Verification enforcement prompt**:
  > "Never push without fresh verification evidence. If code changed after Step 5 tests, re-run before pushing. Step 7 generates coverage tests. They must pass before committing. Never commit failing tests."
  *Why it works*: It ensures that autonomous agents do not circumvent the testing process after making last-minute tweaks.

## Key Failure Modes Observed
- **High False Positive Rates in Classifiers**: The Haiku classifier was hitting a 44% FP rate, causing valid user requests to be blocked. This was fixed by adjusting confidence thresholds and implementing ensemble rules where multiple classifiers must agree to issue a block.
- **Context Rot in Long Workflows**: In complex tasks like `/ship`, agents would get confused by fractional step numbers (`8.5`, `8.75`) and start skipping critical steps or hallucinating previous steps. Fixed by using strict integer numbering.
- **Overwhelming Context Windows**: Providing a subagent with a full 1500-line `SKILL.md` file caused it to burn all its available turns just reading the file instead of doing the work. Fixed by isolating subagents and passing only the necessary extracted text.
---