# Project 9: Active Directory Domain Controller Setup

## Overview

This project demonstrates the promotion of a Windows Server 2022 machine to an Active Directory Domain Controller, establishing the foundation for centralized network management.

## Objectives

- Promote Windows Server 2022 to a Domain Controller
- Create a new Active Directory domain
- Configure DNS services for the domain

## Tasks Completed

### 1. Pre-Promotion Configuration

- Verified server network settings using `ipconfig`
- Documented Local Server status before promotion
- Ensured proper network connectivity

### 2. Domain Controller Promotion

Promoted the server to a Domain Controller with the following configuration:

| Setting | Value |
|---------|-------|
| Deployment Type | New Forest |
| Domain Name | [domain].local |
| Forest/Domain Functional Level | Windows Server 2016 |
| DNS Server | Installed automatically |
| Global Catalog | Yes |

### 3. Post-Promotion Verification

- Confirmed domain controller status in Server Manager
- Verified DNS service installation
- Documented new server configuration

## Active Directory Services Installed

- **AD DS (Active Directory Domain Services):** Core directory service
- **DNS Server:** Name resolution for the domain
- **Global Catalog:** Forest-wide search capabilities

## Skills Demonstrated

- **Active Directory:** Domain Controller deployment
- **DNS Configuration:** Automatic DNS setup with AD DS
- **Server Roles:** Adding and configuring server roles
- **Domain Management:** Creating a new AD forest
- **Documentation:** Before/after configuration recording

## Server Manager Changes

### Before Promotion
- Workgroup: WORKGROUP
- No domain services installed

### After Promotion
- Domain: [domain].local
- Roles: AD DS, DNS Server
- Server Type: Domain Controller

## Key Takeaways

1. Domain Controllers are the backbone of Windows enterprise networks
2. AD DS and DNS are tightly integrated; DNS is required for AD functionality
3. Proper planning of domain names is important (use .local or .internal for labs)
4. The promotion process automatically configures many required services

## Why This Matters

Active Directory is used by most enterprise organizations to:
- Centrally manage user accounts and passwords
- Control access to network resources
- Deploy software and security policies
- Provide single sign-on capabilities

Understanding AD is essential for IT support roles in corporate environments.

## Tools Used

- Windows Server 2022
- Server Manager
- Active Directory Domain Services Configuration Wizard
- Command Prompt (ipconfig)

## Screenshots

Screenshots demonstrating completed tasks are available in the original project documentation, showing:
- ipconfig results before promotion
- Local Server page before promotion
- Local Server page after successful DC promotion
