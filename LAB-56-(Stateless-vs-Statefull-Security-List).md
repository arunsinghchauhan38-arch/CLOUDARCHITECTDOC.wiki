# Stateful vs. Stateless Security Rules in OCI

## 1. What is a Stateful Security Rule?

A **stateful security rule** maintains information about the state of an active network connection. Once a connection is permitted by a stateful rule, the corresponding return traffic is automatically allowed without requiring a separate rule for the return path.

In OCI Security Lists:

Stateless = No  →  Stateful Rule

xample: SSH Connection

Assume a Linux instance has SSH enabled on TCP port 22.

Ingress Rule:

<img width="320" height="246" alt="image" src="https://github.com/user-attachments/assets/0e6b9916-3e2a-4f74-9196-c230d8503dc4" />

The traffic flow is:

```
Laptop
   |
   | SSH Request → TCP/22
   ↓
Security List
   |
   | ALLOW
   ↓
OCI Linux Instance
   |
   | Return Traffic
   ↓
Laptop
```
Because the rule is stateful, OCI tracks the established connection and automatically permits the corresponding return traffic.

**Key Point**

> Stateful = Connection tracking + Return traffic is automatically permitted.

## 2. What is a Stateless Security Rule?

A stateless security rule does not maintain connection state. Each packet is evaluated independently according to the applicable security rules.

Therefore, when using stateless rules, the required traffic must be explicitly permitted in the appropriate direction.

In OCI Security Lists:

Stateless = Yes  →  Stateless Rule

Example: SSH Connection

Ingress Rule:

<img width="294" height="233" alt="image" src="https://github.com/user-attachments/assets/207bc3f5-7612-4e30-981b-7c6ca23d2596" />

The incoming SSH request may be permitted:

```
Laptop
   |
   | SSH Request → TCP/22
   ↓
OCI Linux Instance
```

The server's response travels in the opposite direction:

```
OCI Linux Instance
   |
   | TCP Response
   | Source Port: 22
   | Destination Port: Ephemeral
   ↓
Laptop
```
Because the original rule is stateless, OCI does not use connection tracking to automatically permit the response. An appropriate egress rule must therefore allow the return traffic.

**Key Point**

> Stateless = No connection tracking + Required traffic must be explicitly permitted in each direction.

## 3. Stateful vs. Stateless Security Rules

<img width="594" height="241" alt="image" src="https://github.com/user-attachments/assets/a61174e5-5ee4-4edd-a41e-46ebe337f222" />

## 4. SSH Example

Assume the Linux server has:

<img width="204" height="92" alt="image" src="https://github.com/user-attachments/assets/a30328ff-29ff-4858-b0a1-579f5a3f5f05" />

Stateful SSH Rule

Ingress Security Rule:

<img width="240" height="164" alt="image" src="https://github.com/user-attachments/assets/01fb3a06-f2f8-4d7f-8791-02d7c92e64fb" />

Traffic flow:

```
Client
   |
   | TCP
   | Destination Port: 22
   ↓
Server
   |
   | Return Traffic
   ↓
Client

     ↳ Automatically permitted
```

OCI tracks the connection and permits the corresponding return traffic.

**Stateless SSH Rule**

Ingress Security Rule:

<img width="243" height="165" alt="image" src="https://github.com/user-attachments/assets/b89d9775-c79c-4e0e-875d-afa9e9edb770" />

Traffic flow:

Client
   |
   | TCP
   | Destination Port: 22
   ↓
Linux Server
   |
   | Return Traffic
   | Source Port: 22
   | Destination Port: Ephemeral
   ↓
Client

     ↳ Appropriate EGRESS rule required

The return traffic must be explicitly permitted by an appropriate egress security rule.


## 5. Why is Stateful Commonly Used?

Stateful rules are commonly used because they simplify security configuration.

For example, when an administrator connects to an OCI Linux instance:

ssh opc@<public-ip>

The connection involves traffic flowing in both directions.

With a stateful SSH rule, OCI tracks the connection and automatically permits the corresponding return traffic.

This reduces the number of rules that administrators need to configure and maintain.

## 6. Why Use Stateless Rules?

Stateless rules are useful when administrators require explicit control over traffic in each direction.

They allow inbound and outbound traffic to be controlled independently through separate security rules.

This can provide more granular control over network communication, although it requires more careful configuration.

## 7. Important OCI Interview Question

**Question:**

**What is the difference between Stateful and Stateless Security Rules in OCI?**

**Professional Answer:**

A **stateful security rule** tracks the state of a network connection. When an allowed connection is established, OCI automatically permits the corresponding return traffic. In OCI, Stateless = No represents a stateful rule.

A **stateless security rule** does not track connection state. Therefore, the required traffic must be explicitly permitted in the appropriate directions using ingress and egress rules. In OCI, Stateless = Yes represents a stateless rule.

## 8. Simple Real-World Analogy

**Stateful**

Think of a security guard who remembers you after checking you in.

You enter → Guard verifies you → Guard remembers you
                                  ↓
                         Return access permitted

The connection is tracked.

**Stateless**

Think of a security guard who checks you every time you pass.

Entering → Check required
Returning → Check required

Each direction is evaluated independently.

## 9. One-Line Revision

```
Stateless = No 
     ↓
Connection Tracking 
     ↓ 
Return Traffic Automatically Allowed
```

**Stateless**

```
Stateless = Yes 
      ↓ 
No Connection Tracking 
      ↓ 
Traffic Must Be Explicitly Allowed 
      ↓ 
Appropriate Ingress + Egress Rules
```

## Lab — Stateful vs. Stateless Security Lists Using SSH

**Lab Objective**

The objective of this lab is to understand the behavior and configuration differences between **Stateful** and **Stateless Security List rules** in Oracle Cloud Infrastructure (OCI).

Using the existing **Bastion Server** and **Target Server**, we will establish SSH connectivity, modify the security rules from Stateful to Stateless, observe the resulting connectivity behavior, and then configure the required return-traffic rules to restore SSH connectivity.

### In this lab, we will:

* Verify SSH connectivity using **Stateful Security List rules**.
* Convert the SSH rules to **Stateless**.
* Test SSH connectivity and analyze the failure.
* Configure explicit return-traffic rules.
* Re-test SSH connectivity.
* Understand TCP source and destination ports during an SSH session.
* Compare Stateful and Stateless security behavior in OCI.


<img width="696" height="226" alt="image" src="https://github.com/user-attachments/assets/9521f440-b3e5-490d-9d02-abeebef79d73" />

<img width="690" height="265" alt="image" src="https://github.com/user-attachments/assets/4140901a-40cc-4399-81b6-12479433a77e" />

## Part 1 — Verify Stateful SSH Connectivity

### Step 1 — Verify the Target Server Security List

OCI Console → Networking → VCN → asus_sl → Security Rules → Ingress Rules


SSH Ingress Rule

<img width="261" height="241" alt="image" src="https://github.com/user-attachments/assets/d535cbc3-f8f8-4cd6-82e2-d344bf12b1e3" />

Explanation

In OCI:

Stateless = No
       ↓
Stateful Security Rule

The rule permits TCP traffic destined for port 22 from the Bastion subnet.

Because the rule is Stateful, OCI maintains connection state and automatically permits the corresponding return traffic for the established SSH connection.

Verification

Confirm that:

Stateless = No

This verifies that the SSH ingress rule is Stateful.

<img width="1293" height="532" alt="image" src="https://github.com/user-attachments/assets/3a589193-9186-4cbc-9672-bfbab18ef224" />

### Step 2 — Verify the Bastion Server Security List

Navigate to:

OCI Console → Networking → VCN → hub_publicsub_sl → Security Rules → Egress Rules

Locate the SSH egress rule.

SSH Egress Rule

<img width="276" height="245" alt="image" src="https://github.com/user-attachments/assets/9694b12d-a9c6-4741-ba53-06522680bcfe" />

<img width="1092" height="561" alt="image" src="https://github.com/user-attachments/assets/a413c5ff-ce13-4d98-8df8-c8984f04340a" />


This rule permits the Bastion Server to initiate SSH traffic toward the Target Server.

Because the rule is Stateful, OCI automatically permits the corresponding return traffic associated with the established connection.

Verification

Confirm that:

Stateless = No

### Step 3 — Test Stateful SSH Connectivity

From the Bastion Server, initiate an SSH connection to the Target Server:

```
ssh opc@<TARGET_PRIVATE_IP>
```


Expected Result
SSH Login Successful

Successful authentication confirms that SSH connectivity between the Bastion Server and Target Server is functioning correctly with Stateful Security List rules.

**Verify the Target Server**

After logging in, verify the server identity:

```
hostname
```

Optionally, verify the assigned IP address:

```
hostname -I
```

After completing the verification, exit the Target Server:

```
exit
```

<img width="656" height="367" alt="image" src="https://github.com/user-attachments/assets/325c77f2-c88d-424b-8017-fe5079f64968" />

<img width="660" height="384" alt="image" src="https://github.com/user-attachments/assets/de7bed90-3d1a-46b3-a75d-c22745536e1b" />

