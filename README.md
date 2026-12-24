# Ubuntu Server Administration and Linux Services Lab

## 1. Project Overview

This project documents the practical implementation of Ubuntu Server administration, Linux services management, network configuration, remote administration and infrastructure security.

The objective is to develop practical Linux system administration and infrastructure security skills through controlled implementation, verification and documentation.

## 2. Lab Objectives

- Understand Ubuntu Server architecture and administration.
- Configure and manage Linux network interfaces.
- Implement VLAN-based network connectivity.
- Establish secure remote administration using OpenSSH.
- Configure SSH public-key authentication.
- Manage Linux users, groups and permissions.
- Understand systemd and Linux service management.
- Monitor and investigate system logs.
- Configure host-based firewall protection.
- Apply Linux server security hardening.
- Collect technical evidence and document implementation results.

## 3. Lab Environment

| Component | Configuration |
|---|---|
| Host OS | Windows 11 |
| Virtualization | VMware Workstation |
| Server OS | Ubuntu Server |
| Network Infrastructure | OPNsense |
| Network Configuration | VLAN 40 |
| Server Interface | ens33.40 |
| Server IPv4 | 192.168.40.161/24 |
| Default Gateway | 192.168.40.1 |
| Administrative User | slt16 |
| Remote Administration | OpenSSH |
| Client Environment | Ubuntu Linux VM |

*Note: These are the currently established lab parameters. Additional configurations will be documented as they are verified.*
👉 **[LAB pre configuration ](/Linux_Server_Administration_Lab/pre_configuration_server.md)**

## 4. Implementation Roadmap

### Chapter 01 – Ubuntu Server Installation, Initial Verification and Server Network Configuration

- Verify operating system information.
- Identify hostname and administrative user.
- Inspect kernel and system resources.
- Verify OpenSSH installation and service status.
- Establish remote administration.
- Identify network interfaces.
- Inspect IPv4 addressing and subnet configuration.
- Identify default gateway and routing table.
- Inspect DNS configuration.
- Understand Netplan.
- Verify network and internet connectivity.
- Document VLAN 40 connectivity.

### Chapter 02 – OpenSSH Server,SSH Key-Based Authentication, SSH Hardening


- Understand the SSH architecture.
- Verify OpenSSH server installation.
- Inspect SSH service status.
- Identify listening SSH ports.
- Establish remote connectivity.
- Understand asymmetric cryptography.
- Generate an ED25519 SSH key pair.
- Configure public-key authentication.
- Secure SSH directory and file permissions.
- Verify authentication using SSH keys.
- Inspect SSH configuration.
- Understand SSH security directives.
- Disable unnecessary authentication methods where appropriate.
- Restrict privileged remote access.
- Validate effective SSH configuration.
- Test remote access after hardening.

### Chapter 03 – User and Group Administration

- Create and manage Linux users.
- Create and manage groups.
- Configure group membership.
- Understand sudo privileges.
- Manage file ownership and permissions.
- Apply the principle of least privilege.

### Chapter 04 – systemd and Service Management

- Understand systemd architecture.
- Inspect running services.
- Start and stop services.
- Enable and disable services.
- Inspect service dependencies.
- Investigate service failures.
- Understand service logs.

### Chapter 05 – Linux Log Management

- Understand journald and rsyslog.
- Inspect system logs.
- Investigate authentication events.
- Monitor SSH activity.
- Filter and analyse relevant log entries.
- Understand log retention and rotation.

### Chapter 06 – Firewall Management with UFW

- Understand host-based firewall protection.
- Inspect firewall status.
- Configure inbound and outbound policies.
- Allow required services.
- Manage firewall rules.
- Enable firewall logging.
- Verify firewall behaviour.

## 6. Evidence Collection


```text
Linux-server-administration-lab/
│
├── README.md
│
├── chapter-01-installation/
├── chapter-02-network-configuration/
├── chapter-03-openssh/
├── chapter-04-ssh-key-authentication/
├── chapter-05-ssh-hardening/
├── chapter-06-user-group-administration/
├── chapter-07-systemd-services/
│
├── Screenshots/
│   
└── docs/
   
```

## 7. Learning and Reference Resources

The project uses the following learning resources as complementary references:

- Ubuntu Server documentation.
- OpenSSH documentation.
- Linux manual pages (`man`).
- Netplan documentation.
- systemd documentation.
- UFW documentation.
- CompTIA A+ (220-1201 and 220-1202).
- CompTIA Network+ (N10-009).
- CompTIA Security+ (SY0-701).

