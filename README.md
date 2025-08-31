# Azure-Active-Directory-Lab
Azure Active Directory Lab

Today I will be using Azure to setup an Active Directory Home Lab within the Azure Cloud Service and walking you through how to do so. In later labs I will show you how to use certain tasks, commands via Active Directory.

1. Create Resource Group
   
  1. You want to navigate to (https://azure.microsoft.com/) and login.

  2. In the search bar search 'Resource Groups'

<img width="628" height="313" alt="image" src="https://github.com/user-attachments/assets/db80120c-47e5-42bd-b6b3-8e02451e2308" />

  3. Select Resource Group > Create A Resrouce > Name Resource Group 'ADLAB'

  4. Then refresh the Resource Group page and you should see your new group.

2. Virtual Network

  1. Return to the Azure home portal, then search 'Virtual Network'

<img width="553" height="269" alt="image" src="https://github.com/user-attachments/assets/1cde0d3f-6591-4bef-9fb4-4e2a45e292e4" />

  2. Click the 'Virtual Network' service.

  3. Under Basics Tab, Name the Virtual Network 'OnSite'.

  4. Under the Security tab ensure that all tabs are unselected.

  5. Under the IP addresses tab change the subnet range to '10.0.1.0/24'. Then review and create the Virtual Network.

<img width="360" height="162" alt="image" src="https://github.com/user-attachments/assets/0a2bf2c8-93ef-47f1-9b21-c5225a68c646" />

3. Create First Domain Controller VM

  1. Redirect to the home paortal for Microsoft Azure. Under 'Azure services' select 'Virtual Machines' then select 'Create'

  2. Add to Resource Group 'ADLAB'. Name the virtual machine 'DC1'.

  3. Change Availability option to Availability set and Create an availability set named 'ADLAB'

  4. Use a Windows Server 2019 Database server image (2vCPUs, 8GB memory)

<img width="864" height="545" alt="image" src="https://github.com/user-attachments/assets/143c2448-dfcf-4e40-b4a4-d281443c1bd0" />

  5. Create a username and password.

  6. Under Disks Tab, Change OS Disk type to Standard HDD. Create and attach a 10GB disk for Active Directory installation.

<img width="802" height="757" alt="image" src="https://github.com/user-attachments/assets/af04d22c-94c5-419e-9de8-f0a3b6529178" />

  7. Under the Networking Tab, Ensure the virtual network is 'OnSite' and RDP 3389 is open. Under the Management tab, Disable boot diagnostics. Review & Create.

4. Configuring Virtual Machine 1

  1. Connect to 'DC1' using RDP.
  
  2. Within Server Manager, add Active Directory Domain Services via 'Manage > Add Roles and Features'.
  
<img width="967" height="673" alt="image" src="https://github.com/user-attachments/assets/e71755e9-b5f6-4b75-b6cb-b957bb2c0688" />

  3. After installing the Active Directory Domain Services, in the top right corner you should see a flag with an alert

<img width="510" height="414" alt="image" src="https://github.com/user-attachments/assets/c3630b03-f7d8-4a20-b063-6ada3ceec82c" />
   
  4. Promote the server to a domain controller and add a new forest named 'myazurelab.com'.

  5. The VM should restart after installation.

5. Create Second Domain Controller VM

   1. Similar to Step 3, create a second VM named 'DC2' in the same Resource Group and Availability Set.
  
   2. Attach a 10GB disk for Active Directory. Ensure the network settings are identical to 'DC1'.
  
   3. Deploy the VM and configure it to join the domain 'myazurelab.com' by following the same steps listed under 'Configuring Virtual Machine 1'.

6. Configuring DNS on DC1 & 2

   1. Navigate to 'DC1' and copy the IP address listed under the 'Overview' Tab
  
   2. Redirect to 'Onsite' Virtual Network > Settings > DNS > Custom > then paste the IP address in the tab and save.
  
   3. You will repeat these same steps for DC2.
  
7. Configuring Subnets in Active Directory

   1. Navigate to Virtual Networks > Settings > Subnets > Copy the IPv4
  
   2. Within DC1, Use 'Active Directory Sites and Services' to add the subnets and assign them to the 'Onsite' site.

<img width="920" height="830" alt="image" src="https://github.com/user-attachments/assets/2603af77-76b2-41d9-8739-af66e33e7521" />

8. Confirming Dual Domain Controllers
  
   1.  On DC1, create a test user in Server Manager > Tools > Active Directory Users and Computers > Right Click > New > User

<img width="902" height="672" alt="image" src="https://github.com/user-attachments/assets/47af261b-2999-42c0-a689-b8534b897fbd" />

   2. Switch to DC2 and confirm replication by locating the test user in the same directory.



  


