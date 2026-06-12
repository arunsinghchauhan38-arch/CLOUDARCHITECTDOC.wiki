# create an application instance in Public network from custom image

## Custom Image

In Oracle Cloud Infrastructure (OCI), a custom image is a reusable template of a compute instance that includes your operating system, configurations, patches, and installed software. Its importance lies in ensuring consistency, security, and efficiency when deploying multiple servers across your cloud environment.

### 🖥️ What is a Custom Image in OCI?

* A custom image is a snapshot of a compute instance that you create in OCI.

* It captures:

> Operating system state (Linux, Windows, etc.)

> Installed applications and patches

> Configuration settings (network, security, packages)

* Once created, you can use this image to launch new instances that are identical to the original.

## 🔑 Importance of Custom Images in OCI

### 1. Consistency Across Deployments

* Every new instance launched from the custom image has the same OS, software, and security settings.

* Eliminates manual configuration errors and ensures uniformity across environments (dev, test, prod).

### 2. Security & Compliance

* Hardened images can be created with security patches and compliance settings already applied.

* Ensures all future servers meet organizational or regulatory standards (e.g., PCI-DSS, HIPAA).

### 3. Efficiency & Speed

* Saves time by avoiding repetitive installation and configuration steps.

* Ideal for scaling applications quickly in OCI regions.

### 4. Disaster Recovery & Backup

* Custom images act as a backup of a known-good state.

* In case of failure, you can redeploy servers from the image without rebuilding from scratch.

### 5. Portability

* Custom images can be exported and imported across regions or even tenants in OCI.

* Useful for global deployments where identical environments are needed in multiple locations.

# 🛠️ Steps to Create a Custom Image  

## 1. Prepare the Instance

first we login into our existing instance via putty application 

<img width="663" height="418" alt="image" src="https://github.com/user-attachments/assets/6710ebcc-917f-4127-8310-9febeea66dab" />

## Now we install all required security application/software in to our server 

### 1. Install Telnet

```
yum install telnet
```
<img width="644" height="95" alt="image" src="https://github.com/user-attachments/assets/76019aea-8fcc-4ed9-b313-831813508f92" />

### 2. Intall httpd

```
sudo dnf install httpd -y
```
<img width="640" height="98" alt="image" src="https://github.com/user-attachments/assets/75b41a3d-42df-4967-a474-eb162fcd328d" />


### 3. Install Unzip

```
yum install unzip
```

<img width="642" height="114" alt="image" src="https://github.com/user-attachments/assets/3a4969cc-50cd-430b-be77-387bd82109ff" />


### 4. Install Curl

```
yum install curl
```
<img width="643" height="113" alt="image" src="https://github.com/user-attachments/assets/8184c76b-2a55-477b-9115-d3a66b18f568" />


### 5. Check Status of firwalld

```
systemctl status firewalld
```

<img width="641" height="234" alt="image" src="https://github.com/user-attachments/assets/aa119af5-3591-4b91-b10a-79f6e40de291" />


Before Start Create Custom image we will check the installed application/software list 

```
yum list installed
```


by use this command we will get all installed software/application list running in our server. 

<img width="812" height="612" alt="image" src="https://github.com/user-attachments/assets/af1d0cd6-a38c-4404-8bae-cc59e085501c" />

<img width="1339" height="726" alt="image" src="https://github.com/user-attachments/assets/bb868245-d942-4d1f-a349-bb7b76d11ae4" />

if we want to check specific software/application so we will use its unic name in command and get the result. 


```
yum list installed curl telnet httpd unzip firewalld
```

<img width="1347" height="144" alt="image" src="https://github.com/user-attachments/assets/efcaf862-0b5c-47b5-aedb-03896eb51c2e" />

Ones we confirm all the required software/application installed in our server so we will process for the next step. 


## 2.Create Custom Image in oci Consol 

















