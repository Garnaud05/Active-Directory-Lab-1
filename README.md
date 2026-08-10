# Active-Directory-Lab-1
In this lab I used Active Directory to create a new hire's account and also set up login restrictions for the temporary employee.
Step 1 : In the VM, in server manager, I selected Tools> Active Directory Users and Computers 
![image alt](https://github.com/Garnaud05/Active-Directory-Lab-1/blob/main/Screenshot%20(6).png?raw=true)
Step 2 : I right clicked the required OU and selected New> User 
![image alt](https://github.com/Garnaud05/Active-Directory-Lab-1/blob/main/Screenshot%20(9).png?raw=true)
![image alt](https://github.com/Garnaud05/Active-Directory-Lab-1/blob/main/Screenshot%20(10).png?raw=true)
Step 3 : I created the user account in the provided departmental OU
![image alt](https://github.com/Garnaud05/Active-Directory-Lab-1/blob/main/Screenshot%20(11).png?raw=true)
Step 4 : I configured the following for the temporary employee : 
Password (must change after the first logon) / I limited the logon Hours from 8:00 a.m to 5:00 p.m from Monday to Friday 
/ I set the user account to expire on December 31st of the current year
![image alt](https://github.com/Garnaud05/Active-Directory-Lab-1/blob/main/Screenshot%20(12).png?raw=true0)
![image alt](https://github.com/Garnaud05/Active-Directory-Lab-1/blob/main/Screenshot%20(13).png?raw=true)
![image alt](https://github.com/Garnaud05/Active-Directory-Lab-1/blob/main/Screenshot%20(15).png?raw=true)
Skills Demonstrated :
1. Active Directory user account management — Created a new hire's account through Active Directory Users and Computers, placing it in the correct Organizational Unit (OU) within a structured, multi-department AD hierarchy (Marketing, Sales, Accounting, etc.).
2. OU structure and delegation awareness — Navigated a realistic corporate OU layout (e.g., Marketing > MarketingManagers / PermMarketing / TempMarketing), recognizing why placing accounts in the right sub-OU matters for applying Group Policy and permissions consistently.
3. Account security configuration — Enforced a "must change password at next logon" policy to ensure the temporary employee wasn't using a static default password.
4. Time-based access restrictions — Configured Logon Hours to limit access to 8:00 a.m.–5:00 p.m., Monday–Friday, reducing the account's exposure outside business hours.
5. Account lifecycle management — Set an account expiration date (December 31st) appropriate for a temporary employee, rather than leaving the account active indefinitely — a key control for offboarding and reducing stale/orphaned accounts.
6. Server Manager / Windows Server navigation — Used Server Manager's Tools menu to launch AD DS management consoles in a Windows Server VM environment.

What I Learned :
1. How least-privilege and time-bound access principles are actually implemented in AD — it's not enough to just create an account; restricting when and how long it's valid is part of good account hygiene, especially for temporary or contract staff.
2. The importance of OU design for scalability: placing users in the correct nested OU (e.g., TempMarketing vs. PermMarketing) makes it easier to apply different Group Policies to temporary vs. permanent staff without manual per-user configuration.
3. Why forcing a password change on first login is a baseline security practice for any newly provisioned account, especially when an admin sets the initial password.
4. How these controls map to real-world new hire and offboarding workflows that IT support and help desk roles are responsible for day to day.
