# Topic & Notification 

In Oracle Cloud Infrastructure (OCI), a Topic is a communication channel where messages are published, and Notifications are the delivery mechanism that sends those messages to subscribers via endpoints like email, SMS, or HTTPS. Together, they form the backbone of OCI’s messaging and alert system.

## 1. Topic in OCI

* A Topic is essentially a container or channel for messages.
* You create a topic to group related notifications (e.g., “Billing Alerts” or “System Health”).


**Characteristics:**

> Unique name across the tenancy.

> Optional description and tags for organization.

> Messages published to a topic are automatically sent to all its subscriptions.

* **Use case:** If you want to notify multiple teams about system downtime, you publish one message to the topic, and all subscribers (email, SMS, etc.) receive it.

## **2. Notification in OCI**
The Notifications service is the system that delivers messages from topics to subscribers.

**Supported endpoints:**
* Email
* SMS
* Custom HTTPS endpoints
* OCI Functions (for automation)

Notifications can be triggered by:

> Alarms (e.g., CPU usage exceeds threshold)

> Event rules (e.g., new object uploaded to bucket)

> Manual publishing (directly sending a message to a topic)

* Benefit: Ensures timely communication and automation when cloud events occur

## Steps to Create Topic & Notification

**Step 1** Go to the Burger Menu, click on Developer Services and in Application Integration Option click on Notifications.

<img width="1786" height="878" alt="image" src="https://github.com/user-attachments/assets/6895afe0-205a-4f3e-baf4-67786499dde3" />

**Step 2** Now we select our root compartment (tech141275)and always make sure its made in root compartment. If we created it in root level so we will use it for another compartment. 

Now in Create Topic Fill the all required details as per the requirement and select root compartment and click on create.

<img width="1792" height="858" alt="image" src="https://github.com/user-attachments/assets/e25f4a17-8c09-4c2f-b8ea-631bcecb833f" />

<img width="1788" height="842" alt="image" src="https://github.com/user-attachments/assets/3a2d41b9-8b03-4976-bfbf-8561c46ec095" />

After Click on Crete button our topic successfully created . We will check it on notification menu. 

<img width="2130" height="720" alt="image" src="https://github.com/user-attachments/assets/7ddc1246-895f-4841-aed7-a27a720adf3e" />

**Step 3** Now we create subscriptions in the selected topic "Monitoring_team_Notification".

In Oracle Cloud Infrastructure (OCI), “topic subscriptions” mean registering endpoints (like email, SMS, webhooks, or functions) to receive messages published to a notification topic.

**Endpoints Supported:**
* Email (common for alerts and monitoring)
* SMS (for mobile notifications)
* HTTPS webhooks (to integrate with external systems)
* PagerDuty, Slack, Microsoft Teams (for incident management and collaboration)
* OCI Functions (to trigger serverless workflows)

<img width="1885" height="796" alt="image" src="https://github.com/user-attachments/assets/c108f03d-e032-41c2-b78d-fac341330b3a" />

<img width="2113" height="842" alt="image" src="https://github.com/user-attachments/assets/348fc5e6-324f-4802-89c7-29839585000f" />

We select email address for subscription. When we create subscription on email address that time a confirmation mail received in email address for subscription regarding and subscriber need to confirm the subscription. 

<img width="1214" height="814" alt="image" src="https://github.com/user-attachments/assets/411e1c7b-fc61-44a7-aacb-91eb8af392c5" />

<img width="799" height="945" alt="image" src="https://github.com/user-attachments/assets/7d314c98-b433-4730-8371-4dc2856dc690" />

<img width="2024" height="806" alt="image" src="https://github.com/user-attachments/assets/35bb33e9-7618-455f-86e2-a7b38e411936" />










