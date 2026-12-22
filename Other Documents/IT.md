**IT Cheat Sheet**

**1. How do you use traceroute to identify where a connection drops?**

- Traceroute shows the network hops a packet takes to reach its destination. It helps identify the last responding router before a potential connection issue.

- \* \* \* means a hop did not respond; it does not necessarily mean the network is down.

- The first hop is usually the default gateway.

- Possible causes: router, firewall, modem, ISP, routing issue, or an intermediate device filtering traceroute traffic.

**Commands:**

tracert 8.8.8.8

ping \[default-gateway\]

ping 8.8.8.8

pathping 8.8.8.8

ipconfig /all

**2. User changes their domain password, but Microsoft 365 still accepts the old password. Why?**

- On-premises Active Directory and Microsoft Entra ID (formerly Azure AD) may not be synchronizing correctly.

**Possible causes:**

- DNS/DC discovery: The laptop cannot locate a domain controller.

- Synchronization delay: Password hash synchronization has not completed.

- Sync failure: Entra Connect is not synchronizing properly.

- Separate accounts: The local domain and Microsoft 365 accounts may not be linked.

- Existing session/token: Microsoft 365 may still have an active authentication session.

- Cached credentials: Windows may accept previously cached domain credentials when offline, but this does not explain Microsoft 365 accepting an old password by itself.

**Commands:**

ipconfig /all

ipconfig /flushdns

nltest /dsgetdc:domain.local

**3. How would you transfer everything from an old laptop to a new one?**

- Inventory the user's data and applications, back up their files using an approved migration method, prepare the new laptop, restore the data, and verify everything works.

**Transfer:**

- Desktop, Documents, Downloads, Pictures.

- Browser bookmarks and profiles.

- Outlook data and signatures, where applicable.

- Application settings and work-related files.

- VPN and mapped drive configurations, as appropriate.

**Methods:**

- OneDrive / Known Folder Move.

- Approved encrypted external storage.

- USMT (User State Migration Tool).

- USMT commands:

scanstate C:\\Migration /i:MigDocs.xml /i:MigApp.xml

loadstate C:\\Migration /i:MigDocs.xml /i:MigApp.xml

- Note: FTK Imager is primarily a forensic imaging tool, not the normal choice for routine laptop migrations.

**4. DNS and the default gateway work, but the domain controller is unreachable. Why?**

- The device has basic network connectivity, but something is preventing communication with the domain controller.

**Possible causes:**

- Domain controller is offline.

- AD DS, DNS, or Netlogon service is down.

- Firewall blocking required ports.

- Incorrect DNS configuration or missing AD records.

- VLAN or routing issue.

- VPN disconnected.

- Kerberos time synchronization issue.

**Commands:**

ipconfig /all

nslookup domain.local

nslookup -type=SRV \_ldap.\_tcp.dc.\_msdcs.domain.local

nltest /dsgetdc:domain.local

ping \[DC-IP\]

Test-NetConnection \[DC-IP\] -Port 389

Test-NetConnection \[DC-IP\] -Port 88

Important ports:

Port	Service

53	DNS

88	Kerberos

389	LDAP

445	SMB

636	LDAPS

3268	Global Catalog

**5. Customer reports that the internet is down. You cannot remotely SSH into the network. How do you troubleshoot?**

- Determine whether the issue affects one device or the entire network. Then check IP configuration, test connectivity, and guide the customer through checking the network equipment.

**Check:**

- Modem: power, online, downstream/upstream status.

- Router: power, WAN connection, status lights.

- Switch: power, Ethernet connections, uplink to router.

- Cables: loose, damaged, or disconnected.

- ISP: possible outage.

**Commands:**

ipconfig /all

ping 127.0.0.1

ping \[default-gateway\]

ping 8.8.8.8

nslookup google.com

Remember: An IP beginning with 169.254 usually indicates the device failed to obtain an IP address from DHCP.

**6. User can print, access Active Directory, and ping 8.8.8.8, but the default gateway appears down. Why?**

- First verify whether the gateway is actually unavailable or simply not responding to ping.

- Possible explanations:

- Gateway blocks ICMP requests.

- Alternative route or VPN is being used.

- IPv6 is providing another default route.

- Local resources are on the same subnet and do not require a gateway.

**Commands:**

ipconfig /all

ping \[default-gateway\]

route print

tracert 8.8.8.8

ping 8.8.8.8

Remember: Devices on the same subnet can communicate through the switch without using the default gateway. Off-subnet traffic normally requires a gateway or another route.

**7. Gateway is reachable, but file shares and printing are unavailable, and 8.8.8.8 cannot be pinged. Why?**

- The computer can reach its local router, but that does not guarantee the router can reach other networks or the internet.

**Possible causes:**

- Modem or ISP outage.

- Router WAN connection failure.

- Firewall blocking traffic.

- VLAN or routing issue.

- File server or print server offline.

- DNS failure.

- Incorrect subnet configuration.

**Commands:**

ipconfig /all

ping \[default-gateway\]

nslookup google.com

route print

Test-NetConnection google.com -Port 443

Test-NetConnection \[file-server-IP\] -Port 445

Test-NetConnection \[printer-IP\] -Port 9100

Remember: Ping failing does not automatically mean a service is unavailable. Test the actual service port.

**8. User can ping 8.8.8.8 but cannot access google.com. Why?**

- This strongly suggests a DNS problem.

- The computer can reach an external IP address, but it cannot translate a hostname into an IP address.

**Possible causes:**

- DNS server offline.

- Incorrect DNS server configured.

- DNS service unavailable.

- Firewall blocking DNS traffic.

- Incorrect or stale DNS records/cache.

**Commands:**

ipconfig /all

nslookup google.com

ipconfig /flushdns

**9. Internet works, but company file shares are unavailable. Why?**

- Internet connectivity does not guarantee access to internal company resources.

**Possible causes:**

- VPN disconnected.

- File server offline.

- DNS cannot resolve the file server.

- SMB traffic blocked.

- Incorrect permissions or credentials.

- Network routing or firewall issue.

- Mapped drive disconnected.

**Commands:**

nslookup \[file-server\]

ping \[file-server-IP\]

Test-NetConnection \[file-server-IP\] -Port 445

net use

Remember: Windows file shares normally use SMB over TCP port 445.

**10. File shares work, but the user cannot log into the domain. Why?**

- The user may have an authentication issue even though some network resources remain accessible.

**Possible causes:**

- Incorrect password.

- Account locked, disabled, or expired.

- Domain controller unavailable.

- DNS configuration issue.

- Kerberos time synchronization problem.

- Broken computer secure channel.

- Cached credentials.

- Existing authenticated SMB session.

**Commands:**

whoami

ipconfig /all

nltest /dsgetdc:domain.local

echo %logonserver%

**Important concepts to remember**

Concept  |  What it does

Active Directory (AD DS)  |  Centrally manages users, computers, groups, and permissions.

Domain Controller (DC)  |  Server that runs AD DS and handles domain authentication.

DNS  |  Translates names into IP addresses and helps locate domain controllers.

DHCP  |  Automatically assigns IP addresses and network configuration.

Kerberos  |  Authentication protocol that uses tickets.

LDAP  |  Protocol used to access and query directory information.

Group Policy (GPO)  |  Centrally applies computer and user settings.

Cached Credentials  |  Allows previously logged-in domain users to sign into Windows while offline.

SMB  |  Protocol used for Windows file shares and mapped network drives.

FTP  |  Protocol used to transfer files between systems.

SFTP  |  Secure file transfer over SSH.

**Common ports**

Port  |  Protocol / Service

20 / 21  |  FTP

22  |  SSH / SFTP

53  |  DNS

67 / 68  |  DHCP

80  |  HTTP

88  |  Kerberos

389  |  LDAP

443  |  HTTPS

445  |  SMB

3389  |  RDP

**Essential troubleshooting commands**

Command  |  Purpose

ipconfig /all	Shows IP, subnet, gateway, DNS, and DHCP information.

ipconfig /flushdns	Clears local DNS resolver cache.

ipconfig /release	Releases DHCP-assigned IP configuration.

ipconfig /renew	Requests a new DHCP configuration.

ping \[IP\]	Tests basic IP connectivity.

tracert \[IP\]	Shows the route packets take to a destination.

pathping \[IP\]	Combines route tracing and packet-loss analysis.

nslookup \[hostname\]	Tests DNS name resolution.

route print	Displays the computer's routing table.

net use	Displays or manages network connections and mapped drives.

whoami	Displays the current logged-in user.

nltest /dsgetdc:domain.local	Locates a domain controller.

Test-NetConnection \[IP\] -Port \[PORT\]	Tests TCP connectivity to a specific port.

**The troubleshooting process to remember during an interview**

1. Identify the scope: Is it one user, one device, one department, or the entire network?

2. Check configuration: Verify IP address, subnet mask, default gateway, and DNS.

3. Test connectivity: Ping the loopback address, gateway, internal resources, and external IPs.

**4. Test DNS: Use nslookup to determine whether hostname resolution works.**

**5. Test services: Check the required port, such as SMB 445 or HTTPS 443.**

4. Investigate the cause: Check hardware, cables, switches, routers, firewalls, servers, and authentication.

**7. Verify the fix: Retest the original issue and confirm with the user.**

**Interview tip: Don't jump straight to restarting equipment or changing configurations. Explain what you're testing, what the result tells you, and what you would investigate next. That demonstrates troubleshooting logic rather than just memorizing commands.**

**Part 1: Microsoft 365 interview questions and answers**

These are common topics for entry-level IT support positions.

**1. Microsoft 365 fundamentals**

**Q1. What is Microsoft 365?**

- Microsoft 365 is a cloud-based productivity platform that provides applications and services such as Word, Excel, Outlook, Teams, OneDrive, and SharePoint. It also includes administrative, security, and collaboration tools that organizations use to manage their users and resources.

**Q2. What is the difference between Microsoft 365 and Office 365?**

- Office 365 primarily referred to Microsoft's productivity applications and cloud services. Microsoft 365 is a broader offering that can also include Windows licensing, device management, identity management, and security features, depending on the subscription.

**Q3. What is Microsoft Entra ID?**

- Microsoft Entra ID, formerly Azure Active Directory (Azure AD), is Microsoft's cloud-based identity and access management service.

- It allows administrators to:

- Create and manage user accounts.

- Assign permissions and licenses.

- Manage authentication.

- Configure Multi-Factor Authentication (MFA).

- Control access to organizational resources.

**Q4. What is MFA?**

- Multi-Factor Authentication requires users to verify their identity using more than one authentication factor.

**For example:**

- Something you know: Password.

- Something you have: Phone or security key.

- Something you are: Fingerprint or facial recognition.

- This provides an additional layer of security if someone's password is compromised.

**Q5. What is the difference between OneDrive and SharePoint?**


- OneDrive: Primarily used for individual users to store, access, and share their personal work files.

- SharePoint: Used by organizations and teams to collaborate, share documents, and manage shared content.

- OneDrive for Business is built on SharePoint technology.

**2. Outlook and Exchange Online**

Outlook Help | CustomGuide

**Q6. What is Exchange Online?**

- Exchange Online is Microsoft's cloud-hosted email and calendaring service. It provides organizational email accounts, calendars, contacts, and mailbox management.

**Q7. A user says they aren't receiving emails. How would you troubleshoot this?**


**1. Verify the user has an internet connection.**

**2. Check whether Outlook is connected to the mail server.**

**3. Check the Junk and Spam folders.**

**4. Check mailbox storage limits.**

**5. Verify the user's account and license.**

**6. Check whether Exchange Online is experiencing an outage.**

**7. Test accessing email through Outlook on the web.**

**Q8. What is the difference between Outlook and Exchange Online?**

- Outlook is the email client used to access and manage email. Exchange Online is the backend service that hosts and manages the organization's mailboxes.

**Q9. What is an OST file?**

- An OST file is an Outlook Offline Storage Table. It stores a locally cached copy of mailbox data so users can access previously synchronized emails and other mailbox information while offline.

**Q10. What would you do if Outlook keeps asking a user for their password?**


**1. Verify the user's internet connection.**

**2. Confirm the credentials are correct.**

**3. Check whether the account is locked or requires a password reset.**

**4. Verify MFA requirements.**

**5. Check Windows Credential Manager for outdated saved credentials.**

**6. Test signing in through Outlook on the web.**

**7. If necessary, repair or recreate the Outlook profile.**

**3. OneDrive, Teams, and SharePoint**

**Q11. What is OneDrive synchronization?**

- Synchronization keeps files consistent between a user's local computer and their cloud storage. Changes made to synchronized files can be reflected across connected devices.

**Q12. A user says their OneDrive isn't syncing. What would you check?**


- Internet connectivity.

- Whether OneDrive is running.

- Whether the user is signed in.

- Available local and cloud storage.

- Sync errors or file naming conflicts.

- Whether synchronization has been paused.

**Q13. What is Microsoft Teams?**

- Microsoft Teams is a collaboration platform that provides chat, video conferencing, meetings, file sharing, and integration with Microsoft 365 applications.

**Q14. A user cannot access a shared SharePoint document. What would you check?**


**1. Verify the user is signed into the correct organizational account.**

**2. Check whether the document or site is accessible.**

**3. Verify the user's permissions.**

**4. Check whether the sharing link has expired.**

**5. Confirm whether the document has been moved or deleted.**

**Q15. What is the principle of least privilege?**

- Users should only receive the permissions necessary to perform their job responsibilities. This reduces the risk of unauthorized access and accidental changes.

**4. Microsoft 365 administration**

**Q16. What is a Microsoft 365 license?**

- A license determines which Microsoft 365 services and features a user can access. Administrators assign licenses to users based on their organizational needs.

**Q17. What happens when an employee leaves an organization?**

- An administrator typically disables the user's sign-in, revokes active sessions, handles mailbox and OneDrive data according to company policy, removes or reassigns licenses when appropriate, and ensures access to organizational resources is removed.

**Q18. What is a distribution group?**

- A distribution group is an email-enabled group that allows a message sent to one email address to be delivered to multiple members.

**Q19. What is the difference between a security group and a distribution group?**


- Security groups are used to assign permissions and control access to resources.

- Distribution groups are used to distribute emails to multiple recipients.

**Q20. What is the Microsoft 365 Admin Center?**

- It is a centralized web portal where administrators manage users, licenses, groups, subscriptions, and various Microsoft 365 services.

**2. What configurations can prevent Active Directory connectivity?**

- This is where I want you to understand the underlying causes rather than just memorize commands.

- Here are six common configuration problems.

**1. Incorrect DNS configuration**

Probably one of the most important things to understand.

If a workstation uses an incorrect DNS server, it may not locate the Domain Controller.

Example: The workstation uses Google's DNS (8.8.8.8) instead of the company's internal DNS server.

**2. Firewall blocking ports**

A firewall could block the ports needed for Kerberos, LDAP, DNS, or SMB.

The server might respond to ping but reject the actual connection needed for authentication.

**3. Time synchronization problems**

Kerberos authentication is sensitive to clock differences.

If a workstation's clock differs too much from the Domain Controller's clock, authentication can fail.

A common default Kerberos tolerance is five minutes.

**4. Incorrect IP configuration**

An incorrect IP address, subnet mask, or default gateway can prevent a workstation from reaching the Domain Controller.

For example, the computer might be assigned an IP address from the wrong network.

**5. Active Directory account or computer configuration**

Possible problems include:

- Locked or disabled user accounts.

- Disabled computer accounts.

- Expired passwords.

- Broken computer-to-domain secure channels.

- Incorrect permissions.

**6. Active Directory replication problems**

Organizations may have multiple Domain Controllers.

If they aren't properly replicating changes, one DC might have outdated information compared with another.

For example, a password change might not have replicated successfully.

**3. Additional commands worth knowing**

- These are especially useful for desktop support and Active Directory troubleshooting.

Command  |  What it investigates

nltest /dsgetdc:company.local	Locates a Domain Controller

nslookup -type=SRV \_ldap.\_tcp.dc.\_msdcs.company.local	Checks AD DNS discovery records

Test-NetConnection DC01 -Port 88	Tests Kerberos connectivity

Test-NetConnection DC01 -Port 389	Tests LDAP connectivity

w32tm /query /status	Checks Windows time synchronization

gpresult /r	Displays applied Group Policies

dcdiag /v	Diagnoses Domain Controller health

repadmin /replsummary	Summarizes AD replication health

nltest /sc\_verify:company.local	Checks the computer's domain secure channel
