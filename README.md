<p align="center">
<img src="https://i.imgur.com/Ua7udoS.png" alt="Traffic Examination"/>
</p>

<h1>Network Share Files Between Azure Virtual Machines</h1>
This tutorial will go over network file shares and permissions. We will be sharing resources over a network, allowing us to create file shares with read, write, or deny access for individual users or groups. It will use the Active Directory we made in the previous labs. There are many permissions in modern networking. This will be a simple overview of network file shares and permissions. <br />

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop

<h2>Operating Systems Used </h2>

- Windows 10 (21H2)
- Ubuntu Server 20.04

<h2>Actions and Observations</h2>

<p>
<img width="1913" height="1077" alt="1" src="https://github.com/user-attachments/assets/c3298172-a0b9-478f-9af6-474ad69d00d6" />
</p>
<p>
Start by turning on both virtual machines. Log in to the DNS Server DC-1 as Admin. Log in to the Client-1 computer as a random user that was created under the Active Directory Users and Computers _EMPLOYEES folder on DC-1. Next, create four folders on DC-1, on the C:\ drive: “read-access”, “write-access”, “no-access”, and “accounting”.
</p>
<br />

<p>
<img width="1915" height="1079" alt="2" src="https://github.com/user-attachments/assets/dec8ee67-29af-41de-b2bf-252c97efd456" />
</p>
<p>
Permissions must be set for the newly created folders. Right-click each folder, then go to Properties> Sharing> Share. Then add Domain users and set the permissions.
Folder: “read-access”, Group: “Domain Users”, Permission: “Read”
Folder: “write-access”,  Group: “Domain Users”, Permissions: “Read/Write”
Folder: “no-access”, Group: “Domain Admins”, “Permissions: “Read/Write”
</p>
<br />

<p>
<img width="1919" height="1079" alt="3" src="https://github.com/user-attachments/assets/990c246f-0953-45a5-9cac-d438a5e3e8b8" />
</p>
<p>
On Client-1, open the file folder and search “\\dc-1”. It will show the folders that were previously created. Being logged in as a random user, you will have permissions to read, write, and or access specific files.
</p>
<br />

<p>
<img width="1910" height="1079" alt="4" src="https://github.com/user-attachments/assets/bb981ec2-cae0-437a-9005-45c44c538e0a" />
</p>
<p>
Back on the Domain Controller, DC-1,  open Active Directory Users and Computers. Right-Click MyDomain→New→Organizational Unit. Name it  “_GROUPS”.
</p>
<br />

<p>
<img width="1910" height="1077" alt="5" src="https://github.com/user-attachments/assets/36a2854e-1c0b-4644-b214-cbb6bdda56ac" />
</p>
<p>
Open the _GROUPS folder, right-click, and add a new group. Name it “ACCOUNTANTS”.
</p>
<br />

<p>
<img width="1911" height="1071" alt="6" src="https://github.com/user-attachments/assets/81f1f992-a32c-4c9a-9d6b-a687190634a1" />
</p>
<p>
On the “accounting” folder you created earlier, set the following permissions: Accountants Read/write.
</p>
<br />

<p>
<img width="1919" height="1079" alt="7" src="https://github.com/user-attachments/assets/4118ebd8-a9bf-433a-bad3-937cce1c8a7f" />
</p>
<p>
On Client-1, as a random user, try to access the accountants’ folder. It should fail because the random user isn’t part of the accountants' groups.Log out of the Client-1 PC.
</p>
<br />

<p>
<img width="1911" height="1076" alt="8" src="https://github.com/user-attachments/assets/803195e5-30a4-4e1f-950b-7fe402ad407b" />
</p>
<p>
On the Domain Controller DC-1 in Active Directory Users and Computers, open the _GROUPS file and double-click ACCOUNTANTS. Select Members and ADD the random user from Client-1.
</p>
<br />

<p>
<img width="1919" height="1079" alt="9" src="https://github.com/user-attachments/assets/8b2bd00d-0b55-4d9b-ada9-c382704eb7e9" />
</p>
<p>
Random user on client-1 now has access to the ACCOUNTANTS file.
</p>
<br />
