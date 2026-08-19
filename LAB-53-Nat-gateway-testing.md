


In this lab we create NAT Gateway and with use of natgateway we will connect our private instance with internet secretly.



We want to install some important software in our pvt spoke server but we can't install it because our intance is private and its has no internet connectivity 

let's try to install telnet software in our asus spoke app server

as we seen that software could't install due to non internet connectivity

<img width="1897" height="49" alt="image" src="https://github.com/user-attachments/assets/2abd769a-e070-492c-abad-188354998c8f" />
  



Steps to Create NAT GAteway 

Navigation Path 
Networking - Virtual cloud Network - asus_VCN - Gateway - NAT Gateways


<img width="1872" height="875" alt="image" src="https://github.com/user-attachments/assets/1f0af226-22a6-4f32-b585-4f1ffa973dcb" />

<img width="1516" height="402" alt="image" src="https://github.com/user-attachments/assets/eae5ed59-85c5-4bac-8054-65d5159ff0ff" />

Note :-  At the time of NAT GATEWAY creation  WE ALWAYS SELECT Ephemeral Public IP Address. Because in this option oracle provide us lifetime bounded public ip address. 




Next Step is creating route rule in private subnet 


<img width="1903" height="883" alt="image" src="https://github.com/user-attachments/assets/dc1be432-de75-42bf-a6f1-b71c3fe31358" />

<img width="1621" height="727" alt="image" src="https://github.com/user-attachments/assets/79044176-1d9a-498c-9c69-b3ac0da7f564" />


as soon as we added this rules in our route rule telnet software installation started automattcaly started 


<img width="1893" height="93" alt="image" src="https://github.com/user-attachments/assets/b21c9d81-82d8-40ff-9be3-46e2b0a86448" />

<img width="1898" height="829" alt="image" src="https://github.com/user-attachments/assets/674548d1-7fb7-4742-a98e-572f4238f342" />




