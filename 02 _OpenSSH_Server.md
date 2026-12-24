# Chapters 02 : OpenSSH Server, SSH Key-Based Authentication and SSH Hardening

## Objective

The objective of this chapter was to install, verify and configure the OpenSSH server on Ubuntu Server. This allows the server to be administered remotely from another computer using the Secure Shell (SSH) protocol. Remote administration is one of the most common methods used by Linux system administrators, cloud engineers and cybersecurity professionals to securely manage Linux servers without requiring physical access or a graphical desktop environment.

## 1. Introduction

This document covers three related chapters of the Ubuntu Server Administration and Linux Services Lab:

- **OpenSSH Server**
- **SSH Key-Based Authentication**
- **SSH Hardening**

The practical work focused on configuring a remote SSH connection between two Ubuntu virtual machines, setting up Ed25519 key-based authentication, and strengthening the SSH server's authentication security.

---

#  OpenSSH Server

## 2. Introduction to OpenSSH

OpenSSH is a collection of tools that allows users to securely access and manage computers over a network.

SSH stands for **Secure Shell**. It provides an encrypted connection between a client and a remote server.

In this lab, the Ubuntu client connects to the Ubuntu Server using SSH.

### Important SSH terminology

| Term | Explanation |
|---|---|
| SSH | Secure protocol for remote access |
| SSH client | Computer initiating the connection |
| SSH server | Computer accepting the connection |
| sshd | SSH server daemon that handles incoming connections |
| Port 22 | Default SSH network port |
| TCP | Network protocol used by SSH |
| Encryption | Protects information exchanged during communication |

## 3. Verify the SSH service

The first step was to check whether the SSH server service was running.

Command:

```bash
sudo systemctl status ssh
```
### Explanation

- `systemctl` manages system services.
- `status` displays the current service state.
- `ssh` identifies the SSH service.
- `active (running)` means the SSH server is currently working.
- `enabled` means the service is configured to start automatically during system boot.
- `sshd` is the background process responsible for handling SSH connections.
- `disabled`	The service is not directly enabled to start automatically at boot.
- `preset: enabled`	Ubuntu's default service preset recommends enabling it.

**Screenshot**
![``](/screenshots/ssh_service_status.png)



## 4. Check whether SSH starts automatically

Command:

```bash
systemctl is-enabled ssh
```

Result:

```text
disabled
```

### Explanation

The result confirms that SSH is disabled to start automatically when Ubuntu boots.

This is important to be enabled because a server should remain accessible after a restart without requiring an administrator to start SSH manually.

## 5. Check listening network ports

Command:

```bash
sudo ss -tulpn
```

The output showed SSH listening on:

```text
0.0.0.0:22
[::]:22
```

### Explanation

The `ss` command displays network sockets.

- `-t`: displays TCP sockets.
- `-u`: displays UDP sockets.
- `-l`: displays listening sockets.
- `-p`: displays associated processes.
- `-n`: displays numeric addresses and port numbers.

The address `0.0.0.0` means SSH listens on all available IPv4 interfaces. The address `::` means it listens on all available IPv6 interfaces.

Port `22` is the default SSH port.

**Screenshot**
![``](/screenshots/ssh_listening_port.png)

## 6. Inspect the SSH configuration

The main SSH configuration file is:

```text
/etc/ssh/sshd_config
```

Command:

```bash
sudo cat /etc/ssh/sshd_config
```

The configuration included:

```text
Include /etc/ssh/sshd_config.d/*.conf
#Port 22
#PermitRootLogin prohibit-password
#PubkeyAuthentication yes
#PasswordAuthentication yes
KbdInteractiveAuthentication no
UsePAM yes
```

### Explanation

The main configuration file controls how the SSH server behaves.

Some important settings:

- `Include`: loads additional SSH configuration files.
- `Port`: specifies the SSH listening port. The default is 22 when no other value overrides it.
- `PermitRootLogin`: controls direct SSH login as root.
- `PubkeyAuthentication`: controls public-key authentication.
- `PasswordAuthentication`: controls password-based SSH authentication.
- `KbdInteractiveAuthentication`: controls keyboard-interactive authentication.
- `UsePAM`: enables integration with Linux Pluggable Authentication Modules.

A line beginning with `#` is commented out. It is not an active setting.

## 7. Inspect additional SSH configuration files

Command:

```bash
ls -l /etc/ssh/sshd_config.d/
```

The directory contained:

```text
50-cloud-init.conf
```

The file was inspected using:

```bash
sudo cat /etc/ssh/sshd_config.d/50-cloud-init.conf
```

Its content was:

```text
PasswordAuthentication yes
```

This setting explicitly enabled password authentication.

To verify the effective setting, the following command was used:

```bash
sudo sshd -T | grep -i passwordauthentication
```

Result:

```text
passwordauthentication yes
```

### Explanation

`sshd -T` displays the effective SSH server configuration after processing the configuration files.

This is more reliable than inspecting only one configuration file because SSH settings can come from included files as well as the main file.

**Screenshot**
![``](/screenshots/ssh_configuration_files.png)

## 8. Check the OpenSSH version

Command:

```bash
ssh -V
```

Result:

```text
OpenSSH_10.2p1 Ubuntu-2ubuntu3.8, OpenSSL 3.5.5 27 Jan 2026
```

### Explanation

This command displays the installed OpenSSH client version on the server.

OpenSSH handles SSH communication and authentication. OpenSSL is a separate cryptographic software library used by many applications.

A version number alone does not determine whether software is vulnerable. Distribution security updates may include fixes without changing the upstream version number.

## 9. Test remote SSH connectivity

The SSH connection was tested from the separate Ubuntu client virtual machine.

Command, executed on the client:

```bash
ssh slt16@192.168.40.161
```

The connection succeeded and opened a remote shell on `ubuntu-server`.

The SSH server recorded the successful login from the client address `192.168.1.10`.

### Explanation

The command follows this format:

```text
ssh username@server-ip-address
```

In this lab:

- `slt16` is the account on the server.
- `192.168.40.161` is the server IP address.

A successful connection confirms that the client can reach the server and that SSH authentication is working.

**Screenshot**
![``](/screenshots/successful_initial_ssh_connection.png)

---

# SSH Key-Based Authentication

## 10. Introduction to SSH key-based authentication

SSH supports authentication using a cryptographic key pair.

A key pair contains two related keys:

1. **Private key:** stays on the client and must be kept secret.
2. **Public key:** is installed on the server and can be shared.

During authentication, the server checks whether the client possesses the private key corresponding to an authorized public key.

This provides a secure alternative to entering the server account password for every SSH connection.

### Important terminology

| Term | Explanation |
|---|---|
| Key pair | A related private key and public key |
| Private key | Secret key stored on the client |
| Public key | Key installed on the server |
| authorized_keys | Server file listing permitted public keys |
| Passphrase | Protects the private key on the client |
| Ed25519 | Modern public-key cryptographic algorithm |
| known_hosts | Client file used to recognize previously trusted servers |

**Important distinction:** `authorized_keys` and `known_hosts` serve different purposes. The first controls which client keys may access a server account. The second helps the client verify the identity of a server.

## 11. Check the client's SSH directory

On the Ubuntu client, the SSH directory was inspected:

```bash
ls -la ~/.ssh/
```

Initially, it contained:

```text
known_hosts
known_hosts.old
```

There was no existing identity key pair in that directory.

The `known_hosts` file stores information about servers the client has previously connected to.

## 12. Generate an Ed25519 key pair

The following command was executed on the Ubuntu client:

```bash
ssh-keygen -t ed25519 -C "slt16@ubuntu-server"
```

### Explanation

- `ssh-keygen` generates SSH keys.
- `-t ed25519` selects the Ed25519 algorithm.
- `-C` adds a comment to identify the key.

The default key location was accepted:

```text
/home/silento/.ssh/id_ed25519
```

A passphrase was also configured to protect the private key.

The generated files were checked using:

```bash
ls -l ~/.ssh/id_ed25519*
```

Result:

```text
-rw------- 1 silento silento 464 /home/silento/.ssh/id_ed25519
-rw-r--r-- 1 silento silento 101 /home/silento/.ssh/id_ed25519.pub
```

### Explanation

| File | Purpose |
|---|---|
| id_ed25519 | Private key |
| id_ed25519.pub | Public key |

The private key had permissions `600`, meaning only its owner can read and write it.

The public key had permissions `644`, meaning the owner can read and write it while other users can read it.

The private key must never be shared with other people or copied to the SSH server.

**Screenshot**
![``](/screenshots/ssh_key_generation.png)

## 13. Copy the public key to the SSH server

The public key was transferred from the Ubuntu client to the Ubuntu Server.

Command, executed on the client:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub slt16@192.168.40.161
```

The command requested the server account password for the initial installation.

Result:

```text
INFO: Source of key(s) to be installed: "/home/silento/.ssh/id_ed25519.pub"

1 key(s) remain to be installed

Number of key(s) added: 1
```

### Explanation

`ssh-copy-id` automates the process of installing a client's public key on a remote server.

The public key was added to:

```text
/home/slt16/.ssh/authorized_keys
```

After this step, the server could recognize the client's public key during SSH authentication.

The private key remained on the client.

**Screenshot**
![``](/screenshots/ssh_copy_id.png)

## 14. Test key-based authentication

The connection was tested again from the Ubuntu client:

```bash
ssh slt16@192.168.40.161
```

The SSH client requested the private-key passphrase and successfully logged into the server.

### Explanation

The passphrase protects the private key locally. It is not the same as the server account password.

The passphrase unlocks the private key so the SSH client can use it for authentication.

Successful login demonstrated that the server accepted the public key.

**Screenshot**
![``](/screenshots/successful_key_based_login_1.png)

![``](/screenshots/successful_key_based_login_2.png)
## 15. Verify key-based authentication using verbose mode

To examine the authentication process in more detail, the following command was executed:

```bash
ssh -v slt16@192.168.40.161
```

The output included:

```text
Server host key: ssh-ed25519 SHA256:...

Host '192.168.40.161' is known and matches the ED25519 host key.

Offering public key: /home/silento/.ssh/id_ed25519

Server accepts key: /home/silento/.ssh/id_ed25519

Authenticated to 192.168.40.161 using "publickey".
```

### Explanation

The `-v` option enables verbose output.

It displays additional information about the SSH connection and authentication process.

Important messages:

- `Host ... is known and matches`: the client recognizes the server's host key.
- `Offering public key`: the client offers its public-key identity for authentication.
- `Server accepts key`: the server accepts the offered key.
- `Authenticated ... using "publickey"`: authentication succeeded using the public key.

This confirmed that Ed25519 key-based authentication was functioning correctly.

**Screenshot**
![``](/screenshots/verbose_ssh_authentication.png)

## 16. Test public-key authentication without password fallback

Before disabling password authentication on the server, a separate test was performed.

Command, executed on the client:

```bash
ssh -o PreferredAuthentications=publickey -o PasswordAuthentication=no slt16@192.168.40.161
```

The connection succeeded.

### Explanation

- `PreferredAuthentications=publickey` prioritizes public-key authentication.
- `PasswordAuthentication=no` prevents password fallback for this particular client connection.

This command did not change the server's configuration. It only controlled the authentication methods used during that test.

The successful connection confirmed that the client could access the server using its SSH key without relying on password authentication.

**Screenshot**
![``](/screenshots/key_only_authentication_test.png)

---

# SSH Hardening

## 17. Introduction to SSH hardening

SSH hardening means applying security settings to reduce the risk of unauthorized remote access.

The main objectives in this part were:

- Disable direct root login through SSH.
- Keep public-key authentication enabled.
- Disable password-based SSH authentication.
- Validate the configuration before restarting the service.
- Test that legitimate key-based access still works.
- Confirm that password-only access is rejected.

## 18. Back up the SSH configuration

Before making changes, the main SSH configuration file was backed up.

Command:

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.backup
```

The backup was verified using:

```bash
ls -l /etc/ssh/sshd_config*
```

### Explanation

- `cp` copies files.
- `sudo` runs the command with administrative privileges.
- The original file remains unchanged.
- The backup provides a recovery copy if the main configuration needs to be restored.

The backup file was:

```text
/etc/ssh/sshd_config.backup
```

## 19. Review existing security settings

The following command was used:

```bash
grep -E "^(#)?(PermitRootLogin|PasswordAuthentication|PubkeyAuthentication)" /etc/ssh/sshd_config
```

Result:

```text
#PermitRootLogin prohibit-password
#PubkeyAuthentication yes
#PasswordAuthentication yes
```

### Explanation

The `#` character indicates that these lines were commented out in the main configuration file.

The actual effective settings could also be influenced by the additional configuration file:

```text
/etc/ssh/sshd_config.d/50-cloud-init.conf
```

This file previously contained:

```text
PasswordAuthentication yes
```

Therefore, it was necessary to check the effective configuration instead of relying only on the main file.

## 20. Create a dedicated SSH hardening configuration

Rather than editing the main configuration file, a separate configuration file was created:

```bash
sudo nano /etc/ssh/sshd_config.d/00-hardening.conf
```

The following settings were added:

```text
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
```

### Explanation

**PermitRootLogin no**

Prevents direct SSH login using the root account.

An administrator can instead log in using a normal account and use `sudo` when administrative privileges are needed.

**PubkeyAuthentication yes**

Keeps public-key authentication enabled.

This allows authorized users to authenticate using their SSH key pairs.

**PasswordAuthentication no**

Disables password-based SSH authentication.

Users must use an enabled alternative authentication method, such as public-key authentication.

### Why use 00-hardening.conf?

The SSH configuration directory uses included configuration files.

The `00-hardening.conf` filename places this file before `50-cloud-init.conf` in the usual lexical processing order. OpenSSH generally uses the first obtained value for a configuration option.

The effective settings must still be verified using `sshd -T`.

**Screenshot**
![``](/screenshots/ssh_hardening_configuration.png)

## 21. Validate the SSH configuration syntax

Before restarting the SSH service, the configuration was checked:

```bash
sudo sshd -t
```

Result:

```text
No output
```

### Explanation

The `-t` option checks the SSH server configuration for syntax errors.

No output means the configuration passed this syntax check.

This is an important step because an invalid SSH configuration can prevent the server from accepting new connections.

## 22. Verify the effective security settings

The following command was executed:

```bash
sudo sshd -T | grep -E "permitrootlogin|pubkeyauthentication|passwordauthentication"
```

Actual result:

```text
permitrootlogin no
pubkeyauthentication yes
passwordauthentication no
```

### Explanation

This confirmed that the hardening settings were active in the effective SSH configuration.

| Setting | Effective value | Security result |
|---|---|---|
| PermitRootLogin | no | Direct root SSH login disabled |
| PubkeyAuthentication | yes | Public-key authentication enabled |
| PasswordAuthentication | no | Password-based SSH authentication disabled |

This verification was especially important because the earlier cloud-init configuration explicitly enabled password authentication.

**Screenshot**
![``](/screenshots/effective_ssh_hardening_settings.png)

## 23. Restart the SSH service

After confirming the configuration, the SSH service was restarted:

```bash
sudo systemctl restart ssh
```

The command completed without reporting an error.

### Explanation

Restarting the service makes the new configuration take effect.

The syntax and effective settings had already been checked before this step.

## 24. Verify the SSH service after hardening

Command:

```bash
sudo systemctl status ssh
```

Actual result included:

```text
Loaded: loaded (/usr/lib/systemd/system/ssh.service; enabled)

Active: active (running)

Process: ... ExecStartPre=/usr/sbin/sshd -t (code=exited, status=0/SUCCESS)

Main PID: ... (sshd)

Server listening on 0.0.0.0 port 22.
Server listening on :: port 22.
```

### Explanation

The result confirmed:

- The SSH service remained active.
- The service remained enabled.
- The configuration syntax check succeeded.
- The SSH server continued listening on port 22.

This demonstrated that the hardening configuration did not prevent the SSH service from starting.

**Screenshot**
![``](/screenshots/ssh_service_after_hardening.png)

## 25. Test key-based login after hardening

The Ubuntu client was used to test SSH connectivity again:

```bash
ssh slt16@192.168.40.161
```

The login succeeded using the previously configured Ed25519 key.

### Explanation

This was an important security verification.

Disabling password authentication should not prevent authorized users from connecting through public-key authentication.

The successful connection demonstrated that legitimate remote access was preserved.

**Screenshot**
![``](/screenshots/successful_ssh_login_after_hardening.png)

## 26. Test that password authentication is rejected

Finally, a test was performed to confirm that password-only authentication was no longer accepted.

First, the current SSH session was closed:

```bash
exit
```

Then the following command was executed on the Ubuntu client:

```bash
ssh -o PreferredAuthentications=password -o PubkeyAuthentication=no slt16@192.168.40.161
```

Actual result:

```text
slt16@192.168.40.161: Permission denied (publickey).
```

### Explanation

The command explicitly requested password authentication and disabled public-key authentication for that connection.

The server rejected the attempt.

The message:

```text
Permission denied (publickey).
```

confirmed that password-only SSH authentication was not accepted and that public-key authentication was the permitted authentication method for this test.

**Screenshot**
![``](/screenshots/password_authentication_rejected.png)

---


## 27. Conclusion

This practical exercise demonstrated how to install, inspect, configure and secure remote SSH access on Ubuntu Server.

First, the OpenSSH service was verified and tested to establish remote connectivity.

Next, an Ed25519 key pair was generated on the Ubuntu client. The public key was installed on the server, and successful key-based authentication was verified.

Finally, the SSH server was hardened by disabling direct root login and password-based authentication while keeping public-key authentication enabled.

The final tests confirmed that authorized key-based access continued to work and password-only authentication was rejected.

**Overall outcome:** The Ubuntu Server now uses SSH public-key authentication as its configured remote login method, with direct root login and password-based SSH authentication disabled.

---
