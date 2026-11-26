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

