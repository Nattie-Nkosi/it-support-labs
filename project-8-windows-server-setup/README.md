# Project 8: Windows Server Network Setup

## Overview

This project covers the installation of Windows Server 2022 and configuration of network connectivity between a server and client workstation.

## Objectives

- Install and configure Windows Server 2022
- Set up network communication between server and client
- Verify connectivity using network diagnostic tools

## Tasks Completed

### 1. Windows Server 2022 Installation

- Completed full installation of Windows Server 2022
- Configured initial server settings
- Set up administrator account

### 2. Network Configuration

- Configured server network adapter settings
- Set up NAT Network in VirtualBox for server-client communication
- Assigned appropriate IP addresses to both machines

### 3. Connectivity Testing

Successfully tested bidirectional network communication:

| Test | Command | Result |
|------|---------|--------|
| Client to Server | `ping [server-ip]` | Successful |
| Server to Client | `ping [client-ip]` | Successful |

## Network Topology

```
┌─────────────────┐         ┌─────────────────┐
│  Windows 11     │         │ Windows Server  │
│  Client PC      │◄───────►│ 2022            │
│                 │   NAT   │                 │
│                 │ Network │                 │
└─────────────────┘         └─────────────────┘
```

## Skills Demonstrated

- **Server Installation:** Windows Server 2022 deployment
- **Network Configuration:** IP addressing and adapter settings
- **Virtualization:** VirtualBox NAT Network setup
- **Troubleshooting:** Using ping for connectivity verification
- **Documentation:** Recording network configurations

## Commands Used

```cmd
# View IP configuration
ipconfig

# Test connectivity to server
ping [server-ip-address]

# Test connectivity with extended options
ping -t [ip-address]    # Continuous ping
ping -n 10 [ip-address] # Send 10 packets
```

## Key Takeaways

1. Proper network configuration is essential for server-client communication
2. NAT Networks in VirtualBox allow VMs to communicate while sharing host internet
3. Ping is a fundamental tool for verifying network connectivity
4. Both directions of communication should be tested to ensure full connectivity

## Tools Used

- Oracle VirtualBox
- Windows Server 2022
- Windows 11
- Command Prompt (cmd)
- ipconfig / ping utilities

## Screenshots

Screenshots demonstrating completed tasks are available in the original project documentation, showing:
- Successful Windows Server 2022 installation
- Ping results from client to server
- Ping results from server to client
