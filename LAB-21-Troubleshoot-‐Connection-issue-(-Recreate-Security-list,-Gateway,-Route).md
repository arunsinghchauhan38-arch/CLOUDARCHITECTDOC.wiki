# Troubleshoot -Connection issue ( Recreate Security list, Gateway, Route)

## Recreate Security list


First we login into putty with the available credentials 

<img width="651" height="416" alt="image" src="https://github.com/user-attachments/assets/1829251e-5a1b-4635-a73b-92984d0f3ff3" />
 
We login into the server successfully. 

Now we distroy and Recreate Security List step by step.

First we Distroy the security list

* 1. Goto Networking - Virtual cloud networks - 

<img width="1354" height="589" alt="image" src="https://github.com/user-attachments/assets/8c968f9e-619e-4324-a397-66265592780f" />

* Now Select Hub_Network_Compartment becuase our Virtual Network we create in Network compartment. 

<img width="1365" height="462" alt="image" src="https://github.com/user-attachments/assets/ad16ca85-72e9-4b9a-b9f6-af52fb012088" />

* Now Click on Subnets after this click on Public subnet-HUB_NETWORK becuase our instance connected with the public network.

<img width="1351" height="521" alt="image" src="https://github.com/user-attachments/assets/890f4caa-d5ec-4a50-85e8-e535cd445c8c" />


<img width="1300" height="510" alt="image" src="https://github.com/user-attachments/assets/7c4fdf04-6a14-4d62-a849-24b7a5d127c6" />

<img width="1350" height="487" alt="image" src="https://github.com/user-attachments/assets/4f20669c-b8a5-479b-9a22-9031ec7a8c1e" />

Click on Default Security List for HUB_NETWORK and after this click on security rules

<img width="1347" height="536" alt="image" src="https://github.com/user-attachments/assets/e9fa0b63-52fc-48dd-aa07-d70f67dd6868" />

Inside the Default Security List for HUB_NETWORK we found 2 importent rules for instance connectivity
