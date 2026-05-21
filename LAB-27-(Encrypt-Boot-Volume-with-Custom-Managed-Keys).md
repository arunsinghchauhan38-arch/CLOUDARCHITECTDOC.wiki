# Encrypt Boot Volume with Custom Managed Keys

Encrypting a boot volume with Customer-Managed Keys (CMKs) in OCI (Oracle Cloud Infrastructure) is a powerful way to maintain control over your data security. 

## ## 🔑 Reasons for Using CMKs on Boot Volumes
### ### 1. Enhanced Security Control
By default, OCI encrypts boot volumes with Oracle-managed keys.

With CMKs, you own the keys — meaning you decide when to rotate, disable, or revoke them.

If the key is disabled, the boot volume becomes inaccessible, giving you ultimate control over data exposure.

2. Compliance & Regulatory Requirements
Many industries (finance, healthcare, government) require customer-controlled encryption keys to meet standards like:

GDPR

HIPAA

PCI-DSS