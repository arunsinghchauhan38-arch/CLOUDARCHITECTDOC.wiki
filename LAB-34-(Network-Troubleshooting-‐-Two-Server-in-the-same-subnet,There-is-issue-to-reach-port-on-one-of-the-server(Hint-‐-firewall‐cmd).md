# Network Troubleshooting - Two Server in the same subnet,There is issue to reach port on one of the server(Hint - firewall-cmd)

## Scenario :

* Both Server A and Server B reside in the same subnet.

* Basic network connectivity is confirmed, as ping tests between the servers succeed.

* OCI Security Lists and NSG configurations are already properly set up.

* However, attempts to connect on specific ports (such as 22 for SSH, 80 for HTTP, and 443 for HTTPS) fail.

* The root cause is likely related to the host-level firewall on the target Linux server (e.g., firewalld), which may be blocking access to these ports.

## Troubleshooting Steps

### 1. Check IP Connectivity of Server B by ping Command

```
ping 10.0.0.81
```

Ping working properly, 

<img width="580" height="313" alt="image" src="https://github.com/user-attachments/assets/9c33a5dc-f9aa-4335-bcd5-36fa614f1623" />

### 2. Check Port Connectivity

Server A 

```
telnet 10.0.0.110 22
```

<img width="491" height="98" alt="image" src="https://github.com/user-attachments/assets/bbf9e11e-ce6f-4116-8ca8-97923e1f630e" />

### 3. Now we check firewall status

```
systemctl status firewalld
```
As we seen firewall enabled and active 

<img width="782" height="318" alt="image" src="https://github.com/user-attachments/assets/b159da58-a25c-4e1c-9c37-23e71f4e82d2" />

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



 


