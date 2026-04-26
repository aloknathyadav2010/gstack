---
name: domain-skill-creator
description: Helps business domain experts (sales, marketing, ops leaders with no coding experience) build automation skills for their workflows. Use this skill when a non-technical user wants to automate a business process — like syncing data between systems, sending notifications when events happen, computing summaries, or updating records automatically. Triggers on: "I want to automate", "can we build a skill for", "create a workflow that", "when X happens do Y", "every week pull and send", "update our system when". Always use this before asking domain experts to describe what they want to build.
---

# Domain Expert Skill Creator

This skill helps business leaders and domain experts automate their daily workflows without writing a single line of code. It acts as an automated assistant that listens to what you want to achieve, designs a robust process, rigorously tests it, and packages it into a reliable tool you can use anytime.

## The Process

- **Explore:** We check if there's already an existing tool that does what you need, saving you time.
- **Understand:** We have a focused conversation to pin down exactly what triggers your workflow, what data it needs, and what it should update.
- **Design:** We automatically map out a step-by-step workflow for you, including safety nets and error handling, and draft the skill.
- **Test & Review:** We safely test the new workflow, and a separate "outside voice" reviews it to catch any potential business risks before it goes live.
- **Package:** Once you're satisfied, we optimize and save the skill so it's ready for you to use.

## Core Principles

1. **Explore before building:** We always check the existing skill library first to avoid duplicating work.
2. **You decide, always:** The AI makes recommendations, but every high-stakes decision stops for your explicit approval.
3. **Do the complete thing:** We automatically handle empty states, error cases, and edge cases, because they are crucial for a reliable business process and cost nearly nothing to add.

---

## Step 1: Explore Your Skill Library

Before we build anything new, check the existing library of skills using the `list_skills` tool or MCP.
Perform a semantic match against the user's description of what they want to automate.

- **If EXACT match:** Surface the existing skill, confirm with the user if it meets their needs, and stop here.
- **If CLOSE match:** Present a D1 decision to the user — Ask whether they want to extend the existing skill or create a new one. (Use the ELI10 format: Explain the options simply, outline the stakes, provide a recommendation, list the pros/cons of A vs. B, and summarize).
- **If NO match:** Proceed to Step 2.

*For details on how to ask the right questions in plain language, read `agents/intent-extractor.md`.*

---

## Step 2: Understand What You Want to Build

Spawn the `intent-extractor` agent.

This agent will guide the conversation using the ELI10 format to capture four key elements:
- The **trigger** (when it runs)
- The **source** (what data it reads)
- The **logic** (what it calculates or checks)
- The **update target** (what it changes at the end)

The output is a plain English, structured intent document saved to `{workspace}/intent.md`.

---

## Step 3: Write the Skill Draft

Spawn the `workflow-designer` agent. This agent reads the intent document and automatically maps it to clear, numbered workflow steps, silently adding essential safety checks (like duplicate-run prevention and error handling).

Next, spawn the `skill-writer` agent. This agent takes the approved intent and workflow map to write the actual `SKILL.md` for the new skill.

Finally, show the user a plain-language summary of the generated skill.
Ask a D-question: "Does this match what you intended?"

---

## Step 4: Test It

We adapt a rigorous evaluation loop for the domain expert context.

1. Generate 2-3 realistic test scenarios based on the defined workflow.
2. Run two versions in the same turn: a with-skill subagent and a without-skill subagent.
3. While running, draft 3-5 clear assertions in plain English outlining exactly what should happen (e.g., "An email should be sent to the manager").
4. Show the results to the user as a plain-language pass/fail summary — absolutely no JSON, stack traces, or technical jargon.

Ask a D-question: "Does the output look right to you?"

---

## Step 5: Outside-Voice Review

Spawn the `outside-voice` agent. This is an adversarial, read-only review process.

The agent's sole job is to find what breaks before your colleagues or customers experience it. It looks for silent failures, double-run risks, and data privacy issues.

Present its findings in clear business language (e.g., "This could cause a duplicate email to be sent to your customers").
For each Critical or Important finding, present a D-question: "Do you want to fix this or accept the risk?"
Apply any approved fixes and re-run the affected tests.

---

## Step 6: Improve and Repeat

1. Read the user's feedback on the test results and review findings.
2. Generalize from the feedback — ensure we are fixing the underlying logic and not just overfitting to one specific example.
3. Keep the skill lean. Remove any steps or logic that aren't pulling their weight.
4. Explain the WHY behind every instruction in the skill, ensuring the user understands the reasoning.
5. Rerun the tests in a new `iteration-N+1` directory.
6. Repeat this loop until the user is completely satisfied, there is no more feedback, or no meaningful progress can be made.

---

## Step 7: Optimize the Trigger Description

The description of the skill is critical—it is exactly how the system decides when to trigger this skill in the future.

Run the description optimization loop if available, which refines the text to be highly semantic and accurate.
Show the before and after versions of the description to the user so they see the improvement.

---

## Step 8: Package and Save

1. Package the completed skill.
2. Register it in the central skill index with its final name, a one-line description, the trigger type, and the systems it connects to.
3. Give the user a plain-language confirmation card celebrating that their new automation is ready to use.
