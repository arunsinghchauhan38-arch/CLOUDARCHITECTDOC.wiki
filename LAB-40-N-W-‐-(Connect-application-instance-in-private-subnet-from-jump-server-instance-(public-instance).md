# N/W - connect application instance in private subnet from jump server instance(public instance)

## Steps we Follow to connect app instance with jump server 

### 1. Create Application Instance in private Subnet

<img width="1915" height="706" alt="image" src="https://github.com/user-attachments/assets/02b41eba-c9af-47c5-9196-d74283d1a64e" />

Change Image 

<img width="1877" height="552" alt="image" src="https://github.com/user-attachments/assets/6c9bc894-dc38-4acb-8e5f-02d18d93a81e" />

Here we select Custom Hardened image shape for our Application instance 
 
<img width="1493" height="910" alt="image" src="https://github.com/user-attachments/assets/18641b0b-828e-424b-b30d-8ca5478dee09" />

In Networking we select Private subnet 

<img width="1900" height="841" alt="image" src="https://github.com/user-attachments/assets/67bdad79-6a0a-4f10-9ac0-e56593a0f362" />

<img width="1887" height="767" alt="image" src="https://github.com/user-attachments/assets/ea7338cf-d3bc-4a83-b89a-bcb730374d07" />

<img width="1896" height="842" alt="image" src="https://github.com/user-attachments/assets/33ff9a33-7854-4bdc-b953-e170b882a2b6" />

Application instance Created Successfully.
 
<img width="1612" height="492" alt="image" src="https://github.com/user-attachments/assets/4ba6502c-f019-4036-aef4-c42d951b1034" />

### 2. Console Level Setup for Connect

first we check the security list and configure the Public subnet and Pvt Subnet Security Rules for connectivity 

<img width="1912" height="632" alt="image" src="https://github.com/user-attachments/assets/42b9216a-80c6-4aba-8f19-61f8201ec930" />



