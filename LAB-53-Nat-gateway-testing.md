
# NAT Gateway 

A NAT (Network Address Translation) Gateway in Oracle Cloud Infrastructure (OCI) is a managed networking service that enables resources in a private subnet to initiate outbound connections to the public internet without requiring a public IP address.

The NAT Gateway translates the private IP address of the resource into a NAT public IP for outbound communication. It allows responses to return to the private resource while preventing unsolicited inbound connections from the internet.

**Example**

```
Private Compute Instance
       │
       │ Private IP
       ▼
Private Subnet
       │
       │ Route: 0.0.0.0/0
       ▼
NAT Gateway
       │
       ▼
    Internet
```

**Key point:** NAT Gateway is primarily used when a private resource needs outbound internet connectivity while remaining inaccessible directly from the public internet.



## How NAT Gateway works in OCI

There are several components involved:

**Private Subnet → Route Table → NAT Gateway → Internet Gateway → Internet**

The important point is that the private subnet's route table sends internet-bound traffic to the NAT Gateway.

For example, the route table contains:

<img width="741" height="82" alt="image" src="https://github.com/user-attachments/assets/70cc2130-f0e0-4ad5-aef8-a47b7ce4fb0a" />

**0.0.0.0/0** means all IPv4 destinations that aren't matched by a more specific route.


Traffic flow

Suppose your private VM wants to download an update:


```
Private VM
10.0.1.0
    │
    │ Request
    ▼
Private Subnet
    │
    ▼
Route Table
0.0.0.0/0 → NAT Gateway
    │
    ▼
NAT Gateway
    │
    ▼
Internet
```

The NAT Gateway translates the private source address when the traffic goes toward the internet.

The response comes back through the NAT Gateway, which maintains the connection mapping and forwards the response to the original private VM.

## Why do we need NAT Gateway?

A private subnet normally doesn't have a direct route to the internet.

```
Private VM
     │
     │
     ▼
Private Subnet
     │
     X
   Internet
```

If we need that private VM to access the internet, we can use a NAT Gateway.

```
Private VM
     │
     ▼
Private Subnet
     │
     ▼
Route Table
     │
     ▼
NAT Gateway
     │
     ▼
Internet
```

This provides outbound internet connectivity while keeping the VM private.




**Lab Objective**

In this lab, we will configure an OCI NAT Gateway to provide controlled outbound internet connectivity to a private instance without assigning a public IP address to the instance.

The primary objective is to allow a private spoke server to access the internet for legitimate outbound activities such as installing software, downloading security updates, and retrieving required packages, while keeping the instance inaccessible from the public internet.














In this lab we create NAT Gateway and with use of natgateway we will connect our private instance with internet secretly.



We want to install some important software in our pvt spoke server but we can't install it because our intance is private and its has no internet connectivity 

let's try to install telnet software in our asus spoke app server

as we seen that software could't install due to non internet connectivity

<img width="1897" height="49" alt="image" src="https://github.com/user-attachments/assets/2abd769a-e070-492c-abad-188354998c8f" />
  



Steps to Create NAT GAteway 

Navigation Path 
Networking - Virtual cloud Network - asus_VCN - Gateway - NAT Gateways


<img width="1872" height="875" alt="image" src="https://github.com/user-attachments/assets/1f0af226-22a6-4f32-b585-4f1ffa973dcb" />

<img width="1516" height="402" alt="image" src="https://github.com/user-attachments/assets/eae5ed59-85c5-4bac-8054-65d5159ff0ff" />

Note :-  At the time of NAT GATEWAY creation  WE ALWAYS SELECT Ephemeral Public IP Address. Because in this option oracle provide us lifetime bounded public ip address. 




Next Step is creating route rule in private subnet 


<img width="1903" height="883" alt="image" src="https://github.com/user-attachments/assets/dc1be432-de75-42bf-a6f1-b71c3fe31358" />

<img width="1621" height="727" alt="image" src="https://github.com/user-attachments/assets/79044176-1d9a-498c-9c69-b3ac0da7f564" />


as soon as we added this rules in our route rule telnet software installation started automattcaly started 


<img width="1893" height="93" alt="image" src="https://github.com/user-attachments/assets/b21c9d81-82d8-40ff-9be3-46e2b0a86448" />

<img width="1898" height="829" alt="image" src="https://github.com/user-attachments/assets/674548d1-7fb7-4742-a98e-572f4238f342" />




