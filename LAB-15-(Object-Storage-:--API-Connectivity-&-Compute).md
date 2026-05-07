# LAB 15 (Object Storage :  API Connectivity & Compute)



## Steps to connect Object storage with compute


<img width="831" height="522" alt="image" src="https://github.com/user-attachments/assets/827951ff-a593-43b6-846f-8ae878c97942" />


```
tar -cvf scripts05052026.tar scripts
```

<img width="1914" height="967" alt="image" src="https://github.com/user-attachments/assets/d8f0756a-a7f5-49e1-90e9-82631c5b7342" />


```
oci os object put -bn Test-bucket --file scripts05052026.tar
```

<img width="818" height="62" alt="image" src="https://github.com/user-attachments/assets/33e691da-5989-4bfa-aea1-2b694a2979ae" />

## Step 2 Install Paythan 3 application 

```
sudo dnf install python3
```

<img width="1892" height="986" alt="image" src="https://github.com/user-attachments/assets/e7a8917b-737b-4160-997d-ce5784f5b3e8" />


```
sudo dnf install python3-pip
```


<img width="1895" height="712" alt="image" src="https://github.com/user-attachments/assets/d5d881f2-ebe4-4e29-a097-fbd1161d5c5d" />


```
python3 -m pip install oci-cli --upgrade
```

<img width="1911" height="1112" alt="image" src="https://github.com/user-attachments/assets/ee2d4109-d463-4937-8dd9-f7ad68c2a6b9" />


```
oci --version
```

<img width="817" height="70" alt="image" src="https://github.com/user-attachments/assets/94715ab0-4942-4b41-9c2f-207754993369" />



```
oci os object put -bn Test-bucket --file scripts05052026.tar
```
<img width="957" height="52" alt="image" src="https://github.com/user-attachments/assets/275faeab-b3e8-439e-b881-d07bc300b62d" />



<img width="1887" height="525" alt="image" src="https://github.com/user-attachments/assets/7dde1f09-d437-4d00-b962-5e54c8047c48" />


<img width="1911" height="1014" alt="image" src="https://github.com/user-attachments/assets/3812661c-3a6c-4626-9a33-6057c2309530" />

<img width="1917" height="402" alt="image" src="https://github.com/user-attachments/assets/b5cff25f-7afc-4e46-85ae-86f2d134541a" />

<img width="1914" height="450" alt="image" src="https://github.com/user-attachments/assets/e4b2010c-d466-4b8d-9e1d-71e31e55e828" />


<img width="1900" height="426" alt="image" src="https://github.com/user-attachments/assets/0d499a64-860d-4827-8397-c0fae583d20c" />


<img width="1070" height="144" alt="image" src="https://github.com/user-attachments/assets/d6e19afd-e1fe-4fae-b60a-49a8073732ef" />



<img width="1895" height="912" alt="image" src="https://github.com/user-attachments/assets/aeb08025-a0c8-4823-ac71-c4bd37967b69" />







