# Active Directory Security Capstone

> Understanding enterprise identity from both sides of the firewall.

AI-assisted enumeration of a Windows Server 2022 domain controller in a controlled VMware lab. Completed November 2026.

## Environment

Windows Server 2022 (AD DS and DNS), Kali Linux, a standard domain test account and an isolated virtual network.

## Assessment

- Deployed the domain controller and created a standard domain user.
- Examined directory objects, processes and sessions with AD Explorer and Sysinternals.
- Assessed DNS, SMB, Kerberos and LDAP visibility.
- Compared authenticated and anonymous access.
- Correlated Windows security events with network logon activity.
- Documented a benign scheduled-task artifact for defensive analysis.

## Results

Anonymous LDAP access was rejected. Authorized LDAP queries retrieved the expected user record, and authenticated SMB checks identified normal domain shares. Windows event records associated a successful network logon with the assessment system.

## Tools

Nmap · enum4linux · smbclient · ldapsearch · AD Explorer · PsList · PsLoggedOn · PsLogList · Event Viewer · PowerShell

## Defensive takeaways

Monitor authentication events and scheduled-task changes, restrict unnecessary directory visibility and maintain least privilege.

## Scope

Controlled local capstone. No unauthorized privilege escalation or live exploitation was demonstrated. Report author: Aashray Lath.
