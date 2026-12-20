# Lab 01 — Windows Server 2022 + Active Directory

Goal: build a domain controller from scratch in a virtual machine and create the domain `lab.local`.

Started: 19/12/2026 · Host: Windows Pro, VirtualBox

## 1. Environment

- Hypervisor: VirtualBox (Hyper-V disabled with `bcdedit /set hypervisorlaunchtype off`)
- VM name: DC01
- OS: Windows Server 2022 Standard Evaluation (Desktop Experience)
- Resources: 4 GB RAM, 2 CPUs, 60 GB disk
- Network: NAT (will change to Internal Network later)

## 2. Credentials (lab only)

- User: Administrator
- Password: defined during setup (lab only)

## 3. Configuration log

| Date | What I did | Result |
|---|---|---|
| 19/12/2026 | Installed VirtualBox and created VM DC01 — done | |
| | Installed Windows Server 2022 — done (fixed boot order so the VM boots from disk, not the ISO) | |
| | Renamed server to DC01 — done | |
| | Set static IP — done: 10.0.2.15/24, gateway 10.0.2.2, DNS 127.0.0.1, DHCP disabled; ping 8.8.8.8 works | |
| | Installed AD DS role — done (`Install-WindowsFeature AD-Domain-Services`) | |
| | Promoted to domain controller (lab.local) — done, confirmed with `Get-ADDomain` | |
| | Created OU and test users — next session | |

## 4. Errors and solutions

| Error | Cause | Solution |
|---|---|---|
| Hyper-V Manager: WMI class error when connecting to the server | Hypervisor not starting on this PC | Switched to VirtualBox |
| VM went back to the Windows Setup screen after the first reboot | ISO was first in the boot order | Set Hard Disk first in VM Settings → System → Motherboard → Boot Order |
| `New-NetIPAddress`: Instance MSFT_NetIPAddress already exists (error 87) | Interface already had 10.0.2.15 from DHCP | Disabled DHCP with `Set-NetIPInterface`, IP fell back to 169.254.x, then ran `New-NetIPAddress` again |
| `Remove-NetIPAddress`: no matching objects found | Typed an IP the interface did not have (10.0.2.16) | Checked the real IP with `ipconfig /all` before removing it |
| Keyboard layout in the VM was US, not ABNT2 | Windows Server installed with the default language list | `Set-WinUserLanguageList -LanguageList pt-BR -Force` |

## 5. Commands used

PowerShell commands used in this lab, in order:

| Command | What it does |
|---|---|
| `Rename-Computer -NewName DC01 -Restart` | Renames the server and reboots |
| `Set-WinUserLanguageList -LanguageList pt-BR -Force` | Sets the ABNT2 keyboard layout |
| `Set-NetIPInterface -InterfaceAlias "Ethernet" -Dhcp Disabled` | Turns off DHCP on the network adapter |
| `New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.0.2.15 -PrefixLength 24 -DefaultGateway 10.0.2.2` | Sets the static IP, mask and gateway |
| `Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 127.0.0.1` | Points DNS to the server itself |
| `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools` | Installs the AD DS role and its tools |
| `Install-ADDSForest -DomainName "lab.local" -DomainNetbiosName "LAB" -InstallDns` | Creates the forest and promotes the server to domain controller |
| `Get-ADDomain` | Confirms the domain exists |

## 6. What I learned

A domain controller needs a static IP and points its DNS to itself, because Active Directory depends on DNS. Hyper-V failed with a WMI error on this PC, so I used VirtualBox, which is enough for these labs. Snapshots let me roll back before risky steps like the domain promotion.

## Next steps

- Create an OU and test users with PowerShell
- Practice GPO, DHCP and more PowerShell on this domain
