# Subnet Migration

In Oracle Cloud Infrastructure (OCI), subnet migration refers to moving workloads or service instances from one subnet (or network environment) to another—often during a migration from Oracle Cloud Infrastructure Classic to OCI. It involves redesigning or reassigning Virtual Cloud Networks (VCNs), subnets, and related resources so that applications can run in the new environment with proper connectivity, security, and routing.


## 🔑 What Is Subnet Migration in OCI

* **Definition:** Moving workloads or service instances from one subnet (or legacy environment like OCI Classic) into a new subnet within OCI’s modern VCN model.

* **Purpose:** Align workloads with OCI’s networking architecture for better scalability, security, and automation.

* **Scope:** Involves redesigning VCNs, subnets, gateways, route tables, and security lists.

## 👥 How Cloud Architects Manage It

### Pre-Migration Planning:

* Conduct workshops with network, security, application, and operations teams.

* Document dependencies in a migration runbook.

### Staging/Test Runs:

* Perform migration in a sandbox environment first.

* Validate routing, security, and IAM policies before production cutover.

### Automation:

* Use Terraform/OCI Resource Manager to standardize subnet creation, gateways, and rules.

* Reduces human error and ensures repeatability.

### Change Management:

* Log every change in OCI Audit Logs.






* Keep rollback plans ready (snapshots, backups).