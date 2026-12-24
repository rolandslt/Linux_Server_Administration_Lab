# Chapter 06 : Firewall Management with UFW

## 1. Introduction

A firewall is a security mechanism that controls incoming and outgoing network traffic according to defined rules.

Ubuntu provides **UFW (Uncomplicated Firewall)**, a tool that simplifies firewall management.

UFW allows administrators to:
- Allow or block network connections.
- Control access to specific ports.
- Protect services such as SSH and web servers.
- Manage IPv4 and IPv6 traffic.
- Record firewall events through logging.

## 2. Learning Objectives

- Check the firewall status.
- Allow specific network services.
- Enable UFW safely.
- Configure SSH, HTTP, and HTTPS access.
- Inspect application profiles.
- Enable firewall logging.
- Display numbered firewall rules.
- Understand UFW configuration files.
- Inspect saved IPv4 and IPv6 firewall rules.
- Verify the firewall systemd service.

## 3. Checking the Initial Firewall Status

### Command

```bash
sudo ufw status
```

### Actual output

```text
Status: inactive
```

### Explanation

The command checks whether UFW is active and displays its current firewall rules.

server initially reported:

`Status: inactive`

This means UFW was installed but was not actively enforcing firewall rules.

Before enabling the firewall, it needs to allow SSH traffic to protect  remote administration connection.

## 4. Allowing SSH Traffic

### Command

```bash
sudo ufw allow ssh
```

### Actual output

```text
Rules updated
Rules updated (v6)
```

### Explanation

This command creates a firewall rule allowing SSH connections.

- `sudo`: Executes the command with administrative privileges.
- `ufw`: Ubuntu firewall management tool.
- `allow`: Permits matching network traffic.
- `ssh`: Uses the predefined SSH service profile.

The output confirms that the SSH rule was added for IPv4 and IPv6.

SSH normally uses TCP port 22.

### Verifying the rule

Command:

```bash
sudo ufw status
```

Output:

```text
Status: inactive
```

The firewall was still inactive, so the normal status output did not display the configured rules.

The earlier confirmation showed that the SSH rule had been successfully added.

## 5. Enabling UFW

### Command

```bash
sudo ufw enable
```

### Actual output

```text
Command may disrupt existing ssh connections.
Proceed with operation (y|n)? y
Firewall is active and enabled on system startup.
```

### Explanation

This command enables the firewall.

The warning explains that enabling a firewall can interrupt remote SSH connections if the required SSH rule is missing.

The result confirms:

- The firewall became active.
- UFW was configured to start automatically during system startup.

## 6. Verifying Firewall Status and Default Policies

### Command

```bash
sudo ufw status verbose
```

### Actual output

```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    Anywhere
22/tcp (v6)                ALLOW IN    Anywhere (v6)
```

### Explanation

The verbose option displays additional firewall information.

Important observations:

| Setting | Meaning |
|---|---|
| `Status: active` | Firewall is enforcing its rules. |
| `Logging: on (low)` | Basic firewall logging is enabled. |
| `deny (incoming)` | Incoming traffic is blocked unless allowed by a rule. |
| `allow (outgoing)` | Outgoing traffic is permitted by default. |
| `disabled (routed)` | Routed traffic is not enabled through UFW. |

The SSH rules allow incoming TCP connections on port 22 from any source address over IPv4 and IPv6.

**Screenshot**
![``](/screenshots/Initial_ufw_status.png)

## 7. Allowing HTTP Traffic

### Command

```bash
sudo ufw allow http
```

### Actual output

```text
Rule added
Rule added (v6)
```

### Verification

```bash
sudo ufw status verbose
```

Relevant output:

```text
22/tcp                     ALLOW IN    Anywhere
80/tcp                     ALLOW IN    Anywhere
22/tcp (v6)                ALLOW IN    Anywhere (v6)
80/tcp (v6)                ALLOW IN    Anywhere (v6)
```

### Explanation

The HTTP service normally uses TCP port 80.

This rule allows incoming HTTP traffic through the firewall.

Allowing port 80 does not mean that a web server is installed or running. It only permits the network traffic through UFW.

## 8. Allowing HTTPS Traffic

### Command

```bash
sudo ufw allow https
```

### Actual output

```text
Rule added
Rule added (v6)
```

### Verification

The relevant firewall rules became:

```text
22/tcp                     ALLOW IN    Anywhere
80/tcp                     ALLOW IN    Anywhere
443                        ALLOW IN    Anywhere
22/tcp (v6)                ALLOW IN    Anywhere (v6)
80/tcp (v6)                ALLOW IN    Anywhere (v6)
443 (v6)                   ALLOW IN    Anywhere (v6)
```

### Explanation

HTTPS normally uses TCP port 443.

The firewall now permits SSH, HTTP, and HTTPS traffic over IPv4 and IPv6.

Later, when inspecting the saved firewall configuration, I observed that the HTTPS profile had created both TCP and UDP rules for port 443.

UDP port 443 can support QUIC, which is used by HTTP/3.

## 9. Inspecting UFW Application Profiles

UFW supports predefined application profiles. These profiles simplify firewall configuration by allowing administrators to use application names instead of manually entering ports.

### 9.1 Listing available profiles

Command:

```bash
sudo ufw app list
```

Actual output:

```text
Available applications:
  OpenSSH
```

### Explanation

server had one registered application profile: `OpenSSH`.

HTTP and HTTPS rules had already been added using their service names, but they were not listed as registered application profiles.

### 9.2 Inspecting the OpenSSH profile

Command:

```bash
sudo ufw app info OpenSSH
```

Actual output:

```text
Profile: OpenSSH
Title: Secure shell server, an rshd replacement
Description: OpenSSH is a free implementation of the Secure Shell protocol.

Port:
  22/tcp
```

### Explanation

This confirms that the OpenSSH profile uses TCP port 22.

It explains why the command:

```bash
sudo ufw allow ssh
```

created a rule permitting incoming traffic on port 22.

## 10. Enabling Firewall Logging

### Command

```bash
sudo ufw logging on
```

### Actual output

```text
Logging enabled
```

### Explanation

Firewall logging records relevant network events and helps administrators investigate blocked traffic and suspicious connection attempts.

earlier firewall status already showed:

```text
Logging: on (low)
```

The command confirmed that logging remained enabled.

### Verification

```bash
sudo ufw status verbose
```

The output confirmed:

```text
Status: active
Logging: on (low)
```

The SSH, HTTP, and HTTPS rules were also still present.

**Screenshot**
![``](/screenshots/active_ufw_firewall_rules.png)

## 11. Displaying Numbered Firewall Rules

### Command

```bash
sudo ufw status numbered
```

### Actual output

```text
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 22/tcp                     ALLOW IN    Anywhere
[ 2] 80/tcp                     ALLOW IN    Anywhere
[ 3] 443                        ALLOW IN    Anywhere
[ 4] 22/tcp (v6)                ALLOW IN    Anywhere (v6)
[ 5] 80/tcp (v6)                ALLOW IN    Anywhere (v6)
[ 6] 443 (v6)                   ALLOW IN    Anywhere (v6)
```

### Explanation

The command displays firewall rules with numbers.

These numbers make it easier to identify a specific rule when managing or deleting firewall rules.

For example, rule number 2 represents the IPv4 HTTP rule.

**Screenshot**
![``](/screenshots/numbered_ufwr_ules.png)

## 12. Exploring UFW Configuration Files

### Command

```bash
ls /etc/ufw
```

### Actual output

```text
after.init  after.rules  after6.rules  applications.d
before.init  before.rules  before6.rules  sysctl.conf
ufw.conf  user.rules  user6.rules
```

### Explanation

The `/etc/ufw/` directory contains important configuration files used by UFW.

| File | Purpose |
|---|---|
| `before.rules` | IPv4 rules applied before user-defined rules. |
| `before6.rules` | Equivalent IPv6 rules. |
| `after.rules` | IPv4 rules applied after user-defined rules. |
| `after6.rules` | Equivalent IPv6 rules. |
| `user.rules` | Saved user-defined IPv4 rules. |
| `user6.rules` | Saved user-defined IPv6 rules. |
| `applications.d/` | Application profile definitions. |
| `ufw.conf` | Main UFW enablement and logging settings. |
| `sysctl.conf` | Kernel network settings used by UFW. |

These files control different aspects of firewall operation.

## 13. Examining the Main UFW Configuration

### Command

```bash
cat /etc/ufw/ufw.conf
```

### Actual output

```text
# /etc/ufw/ufw.conf
#

ENABLED=yes

LOGLEVEL=low
```

### Explanation

Two important settings were observed:

**ENABLED=yes**

This means UFW is configured to start during system startup.

**LOGLEVEL=low**

This specifies the firewall logging level.

The settings agree with the earlier firewall status output.

## 14. Examining Default Firewall Policies

### Command

```bash
cat /etc/default/ufw
```

### Important actual configuration

```text
IPV6=yes

DEFAULT_INPUT_POLICY="DROP"

DEFAULT_OUTPUT_POLICY="ACCEPT"

DEFAULT_FORWARD_POLICY="DROP"

DEFAULT_APPLICATION_POLICY="SKIP"

MANAGE_BUILTINS=no
```

### Explanation

| Setting | Value | Meaning |
|---|---|---|
| `IPV6` | `yes` | UFW manages IPv6 traffic. |
| `DEFAULT_INPUT_POLICY` | `DROP` | Incoming traffic is dropped by default. |
| `DEFAULT_OUTPUT_POLICY` | `ACCEPT` | Outgoing traffic is allowed by default. |
| `DEFAULT_FORWARD_POLICY` | `DROP` | Forwarded traffic is dropped by default. |
| `DEFAULT_APPLICATION_POLICY` | `SKIP` | Unmatched application-profile traffic is skipped by the default application policy. |
| `MANAGE_BUILTINS` | `no` | UFW does not manage all built-in firewall chains. |

### Important security concepts

**DROP:** Discards a packet without sending a rejection response.

**REJECT:** Blocks a packet and sends a rejection response.

The `IPV6=yes` setting explains why UFW created separate IPv6 firewall rules.

## 15. Inspecting Saved IPv4 Firewall Rules

### Command

```bash
sudo cat /etc/ufw/user.rules
```

### Important actual output

```text
### RULES ###

### tuple ### allow tcp 22 0.0.0.0/0 any 0.0.0.0/0 in
-A ufw-user-input -p tcp --dport 22 -j ACCEPT

### tuple ### allow tcp 80 0.0.0.0/0 any 0.0.0.0/0 in
-A ufw-user-input -p tcp --dport 80 -j ACCEPT

### tuple ### allow any 443 0.0.0.0/0 any 0.0.0.0/0 in
-A ufw-user-input -p tcp --dport 443 -j ACCEPT
-A ufw-user-input -p udp --dport 443 -j ACCEPT
```

### Explanation

This file shows how UFW translates simple firewall commands into lower-level firewall rules.

For example:

```text
-A ufw-user-input -p tcp --dport 22 -j ACCEPT
```

Meaning:

- `-A`: Append a rule.
- `ufw-user-input`: Incoming user-defined firewall chain.
- `-p tcp`: Match TCP traffic.
- `--dport 22`: Match destination port 22.
- `-j ACCEPT`: Allow matching traffic.

The HTTPS rules contain both TCP and UDP port 443.

The file also contains logging and rate-limiting rules, including the prefixes:

```text
[UFW BLOCK]
[UFW ALLOW]
[UFW LIMIT BLOCK]
```

These help identify firewall events in logs.

## 16. Inspecting Saved IPv6 Firewall Rules

### Command

```bash
sudo cat /etc/ufw/user6.rules
```

### Important actual output

```text
### RULES ###

### tuple ### allow tcp 22 ::/0 any ::/0 in
-A ufw6-user-input -p tcp --dport 22 -j ACCEPT

### tuple ### allow tcp 80 ::/0 any ::/0 in
-A ufw6-user-input -p tcp --dport 80 -j ACCEPT

### tuple ### allow any 443 ::/0 any ::/0 in
-A ufw6-user-input -p tcp --dport 443 -j ACCEPT
-A ufw6-user-input -p udp --dport 443 -j ACCEPT
```

### Explanation

The IPv6 configuration contains equivalent rules for SSH, HTTP, and HTTPS.

The difference is the address family:

- `user.rules`: IPv4 firewall rules.
- `user6.rules`: IPv6 firewall rules.

Both configurations also contain logging and rate-limiting rules.

**Screenshot**
![``](/screenshots/ipv4_firewall_rules.png)

![``](/screenshots/ipv6_firewall_rules.png)

## 17. Verifying the UFW Systemd Service

### Command

```bash
sudo systemctl status ufw
```

### Actual output

```text
ufw.service - Uncomplicated firewall

Loaded: loaded (/usr/lib/systemd/system/ufw.service; enabled; preset: enabled)

Active: active (exited)

Process: 842 ExecStart=/usr/lib/ufw/ufw-init start quiet
(code=exited, status=0/SUCCESS)
```

### Explanation

The output confirms:

- `loaded`: systemd found the UFW service definition.
- `enabled`: The service is configured to start automatically.
- `active (exited)`: The startup process completed successfully.
- `status=0/SUCCESS`: UFW initialization succeeded.

`active (exited)` is normal for UFW. It applies firewall rules to the kernel and does not need to remain running as a continuously active daemon.

**Screenshot**
![``](/screenshots/ufw_systemd_service.png)

## 18. Final Firewall Verification

### Command

```bash
sudo ufw status
```

### Actual output

```text
Status: active

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW       Anywhere
80/tcp                     ALLOW       Anywhere
443                        ALLOW       Anywhere
22/tcp (v6)                ALLOW       Anywhere (v6)
80/tcp (v6)                ALLOW       Anywhere (v6)
443 (v6)                   ALLOW       Anywhere (v6)
```

### Final observations

Ubuntu Server firewall is active and contains six rules covering three services over IPv4 and IPv6.

| Service | Port | IPv4 | IPv6 |
|---|---|---|---|
| SSH | 22/TCP | Allowed | Allowed |
| HTTP | 80/TCP | Allowed | Allowed |
| HTTPS | 443 | Allowed | Allowed |

The default incoming policy is deny, while outgoing traffic is allowed.

**Security observation:** SSH is currently allowed from any source address. In a production environment, restricting SSH access to trusted management addresses or networks would improve security.

### Practical Security Importance

A firewall is an essential part of server security.

It helps administrators control network access, reduce unnecessary exposure, and protect services from unwanted connections.

Understanding firewall rules is also important for cybersecurity professionals because firewall configuration is part of network defense and access control.

