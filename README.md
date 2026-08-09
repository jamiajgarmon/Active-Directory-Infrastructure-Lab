# Active-Directory-Infrastructure-Lab
Hands-on Active Directory infrastructure lab documenting Windows Server, domain services, client deployment, domain integration, and infrastructure troubleshooting in a virtualized environment
## Active Directory Domain Setup
Established the 'iamlab.local' Active Directory domain to provide centralized identity and access management for the lab environment
<img width="1536" height="1152" alt="028CE2E0-D7CB-49F5-AF5E-3066C2FE7227" src="https://github.com/user-attachments/assets/9a93c064-cc30-4afb-ab86-6c72aafc0b01" />

## Finance Organizational Unit
Created a dedicated Finance Organizational Unit (OU) within iamlab.local to organize Finance identities and support department-based access management
<img width="1536" height="1152" alt="BEE616EB-8885-4F03-9DF7-9F0AAA04EEAB" src="https://github.com/user-attachments/assets/be94b486-6b07-447b-a5b6-ed827b2ab29c" />

## Domain-Joined Client Verification
Verified that the Windows 11 client workstation was successfully joined to the local 'iamlab.local' Active Directory domain using the 'systeminfo' command.
<img width="5712" height="4284" alt="IMG_1465" src="https://github.com/user-attachments/assets/66d58f97-0af2-4c5f-92a1-ae357b4b443e" />

## Client Network & DNS Configuration
Configured the Windows 11 client with network settings required for Active Directory communication. The client uses the domain controller at '10.0.2.15' as its DNS server, enabling DNS resolution and communication with the 'iamlab.local' domain.
<img width="5712" height="4284" alt="IMG_1466" src="https://github.com/user-attachments/assets/5f758d8c-c237-410d-a422-ad300050c714" />

## Client-To-Domain Controller Connectivity Test
Verified network connectivity from the domain controller at 10.0.2.15 using ICMP. The successful ping confirms that the client can communicate with the domain controller across the lab network.
<img width="5712" height="4284" alt="IMG_1467" src="https://github.com/user-attachments/assets/6d1f20b7-877e-4571-87d3-c250a473d1b6" />

## DNS Name Resolution Verification
Verified DNS name resolution from the domain-joined Windows 11 client using nslookup. The domain controller hostname resolved to 10.0.2.15, confirming that the client can locate the domain controller through DNS.
<img width="4284" height="5712" alt="IMG_1468" src="https://github.com/user-attachments/assets/4f303adb-375c-48c3-8c9a-f0a518dac1af" />

## Role-Based Authorization - Finance Share
Configured role-based authorization for the Finance network share by granting the IAMLAB\Finance_Analyst security group Change permissions. This allows access to Finance resources to be managed through Active Directory group membership rather than assigning permissions directly to individual users.
<img width="1152" height="1536" alt="846F2328-8F66-44C5-8E99-9B78FC0EDC08" src="https://github.com/user-attachments/assets/ea1354a8-6a75-4d7c-b026-78a51088c345" />
