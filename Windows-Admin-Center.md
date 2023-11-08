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

### Setup AD/DS

Install-WindowsFeature DNS -IncludeManagementTools
Add-DnsServerPrimaryZone -NetworkID 10.0.5.0/24 -ReplicationScope "Domain"
Add-DnsServerResourceRecordA -CreatePtr -Name "fs01-max" -ZoneName "max.local" -AllowUpdateAny -IPv4Address "10.0.5.7"
Add-DnsServerResourceRecordPtr -Name "5" -ZoneName "5.0.10.in-addr.arpa" -AllowUpdateAny -AgeRecord -PtrDomainName "ad01-max.max.local"

### Create Admin and Domain Users

Admin:

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/d627d87a-fab5-4cd9-afc7-61f0ef480cce)


# System Configurations

## AD01
![image](https://github.com/max-gallagher/SEC-440/assets/70865313/09a72b53-7bd9-441e-bfa8-e28d83cc4e2a)

![image](https://github.com/max-gallagher/SEC-440/assets/70865313/e4d5a3df-2a45-4fc7-ad52-a34c840694d6)

## FS01


## WKS01