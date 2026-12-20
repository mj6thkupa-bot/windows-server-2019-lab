# Windows Server 2019 Lab: AD DS, DHCP, DNS, Group Policy, VPN and Certificate Services

A practical implementation of a small Windows Server 2019 network, built and tested in Oracle VirtualBox.
This was a group project for **Operating Systems 2 (OPS260S)** at the **Cape Peninsula University of Technology (CPUT)**, Faculty of Electrical, Electronics and Computer Engineering.

**Group 45** | Submitted 30 October 2026

> The full write-up, with a screenshot for every step and test, is in
> [`docs/Group45_Windows_Server_2019_Report.pdf`](docs/Group45_Windows_Server_2019_Report.pdf) (121 pages).

## What was built

| Service | What was configured |
| --- | --- |
| **Active Directory Domain Services (AD DS)** | New forest `group6lab.local` (NetBIOS name `GROUP6LAB`), an organisational unit, users and security groups |
| **DHCP** | Authorised DHCP server with a scope of `172.16.6.10` – `172.16.6.100`, router `172.16.6.1`, DNS server and domain options |
| **DNS** | Forward and reverse lookup zones, host (A), pointer (PTR) and alias (CNAME) records, forwarder to `8.8.8.8` |
| **Group Policy** | Password, software-installation, removable-media and Command Prompt restrictions (see below) |
| **Remote Access (VPN)** | Routing and Remote Access with a PPTP VPN and a static address pool for VPN clients |
| **Active Directory Certificate Services** | Enterprise root certification authority, a new web server certificate template, and a certificate that was requested and issued |

A **Kali Linux** virtual machine was used as the test client for DHCP, DNS and the VPN.

## Lab environment

| Item | Detail |
| --- | --- |
| Hypervisor | Oracle VirtualBox |
| Server OS | Windows Server 2019 Standard Evaluation (Desktop Experience) |
| Client | Kali Linux (virtual machine) |
| Domain | `group6lab.local` |
| Server name | `Group6` (`group6.group6lab.local`) |
| Server address | `172.16.6.1` (static) |
| Lab network | VirtualBox internal network `intnet`, `172.16.6.0/24` |
| Certification authority | `group6lab-GROUP6-CA` |

> **Why "Group 6" in the lab but "Group 45" on the report?** The lab was built and named as Group 6, and the group was
> later renumbered Group 45. Names such as `group6lab.local` and `Group6-Users` come from the original lab setup.

## Security requirements and how they were met

| Requirement | Setting | Result |
| --- | --- | --- |
| Disable Command Prompt | *Prevent access to the command prompt* = Enabled | Command Prompt is blocked for the test user |
| Disable removable media, CD/DVD and floppy drives | *All Removable Storage classes: Deny all access*, plus *CD and DVD* and *Floppy Drives: Deny read access* = Enabled | Removable drives not available; CD/DVD access denied |
| Prevent software installation | *Turn off Windows Installer* = Enabled; *Allow user control over installs* = Disabled | Configured (see limitations) |
| Minimum password length of 10 characters | Default Domain Policy | A short password was rejected |
| Maximum password age below 42 days | Default Domain Policy, set to 30 days | Shown in the policy list |

## Test results

| Service | Test | Result |
| --- | --- | --- |
| Server | `ipconfig /all` and `ping 172.16.6.1` | Static address shown; ping replies |
| AD DS | `Get-ADDomain` and `dcdiag` | Domain properties returned; `dcdiag` tests passed |
| DHCP | Lease on the Kali client, DHCP console, `Get-DhcpServerv4Lease` | Client received `172.16.6.10` with router, DNS server and domain |
| DNS | `nslookup` of the zone, host, alias and address | Forward, alias and reverse lookups all resolve |
| Group Policy | `gpupdate`, `gpresult` and sign-in tests as a domain user | Restrictions seen working |
| Remote Access | `Get-Service RemoteAccess` and the Kali VPN | Service running; VPN client received `172.16.6.201` with 128-bit MPPE encryption |
| Certificate Services | `Get-Service certsvc` and `Get-Certificate` | Service running; certificate request returned *Issued* |

## Known limitations

- The **Windows Installer block message was not captured** in a screenshot, so that restriction is reported as *configured*, not *proved*.
- The DNS forwarder `8.8.8.8` did not validate because the isolated lab network has no internet access. Internal name resolution is not affected.
- **PPTP is considered weak.** It was used because it matched the brief and the lab setup. Do not use it in production.
- The Group Policy restrictions were tested on the server only, not on a domain-joined Windows client.

## Challenges and what we learned

| Challenge | Solution |
| --- | --- |
| Server and Kali client could not reach each other | Added a second adapter on the internal network `intnet` to both machines |
| Ping blocked by Windows Firewall | Created a firewall rule allowing ICMP from the lab network |
| Certificate requests failed with a permission error | Gave the server account the *Enroll* permission, restarted `certsvc` and repeated the request with a subject name |
| VPN dialog offered L2TP but the server listens for PPTP | Made the connection with `pptpsetup` on the Kali client |

### Recommendations for a real deployment

- Use a second domain controller, and put the domain controller, CA, VPN and DHCP roles on separate servers. An offline root CA with an issuing CA is the usual design.
- Prefer long passphrases, banned-password lists and multifactor authentication over short forced expiry.
- Replace PPTP with SSTP or L2TP/IPsec using a certificate from the CA.
- Use DHCP snooping and port security on switches to protect against rogue DHCP servers.
- Back up Active Directory and the CA database regularly.

## Repository structure

```
.
├── README.md
├── .gitignore
└── docs/
    └── Group45_Windows_Server_2019_Report.pdf
```

## Notes

- This is a **lab environment** built on evaluation software. No production systems or real user accounts are involved.
- Lab passwords are not documented anywhere in this repository.
- Group members' names and student numbers have been removed from the report for privacy.
- This work is shared for learning and portfolio purposes. If you are a student, please use it as a reference and do your own practical.

## Course

Operating Systems 2 (OPS260S), Cape Peninsula University of Technology
