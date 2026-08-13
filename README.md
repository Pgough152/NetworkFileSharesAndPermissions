# NetworkFileSharesAndPermissions

<h1>Network File Shares and Permissions</h1>


<h2>Description</h2>
In this project I will be practicing the different actions that can be done involving file sharing and permissions within a network.
<br />


<h2>Utilities Used</h2>

- <b>Microsoft Azure</b> 
- <b>Remote Desktop Connection</b>
- <b>Active Directory</b>
- <b>Windows File Explorer</b>

<h2>Lab walk-through:</h2>

<p align="center">
I started the lab by remoting into my DC1 VM as jane.admin and my Client VM as a normal user. I chose bal.guv from AD.<br/><BR>
<img width="456" height="155" alt="image" src="https://github.com/user-attachments/assets/e362175d-cb6f-4f50-98bd-2f37c447990e" /><BR><BR>
In DC1, I created 4 Folders on the C: Drive. They will be named “read-access”, “write-access”, “no-access”, “accounting”<BR><BR>
<img width="502" height="158" alt="image" src="https://github.com/user-attachments/assets/3289198c-9814-4277-ac9c-3b63b552c0f4" /><BR><BR>
Next I set permissions for the folders. For read-access I set Domain Users permission to Read.<BR><BR>
<img width="657" height="146" alt="image" src="https://github.com/user-attachments/assets/26058576-2848-4064-ba23-2e2fb8c602ca" /><BR><BR>

For write-access, I set the permission for domain users to Read/Write<BR><BR>
<img width="654" height="137" alt="image" src="https://github.com/user-attachments/assets/4a683eb6-7aa2-4300-8bbe-c064a04c6f99" /><BR><BR>

For no-access, I set permissions for domain admins to Read/Write<BR><BR>
<img width="639" height="131" alt="image" src="https://github.com/user-attachments/assets/9c8c7cae-11fb-408a-885c-ee15e2f54fb7" /><BR><BR>

From Client1 I attempt to access the folders as a normal user. When I opened file explorer, I noticed the DC1 drive did not appear. I would have to go to start > Run >and type \\DC1 to access the drive.
<img width="816" height="524" alt="image" src="https://github.com/user-attachments/assets/e97c9986-a8b4-4e5f-8ab9-38b5e010e271" /><BR>
<img width="1037" height="341" alt="image" src="https://github.com/user-attachments/assets/a9b7a972-e9b3-4bd6-a372-50e02d11e6e6" /><BR><BR>

I can access read-access but cannot create a file within the folder.<BR><BR>
<img width="557" height="315" alt="image" src="https://github.com/user-attachments/assets/9347f227-ca9c-42d6-8848-3d3e25aa6b29" /><BR><BR>
I can access write-access and I am able to create files within the folder.<BR><BR>
<img width="481" height="200" alt="image" src="https://github.com/user-attachments/assets/73a45de5-8008-444b-aa58-9dd2ea34f494" /><BR><BR>
I cannot access the no-access folder.<BR><BR>
<img width="650" height="321" alt="image" src="https://github.com/user-attachments/assets/c9d42789-b576-4ed8-a3ca-5ab7310a0b21" /><BR><BR>
Now I'm going to creat a new security group in AD called ACCOUNTANTS.<BR><BR>
<img width="647" height="215" alt="image" src="https://github.com/user-attachments/assets/61a8b643-fba0-4cbf-b393-9a67daa3c876" /><BR><BR>
<img width="520" height="421" alt="image" src="https://github.com/user-attachments/assets/7fff7d9c-7e0e-47e9-818f-cd5dc6ee9b1f" /><BR><BR>
Then I go to the accounting folder that I created earlier and give ACCOUNTANTS group read/write permission.<BR><BR>
<img width="712" height="92" alt="image" src="https://github.com/user-attachments/assets/bc267d06-b848-41b2-bebb-c8320d05df42" /><BR><BR>
Now from the Client1 VM I will try to access to accounting folder.<BR><BR>
<img width="775" height="360" alt="image" src="https://github.com/user-attachments/assets/9d5bf508-e642-469e-a24b-3267aeb10c70" /><BR><BR>
In DC1 I add bal.guv1(the user I have logged into Client 1) to the ACCOUNTANTS security group. I restarted Client1 and logged into it with bal.guv and attempted to access the accounting shared file.<BR><BR>
<img width="563" height="423" alt="image" src="https://github.com/user-attachments/assets/fca82a26-e41d-4ab4-a500-cbd33a1c575a" /><BR><BR>
<img width="492" height="205" alt="image" src="https://github.com/user-attachments/assets/5618a517-b512-4dbf-bf6b-7043e9966e00" /><BR><BR>





