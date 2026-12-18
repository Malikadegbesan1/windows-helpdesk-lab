# windows-helpdesk-lab
IT Support Network Troubleshooting Lab (Scenario:

An employee reports that they cannot reach the internet) 
<img width="750" height="392" alt="image" src="https://github.com/user-attachments/assets/8ce4b3d3-625f-4909-bbd9-1a90d71ce653" />

Troubleshooting Steps: 
Step 1: Logged into Users PC
Step 2:  check the laptops current IP address and network settings screenshot below
<img width="1344" height="610" alt="image" src="https://github.com/user-attachments/assets/764ad8f7-3d34-465c-8334-a1557c9669a3" />
Step 3: As we can see in the screenshot, an adress starting with 169.254 means the laptop couldn’t get a DHCP lease.
<img width="1365" height="576" alt="image" src="https://github.com/user-attachments/assets/6df57b02-9e75-4a83-86f9-6a54f25d24bf" />
Step 4: Asked the DHCP server for a new IP address, typed the command, ipconfig /renew and pressed enter 
<img width="1361" height="558" alt="image" src="https://github.com/user-attachments/assets/a12f451b-e34f-4f2e-b1e1-8309f34546fd" />
Step 5:  Checked again for a new IP address, a default gateway and DNS servers, typed the command ipconfig /all and pressed enter
<img width="1365" height="591" alt="image" src="https://github.com/user-attachments/assets/bd22f291-5bc6-4326-a8fd-0f700c5df87e" />
Step 6: Jordans Laptop is back Online 
<img width="1361" height="566" alt="image" src="https://github.com/user-attachments/assets/4bca6977-73e2-41c2-97f1-7c8985b6c8a9" />



