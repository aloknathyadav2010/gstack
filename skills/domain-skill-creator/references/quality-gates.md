# Quality Gates Reference

## Overview
Quality gates exist because of gstack's "Boil the Lake" ethos: errors caught during the design phase are nearly free to handle, while errors caught in production cost trust, time, and sometimes money.

Domain experts don't know what they don't know about edge cases. If they ask to "sync new rows to my CRM," they aren't thinking about what happens if the CRM is down, or if the row is blank, or if the automation accidentally runs twice. The Quality Gates are our systematic defense against these silent killers.

There are two types of gates:
1. **Automatic Gates**: Handled silently by the `workflow-designer`. We apply best-practice safety nets without bothering the user, only explaining them after the fact.
2. **Human-Confirmed Gates**: Applied when the fix requires a business decision. These trigger an ELI10 D-question because the "safe" technical choice might conflict with their business goals.

## Automatic Gates (applied silently by workflow-designer)

### Gate 1: Idempotency
**What it checks:** Does the workflow do damage if triggered twice for the exact same event?
**What "unsafe to run twice" looks like:**
- Creating a duplicate invoice every time a retry happens.
- Sending the same "Welcome" email to a customer three times.
- Adding +1 to a "total logins" counter multiple times for a single login event.
**The fix pattern:** Always include a 'Search/Check' step before a 'Create' step. (e.g., Search for Invoice ID; if exists, Update; if not, Create). Use upsert operations when APIs support them.
**Business framing when explaining to user:** "I set this up to be safe to run twice (idempotent). Before it creates a new record, it checks if one already exists, so you'll never get duplicates if the system hiccups."

### Gate 2: Empty State Handling
**What it checks:** Does the workflow crash if an expected field is completely blank?
**The fix pattern:** Add conditional logic: `If [Field] is empty, then [Graceful exit or use default value]`.
**Business framing:** "I noticed the 'Company Name' field isn't required in your form. I added a rule: if someone leaves it blank, the automation will gracefully skip creating a CRM account rather than crashing."

### Gate 3: Error Handling Per External Call
**What it checks:** What happens if an API or external system is down or rejects the request?
**The fix pattern:** Wrap external calls in a try/catch equivalent. On failure, log the error, send a notification to the owner, and stop that specific execution without crashing the whole service.
**Business framing:** "If Salesforce ever goes down for maintenance, this automation won't break. It's built to stop, send you a quick alert, and wait for the system to come back online."

### Gate 4: Partial Run / Interruption Safety
**What it checks:** If a 5-step workflow fails at Step 3, what state is left behind?
**The fix pattern:** Where possible, group changes into a single transaction. If not possible, ensure steps 1 and 2 don't leave the system in a corrupted state (e.g., charging a credit card in Step 1, but failing to create the order in Step 2). Move high-risk/irreversible actions to the very end of the workflow.
**Business framing:** "I reordered the steps so it does all the math and data formatting first. It only actually updates your live database as the very last step, so we never end up with half-finished records."

## Human-Confirmed Gates (require D-question)

### Gate 5: Approval Gates for High-Stakes Steps
**Triggers when:** A workflow involves moving money, sending emails to large external lists, deleting records, or granting system access.
**The D-question template:** "We are setting up the step where the automation [takes high-stakes action]. The Stakes: An incorrect automated update here could result in [bad outcome]..." (Use standard ELI10 format to offer Auto vs Human-Approval).
**What to do if user skips/ignores:** Default to the Human-Approval route. It is always better to require a button click than to cause a catastrophe.

### Gate 6: Sensitive Data Handling
**Triggers when:** Workflows touch PII (Personally Identifiable Information like SSNs), financial data (credit cards), health data, or authentication credentials.
**The D-question template:** "This workflow pulls in data that looks like [Data Type]. The Stakes: Storing or passing this data insecurely violates [Compliance Standard]..."
**Compliance flags to watch for:**
- **GDPR / CCPA:** Triggered by names, emails, IP addresses. *Explain as: "Privacy laws covering European/California citizens."*
- **HIPAA:** Triggered by medical records, appointment notes. *Explain as: "Strict healthcare privacy laws."*
- **SOC2 / PCI:** Triggered by credit cards, passwords. *Explain as: "Security rules for handling money and passwords."*

## The Pre-Publish Checklist
Before finalizing any skill, the `outside-voice` agent must verify these 5 questions as a go/no-go gate:

1. **The Trigger Trap:** Is the trigger specific enough?
   - *Verify:* Ensure "When a record updates" specifies *which* fields updating should trigger it.
   - *Pass:* Triggers on "Status changes to Closed-Won", not just "Record updated."
2. **The Infinite Loop:** Can the automation trigger itself?
   - *Verify:* Check if the action updates the same record/system that the trigger monitors.
   - *Pass:* Workflow has a condition to ignore its own updates (e.g., "Updated By is not AutomationBot").
3. **The Volume Spike:** What happens if 10,000 records hit this at once?
   - *Verify:* Ensure there are no nested loops making individual API calls without batching.
   - *Pass:* Uses bulk/batch endpoints, or has explicit rate limiting handling.
4. **The Missing ID:** Does the workflow know *exactly* which record to update?
   - *Verify:* Look for steps updating records based on "Name" instead of a unique "ID".
   - *Pass:* Lookups and updates strictly use Primary Keys (Internal IDs, email addresses).
5. **The Secret Leak:** Are API keys or passwords hardcoded?
   - *Verify:* Scan the final code/config for hardcoded secrets.
   - *Pass:* All secrets use Environment Variables or secure credential managers.

## Failure Mode Taxonomy

| Failure Mode | How it manifests | Business Consequence | Detection Method | Fix Pattern |
| :--- | :--- | :--- | :--- | :--- |
| **Silent Failure** | The workflow runs, encounters an error, stops, and tells no one. | Domain expert thinks work is being done, data silently drifts out of sync. | System logs show errors but no alerts are configured. | Wrap workflows in a global error handler that routes failures to a dedicated Slack channel or email. |
| **Double-run Corruption** | The same event triggers the workflow twice, creating duplicate data. | Messy CRM, double-billing, confused customers receiving multiple emails. | Audit logs show two identical trigger events milliseconds apart. | Implement idempotency checks (Gate 1); use upsert instead of create. |
| **Half-run State** | Workflow crashes halfway through; Step A succeeded, Step B failed. | Data inconsistency (e.g., money collected but receipt not sent). | Manual review of data states across different systems. | Reorder steps to put irreversible actions last; use transactional rollbacks if supported. |
| **Empty Data** | A required field is blank in the source system. | Workflow crashes with a "Null Reference" or "Missing Field" error. | Reviewing failed execution logs. | Implement empty state handling (Gate 2); use fallback default values. |
| **Bad Data Format** | System A sends "11/25/2023" but System B expects "2023-11-25". | Destination system rejects the payload. | API error responses ("Invalid date format"). | Explicit data mapping and transformation steps before the final API call. |
| **Permission Error** | The automation's account lacks access to read/write specific data. | "403 Forbidden" or "Unauthorized" errors. | Fails immediately upon first test run. | Verify authentication (token/OAuth) and request the correct scopes/permissions. |
| **Rate Limit Hit** | The workflow sends too many requests too quickly. | "429 Too Many Requests" errors; data sync pauses. | High volume of temporary failures in logs. | Implement exponential backoff and retry logic; use bulk APIs instead of single-record calls. |
| **Timeout** | External system takes too long to respond. | Workflow hangs and eventually fails with a timeout error. | Execution duration exceeds limits. | Set explicit, reasonable timeouts; implement retry logic; move to asynchronous processing if possible. |
