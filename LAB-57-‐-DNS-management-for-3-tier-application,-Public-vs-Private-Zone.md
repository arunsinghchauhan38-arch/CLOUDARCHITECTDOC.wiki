## 1. What is DNS?

**DNS (Domain Name System)** is a naming service that translates **human-readable domain names into IP addresses**. It allows users and applications to access services using easy-to-remember names instead of numerical IP addresses.

For example, instead of accessing an application using its IP address:

10.0.1.25

users and applications can use a DNS name:

app.example.com

The DNS resolution process looks like this:

app.example.com → **DNS Lookup** → 10.0.1.25

### Why is DNS important in cloud environments?

DNS is especially important in cloud environments because application components should generally communicate using DNS names instead of hard-coded IP addresses.

For example, if a backend server's IP address changes due to scaling, failover, or infrastructure changes, the application can continue using:

**backend.example.com**

The DNS record can then be updated to point to the new IP address without requiring changes to the application configuration.

In simple terms:

> **DNS provides a human-friendly and flexible way to locate applications, servers, and services over a network.**



## 2. DNS in a 3-Tier Application

Consider a standard OCI 3-tier application architecture consisting of:

* **Web Tier** – Public-facing web servers or load balancer
* **Application Tier** – Private application servers
* **Database Tier** – Private database servers

In this architecture, DNS has **two different requirements:** one for external users and another for internal application communication.

### 1. External DNS Requirement — Public DNS

External users need to access the application using a publicly resolvable domain name such as:

www.example.com

The DNS record can point the domain name to the public IP address or public load balancer endpoint.

For example:

www.example.com → **Public DNS → Public Load Balancer**

This allows users on the Internet to access the application without knowing its underlying IP address.

### 2. Internal DNS Requirement — Private DNS

The application servers and database servers are located in private subnets and should generally **not be directly accessible from the Internet.**

They can use internal DNS names such as:

* **app.internal.example.com**
* **db.internal.example.com**

For example:

app.internal.example.com → **Private IP → Application Server**

db.internal.example.com → **Private IP → Database Server**

These DNS names are resolved using a **Private DNS Zone**, which is accessible only within the appropriate private network/VPC/VCN environment.

### 3. What is a DNS Zone?

A DNS Zone is a logical container that holds DNS records for a specific DNS namespace.

For example, suppose your organization owns the domain:

example.com

You can create different DNS records within the example.com zone:

<img width="636" height="186" alt="image" src="https://github.com/user-attachments/assets/5ae535b2-35c5-4bd6-887f-3bedeadd035f" />

The DNS zone contains the information that tells DNS **how each domain name should be resolved.**

**Example**

**Zone:** example.com

**Records:**

```
www.example.com  →  A  →  129.x.x.x
api.example.com  →  A  →  129.x.x.x
```

When a user requests:

```
www.example.com
```
DNS looks at the appropriate zone and returns the IP address associated with that record.

**Simple Definition**

> **A DNS Zone is a container that stores DNS records and defines how domain names within a particular namespace are resolved.**


### 4. Public DNS Zone

A **Public DNS Zone** contains DNS records that are intended to be resolvable through the **public DNS system.**

This is typically used for applications or services that need to be accessed by users over the Internet.

For example, suppose your OCI Load Balancer has the following public IP:

129.146.10.20

You can create a public DNS zone:

Zone: example.com

and add an A record:

```
Name:     www
Type:     A
Address:  129.146.10.20
```

This creates the following DNS mapping:

```
www.example.com
       |
       v
 Public DNS
       |
       v
129.146.10.20
       |
       v
OCI Public Load Balancer
       |
       v
Application
```

Therefore, when an Internet user enters:

www.example.com

the public DNS system can resolve the name to the public IP address of the OCI Load Balancer.

T### ypical 3-Tier Application Use

In a 3-tier application, **Public DNS is normally used for the public-facing entry point**, such as the web tier or public load balancer.

```
                    INTERNET
                        |
                        v
              www.example.com
                        |
                 Public DNS Zone
                        |
                        v
             OCI Public Load Balancer
                        |
                        v
                    Web Tier
                        |
                        v
                 Application Tier
                        |
                        v
                  Database Tier
```

**Important Point**

We generally do not create public DNS records for internal application and database servers simply because they need DNS names.

For example, we should avoid exposing:

```
app.example.com     → 10.0.1.20
db.example.com      → 10.0.2.30
```
as public DNS records when these are internal resources.

Instead, internal resources can use **Private DNS.**

### 5. Private DNS Zone

A Private DNS Zone is used to provide DNS name resolution within an authorized private environment.

In OCI, a private DNS zone can be associated with a VCN through a private DNS view, allowing resources in that VCN to resolve the DNS records defined in the zone.

For example:

```
app.internal.example.com  → 10.0.1.20
db.internal.example.com   → 10.0.2.30
```


These records are intended for internal name resolution rather than general Internet access.

Example Architecture

```
                OCI VCN
        ┌─────────────────────────┐
        │                         │
        │   Web / App Server      │
        │          |              │
        │          | DNS Query    │
        │          v              │
        │    Private DNS Zone     │
        │          |              │
        │    +-----+------+       │
        │    |            |       │
        │    v            v       │
        │  App Server   Database  │
        │  10.0.1.20    10.0.2.30 │
        │                         │
        └─────────────────────────┘
```




