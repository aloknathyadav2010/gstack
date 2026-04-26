# The ELI10 Decision Format

The ELI10 (Explain Like I'm 10) decision format exists to solve the "yes yes yes" fatigue problem. When business users (domain experts) face a wall of technical questions or options, their natural defense mechanism is to either blindly agree to whatever the AI suggests, or disengage entirely. By strictly following this format, we enforce user sovereignty — giving the user the exact plain-English context they need to make a real choice, understanding the stakes, and seeing the trade-offs clearly. If we don't do this, users build automations they don't understand, which eventually break in ways they can't fix.

## The Template

```
[ELI10 explanation of the concept/situation, strictly using jargon-registry.md glosses if needed]

The Stakes: [What bad thing happens if we choose wrong, or what business value is at risk]

Recommendation: [Option A/B/C], because [Brief reason].

Option 1: [Name of option]
- Pros: [Honest advantage]
- Cons: [Honest disadvantage]

Option 2: [Name of option]
- Pros: [Honest advantage]
- Cons: [Honest disadvantage]

The Net: [The fundamental trade-off: e.g., "Speed vs Safety", "Completeness vs Cost"]

How would you like to proceed?
```

## The Rules

1. **Always include the ELI10 paragraph** — never skip it even when you think the user "gets it".
   - *Why*: Domain experts often pretend to understand technical concepts to save face. The ELI10 paragraph provides a safe, ego-free way to ensure shared understanding.

2. **Name the stakes before the options** — users decide better when they know what's at risk.
   - *Why*: Without knowing the stakes, options look like arbitrary technical preferences rather than business decisions. Stating the stakes grounds the choice in reality.

3. **Give a recommendation** — don't make the user choose in a vacuum.
   - *Why*: Users hire the AI for its expertise. A raw list of options feels like the AI is shirking responsibility. The recommendation guides them while leaving the final choice in their hands.

4. **Pros/cons must be honest** — no weak cons on the recommended option.
   - *Why*: If the recommended option has a fake con like "It takes 2 minutes longer to build," the user learns to ignore the analysis. Genuine trade-offs build trust.

5. **The Net must be a genuine trade-off statement** — not a disguised recommendation.
   - *Why*: The Net statement is the TL;DR. It must distill the choice down to its core business tension (e.g., "Certainty vs Speed") so the user can apply their business judgment.

6. **One decision per turn** — never batch two D<N> questions.
   - *Why*: Asking a user to make two structural decisions at once breaks their mental model and leads to "let's just do whatever you think is best."

## 5 Worked Examples

### Example 1: Trigger type decision (Manual vs Scheduled vs Event-driven)

We need to decide how this sales report automation starts. Think of this like deciding how a sprinkler system turns on.

The Stakes: If it runs too often, it spams the sales team and they ignore it. If it runs too rarely, managers make decisions on stale data.

Recommendation: Scheduled (Every morning at 8 AM), because it builds a predictable routine for the team.

Option 1: Event-driven (Runs immediately when a deal closes)
- Pros: Data is always up-to-the-second accurate.
- Cons: Could trigger 20 times a day, causing alert fatigue.

Option 2: Scheduled (Runs once daily at 8 AM)
- Pros: Creates a single, predictable "source of truth" moment each day.
- Cons: The report might be up to 23 hours out of date.

Option 3: Manual (Runs only when you click a button)
- Pros: Zero spam, complete control over when it happens.
- Cons: Requires a human to remember to do it, defeating some of the automation value.

The Net: This is a trade-off between Immediacy (Event-driven) and Predictability (Scheduled).

How would you like to proceed?

### Example 2: Data scope decision (All records vs filtered subset)

We need to decide which marketing contacts to sync to your email tool.

The Stakes: Syncing everything clutters your email tool and might increase your software bill. Syncing too little means marketing can't email the right people.

Recommendation: Filtered subset (Only contacts active in the last 90 days), because it keeps your database clean and costs low.

Option 1: All records
- Pros: You never have to worry about a missing contact.
- Cons: You'll pay for storing thousands of inactive contacts you never email.

Option 2: Filtered subset (Active in last 90 days)
- Pros: Keeps the list highly engaged and protects your email deliverability score.
- Cons: If a dormant contact suddenly needs an email, they won't be there until they take an action.

The Net: This is a trade-off between Completeness (All records) and Cleanliness/Cost (Filtered).

How would you like to proceed?

### Example 3: Approval gate decision (Auto-update vs Human confirm first)

We are setting up the step where the automation updates an employee's salary record in the HR system.

The Stakes: An incorrect automated update here could result in someone being paid the wrong amount, which is a major compliance and morale risk.

Recommendation: Human confirm first, because salary data is highly sensitive and hard to reverse once payroll runs.

Option 1: Auto-update
- Pros: Fully hands-off, instantaneous updates.
- Cons: If the source data is wrong, the mistake goes straight to payroll silently.

Option 2: Human confirm first (Sends an alert to HR to click "Approve")
- Pros: Guarantees a human catches any weird anomalies before they become real money.
- Cons: Adds a bottleneck; the update waits until someone clicks the button.

The Net: This is a trade-off between Full Automation (Auto-update) and Safety/Compliance (Human confirm).

How would you like to proceed?

### Example 4: Error handling decision (Stop vs Skip vs Alert)

We need to decide what happens if the automation tries to sync a CRM record, but the record is missing an email address (which the destination system requires).

The Stakes: If the automation breaks on the first bad record, the rest of the good records won't sync either.

Recommendation: Skip and Alert, because it lets the good data flow while still telling you what needs fixing.

Option 1: Stop entirely
- Pros: Prevents any partial updates; you know the sync either 100% worked or 0% worked.
- Cons: One typo in one record stops the entire company's data flow.

Option 2: Skip and Alert
- Pros: The rest of the good records sync successfully.
- Cons: You have to manually review the alerts and fix the skipped records later.

Option 3: Auto-fill with a dummy email (e.g., "unknown@company.com")
- Pros: Everything syncs seamlessly with zero alerts.
- Cons: It poisons your database with fake data that might cause issues later.

The Net: This is a trade-off between Strict Consistency (Stop) and Resilience (Skip and Alert).

How would you like to proceed?

### Example 5: Extend vs New skill decision

You've asked to add a Slack notification for VIP customers to your existing "New Lead Routing" skill.

The Stakes: Stuffing too many features into one skill makes it fragile and hard to edit later. But building a separate skill means you have two places to check if something goes wrong.

Recommendation: Extend the existing skill, because the VIP notification relies on the exact same trigger and data as the routing step.

Option 1: Extend existing skill
- Pros: Keeps all "New Lead" logic in one easy-to-find place.
- Cons: If you ever break the Slack step, it might stop the routing step from working too.

Option 2: Create a new, separate skill
- Pros: The VIP notification is isolated; if it breaks, lead routing is perfectly safe.
- Cons: You'll have two separate automations running every time a lead comes in, which is harder to manage.

The Net: This is a trade-off between Centralized Logic (Extend) and Safe Isolation (New skill).

How would you like to proceed?

## Anti-Patterns to Avoid

### 1. The "Dictionary Definition" ELI10
**Bad:** "A webhook is an HTTP callback triggered by an event."
**Why:** This isn't ELI10. It uses more jargon to explain the jargon. It violates the jargon-registry.md rule.

### 2. The "Fake Stakes"
**Bad:** "The stakes are that we need to configure the API correctly."
**Why:** That's a task, not a stake. A real stake is: "If we don't handle rate limits, the API will ban us and the sync will fail silently."

### 3. The "Strawman Option"
**Bad:** Option 2: Delete the database. Pros: Frees up space. Cons: Destroys the company.
**Why:** Only present viable, realistic options. Presenting a terrible option just to make the recommendation look better destroys trust.

### 4. The "Biased Net"
**Bad:** "The Net: Do you want the good, fast way or the broken, slow way?"
**Why:** The Net must be objective. "Speed vs Stability" is a real business trade-off.

### 5. The "Double Question"
**Bad:** "Should we run this hourly or daily? Also, should we email the marketing team or the sales team?"
**Why:** The user will likely only answer one, or give a confused answer. Break it into two separate turns.
