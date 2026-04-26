# Workflow Pattern Library

## How to Use This
When the `intent-extractor` figures out what the user wants to do, it maps that intent to one of the blueprints below. These patterns give the `workflow-designer` a massive head start. Instead of designing from a blank page, it starts with a battle-tested structure.

Patterns are starting points — they will be customized to the user's specific systems (e.g., Salesforce, Slack, Stripe) and their unique data schema.

## Pattern Categories
1. **Sync patterns** — keeping two systems in alignment
2. **Notify patterns** — sending alerts when conditions are met
3. **Compute patterns** — calculating summaries and reporting
4. **Qualify/Route patterns** — scoring or routing records based on criteria
5. **Reconcile patterns** — checking for discrepancies between systems

---

## 1. Sync Patterns

### 1a. One-Way Sync on Event
**Trigger:** Event in System A (e.g., "Deal Won" in HubSpot).
**Reads:** New/changed record from System A.
**Logic:** Transform data to match System B's format (e.g., mapping HubSpot properties to Stripe customer fields).
**Approval gate:** Required only if syncing high-stakes fields (like billing addresses or subscription amounts).
**Updates:** Creates or updates the matching record in System B.
**Common use cases:**
- Syncing a new lead from Facebook Ads to your CRM (like Salesforce).
- Creating a customer in your billing system (like Stripe) when a contract is signed.
- Adding a new employee to your HR portal when they sign their offer letter.
**Common failure modes:**
- *The Missing Link:* The automation tries to update a record in System B that doesn't exist yet, causing a crash.
- *Infinite Loop:* If System B's update triggers a webhook back to System A, they ping-pong forever.
- *Field Mismatch:* System A allows text in a "Phone" field, but System B strictly requires numbers.
**Idempotency approach:** Always Search first. Use Upsert (Update if exists, Create if not).

### 1b. Scheduled Bulk Sync
**Trigger:** Scheduled time (e.g., Every night at 2 AM).
**Reads:** A list of records updated in the last 24 hours from System A.
**Logic:** Loop through each record; transform data.
**Approval gate:** Rarely needed, usually runs silently.
**Updates:** Bulk create/update in System B.
**Common use cases:**
- Exporting daily sales totals from your e-commerce platform to your accounting software.
- Syncing an entire list of active users from your app database to your marketing email tool.
**Common failure modes:**
- *Rate Limit Hit:* The loop tries to send 5,000 updates in one minute, and System B blocks the automation.
- *Timeout:* The list of records is so large that the automation takes too long and forcefully shuts down half-finished.
**Idempotency approach:** Ensure the sync relies on a specific "Last Modified Date" so if it runs twice, the second run finds nothing new to do.

### 1c. Bidirectional Sync
**Trigger:** Event in System A OR System B.
**Reads:** The changed record from the triggering system.
**Logic:** Determine which system has the "freshest" data to avoid overwriting good data with old data.
**Approval gate:** Highly recommended during initial setup/testing.
**Updates:** Updates the *other* system.
**Common use cases:**
- Keeping customer phone numbers identical in both your support desk (like Zendesk) and your CRM.
- Syncing calendar events between Google Calendar and a booking software.
**Common failure modes:**
- *Race Condition:* A user updates the CRM while another user updates Zendesk at the exact same second. The automation gets confused about which update "wins."
- *Ghost Deletions:* Someone deletes a record in System A, and the automation accidentally recreates it because it sees it missing and assumes it needs to "sync" it back from System B.
**Idempotency approach:** Extremely strict logic requiring an external "State" database to track the exact timestamp of the last successful sync for every individual record.

## 2. Notify Patterns

### 2a. Threshold Alert
**Trigger:** Event or Scheduled check.
**Reads:** A specific metric or value (e.g., Bank account balance, inventory count).
**Logic:** `If Value > (or <) Threshold, then proceed.`
**Approval gate:** Not required.
**Updates:** Sends a message (Slack, Email, SMS).
**Common use cases:**
- Pinging the operations channel in Slack when warehouse inventory for a key item drops below 50.
- Sending a text to the CEO if a single transaction over $100,000 is processed.

### 2b. Anomaly Alert
**Trigger:** Scheduled check (e.g., hourly).
**Reads:** Historical average vs Current value.
**Logic:** `If Current > (Average + 20%), then proceed.`
**Approval gate:** Not required.
**Updates:** Sends an alert to an investigation team.
**Common use cases:**
- Alerting the marketing team if website traffic suddenly drops by 50% on a Tuesday.
- Pinging engineering if the number of password reset requests triples in one hour.

### 2c. Status Change Notify
**Trigger:** Event (Record status field changes).
**Reads:** The new status and record owner.
**Logic:** Route the message to the specific owner.
**Approval gate:** Not required.
**Updates:** Sends a targeted message.
**Common use cases:**
- Emailing a customer automatically when their support ticket status changes to "Resolved."
- Sending a Slack DM to a sales rep when their prospect opens a proposal document.

## 3. Compute Patterns

### 3a. Scheduled Summary Report
**Trigger:** Scheduled time (e.g., Friday 4 PM).
**Reads:** List of records matching a timeframe (e.g., all deals closed this week).
**Logic:** Aggregate data (Sum, Average, Count). Format into a readable table or text block.
**Approval gate:** Not required.
**Updates:** Sends summary to an audience (Email list, Slack channel).
**Common use cases:**
- The automated "Friday Wins" Slack message summarizing all new revenue closed that week.
- A Monday morning email to the CS team listing accounts up for renewal in the next 30 days.

### 3b. Rolling Metric
**Trigger:** Event (New action occurs).
**Reads:** Current total from a storage location.
**Logic:** `New Total = Current + 1 (or + Value)`.
**Approval gate:** Not required.
**Updates:** Overwrites the total in the storage location.
**Common use cases:**
- Updating a "Total Lifetime Value" field on a customer's CRM profile every time they make a new purchase.

### 3c. Aggregation to Dashboard
**Trigger:** Scheduled time (e.g., every 5 minutes).
**Reads:** Raw data points from multiple systems (e.g., ad spend from Google, ad spend from Facebook).
**Logic:** Standardize the data into one format, sum them up.
**Approval gate:** Not required.
**Updates:** Pushes the final combined number to a dashboard tool (like Geckoboard or Looker).
**Common use cases:**
- Fueling a live TV dashboard in the sales pit showing combined metrics from three different tools.

## 4. Qualify/Route Patterns

### 4a. Lead Scoring
**Trigger:** Event (New lead created or updated).
**Reads:** Lead profile data (Job title, company size, website visits).
**Logic:** Apply a point system (e.g., +10 for 'CEO', +5 for >100 employees).
**Approval gate:** Not required.
**Updates:** Writes the final score back to the lead record.
**Common use cases:**
- Automatically flagging signups from Fortune 500 companies as "VIP" so they get white-glove treatment.

### 4b. Record Routing
**Trigger:** Event (New record created).
**Reads:** Record properties (e.g., Geography, Industry, Score).
**Logic:** Match properties to a routing table (e.g., If Region = 'EMEA', Assignee = 'Sarah').
**Approval gate:** Not required.
**Updates:** Changes the "Owner" field on the record and notifies the new owner.
**Common use cases:**
- A round-robin system that assigns incoming demo requests evenly among the sales team.
- Routing support tickets containing the word "refund" directly to the finance queue.

## 5. Reconcile Patterns

### 5a. Cross-System Audit
**Trigger:** Scheduled time (e.g., Monthly).
**Reads:** Full lists from System A and System B.
**Logic:** Compare lists by ID. Identify missing items or mismatched values.
**Approval gate:** Required if the automation will attempt to automatically fix the mismatches.
**Updates:** Generates an exception report (a list of things that don't match).
**Common use cases:**
- Comparing the active employee list in HR to the active software licenses in IT to find people who left the company but still have access.

### 5b. Drift Detection
**Trigger:** Event (Record updated).
**Reads:** The previous state vs the new state.
**Logic:** Check if the change violates a business rule.
**Approval gate:** Not required.
**Updates:** Reverts the change or alerts a manager.
**Common use cases:**
- Alerting a sales manager if a rep manually changes a "Closed-Won" deal back to "In Progress."

---

## Pattern Combination Guide

Workflows are rarely just one pattern. They combine like Lego blocks.

**Common Combinations:**
- **Sync + Notify:** One-Way Sync a new deal to the billing system, *then* Status Change Notify the team in Slack.
- **Compute + Route:** Lead Score a new signup based on their data, *then* Record Route them to the right sales rep based on that score.
- **Reconcile + Compute:** Cross-System Audit the HR and IT systems, *then* Scheduled Summary Report the discrepancies to the security team.

**Triggers vs Patterns:**
| Trigger Type | Best Suits | Worst Suits |
| :--- | :--- | :--- |
| **Event (Real-time)** | Notify, Qualify/Route, One-Way Sync | Compute (too noisy), Reconcile |
| **Scheduled (Batch)** | Compute, Reconcile, Bulk Sync | Anomaly Alert (might detect too late) |
| **Manual (Button)** | Complex Bidirectional Sync fixes | Any Notify pattern |
