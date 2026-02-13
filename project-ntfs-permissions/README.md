# Project: NTFS Permissions and Access Control

## Overview

This comprehensive project demonstrates the creation of an organizational structure in Active Directory and the implementation of role-based access control using NTFS and Share permissions. This simulates a real-world corporate environment where different departments need access to different resources.

## Objectives

- Create Organizational Units (OUs) to organize users and groups
- Create users representing different departments
- Create security groups for role-based access
- Configure shared folders with appropriate permissions
- Implement NTFS permissions for granular access control
- Test access restrictions across different user roles

## Scenario

A company needs to set up folder access so that:
- **Sales staff** can only access Sales documents
- **Marketing staff** can only access Marketing documents
- **Managers** can access both Sales and Marketing documents

## Tasks Completed

### 1. Organizational Unit Structure

Created the following OUs to organize department users:

| Organizational Unit | Purpose |
|---------------------|---------|
| Nkosinathi Sales Users | Contains sales department users and groups |
| Nkosinathi Marketing Users | Contains marketing department users and groups |
| Nkosinathi Managers | Contains management users and groups |

### 2. User Accounts Created

| User | Username | Department | OU |
|------|----------|------------|-----|
| Nkosinathi Boss | NkosinathiBoss | Management | Nkosinathi Managers |
| Nkosinathi Salesbody | NkosinathiSalesbody | Sales | Nkosinathi Sales Users |
| Nkosinathi Marketer | NkosinathiMarketer | Marketing | Nkosinathi Marketing Users |

### 3. Security Groups Configuration

| Group | Type | Members | Purpose |
|-------|------|---------|---------|
| Nkosinathi Manager | Global Security | NkosinathiBoss | Manager access to all departments |
| Nkosinathi Sales | Global Security | NkosinathiSalesbody, Nkosinathi Manager | Sales folder access |
| Nkosinathi Marketing | Global Security | NkosinathiMarketer, Nkosinathi Manager | Marketing folder access |

### 4. Folder Structure

```
C:\Nkosinathi Share\                    (Shared folder)
├── Nkosinathi Sales\                   (Sales department only)
│   └── Sales Document.txt
└── Nkosinathi Marketing\               (Marketing department only)
    └── Marketing Document.txt
```

### 5. Permission Configuration

#### Share Permissions (Network Access)
| Folder | Group | Permission |
|--------|-------|------------|
| Nkosinathi Share | Everyone | Read/Write |

#### NTFS Permissions (File System Security)
| Folder | Group | Permission |
|--------|-------|------------|
| Nkosinathi Sales | Nkosinathi Sales | Full Control |
| Nkosinathi Marketing | Nkosinathi Marketing | Full Control |

**Important:** Inheritance was disabled and the "Everyone" group was removed from subfolders to enforce department-specific access.

### 6. Access Control Testing Results

| User | Sales Folder | Marketing Folder |
|------|--------------|------------------|
| NkosinathiMarketer | ❌ Access Denied | ✅ Full Access |
| NkosinathiSalesbody | ✅ Full Access | ❌ Access Denied |
| NkosinathiBoss | ✅ Full Access | ✅ Full Access |

## Skills Demonstrated

- **Active Directory Management:** Creating and organizing OUs, users, and groups
- **Security Groups:** Understanding Global Security groups and nested membership
- **Share Permissions:** Configuring network-level access
- **NTFS Permissions:** Implementing file system security
- **Permission Inheritance:** Disabling and converting inherited permissions
- **Access Control Testing:** Verifying permissions work as intended
- **Role-Based Access Control (RBAC):** Implementing department-based security

## Key Concepts

### Share vs NTFS Permissions

| Aspect | Share Permissions | NTFS Permissions |
|--------|-------------------|------------------|
| Applies to | Network access only | Local and network access |
| Granularity | Basic (Read, Change, Full) | Detailed (13+ permissions) |
| Inheritance | No inheritance | Supports inheritance |
| Best Practice | Set to broad access | Use for granular control |

### Effective Permissions

When both Share and NTFS permissions apply, the **most restrictive** permission wins. In this lab:
- Share: Everyone = Read/Write
- NTFS: Department groups = Full Control
- Result: Only department members get access

## Why This Matters

This project simulates real-world IT scenarios:
- **Data Security:** Preventing unauthorized access to sensitive information
- **Compliance:** Many regulations require role-based access control
- **Efficiency:** Users only see folders relevant to their work
- **Audit Trail:** Security groups make it easy to track who has access

## Tools Used

- Windows Server 2022
- Active Directory Users and Computers (ADUC)
- File Explorer (for permission configuration)
- Windows 11 (client testing)

## Commands and Paths

```powershell
# Open Active Directory Users and Computers
dsa.msc

# Open Computer Management (for local users)
compmgmt.msc

# Access shared folder from client
\\ServerName\Nkosinathi Share
```

## Screenshots

Screenshots demonstrating completed tasks are available in the original project documentation, showing:
- OU structure with users and groups
- Group membership configuration
- Share permission settings
- NTFS permission configuration
- Successful access tests for each user role
- Access denied messages for restricted users
