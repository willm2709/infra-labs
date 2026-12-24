# Lab 02 – OUs, Users, Groups and Permissions in Active Directory

## Objective

Organize the `lab.local` domain and control access to a shared folder through security groups, following the principle of least privilege.

## Environment

- VirtualBox
- Windows Server 2022 (evaluation), VM `DC01`
- Domain `lab.local`

## OU structure

OU names are in Portuguese: *Empresa* (Company), *Usuarios* (Users), *Financeiro* (Finance), *Grupos* (Groups), *Computadores* (Computers).

```
lab.local
└── Empresa
    ├── Usuarios
    │   ├── TI
    │   ├── RH
    │   └── Financeiro
    ├── Grupos
    └── Computadores
```

## Users and groups

Fictitious users were created for each department and added to a global security group: `GG_TI` (IT), `GG_RH` (HR) and `GG_Financeiro` (Finance).

## Shared folder

Path: `C:\Dados\Financeiro`, shared as `\\DC01\Financeiro`.

| Layer | Configuration |
|---|---|
| Share | `GG_Financeiro` with *Change*; `Everyone` removed |
| NTFS | Inheritance disabled; `Users` removed; `GG_Financeiro` with *Modify* |

`SYSTEM`, `Administrators` and `CREATOR OWNER` were kept in the NTFS permissions.

## Validation

Tested with the *Effective Access* tab:

| User | Result |
|---|---|
| Member of `GG_Financeiro` | Can read, create, change and delete files; no *Full control* |
| Not a member | Access denied |

![Access allowed](acesso-permitido.png)
![Access denied](acesso-negado.png)

## What I learned

- An OU defines where an object is and which policies it receives; a group defines what it can access.
- Permissions are granted to groups, not directly to users.
- Over the network, the most restrictive of share and NTFS permissions applies.

## Next steps

- Join a client VM to the domain and test access with the users.
