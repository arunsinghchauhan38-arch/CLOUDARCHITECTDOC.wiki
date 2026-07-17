# Connect to github Repo

## Steps to connect oci local folder with github repo.

### Step 1. Create New Repository oci-terraform.


<img width="975" height="1003" alt="image" src="https://github.com/user-attachments/assets/b5eb9781-3388-4701-97fd-a1aed3948b7e" />

<img width="1539" height="689" alt="image" src="https://github.com/user-attachments/assets/0575a2cf-93e8-4bcd-81ee-0c7ab4451fae" />


### Step 2. Initiate git init code editor 

```
git init
``` 

<img width="1014" height="276" alt="image" src="https://github.com/user-attachments/assets/1d0118e9-716f-4951-b926-a838aa24e840" />

### Step 3. Clone the git 

```
git clone  https://github.com/arunsinghchauhan38-arch/oci-terraform.git
```

here we clone our remote repo into the local folder 

<img width="1117" height="145" alt="image" src="https://github.com/user-attachments/assets/2798302e-6832-48c8-9e59-4925b427005e" />

### Step 4. Add remote origin

```
git remote add origin  https://github.com/arunsinghchauhan38-arch/oci-terraform.git
```

### Step 5. Stage the git 

```
git add .
```

### Step 6. Status check

```
git status
```

<img width="1317" height="657" alt="image" src="https://github.com/user-attachments/assets/d80da036-fc6b-41db-bbbf-020b936f14d1" />
 

### Step 7. Commit 

```
git commit -m "initial commit"
```

<img width="911" height="295" alt="image" src="https://github.com/user-attachments/assets/2c5270ff-be83-4c10-b873-249f2d13bf4c" />

When we run this command a error will come "Author identity unknown" to resolve this issue we will provide the user email id and user name details 


```
git config --global user.email "arunsinghchauhan38@gmail.com"
git config --global user.name "Arun"
```
<img width="1047" height="35" alt="image" src="https://github.com/user-attachments/assets/df4e831c-c452-4aed-adf1-ec4f55ffa520" />


again run command 

```
git commit -m "initial commit"
```
 
<img width="1350" height="619" alt="image" src="https://github.com/user-attachments/assets/64825cd8-f388-46e6-be6e-6d8306fc5b36" />

### Step 8. Push

```
git push -u origin master
```
after run command asking for the username. so for username we will provide our github account username. 
after giving username its asking for the password of our github account. so we will provide the our github account password. 

<img width="662" height="63" alt="image" src="https://github.com/user-attachments/assets/1ccf6744-7f88-4e63-a6b8-40208f45360a" />

<img width="1127" height="308" alt="image" src="https://github.com/user-attachments/assets/b3dbd73d-2fb1-45db-af08-c156df65b43c" />

### Step 9. Go to Github window 

In github window we see master and main branches. 

master represent our local folder root branch
main represent our git repo root branch 

<img width="1147" height="612" alt="image" src="https://github.com/user-attachments/assets/5e25d84f-d4eb-41c0-87dd-77660d137c74" />



<img width="1146" height="713" alt="image" src="https://github.com/user-attachments/assets/42655b00-24d5-406a-bcf8-f353102264c2" />



<img width="1147" height="612" alt="image" src="https://github.com/user-attachments/assets/025dd5d9-55f4-4e96-b937-27e2294c729f" />

