# Object Storage Configuration

In Oracle Cloud Infrastructure (OCI), Object Storage configuration refers to the process of setting up and managing buckets, policies, and access methods so you can store and retrieve data securely and efficiently.

## Core Components of Object Storage Configuration

### 1. Buckets
* Buckets are logical containers for objects (files).

* You configure:

> Name (unique within a namespace).

> Compartment (to organize resources).

> Storage tier (Standard or Archive).

> Encryption (default is Oracle-managed keys, but you can use your own).



### 2. Namespaces

* Each tenancy has a unique namespace

* The namespace is part of the Object Storage URL and ensures uniqueness across regions.

### 3. Access Control

* Managed through OCI Identity and Access Management (IAM).

* You define policies to grant users/groups permissions like:

* read buckets

* manage objects

* write objects

* Fine-grained access can be controlled with pre-authenticated requests or PARs.

### 4. Authentication 

* Options include:

> Console access (via OCI web interface).

> Auth tokens (for CLI or SDKs).

> API keys (for programmatic access).

> Pre-authenticated requests (temporary public access).

### 5. Lifecycle Rules

* Automate object transitions:

* Move objects to Archive Storage after a set time.

* Delete objects after retention periods.

* Helps with compliance and cost optimization.

### 6. Networking & Security

* Configure private endpoints if you want Object Storage accessible only within your VCN.

* Use encryption at rest and in transit (enabled by default).