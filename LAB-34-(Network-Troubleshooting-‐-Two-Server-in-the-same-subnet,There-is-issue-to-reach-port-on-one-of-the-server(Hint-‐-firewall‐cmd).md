# Network Troubleshooting - Two Server in the same subnet,There is issue to reach port on one of the server(Hint - firewall-cmd)

## Scenario :

* Both Server A and Server B reside in the same subnet.

* Basic network connectivity is confirmed, as ping tests between the servers succeed.

* OCI Security Lists and NSG configurations are already properly set up.

* However, attempts to connect on specific ports (such as 22 for SSH, 80 for HTTP, and 443 for HTTPS) fail.

* The root cause is likely related to the host-level firewall on the target Linux server (e.g., firewalld), which may be blocking access to these ports.

<img width="1612" height="576" alt="image" src="https://github.com/user-attachments/assets/b6a4407c-8643-4352-839a-540df707d1d4" />


## Troubleshooting Steps

### 1. Check IP Connectivity of Server B by ping Command from server A

```
ping <Server-B-IP>
```


```
ping 10.0.0.68
```

Ping working properly, 

<img width="818" height="518" alt="image" src="https://github.com/user-attachments/assets/bac6d515-ca68-46fe-9fea-200387c11700" />


### 2. Check Port Connectivity

Server A 

```
telnet 10.0.0.68 80
```

<img width="802" height="122" alt="image" src="https://github.com/user-attachments/assets/9c2d63c7-6642-40c3-9ee2-199e9b6fcb28" />


### 3. Now we check firewall status

```
systemctl status firewalld
```
As we seen firewall enabled and active 

<img width="826" height="510" alt="image" src="https://github.com/user-attachments/assets/cc77ae8b-a3b1-49ef-af7c-4e57c5cd3855" />

### 4. Now we stop the firewall 

```
systemctl stop firewalld
```
Now firewall showing inactive

<img width="930" height="331" alt="image" src="https://github.com/user-attachments/assets/f13e9ac6-1c0e-4593-a689-328badc37f7f" />

Note :-  when we stop the server level firewall that time its inactive till the next reboot. if we reboot it so firewall again go into active mode by default. too fix it we disable the firewall so if reboot it and that time its not active again.

### 5.  Now we Disable the Server Firewall

 ```
systemctl disable firewalld
```
Now server firewall disabled. if we reboot the server and open the server so firewall not active or enable it self. 

<img width="752" height="190" alt="image" src="https://github.com/user-attachments/assets/358b0f0e-0986-4236-b7fd-417903a01c37" />

###  Now we enable the Server Firewall and start the firewall.

```
systemctl enable firewalld
```
```
systemctl start firewalld
```
here we see that server firewall now start active or enabled and working properly.

<img width="824" height="239" alt="image" src="https://github.com/user-attachments/assets/aa8574da-0321-4e55-92e8-55db9cf8528c" />

### 6. Now we check allow port list in firewall 

```
firewall-cmd --list-ports
```
We see here no ports showing in list becuase firewall not allow any port here. so now we add new port into the firewall

<img width="473" height="86" alt="image" src="https://github.com/user-attachments/assets/41c32686-f8c9-459e-8e79-a8d6d84e6819" />


### 7. Add Port into the firewall 

```
firewall-cmd --permanent --zone=public --add-port=80/tcp
```
<img width="688" height="39" alt="image" src="https://github.com/user-attachments/assets/de88ffa6-282f-49fb-8136-ffddebfd90a4" />

Now we again check the port list 

```
firewall-cmd --list-ports
```
but still here no list showing. so we restart the firewall and check.

<img width="426" height="31" alt="image" src="https://github.com/user-attachments/assets/958038b4-d6a4-4c0e-8284-28a046104477" />

### Restart the firewall and check the firewall port list

```
firewall-cmd --list-ports
```
```
firewall-cmd --list-ports
```

Now see finaly our port added into firewall port list and showing. 

<img width="465" height="104" alt="image" src="https://github.com/user-attachments/assets/d40f8942-0c0e-4195-9ff6-82713f4d1583" />



 


