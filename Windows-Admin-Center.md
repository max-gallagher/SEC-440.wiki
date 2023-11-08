# Deliverables

Deliverable 1:
![image](https://github.com/max-gallagher/SEC-440/assets/70865313/d7318659-0e6c-4c78-948a-ed5549fbaa25)

Deliverable 2:

AD: 
![image](https://github.com/max-gallagher/SEC-440/assets/70865313/bd3752f7-daeb-456f-a867-9407254821d2)

DNS:
![image](https://github.com/max-gallagher/SEC-440/assets/70865313/6cd3de05-25c3-4681-946d-3679fcdbdb9d)


Deliverable 3:

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/bd2d5f12-3ee2-443e-920e-c9ba839b0081)

Deliverable 4:
https://server-essentials.com/support/windows-admin-center-connection-error-winrm-cannot-complete-the-operation#

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/ed4e5b35-4c2c-40fe-b85f-2fbee9eaa6a5)

# System Configurations

## AD01
![image](https://github.com/max-gallagher/SEC-440/assets/70865313/09a72b53-7bd9-441e-bfa8-e28d83cc4e2a)

### Setup AD/DS

Install-WindowsFeature DNS -IncludeManagementTools
Add-DnsServerPrimaryZone -NetworkID 10.0.5.0/24 -ReplicationScope "Domain"
Add-DnsServerResourceRecordA -CreatePtr -Name "fs01-max" -ZoneName "max.local" -AllowUpdateAny -IPv4Address "10.0.5.7"
Add-DnsServerResourceRecordPtr -Name "5" -ZoneName "5.0.10.in-addr.arpa" -AllowUpdateAny -AgeRecord -PtrDomainName "ad01-max.max.local"

### Create Admin and Domain Users

Admin:

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/d627d87a-fab5-4cd9-afc7-61f0ef480cce)

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/e4d5a3df-2a45-4fc7-ad52-a34c840694d6)

Domain:

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/39241f1a-3725-4c28-afa4-a543cba6f647)

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/7f179985-c3df-46cc-91e2-2dd0dbe955fa)

## Setup DHCP

Install-WindowsFeature DHCP -IncludeManagementTools
netsh dhcp add securitygroups
Restart-Service dhcpserver
Add-DHCPServerv4Scope -Name "lan-scope" -StartRange 10.0.5.50 -EndRange 10.0.5.75 -SubnetMask 255.255.255.0 -State Active -LeaseDuration 1.00:00:00
Set-DHCPServerv4OptionValue -ScopeID 10.0.5.0 -DnsDomain max.local -DnsServer 10.0.5.5 -Router 10.0.5.1
Add-DhcpServerInDC -DnsName "ad01-max.max.local" -IpAddress 10.0.5.5

## FS01

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/3d24d6c8-5bb7-4250-acdf-ce5c09d1ee82)

### Join the domain and set hostname

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/64ac6ae2-0925-461f-a109-28b030f929af)

## WKS01

Ip should be set automatically through dhcp:

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/57fe0588-2ed1-4b2c-9b86-f1598cfbb628)

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/fdbe6299-7fcf-49d9-8c0f-21cfec9b2485)

### Join the domain and set hostname

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/3ece46c4-89be-4a40-b6b1-57ac729ccd48)

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/0149726c-61e6-4abc-a775-a780df893b17)

# Setup Windows Admin Center

## Initial Setup

- On fs01 open windows server manager

- This pop-up should appear: 

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/49ff40f2-c664-4808-9e94-2a9643641276)

- Click the link in the pop-up 

- Download Windows Admin Center 
![image](https://github.com/max-gallagher/SEC-440/assets/70865313/2d372bcc-ed92-4199-a2b3-c06e5c7fa33b)

- Once it is downloaded go to the url provided by the installer and it should look something like the image below (there would only be fs01-max normally but I took the screenshot after adding the other systems)
![image](https://github.com/max-gallagher/SEC-440/assets/70865313/41942729-0d73-4a05-91b9-0d0b2602c5e8)

## Add new servers/computers

### Add a new Server (ad01-max)

- Click add in the top left corner

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/686fa83e-a12c-4dcb-baea-c620134df222)

- Then click Servers to add a new server

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/0aa38003-122a-45d6-9a80-dfe689e5338b)

- Search up the name of the server you want to add and then login and the server should now appear on your device list

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/0e4ab327-eb3a-49b1-9e19-046fb45ad6d8)

### Add a new computer (wks1-max)

- Once again click add in the top left corner

- Then instead of clicking on servers click on Windows PCs

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/e02dc16f-ec12-40a2-8f58-c72401f2b8d9)

- This time instead of instantly searching the computer you want to add click on "search active directory" then search the device you want to add

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/4046f258-ddb8-410f-8442-ec085f0d986a)

- Add the device and it should appear on your device list

## Add AD and DNS Extensions through WAC

- Connect to AD01

- Click the settings gear in the top right of the page

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/7aadfd1d-8361-4d36-8084-50436f78562f)

- Go to the extensions menu on the side bar 

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/a8685752-1e4d-4878-85f0-230949365f52)

- Search up Active Directory and DNS and install them

- These will both now be found in the tools menu

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/c255af80-ecc0-4c51-99c9-97fa4fc38be8)

# Setup GPO for WAC Remote Management 

Follow the instructions found on this website in order to set up a group policy to allow for you to remote into wks1 from windows admin center: [https://server-essentials.com/support/windows-admin-center-connection-error-winrm-cannot-complete-the-operation#](https://server-essentials.com/support/windows-admin-center-connection-error-winrm-cannot-complete-the-operation#)