# Resizing Block Volumes

## Increase Block Volume size in OCI console

### 1. Go to the Block Volumes, click on the 3 dots and select the edit option.

<img width="2111" height="784" alt="image" src="https://github.com/user-attachments/assets/95928869-036a-44ca-a104-cb953caf9cad" />

<img width="2135" height="878" alt="image" src="https://github.com/user-attachments/assets/95ebd6f6-3d19-4bee-86d1-022929591f83" />

<img width="2111" height="916" alt="image" src="https://github.com/user-attachments/assets/9be87424-4a70-4f17-a3d7-992ba4fca436" />

### 2. Update the Size as 60 GB and then click on Update.
 
<img width="1686" height="457" alt="image" src="https://github.com/user-attachments/assets/522655ff-52c7-421d-aa97-eddb45534f96" />

<img width="1694" height="861" alt="image" src="https://github.com/user-attachments/assets/9edab0e7-1f88-4aa3-bc95-dc0c17f3b8fc" />


### 3. After Click on update copy the given command. 

```
sudo dd iflag=direct if=/dev/oracleoci/oraclevd<paste device suffix here> of=/dev/null count=1
```

```
echo "1" | sudo tee /sys/class/block/`readlink /dev/oracleoci/oraclevd<paste device suffix here> | cut -d'/' -f 2`/device/rescan
```
<img width="952" height="586" alt="image" src="https://github.com/user-attachments/assets/208f75f9-42c4-45e3-986a-d4587a7e4b86" />

## Increase disk Size Using Putty

Now open the putty application and login into server. After this run command 

Before running the copied command we will check the size of block volume 

```
lsblk
```

we also check the current size of the specific disk we want to increase

```
lsblk -ap /dev/sdb | head -2
```

<img width="1005" height="392" alt="image" src="https://github.com/user-attachments/assets/a9bfea39-c753-419f-a788-4db9136697f8" />


Now, we edit copied command as per the current requirement.

```
sudo dd iflag=direct if=/dev/sdb  of=/dev/null count=1
``` 

<img width="1031" height="139" alt="image" src="https://github.com/user-attachments/assets/48a278e7-2cca-45f8-b593-7d13920a9c3b" />


```
echo "1" | sudo tee /sys/class/block/sdb/device/rescan
```

<img width="1463" height="114" alt="image" src="https://github.com/user-attachments/assets/ebc92abf-819a-42d4-8675-aa047d9ace83" />

After this, next we run lsblk command to check disk size has increased or not

<img width="741" height="311" alt="image" src="https://github.com/user-attachments/assets/eb266d99-279f-4c1f-91ca-34b1e3a4a51d" />

Check the disk size by command 

```
lsblk -ap /dev/sdb | head -2
```

<img width="978" height="116" alt="image" src="https://github.com/user-attachments/assets/acda8633-0031-4d3c-ac09-2b559ca8472a" />

## Check the partition exists or not

```
sudo parted /dev/sdb print
```

<img width="969" height="240" alt="image" src="https://github.com/user-attachments/assets/0a189f8b-491f-4332-b4b1-54f707fe56e7" />

## To increase the partition to new size

```
sudo growpart /dev/sdb 1
```

<img width="1292" height="50" alt="image" src="https://github.com/user-attachments/assets/6d8250d6-f4d2-400a-9adc-cf7ffa9d5809" />

Now again run partition command and check the size of part

<img width="920" height="232" alt="image" src="https://github.com/user-attachments/assets/4b9ccccc-34d6-41c8-b4eb-0d58c7621f96" />

Now Size of the partition increased , as we can see, the size has increased by lsblk command

<img width="808" height="283" alt="image" src="https://github.com/user-attachments/assets/7860d5bb-39bd-490b-ac8d-a660a26d5ec0" />

Now run the command to display detailed information about logical volume. 

```
lvdisplay -am /dev/mapper/vg_u01-lv_u01
```

<img width="884" height="589" alt="image" src="https://github.com/user-attachments/assets/ec84a1ee-35bd-4f4c-b22b-e030937a84e9" />

The Logical Volume is still same as before, it has not changed or increased not.

## Next , We resize the physical Volume

```
pvresize /dev/sdb1
```


```
pvdisplay /dev/sdb1
```

<img width="1066" height="397" alt="image" src="https://github.com/user-attachments/assets/7b8b4455-9064-42b7-9b2a-a3e511c8fd4c" />

Now total physicla extent now 15359

## Next,  we check volume Group 


```
vgdisplay vg_u01
```

<img width="867" height="541" alt="image" src="https://github.com/user-attachments/assets/15ba7710-8cff-44a5-9bfa-ff9049543dc5" />


## Now we check logical volume size

```
df -h
```
<img width="970" height="335" alt="image" src="https://github.com/user-attachments/assets/1c482b1f-b56e-421e-a302-28d017f11827" />

but Logical volume showing same old size.

<img width="739" height="272" alt="image" src="https://github.com/user-attachments/assets/6f5f2899-f90c-4cf0-9402-0894d91dbb7c" />

## Now we increase the logical volume size

```
lvextend -l +100%FREE /dev/mapper/vg_u01-lv_u01
```

<img width="1381" height="82" alt="image" src="https://github.com/user-attachments/assets/482dec05-e865-489f-8f8f-1fa52c8b01f2" />

Now we show the our logical volume successfully resized - 15359

<img width="817" height="277" alt="image" src="https://github.com/user-attachments/assets/cdec02c3-3ee3-4c21-9a7a-9583ab5fa8d7" />

```
df -h
```

when we run this command that time we found that our previous size

<img width="983" height="331" alt="image" src="https://github.com/user-attachments/assets/2c3bebb4-33f0-43f4-bfeb-4243d7f7fd26" />


The last Step to resize the file system to extended 10 gb with right file format

```
resize2fs /dev/mapper/vg_u01-lv_u01
```

<img width="1114" height="145" alt="image" src="https://github.com/user-attachments/assets/64164326-08a7-4cac-bb68-659a5efcb31c" />

after run this command its show that our filesystem now updated or changed with 15727616


```
df -h
```

when we run this command we found our filesystem now updated with new volume 

<img width="1027" height="325" alt="image" src="https://github.com/user-attachments/assets/f1fb367f-217b-4c97-9ce5-d0d4be890577" />
