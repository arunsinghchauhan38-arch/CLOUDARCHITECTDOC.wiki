# OCI Cloud Shell

OCI Cloud Shell is a free, browser-based Linux terminal built directly into the Oracle Cloud Console. It comes preloaded with the OCI CLI, Ansible, Terraform, Git, Python, and other tools, plus 5GB of persistent encrypted storage—making it ideal for quick administration, automation, and labs without needing local setup.

🔑 Key Features of OCI Cloud Shell

* **Access Method:** Available directly in the Oracle Cloud Console as a persistent frame.

**Pre-authenticated Tools:**

* OCI CLI (already configured for your tenancy and region).

* Ansible for automation.

* Terraform for infrastructure as code.

* Git, Java, Python (multiple versions switchable via csruntimectl).

* Storage: 5GB encrypted persistent home directory.

* OS: Runs on Oracle Linux 8.

* Networking: Public internet access only if tenancy security policies allow.

* Cost: Free within tenancy limits; does not consume your tenancy’s compute resources.


steps to access the power shell

### Step 1. Go to Navigate to Developer tools icon and click on it. after click on cloud shell option.

<img width="1915" height="277" alt="image" src="https://github.com/user-attachments/assets/33585bb5-9cb7-48da-a5ee-281b2f0343b1" />
 
<img width="1917" height="187" alt="image" src="https://github.com/user-attachments/assets/435c7a6d-72bb-4e00-914d-67631b1034cf" />

<img width="1917" height="382" alt="image" src="https://github.com/user-attachments/assets/0ecb0c8c-65ef-4619-a794-1f8861a7ca21" />

Now its open successfully

<img width="1918" height="565" alt="image" src="https://github.com/user-attachments/assets/46cb9c94-886d-4746-bd20-04d342bceb22" />

Its like a putty application we are able to do all commands here and here  we connect by default with the public network.

<img width="1912" height="497" alt="image" src="https://github.com/user-attachments/assets/b360852e-05e0-4e29-b5c3-5c7602630f4f" />

## Step 2. Now we change Network public to Private Network Defination List

<img width="1370" height="550" alt="image" src="https://github.com/user-attachments/assets/12a10673-39b5-4ddd-902e-f0c5fd69f8f3" />

Now Click on **Create private network defination**

<img width="903" height="555" alt="image" src="https://github.com/user-attachments/assets/8dd84506-5c44-4f16-9d65-55d34b354440" />

## Step 3. We fill name name and select vcn hub_network and in subnet select Hub_Network_Compartment -public subnet hub network

<img width="443" height="548" alt="image" src="https://github.com/user-attachments/assets/54aa77e2-d979-4e89-addf-d07a12824cb7" />

<img width="1251" height="592" alt="image" src="https://github.com/user-attachments/assets/a3438c73-5b93-40f1-b9be-4a4083a35930" />

###  Step 4. After creating if we want to use this private network we need to click on Use as Active Network

<img width="1241" height="617" alt="image" src="https://github.com/user-attachments/assets/111888cc-8eb0-4e3f-bf50-16d60d25bda3" />

<img width="1863" height="407" alt="image" src="https://github.com/user-attachments/assets/57bd176b-89d2-427f-b9ab-01b4319405c5" />

## Download files from Cloud Shell

### Step 1 First we create Directory **Amazon** and go to **Amazon directory** and create file **abc.txt** after this create added text into the text file with help of vi editor.
 
<img width="1918" height="256" alt="image" src="https://github.com/user-attachments/assets/be2995e3-d417-41cc-b129-04370710ff77" />

### Step 2. Now we Download the file into our laptop or computer

<img width="1907" height="527" alt="image" src="https://github.com/user-attachments/assets/b8b11da7-ae55-4c1b-a6b6-fb39c80d813b" />

<img width="692" height="282" alt="image" src="https://github.com/user-attachments/assets/7c1ab163-94e5-425b-b5df-945a25925ffb" />
 
<img width="1917" height="500" alt="image" src="https://github.com/user-attachments/assets/7bdf53c4-7a1f-43af-b79f-0fa38fd9e11f" />

when download complete we can open the downloaded file and see the data inside the file 

<img width="1411" height="212" alt="image" src="https://github.com/user-attachments/assets/2d61f35a-dd39-436d-8db7-a73332f33f88" />

