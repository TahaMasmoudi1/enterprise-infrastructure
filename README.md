# Enterprise Infrastructure Deployment

Deployment and securing of a company network: virtualization, identity, segmentation, firewall, VPN, power continuity and backup.

## Contents
Overview · Stack · Architecture · Security design · Implementation · Backup · Troubleshooting · Lessons

## Overview

| Item | Detail |
|---|---|
| My role | Infrastructure deployment and administration, guided by a senior lead |
| Goals | Reliable connectivity, central user management, secure remote access, recoverable data |

## Technology stack

| Layer | Technology |
|---|---|
| Virtualization | Proxmox VE on a Dell server |
| Identity | Windows Server, Active Directory |
| Security | Sophos XGS 88, IPsec VPN |
| Network | Ruijie switch and access point |
| Continuity | UPS with automatic shutdown |
| Backup | Windows Server Backup, Asustor NAS (iSCSI) |

## Architecture

![Network architecture](network-architecture.svg)

![VLAN design](vlan-design.svg)

> Reference design: VLAN names and subnets are examples, not the production configuration.

## Security purpose and allowed flows

Everything not listed is blocked.

| VLAN | Purpose | Allowed access |
|---|---|---|
| 10 Management | Protect admin interfaces | Admins to infrastructure devices |
| 20 Servers | Isolate AD and applications | Required service ports from user VLANs |
| 30 Administration | Contain office workstations | Servers, printers, Internet |
| 40 Finance | Protect sensitive data | Finance services, printers, Internet |
| 50 Technical | Separate technical users | Servers, printers, Internet |
| 60 Backup | Limit ransomware reach | Backup traffic with the backup server only |
| 70 Printers | Contain weak devices | Print jobs from user VLANs |
| 80 Guest Wi-Fi | Keep visitors out | Internet only |

## Implementation

1. Organized the rack and repaired network outlets.
2. Installed Proxmox on the Dell server and created the virtual machines.
3. Administered users and permissions with Active Directory groups.
4. Deployed the switch, access point and VLANs.
5. Configured the Sophos firewall and IPsec VPN.
6. Set up the UPS shutdown and backups.

## Backup and restore

Windows Server Backup writes to an Asustor NAS over iSCSI. A user data restore (about 400 GB) was tested successfully.

## Troubleshooting

> DRAFT: confirm each row against what really happened, then delete this line.

| Area | Symptom | Cause | Fix and check |
|---|---|---|---|
| VLAN | PC gets no IP or the wrong subnet | Switch port in the wrong VLAN | Corrected the access VLAN, renewed the address |
| VLAN | One VLAN fails across switches | VLAN not allowed on the trunk | Added it to the trunk, tested with ping |
| Routing | VLANs cannot reach servers | Missing inter-VLAN firewall rule or wrong gateway | Fixed the gateway, allowed only required services |
| Routing | VPN connects but LAN is unreachable | Missing return route, VPN rule or overlapping subnets | Checked routes, rules and subnets, then tested remotely |
| Active Directory | Users cannot open folders | Wrong group or NTFS permissions | Reassigned rights through groups |
| Migration | Data or profiles missing | Incomplete copy or changed paths | Compared source and destination, updated paths |
| Cabling | Devices offline after recabling | Faulty cable or wrong port | Tested, replaced and labelled |

## Lessons and next steps

- Document VLANs, ports and addresses before changing cables.
- A backup counts only after a tested restore.
- Next: central log monitoring and a scheduled restore test.
