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

check in Server A 


```
telnet <target_server_ip> <Port_Number>
```

```
telnet 10.0.0.68 80
```

<img width="802" height="122" alt="image" src="https://github.com/user-attachments/assets/9c2d63c7-6642-40c3-9ee2-199e9b6fcb28" />


### 3. Now we check firewall status

```
systemctl status firewalld
```

As we seen firewall enabled and active 

<img width="820" height="522" alt="image" src="https://github.com/user-attachments/assets/325b6ea4-32e5-47ca-9955-1670179e0c3b" />

### 4. Now we stop the firewall 

```
systemctl stop firewalld
```
Now firewall showing inactive

<img width="817" height="517" alt="image" src="https://github.com/user-attachments/assets/4584087f-e94a-40ee-a036-52f7b8d88873" />

Note :-  when we stop the server level firewall that time its inactive till the next reboot. if we reboot it so firewall again go into active mode by default. too fix it we disable the firewall so if reboot it and that time its not active again.

### 5.  Now we Disable the Server Firewall

 ```
systemctl disable firewalld
```
Now server firewall disabled. if we reboot the server and open the server so firewall not active or enable it self. 

<img width="817" height="518" alt="image" src="https://github.com/user-attachments/assets/531bcffb-7a9c-48a3-8cd4-f372afc1dbfd" />

###  Now we enable the Server Firewall and start the firewall.

```
systemctl enable firewalld
```
```
systemctl start firewalld
```
here we see that server firewall now start active or enabled and working properly.

<img width="837" height="328" alt="image" src="https://github.com/user-attachments/assets/ff6eedfe-3a33-49bd-b44f-8edfcaa07172" />

<img width="995" height="533" alt="image" src="https://github.com/user-attachments/assets/10b2dab4-b9ae-4862-af1e-278b5cef2433" />


### 6. Now we check allow port list in firewall 

```
firewall-cmd --list-ports
```
We see here no ports showing in list becuase firewall not allow any port here. so now we add new port into the firewall

<img width="715" height="83" alt="image" src="https://github.com/user-attachments/assets/f6a4f04c-01fa-4d59-810c-65adda04c1a4" />

### 7. Add Port into the firewall 

```
firewall-cmd --permanent --zone=public --add-port=80/tcp
```
<img width="1033" height="57" alt="image" src="https://github.com/user-attachments/assets/ae3c2992-0888-460b-a534-e01bd39b4bc6" />

Now we again check the port list 

```
firewall-cmd --list-ports
```
but still here no list showing. so we restart the firewall and check.

<img width="704" height="76" alt="image" src="https://github.com/user-attachments/assets/23bdacbe-c80b-4387-b652-5e34c6f7b42f" />

### Restart the firewall and check the firewall port list

```
systemctl restart firewalld
```
```
firewall-cmd --list-ports
```

Now see finally our port added into firewall port list and showing. 

<img width="815" height="92" alt="image" src="https://github.com/user-attachments/assets/c892c09b-23c1-4a2f-b2dc-f59f689ccb2e" />


 


