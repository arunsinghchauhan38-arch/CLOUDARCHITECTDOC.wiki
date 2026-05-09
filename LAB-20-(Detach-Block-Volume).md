# Detach Block Volume

## Step 1 Detach Block Volume 

Befor Detaching the block volume, please use the steps below to confirm the block volume data on the new instance.

1.Add a test file in the mounted folder /u01

2. Display the total size of the current directory in a human- readable format

```
du -sh /u01
```
<img width="395" height="57" alt="image" src="https://github.com/user-attachments/assets/60ebed0f-7086-441f-b599-44272eec4cd3" />

Run below commands before unmounting block volume

```
lsblk
```

```
df -h
```

<img width="467" height="212" alt="image" src="https://github.com/user-attachments/assets/94ca0361-aaac-48a3-8ef8-670526726996" />

<img width="633" height="238" alt="image" src="https://github.com/user-attachments/assets/46abdca1-60c1-4bbf-8789-cf06cac5ef4e" />

Now unmount block volume which is currently mounted at the /u01 directory

```
umount /u01
```
<img width="323" height="36" alt="image" src="https://github.com/user-attachments/assets/ce3d88bb-21d4-4286-80e8-db53bb0ca1af" />

Again run below commands to check volume unmounted or not?

```
lsblk
```

```
df -h
```

<img width="477" height="178" alt="image" src="https://github.com/user-attachments/assets/2aaf7025-8475-4a31-bf92-956dad888133" />

<img width="631" height="214" alt="image" src="https://github.com/user-attachments/assets/9e25cccb-2dab-4b32-b62c-51a2cf1e8071" />

Since the mounted folder is not visible, but the volume is still present, we will execute the iSCSI detach command in PuTTY.

open that particular attached BV in OCI Go to three dots,

select iSCSI commands & information and copy disconnect command.

<img width="1073" height="282" alt="image" src="https://github.com/user-attachments/assets/ff885e96-f47f-49a1-9f17-3a34c43a4dcd" />

<img width="1083" height="548" alt="image" src="https://github.com/user-attachments/assets/7ac0b4de-1a37-420a-a941-7ebd4621bc3f" />


Run the iSCSI detach command in putty

<img width="746" height="147" alt="image" src="https://github.com/user-attachments/assets/96ec92bc-8f2c-4fae-84cd-df0c8a4dabe9" />

and again run lsblk command to check

```
lsblk
```

<img width="569" height="145" alt="image" src="https://github.com/user-attachments/assets/d462e3b2-2f63-4675-863b-f9a0d1105cc1" />

so, now block volume is not showing.

Before detaching the volume in OCI, we'll remove the last line from the fstab file that was added during mounting.

```
vi  /etc/fstab
```

<img width="1344" height="687" alt="image" src="https://github.com/user-attachments/assets/c1ee8cb3-c498-43db-bc5a-73046b0e87dc" />


Save & exit

```
:wq!
```

Finally we will detach block volume in OCI

<img width="1353" height="516" alt="image" src="https://github.com/user-attachments/assets/4bcdfe2e-d887-417d-a0df-df16ac5c2033" />

<img width="610" height="508" alt="image" src="https://github.com/user-attachments/assets/2becfa7c-efb4-48f2-915c-864589fe345a" />

<img width="603" height="230" alt="image" src="https://github.com/user-attachments/assets/3ee99954-5357-4cda-a562-113f45258985" />

<img width="1350" height="531" alt="image" src="https://github.com/user-attachments/assets/feb36ad1-fc2f-4016-9a40-47f001dbceec" />



