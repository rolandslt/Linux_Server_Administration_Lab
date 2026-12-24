# Chapter 07 : Final System Hardening and Security Verification

## Introduction

The purpose of this chapter is to perform a final security review of the Ubuntu Server. After configuring networking, SSH, users and groups, system services, logs, and the firewall, we need to verify that the server is properly configured and that no unnecessary security risks remain.

This chapter focuses on checking the system rather than introducing major new configurations.

## 10.1 Updating the Operating System

**Objective:** Ensure that Ubuntu has the latest available package information and security updates.

First, refresh the package repository information:

```bash
sudo apt update
```

This command downloads the latest package lists from configured repositories. It does not install or upgrade packages.

Next, check which packages can be upgraded:

```bash
apt list --upgradable
```

Review the available updates before installing them.

To upgrade installed packages, use:

```bash
sudo apt upgrade
```

This installs available updates. Review the proposed changes and download size before confirming.

**Why this matters:**

- Updates fix known software vulnerabilities.
- Updates improve system stability.
- Security patches help protect the server against known threats.


## 10.2 Verify SSH Configuration

**Objective:** Confirm that SSH is configured securely.

Run:

```bash
sudo sshd -T
```

This displays the effective SSH server configuration after applying the main configuration file and any included configuration files.

Check these important settings:

- `port 22`: SSH listens on port 22.
- `permitrootlogin no`: Direct root login is disabled.
- `pubkeyauthentication yes`: Public-key authentication is enabled.
- `passwordauthentication no`: Password authentication is disabled when using key-only authentication.

Other security-related settings should also be reviewed, including authentication attempts, connection timeouts, and permitted encryption algorithms.

**Why this matters:**

SSH provides remote administration. Weak SSH settings can expose the server to unauthorized access. Public-key authentication and disabling direct root login help reduce this risk.

## 10.3 Verify Firewall Configuration

**Objective:** Confirm that the firewall is active and only the required traffic is permitted.

Run:

```bash
sudo ufw status verbose
```

Review the following:

- Firewall status should be active.
- Incoming connections should be denied by default.
- Outgoing connections should be allowed by default.
- SSH should be allowed so remote administration remains possible.
- HTTP and HTTPS should only be allowed if the server needs to provide web services.

**Why this matters:**

A firewall controls network traffic entering and leaving the server. It reduces exposure by blocking connections that are not explicitly permitted.

## 10.4 Review Running Services

**Objective:** Identify services currently running on the server and determine whether they are necessary.

Run:

```bash
systemctl list-units --type=service --state=running
```

Review the listed services.

Pay attention to:

- SSH service.
- Networking services.
- System logging services.
- Time synchronization services.
- Scheduled task services.
- Any additional application services.

Do not disable a service simply because its purpose is unfamiliar. First understand what it does and whether another system component depends on it.

**Why this matters:**

Unnecessary services can increase the server's attack surface. Keeping only required services running helps reduce potential security risks.

## 10.5 Check Listening Network Ports

**Objective:** Identify the network ports currently accepting connections or listening for traffic.

Run:

```bash
sudo ss -tulnp
```

The command displays listening TCP and UDP sockets, along with process information where available.

Understand the main options:

- `-t`: Display TCP sockets.
- `-u`: Display UDP sockets.
- `-l`: Display listening sockets.
- `-n`: Display numerical addresses and ports.
- `-p`: Display associated processes.

Review each listening port and identify the service using it.

For example, SSH normally uses TCP port 22. Other ports may belong to DNS, DHCP, time synchronization, or applications installed on the server.

**Why this matters:**

Open ports indicate services that may be reachable through the network. Every listening port should have a clear purpose.

## 10.6 Review Authentication Logs

**Objective:** Check authentication records for failed login attempts and suspicious activity.

Run:

```bash
sudo grep "Failed" /var/log/auth.log
```

This searches the authentication log for entries containing the word `Failed`.

Review the results and identify:

- Failed SSH authentication attempts.
- Attempts involving unknown usernames.
- Repeated failed login attempts.
- Unexpected login activity.

A failed login does not automatically mean that the server has been compromised. Investigate the username, source address, time, and surrounding log entries before drawing conclusions.

**Why this matters:**

Authentication logs help administrators identify unusual login activity and investigate possible unauthorized access attempts.

## 10.7 Verify Administrative Users

**Objective:** Identify which accounts have administrative privileges.

Run:

```bash
getent group sudo
```

This displays the members of the `sudo` group.

Review the accounts listed and confirm that only trusted users have administrative privileges.

**Why this matters:**

Members of the sudo group can execute administrative commands. Limiting membership reduces the risk of unauthorized system changes.


## 10.8 Check Disk Usage

**Objective:** Verify that the server has sufficient available disk space.

Run:

```bash
df -h
```

This displays filesystem usage in a human-readable format.

Review:

- Filesystem name.
- Total filesystem size.
- Used space.
- Available space.
- Percentage of space used.
- Mount point.

Pay particular attention to the root filesystem (`/`). A filesystem that becomes full can affect logging, updates, applications, and normal system operation.

**Why this matters:**

Monitoring disk usage helps prevent service interruptions and ensures that the server has enough storage for normal operation.

## 10.9 Final Security Assessment

After completing all the checks, review the overall server configuration.

The final assessment should confirm the following:

1. The operating system and installed packages have been reviewed for available updates.
2. SSH uses secure authentication settings.
3. Direct root login is disabled.
4. The firewall is active and has appropriate rules.
5. Running services have been reviewed.
6. Listening network ports have been identified and justified.
7. Authentication logs have been inspected.
8. Administrative privileges are restricted to trusted accounts.
9. Disk usage has been checked.
10. System logs and scheduled tasks are functioning as expected.

### Conclusion

This chapter completes the Ubuntu Server Administration and Linux Services Lab.

A secure server requires continuous maintenance. Administrators should regularly review updates, user permissions, SSH configuration, firewall rules, running services, logs, and available system resources.
