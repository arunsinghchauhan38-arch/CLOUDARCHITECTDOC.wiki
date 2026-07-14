# Difference between Hub -spoke & Mesh topology(asymmetric routing)


## 🌐 Hub-and-Spoke Topology

* Structure: All branch sites (spokes) connect to a central hub (HQ or data center).

* Routing: Traffic between spokes must pass through the hub.

* Asymmetric Routing Risk:

Example: A spoke sends traffic to another spoke via the hub, but the return traffic bypasses the hub (e.g., goes directly to the internet).

This mismatch in forward vs. return paths is asymmetry.

It can break stateful firewalls, NAT, or monitoring tools that expect flows to be symmetric.

Use Case: Centralized workloads, SaaS inspection, or when you want simple management.