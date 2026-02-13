# Project 5: Group Policy Configuration

## Overview

This project demonstrates the configuration of Windows Group Policy Objects (GPO) to enforce security policies and restrict user access to system settings.

## Objectives

- Configure account lockout policies to protect against brute-force attacks
- Restrict Control Panel access for specific users
- Apply user-specific Group Policy Objects

## Tasks Completed

### 1. Account Lockout Policy Configuration

Configured security settings to protect user accounts:

| Setting | Value |
|---------|-------|
| Account lockout threshold | 3 invalid attempts |
| Account lockout duration | 3 minutes |
| Reset account lockout counter | After 3 minutes |

### 2. Control Panel Restrictions

Created a Group Policy Object that:
- Restricts access to most Control Panel items
- Allows access only to Network and Sharing Center
- Applies specifically to the Project5 user account

### 3. User-Specific GPO Application

- Created a GPO that applies only to a designated user
- Saved GPO shortcut to desktop for easy management
- Verified policy application through user testing

## Skills Demonstrated

- **Group Policy Management:** Creating and configuring GPOs
- **Security Policy:** Implementing account lockout protection
- **Access Control:** Restricting system settings access
- **User Management:** Applying policies to specific users
- **Troubleshooting:** Verifying policy application and testing results

## Key Takeaways

1. Group Policy is a powerful tool for enforcing security standards across an organization
2. Account lockout policies help prevent unauthorized access attempts
3. GPOs can be targeted to specific users, groups, or organizational units
4. Proper testing is essential to verify policies work as intended

## Tools Used

- Windows Server 2022
- Group Policy Management Console (GPMC)
- Local Users and Groups (lusrmgr.msc)
- Local Security Policy (secpol.msc)

## Screenshots

Screenshots demonstrating completed tasks are available in the original project documentation, showing:
- Control Panel with restricted access
- Account lockout status in Local Users and Groups
- User-specific GPO configuration
