# OCI Budget

OCI Budget is a cost-management feature that establishes planned spending limits for Oracle Cloud Infrastructure (OCI) resources and triggers notifications when usage reaches defined thresholds.

**Example**

If a budget is configured with:

* Budget Amount: 1,000 (in the tenancy's configured currency)

* Alert Threshold: 70%

OCI generates a budget alert once actual spending reaches 700. Budgets act as soft limits—running resources are not terminated or throttled when a threshold is crossed. Alerts serve as operational signals to investigate spending rather than automated enforcement controls.


### Implementation Overview


<img width="796" height="183" alt="image" src="https://github.com/user-attachments/assets/42cad355-e499-450b-b699-bcb54e8e973b" />

### 1. Prepare Access and Select Scope

Ensure you have an active OCI account, a target compartment, a defined budget amount, and a monitored email address. A tenancy administrator can grant required permissions using your actual group name:


```
Allow group BillingAdmins to manage usage-budgets in tenancy

```

*  **Tenancy-level scope:** Budget permissions are granted at the tenancy level, and budget resources reside in the root compartment even when targeting a child compartment. The use verb permits creating and updating budgets; manage additionally permits deletion.

*  **Compartment vs. tag targets:** Select a Compartment when cost ownership aligns with compartment boundaries, noting that child compartments are included in the scope. Select a Tag target (specifying namespace, key, and value) when tracking cross-cutting project resources.


### 2. Create the Monthly Budget

**Navigate to Navigation menu → Billing & Cost Management → Budgets, and select Create Budget.**

<img width="554" height="257" alt="image" src="https://github.com/user-attachments/assets/5e335658-c00f-43d2-89d5-58c27a3c13b9" />

* **Schedule and currency:** Confirm the currency displayed in the Console. While day 1 aligns with a standard calendar month, you may select another processing day to match your billing cycle or choose a custom non-recurring date range.

* **Avoid duplicate budgets:** If a budget already exists for the target, open the existing budget and add alert rules rather than creating a duplicate.


### 3. Configure Alert Rules and Response Guidance

You can define an initial alert during budget creation or save the budget first and navigate to **Budget Alert Rules → Create Budget Alert Rule**.

<img width="849" height="131" alt="image" src="https://github.com/user-attachments/assets/bb026408-a6d8-4431-926b-fbc17c0839b2" />


* **Notifications**: Enter comma-separated recipient email addresses and include actionable context in the message body—for example: "Production budget warning: review costs for the target compartment, identify unexpected usage, and coordinate with the budget owner before making changes." If an initial rule was created during setup, add only the second rule afterward.

* **Percentage vs. absolute thresholds**: On a budget of 100, an 80% threshold equals 80. Percentage thresholds scale automatically if the budget amount changes, whereas absolute thresholds remain fixed at the specified monetary value.


### 4. Understand Forecast Calculations and Timing

Actual spend reflects costs incurred to date, whereas forecast spend projects total period spend based on the current run rate:

<img width="585" height="91" alt="image" src="https://github.com/user-attachments/assets/419bcd23-e965-45b8-9418-e3165d4edbc8" />

For example, spending 30 over 10 processed days in a 30-day period yields a forecast of 90—exceeding an 80% forecast threshold even though actual spend is only 30% of the budget.

* **Minimum history and variability**: Forecast alerts require a minimum of three days of consumption history and can fluctuate sharply when usage changes. Treat forecasts as estimates rather than exact outcomes.

* **Evaluation cadence**: Forecast alerts are documented as evaluated hourly in alert documentation and periodically (up to every 24 hours) in budget overview documentation; allow time for evaluation and delivery rather than expecting instant notifications.

### 5. Verify the Configuration

* Confirm the target scope, currency, budget amount, schedule, and processing day.

* Verify that both alert rules display the intended metric and threshold.

* Check recipient email addresses for typos and confirm spam/junk filtering rules.

* Inspect current spend, forecast spend, and last evaluation details on the budget summary page.

* Document the budget owner and expected response workflow for each alert.

Do not provision paid resources solely to test alert delivery; validate the configuration and observe normal telemetry as usage accumulates.

### 6. Troubleshooting Common Issues

<img width="922" height="254" alt="image" src="https://github.com/user-attachments/assets/4ac2ed89-2dd0-4572-aef6-242f71ee66d2" />

### 7. Ongoing Operations and Maintenance

* **Incident triage**: When an alert triggers, identify the primary cost-driving services, verify whether the increase was planned, and assign a response owner. Check for idle resources or schedules, confirming dependencies before stopping workloads.

* **Budget hygiene**: Adjust budget amounts only when an approved spending plan changes—avoid raising limits solely to suppress alerts.

* **Automation boundaries**: Adding an email address does not integrate budgets with chat tools (such as Slack or Teams) or automated shutdowns. Build separate OCI Events rules and supported actions if automated workflows are required.

* **Lifecycle management**: Update recipient lists and ownership as teams evolve, and remove temporary or obsolete lab budgets and rules once no longer needed.

## Step-by-step guide


### Step 1: Open Budgets

* Sign in to the OCI Console.

* Go to Navigation Menu → Billing & Cost Management → Budgets.

* Click Create Budget.

<img width="1353" height="551" alt="image" src="https://github.com/user-attachments/assets/9b178b13-5464-4d7e-8b16-8f705e37ed46" />

### Step 2: Configure Budget Details

Enter the basic information for your budget:

* Name: Enter a descriptive name that clearly identifies the budget's purpose.

> Example: Production_Monthly_Budget

* Description: Provide a brief summary of what the budget tracks.

> Example: This Will show the monthly budget for all the production resoureces

* Budget Scope: Select the target compartment. To track spending across the entire tenancy, select the Root Compartment (Tenancy).

* Tags: (Optional) Apply tags if you need tag-based cost tracking and monitoring.

<img width="1338" height="410" alt="image" src="https://github.com/user-attachments/assets/b48c70ac-23c3-4cad-9626-2b44212a6b28" />


### Step 3: Configure Budget Schedule and Amount

Set the tracking period and spending limit for your budget:

* Schedule: Select Monthly.

* Budget Amount: Enter 10 (SGD).

* Day of the Month to Begin Budget Processing: Select 1.

This configuration establishes a recurring monthly budget of SGD 10, resetting on the first day of each month.

<img width="1336" height="338" alt="image" src="https://github.com/user-attachments/assets/e627fe4e-3def-4d5e-a746-8eba0f33c34b" />

### Step 4: Configure Budget Alert Rule

Set up an alert rule to receive notifications when spending approaches your limit:

* Threshold Metric: Select Actual Spend.

* Threshold Type: Select Percentage of Budget.

* Threshold: Enter 80 (%).

With a SGD 10 budget, this triggers an alert once your actual spend reaches SGD 8. You can add additional alert rules (such as a 100% threshold) if required.

<img width="1354" height="365" alt="image" src="https://github.com/user-attachments/assets/afff4f95-1921-4b16-b6d3-448c84841ece" />

### Step 5: Configure Notification

Set up the alert notification details:

* Email Recipient: Enter the email address where you want to receive alerts.

* Email Message: Provide a clear, actionable message to include in the alert.

> Example: **"The Development budget has reached 80% of its configured monthly limit. Please review your current OCI spending."**

<img width="1343" height="479" alt="image" src="https://github.com/user-attachments/assets/bdcc0120-5aa7-4160-aa3e-64d0f47391cf" />

### Step 6: Verify the Budget

Once the budget is created, open it to review and confirm that all settings are accurate:

* Budget Name: Ensure the name is clear and matches your naming conventions.

* Scope: Confirm the correct compartment or cost-tracking tag is selected.

* Budget Amount: Verify the allocated spending limit.

* Schedule: Check that the reset period (e.g., monthly) and start/end dates are accurate.

* Alert Rule: Confirm the rule is active and configured as intended.

* Threshold: Verify the percentage or absolute amount set to trigger the alert.

* Notification Configuration: Check that the recipient email address and alert message are correctly entered.

* Current Spending: Review the baseline spend tracked against the budget so far.

<img width="1362" height="440" alt="image" src="https://github.com/user-attachments/assets/9b572585-1dd9-4fa3-a8a3-c9acccf46002" />

