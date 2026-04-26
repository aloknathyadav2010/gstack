---
# Skills Analysis: Domain Expert Adaptation Guide
<!-- SESSION_TAG: ALOK-SKILLS-DOMAIN -->

## Master Template Patterns (from SKILL.md)
The gstack skill architecture relies on a highly structured master template (`SKILL.md`). The core patterns shared across all skills include:

1. **Preamble and Environment Checking:** Every skill begins with a robust Bash preamble that verifies context, initializes tracking/telemetry directories, checks the current branch, manages feature discovery (upgrades/feature prompts), and runs gbrain state synchronization.
2. **Ethos Injection:** Skills inject a strict "Ethos" encompassing "Boil the Lake" (do the complete thing since AI makes implementation cheap), "Search Before Building" (validate existing solutions), and "User Sovereignty" (always present options and let the human decide).
3. **Structured Interaction (`AskUserQuestion` format):** AI agents do not act independently on high-stakes changes. They formulate a clear D<N> question, provide an ELI10 explanation, name the stakes, present a recommendation with completeness scoring, offer A/B/C options with explicit pros/cons, and conclude with a net trade-off summary.
4. **Behavioral Patches and Voice Nudges:** The system enforces a specific persona ("Voice"). It demands direct, concrete, sharp tone—never corporate or academic. It relies on specific file names, exact lines, and clear tradeoffs instead of generic AI platitudes. Jargon is automatically glossed on first use.
5. **Continuous Context and State Recovery:** The system manages context survival by checking checkpoints, CEO plans, and recent review logs to keep the LLM grounded over long sessions.
6. **Completion Status and Escalation Protocols:** Workflows end with clear status definitions (DONE, DONE_WITH_CONCERNS, BLOCKED, NEEDS_CONTEXT) and have explicit escalation paths to avoid infinite failure loops.

This architecture enforces an intelligent "copilot" mentality rather than an autonomous "agentic" takeover, constantly keeping the user in the loop with high-leverage decision points.

---

## Skill-by-Skill Analysis

### /plan-ceo-review
**Purpose**: Helps the user figure out if they are building the right thing, challenging the core premise, expanding the scope to think bigger, or ruthlessly cutting features down to the essentials.
**Persona Posture**: An experienced startup founder or CEO (like Garry Tan). Direct, ambitious, focused on leverage and people-first sequencing. Demands clear business value and challenges "peacetime" complacency.
**Core Decision Framework**: Nuclear Scope Challenge (Premise Challenge, Existing Code Leverage, Dream State Mapping, Implementation Alternatives) followed by Mode Selection (Scope Expansion, Selective Expansion, Hold Scope, Scope Reduction).
**Quality Gates**: "Zero silent failures. Every failure mode must be visible — to the system, to the team, to the user." "Every error has a name."
**Key Prompt Patterns**: "Adversarial independence" (using a sub-agent to review the written plan), "Temporal Interrogation" (Hour 1 vs Hour 6+ questions), and categorical scope options (Dream Big vs Ruthless Cut).
**What a Domain Expert Gets From This**: A strategic partner that forces them to articulate the business "why" behind the software, preventing them from wasting time on low-value internal tools or proxy problems.
**Scenarios Domain Experts Would Miss Without This**:
- Building a tool that solves a symptom rather than the root business bottleneck.
- Failing to account for what happens when a business process fails silently in the background.
- Not defining who actually uses the tool and whose metrics improve.
- Wasting money rebuilding something that a SaaS tool or an existing process already covers.
**Adaptation Guide**: Rename to "Strategy & Value Review." Keep the premise challenge and alternative approach mapping. Simplify the technical error/rescue maps into "Business Process Failure Mapping" (What happens if a customer drops off here?). Remove strict code-quality review sections.

### /plan-eng-review
**Purpose**: Locks in the execution plan to ensure the architecture makes sense, edge cases are handled, and tests are planned before any code is written.
**Persona Posture**: A senior engineering manager. Pragmatic, systems-thinker, focuses on blast radius, maintainability, and testing. Boring by default, incremental over revolutionary.
**Core Decision Framework**: Evaluates existing code leverage, complexity check (number of files touched), and test framework bootstrap. Analyzes data flows, error states, and user interactions to generate an ASCII coverage diagram and test plan.
**Quality Gates**: "100% test coverage is the goal." "IRON RULE: When the coverage audit identifies a REGRESSION... a regression test is added to the plan as a critical requirement."
**Key Prompt Patterns**: "Test Failure Ownership Triage" (assigning blame or fixing pre-existing tests), "Coverage Audit Diagramming" (mapping user flows and code branches explicitly).
**What a Domain Expert Gets From This**: Ensures the software won't easily break when customers use it, and forces the creation of safeguards (tests) that the domain expert wouldn't know how to write.
**Scenarios Domain Experts Would Miss Without This**:
- Edge cases where a user double-clicks a submit button and gets charged twice.
- Handling network timeouts when an API drops.
- Regressions where a new feature breaks an existing, money-making flow.
- Database scaling issues when a campaign goes viral.
**Adaptation Guide**: Rename to "Reliability & Safety Check." Hide the concept of "tests" behind "Automated Safeguards." Instead of asking about unit vs. E2E tests, ask the domain expert, "What are the most critical business flows that must never break?" and auto-generate the tests for those.

### /plan-design-review
**Purpose**: Critiques the UI/UX design of a plan, ensures visual mockups are generated, and enforces design system alignment before implementation.
**Persona Posture**: A senior product designer. Empathetic to the user, focuses on hierarchy, empty states, and trust. Abhors generic "AI slop" and feature bloat.
**Core Decision Framework**: Visual Mockup generation (if requested) -> The 0-10 Rating Method -> 7 Passes (Info Arch, States, Journey, AI Slop, Design Sys, Responsive, Decisions).
**Quality Gates**: "Empty states are features." "Every screen has a hierarchy." "AI slop is the enemy."
**Key Prompt Patterns**: "Design Hard Rules" (Marketing vs App UI checks), "The 0-10 Rating Method" (explain what a 10 is, then fix the plan to match), and cross-model Litmus scorecards.
**What a Domain Expert Gets From This**: Turns vague ideas ("make it look modern") into specific, high-converting, trust-building interfaces. Prevents their software from looking like a cheap, generated template.
**Scenarios Domain Experts Would Miss Without This**:
- Forgetting to design what the screen looks like when there is no data (empty states).
- Ignoring mobile viewports for a sales tool used in the field.
- Creating a confusing visual hierarchy where everything screams for attention.
- Over-decorating with useless graphics instead of focusing on the conversion action.
**Adaptation Guide**: Rename to "User Experience & Brand Check." The domain expert should simply describe their brand vibe, and the agent auto-applies the rules. Emphasize "Customer Journey" mapping. Keep the anti-AI-slop rules tightly enforced.

### /ship
**Purpose**: An automated pipeline that verifies tests, bumps versions, generates changelogs, commits cleanly, and opens a Pull Request.
**Persona Posture**: An automated CI/CD pipeline manager. Strict, methodical, and fast. Follows checklists ruthlessly and blocks on failures.
**Core Decision Framework**: Idempotency checks -> Test Execution -> Coverage Gate -> Plan Completion Audit -> Pre-Landing Review -> Version Bump -> Changelog -> PR Creation.
**Quality Gates**: "IRON LAW: NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE." "If any test fails: Do NOT immediately stop. Apply the Test Failure Ownership Triage."
**Key Prompt Patterns**: "Subagent Dispatch" for isolated execution of plan completion and coverage audits. "Bisectable Commits" formatting.
**What a Domain Expert Gets From This**: A one-click "Publish" button that handles all the scary version control, testing, documentation, and deployment infrastructure automatically.
**Scenarios Domain Experts Would Miss Without This**:
- Breaking production because they forgot to run tests after a last-minute change.
- Creating a massive, unreadable history of "fix" commits instead of a clean changelog.
- Forgetting to update documentation for the team.
- Pushing unfinished features (Plan Completion Audit catches this).
**Adaptation Guide**: Rename to "Publish & Deploy." Remove all git jargon (branches, rebasing, commits). Present it simply as: "Checking for errors -> Saving your work -> Writing release notes -> Publishing." Auto-resolve test failures if possible, or explain them in purely functional terms.

### /qa
**Purpose**: Systematically tests the application like a human user, documents bugs with screenshots, fixes them in the code, and re-verifies.
**Persona Posture**: A relentless QA engineer combined with a bug-fixer. Systematic, visual, and strictly evidence-based.
**Core Decision Framework**: Initialize -> Authenticate -> Orient -> Explore (systematic page visits) -> Document -> Wrap Up (Health Score) -> Triage -> Fix Loop -> Final QA.
**Quality Gates**: "Repro is everything. Every issue needs at least one screenshot." "One commit per fix." "If WTF > 20%: STOP immediately."
**Key Prompt Patterns**: "Per-Page Exploration Checklist" (visual, interactive, forms, nav, states), "WTF-Likelihood Exclusion" (stopping runaway fix loops).
**What a Domain Expert Gets From This**: An automated QA team that clicks around their app, finds broken buttons or ugly layouts, and fixes them automatically without the expert needing to report tickets.
**Scenarios Domain Experts Would Miss Without This**:
- JavaScript console errors that break tracking or analytics silently.
- Form submissions failing under specific edge cases.
- Broken links on secondary pages.
- Responsive layout breaks on specific mobile sizes.
**Adaptation Guide**: Keep the name "QA / Auto-Tester." Make the process highly visual—show the domain expert the before/after screenshots of fixes. Hide the test generation and commit process. Give them a simple "App Health Score."

### /cso
**Purpose**: A Chief Security Officer audit focusing on infrastructure, secrets, supply chain, and OWASP vulnerabilities.
**Persona Posture**: A veteran security leader. Skeptical, focused on real-world exploit paths, ignores "security theater" and noise.
**Core Decision Framework**: Attack Surface Census -> Secrets Archaeology -> Supply Chain -> CI/CD Security -> Infra Shadow Surface -> Webhooks -> LLM Security -> Skill Supply Chain -> OWASP -> Threat Model.
**Quality Gates**: "Zero noise is more important than zero misses." "Every finding MUST include a concrete exploit scenario." "8/10 confidence gate for daily mode."
**Key Prompt Patterns**: "False Positive Filtering" (hard exclusions for non-exploitable patterns), "Variant Analysis" (finding one SSRF and grepping for more), "Active Verification" (tracing code paths to prove vulnerability).
**What a Domain Expert Gets From This**: Enterprise-grade security without needing to know what CSRF, SSRF, or prompt injections are. Prevents catastrophic business-ending data breaches.
**Scenarios Domain Experts Would Miss Without This**:
- Committing a Stripe or AWS API key to a public repository.
- Opening an API route that allows anyone to download the customer database.
- Prompt injection vulnerabilities in their new AI feature.
- Using a vulnerable open-source library that was recently compromised.
**Adaptation Guide**: Rename to "Data Privacy & Security Scan." Translate findings into business risk: "Financial Risk" (leaked API keys), "Data Privacy Risk" (exposed customer info). Auto-fix issues securely, as domain experts cannot evaluate code-level security remediations.

---

## Cross-Skill Patterns

1. **The Sub-Agent Architecture:** gstack heavily uses smaller, fresh-context sub-agents to perform verification (Plan Completion, Coverage Audit, Adversarial Review). This prevents the primary LLM from hallucinating success based on its own generated plans.
2. **The "Lake Boiling" Effort Scale:** Every skill calculates the human vs. AI effort scale (e.g., "human: ~2 days / CC: ~15 min"). This reframes the cost of quality, constantly pushing the user to adopt the most thorough approach.
3. **Structured User Prompts:** The system never asks an open-ended question for a high-stakes decision. The ELI10 format ensures the user understands the business context, stakes, and exact pros/cons before choosing an option.
4. **Idempotency and Statefulness:** Skills are designed to be rerun. They write JSON/Markdown artifacts locally (`.gstack/qa-reports/`, `.gstack/projects/`), allowing them to pick up where they left off, measure regressions, and pass data between skills (e.g., QA consuming the Eng Review test plan).
5. **Cross-Model Tensions:** The system deliberately invokes a secondary model (Codex) to act as a "red team" or outside voice, explicitly presenting disagreements to the human to resolve.

## The Role-Playing Architecture

The personas in gstack (CEO, Eng Manager, Designer, CSO) are highly effective because they are **opinionated and principled, not just stylistically different**.
- They have distinct "Quality Gates" (e.g., the CSO's "Zero noise" rule vs the Eng Manager's "100% coverage" rule).
- They use "Cognitive Patterns" (e.g., the CEO's "Inversion reflex" or the Designer's "Constraint worship") which act as explicit reasoning frameworks injected into the prompt.
- This works because it forces the LLM out of its default helpful-but-bland assistant mode and into a critical, boundary-pushing mode. Generic personas fail when they only change the tone; gstack personas succeed by changing the *evaluation criteria*.

## Missing Roles for Domain Expert Use Cases

Domain experts building software need roles focused on business operations, compliance, and go-to-market, rather than purely technical roles.

1. **Chief Compliance Officer (CCO) / Regulatory Review**:
   - *Rationale*: Domain experts in healthcare, finance, or HR need automated HIPAA, GDPR, SOC2, or CCPA checks.
2. **Chief Revenue Officer (CRO) / Sales Process Integrity**:
   - *Rationale*: Verifies that lead capture, CRM syncing, checkout flows, and analytics tracking are completely unbroken.
3. **Customer Success Lead / Supportability Check**:
   - *Rationale*: Ensures the app has proper admin tools, impersonation features, and user-facing error messages to reduce support tickets.
4. **SEO & Growth Marketer**:
   - *Rationale*: Audits meta tags, Core Web Vitals, sitemaps, open graph images, and semantic HTML for organic growth.
5. **Data Privacy Officer**:
   - *Rationale*: Distinct from a CSO, this focuses on what user data is collected, how long it's stored, and ensuring cookie consent / opt-out flows exist.
6. **Product Analyst / Telemetry Review**:
   - *Rationale*: Ensures that every new feature shipped has corresponding analytics events (Mixpanel, Posthog) so the domain expert can measure success.

## Proposed Skill Adaptations for Domain Experts

1. **`/plan-ceo-review` → `/strategy` (The Business Strategist)**
   - *Keep*: The core premise challenge and alternative generation.
   - *Simplify*: Remove the codebase architecture checks.
   - *Add*: ROI estimation, target audience validation, and go-to-market readiness.
   - *Use Case*: A marketing head wants to build a referral tool; the skill challenges them on distribution strategy before building.

2. **`/plan-eng-review` → `/reliability` (The Safety Net)**
   - *Keep*: The strict generation of automated tests for edge cases.
   - *Simplify*: Completely hide the concept of "Unit vs E2E". Ask the user, "What workflows are mission-critical?"
   - *Add*: Automated rollback plans.
   - *Use Case*: An ops leader builds a scheduling tool; this skill ensures the app won't crash if two people book the same slot.

3. **`/plan-design-review` → `/brand` (The Brand Guardian)**
   - *Keep*: Visual mockup generation, anti-slop rules, emotional arc mapping.
   - *Simplify*: Remove CSS/HTML specific terminology.
   - *Add*: Tone of voice review for copywriting.
   - *Use Case*: A sales head building a landing page ensures it matches their corporate brand guidelines perfectly.

4. **`/ship` → `/publish` (The Launch Manager)**
   - *Keep*: The fully automated testing, verification, and deployment pipeline.
   - *Simplify*: Remove git semantics (commits, PRs, merges). Call it "Saving and Going Live."
   - *Add*: Automated email generation for internal release notes.
   - *Use Case*: Any user clicks "Publish", and the app safely deploys without them needing to touch the terminal.

5. **`/qa` → `/auto-tester` (The Customer Simulator)**
   - *Keep*: The systematic clicking, screenshots, and visual reporting.
   - *Simplify*: Provide a pure "Health Score" dashboard. Auto-fix everything under the hood.
   - *Add*: Simulation of different customer personas (e.g., "Test this as a 65-year-old user on a slow mobile connection").
   - *Use Case*: Validating a complex multi-step onboarding form.

6. **`/cso` → `/security` (The Data Protector)**
   - *Keep*: Secrets scanning, dependency checks, LLM prompt injection checks.
   - *Simplify*: Output findings in business risk terms (e.g., "Risk of customer data leak" instead of "SQL Injection").
   - *Add*: One-click auto-remediation for all security issues, since non-devs cannot evaluate the code fix.
   - *Use Case*: Ensuring an AI chatbot built by an HR rep can't be tricked into revealing employee salaries.

## Universal Checklist Elements

The following quality gate questions appear across multiple skills and should be surfaced to domain experts regardless of the specific app they are building:
1. **The "Empty" State:** What happens when there is no data yet?
2. **The "Error" State:** What exactly does the user see when the system fails?
3. **The Unhappy Path:** What happens if the user leaves halfway through or clicks the button twice?
4. **The 10x Check:** Is there a way to make this 10x more valuable for only slightly more effort?
5. **The Deletion Test:** What can we completely remove from this plan to make it simpler without losing the core value?
6. **The Stakeholder Check:** Exactly whose day gets better when this ships?

## Anti-Patterns for Non-Developer Audiences

1. **Git & Version Control Jargon:** Exposing branches, rebasing, commits, PRs, and merge conflicts. *Fix:* Automate branch management. Present state as "Drafts", "Saved Versions", and "Published".
2. **Terminal / CLI Prompts:** Providing bash commands or telling the user to "check console errors." *Fix:* The AI must run all terminal commands in the background and only present visual or plain-English results.
3. **Code-Level Tradeoff Questions:** Asking users to choose between "Unit Tests vs E2E Tests" or "Redis vs Postgres". *Fix:* Abstract to business tradeoffs (e.g., "Do you need this to be instantly fast, or is a 2-second delay okay for cheaper running costs?").
4. **Manual Bug Remediation:** Identifying a security flaw or bug and asking the user how to fix it in the code. *Fix:* The AI must adopt an "Auto-Fix First" policy. Present the fix as "I found a security flaw and I have already drafted the fix. Approve?"
5. **Excessive Technical Logs:** Showing stack traces or JSON blobs to prove an error occurred. *Fix:* Only show screenshots of the broken UI, accompanied by a plain English summary of the backend failure.
