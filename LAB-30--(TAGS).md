# TAGS

Tags in Oracle Cloud Infrastructure (OCI) are metadata labels attached to resources that help with organization, governance, cost management, and automation. They are critical for large-scale cloud environments because they enable consistent tracking, reporting, and policy enforcement across compartments and services.

## 🔑 What Are Tags in OCI?

**Definition:** Tags are key–value pairs (e.g., Environment=Dev, Criticality=High) applied to OCI resources.

**Types of Tags:**

* Free-form tags: User-defined, flexible but prone to inconsistency.

Defined tags: Pre-created in a namespace with controlled keys and values, ensuring standardization.

Namespaces: Containers for tag keys (e.g., OracleStandard, OracleApplicationName).

📌 Why Tags Matter in OCI
Organization: Group resources logically (by environment, project, or department).

Cost Tracking: Attribute cloud spend to specific teams or projects.

Access Control: Use IAM policies tied to tags (e.g., only HR can manage resources tagged Department=HR).

Automation: Apply scripts or policies to resources with certain tags (e.g., auto-shutdown all Environment=Dev VMs at night).

Governance & Compliance: Enforce mandatory tagging at resource creation to meet organizational standards.


📊 Example of Tag Usage

<img width="911" height="268" alt="image" src="https://github.com/user-attachments/assets/ef084cea-99b7-420a-a0b8-d7af0e04d391" />


<img width="1058" height="694" alt="image" src="https://github.com/user-attachments/assets/2e9896d1-3806-4fc5-9042-3b0350bf358e" />



