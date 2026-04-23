# Performance Monitoring and Alerting for CPU, Memory of Instance

## Steps to create Alarm at instance level

### 1. Go to Burger Menu click on Compute - instance -  

<img width="1314" height="564" alt="image" src="https://github.com/user-attachments/assets/dcc53e9e-7576-4d33-abc7-a8b69d4fc07f" />

### 2. Click on Running instance

<img width="1354" height="478" alt="image" src="https://github.com/user-attachments/assets/adbf2677-55af-4a6d-9e5e-7760b1d0db24" />

### 3. Now Click on Monitoring 

<img width="1352" height="546" alt="image" src="https://github.com/user-attachments/assets/a11d4219-6a77-4f7f-a4da-7a5cb2caf910" />

### 4.In CPU Utilization we create a Alarm

<img width="1360" height="629" alt="image" src="https://github.com/user-attachments/assets/8645b6f0-76eb-4b00-9445-8224aabf7795" />

### 5. Click on 3 Dots (...) - Click on Create an alarm on this query

<img width="1346" height="535" alt="image" src="https://github.com/user-attachments/assets/33509652-7992-4c75-939c-fc31ac98471d" />

### 6. Now we fill Alarm Name and Fill the alarm summery with details. we fill the reason why we create this alarm and what we do when alarm triggered.

<img width="1335" height="383" alt="image" src="https://github.com/user-attachments/assets/3ad54ae4-a7e5-4e46-be51-910e9dbe55bb" />

In Metric description we select **Hub_Compute_and_storage_compartment** , Metric namespace - **oci_compute** and interval we select **15 minutes** interval time. 

<img width="1333" height="514" alt="image" src="https://github.com/user-attachments/assets/cae1ed37-6583-4464-a6c1-553ec35aa00f" />

In **Trigger rule 1** we set **value 75** and in **Trigger delay minutes** we set **10 minutes** and  in **Alarm severity** we select **Warning**

<img width="1290" height="355" alt="image" src="https://github.com/user-attachments/assets/b78c07d9-232e-49c9-b447-6df3bfda077b" />

**Define alarm notifications**

 **Destination service** - Notification, **Compartment** - Root Compartment, **Topic** - Monitoring-team-notification

<img width="1298" height="385" alt="image" src="https://github.com/user-attachments/assets/446eb6fd-4dd3-4527-ae87-90b775c02054" />

**Massage grouping**  we select **Group Notification across metric streams**

**Massage Formate** we select **Send formatted messages**

Now Click on Save Alarm.

<img width="1352" height="570" alt="image" src="https://github.com/user-attachments/assets/00d388af-5c9d-4a40-948c-fdd65b9c7731" />

After Alarm  create we  can see details as like 

<img width="1344" height="558" alt="image" src="https://github.com/user-attachments/assets/bd14813a-8353-4adb-8f3a-7ad251abfca9" />

<img width="1088" height="509" alt="image" src="https://github.com/user-attachments/assets/b9acd2d0-eb80-484b-aeeb-3fe442a5a509" />

<img width="1345" height="558" alt="image" src="https://github.com/user-attachments/assets/6be43123-130c-407f-8b0b-691c6ac35cc1" />
