# Chapter 04 : Systemd and Service Management

## Objective

This chapter demonstrates how to manage Linux services using systemd. The exercises include listing running services, checking service status, restarting services, enabling services at boot, reviewing service logs and identifying failed services.

## 1. Introduction

### 1.1 What is systemd?

Systemd is the system and service manager used by Ubuntu. It is responsible for starting and managing services and other system components during boot and while the operating system is running.

In simple terms, systemd helps the server start, run, monitor, and stop background services.

Examples of services include:

- SSH: Allows remote server administration.
- Cron: Runs scheduled tasks.
- Chrony: Synchronizes system time.
- Systemd-networkd: Manages network configuration.
- Systemd-resolved: Handles DNS resolution.

### 1.2 What is systemctl?

`systemctl` is the command-line tool used to communicate with systemd.

It allows administrators to:
- Start and stop services.
- Restart and reload services.
- Enable or disable services at boot.
- Check service status.
- Inspect systemd units and targets.

---

## 2. Checking the systemd version

Command:

```bash
systemctl --version
```

Observed result:

```text
systemd 259 (259.5-0ubuntu3.4)
```

The output also displayed compiled features, marked with `+` or `-`.

- `+` means the feature is included in the systemd build.
- `-` means the feature is not included in that build.

**Explanation:**

This command identifies the installed systemd version. It helps administrators understand which systemd implementation and features are available.

**Screenshot**
![``](/screenshots/systemd_version.png)

---

## 3. Checking the overall systemd status

Command:

```bash
systemctl status
```

Observed result:

```text
● ubuntu-server
    State: running
    Units: 473 loaded (incl. loaded aliases)
     Jobs: 0 queued
   Failed: 0 units
   systemd: 259.5-0ubuntu3.4
   Tainted: unmerged-bin
```

**Explanation:**

This command displays the general state of the systemd manager and a tree of running system components.

Important fields:

- `State: running`: The system is operating normally according to systemd.
- `Units: 473 loaded`: Systemd has loaded 473 units, including aliases.
- `Jobs: 0 queued`: No pending systemd jobs at the time of inspection.
- `Failed: 0 units`: No failed units were reported.
- `Tainted: unmerged-bin`: A systemd diagnostic flag concerning the system's filesystem layout. It does not mean a service has failed.

**Technical explanation:**

Systemd maintains a dependency-based hierarchy of units. The status command provides an overview of the manager and its control groups.

---

## 4. Listing running services

Command:

```bash
systemctl list-units --type=service --state=running
```

The command displayed 23 running services.

Important services identified included:

| Service | Purpose |
|---|---|
| `ssh.service` | Provides remote SSH access. |
| `cron.service` | Executes scheduled tasks. |
| `chrony.service` | Synchronizes system time. |
| `systemd-networkd.service` | Manages network interfaces. |
| `systemd-resolved.service` | Handles DNS resolution. |
| `systemd-journald.service` | Collects system logs. |
| `rsyslog.service` | Provides system logging. |
| `open-vm-tools.service` | Provides VMware integration. |
| `systemd-logind.service` | Manages user logins and sessions. |

**Explanation:**

This command lists services that are currently loaded and running.

It is useful when checking whether important server services are operational.

**Screenshot**
![``](/screenshots/running_services.png)

---

## 5. Inspecting the SSH service

Command:

```bash
systemctl status ssh
```

Observed result:

```text
● ssh.service - OpenBSD Secure Shell server
     Loaded: loaded (/usr/lib/systemd/system/ssh.service; enabled; preset: enabled)
     Active: active (running)
     TriggeredBy: ● ssh.socket
    Process: 1116 ExecStartPre=/usr/sbin/sshd -t (code=exited, status=0/SUCCESS)
   Main PID: 1148 (sshd)
```

The service logs also showed:

```text
Server listening on 0.0.0.0 port 22.
Server listening on :: port 22.
Accepted publickey for slt16 from 192.168.1.10
```

**Explanation:**

The SSH service was successfully loaded and running.

Important fields:

- `Loaded`: Shows that systemd found and loaded the service unit.
- `enabled`: Indicates that the service is configured for automatic startup.
- `active (running)`: Indicates that the service is currently running.
- `Main PID`: Identifies the main SSH daemon process.
- `ExecStartPre`: Runs a configuration validation command before starting SSH.
- `TriggeredBy`: Shows the socket unit associated with SSH.

The logs confirmed that the server was listening on port 22 and had accepted a public-key login from the client VM.

**Technical explanation:**

The SSH daemon (`sshd`) listens for incoming SSH connections and authenticates users according to its security configuration.

**Screenshot**
![``](/screenshots/ssh%20_service_status.png)

---

## 6. Checking whether a service is enabled

Command:

```bash
systemctl is-enabled ssh
```

Observed result:

```text
enabled
```

**Explanation:**

This command checks whether SSH is configured to start automatically during system boot.

The result `enabled` confirms that SSH is enabled.

Important distinction:

- Enabled means configured for automatic startup.
- Active means currently running.

A service can be enabled but inactive, or active but disabled.

---

## 7. Checking whether a service is active

Command:

```bash
systemctl is-active ssh
```

Observed result:

```text
active
```

**Explanation:**

This command checks the current runtime state of a service.

The result `active` confirms that SSH is currently running.

Unlike `is-enabled`, this command does not check whether the service starts automatically after a reboot.

---

## 8. Listing all loaded services

Command:

```bash
systemctl list-units --type=service --all
```

This command displayed active and inactive service units.

Examples observed included:

- `chrony.service`: Active and running.
- `cron.service`: Active and running.
- `apparmor.service`: Active and exited.
- `apt-daily.service`: Inactive and dead.
- `fstrim.service`: Inactive and dead.
- `auditd.service`: Not found.

**Understanding the service states:**

| State | Meaning |
|---|---|
| `active (running)` | The service is currently running. |
| `active (exited)` | A service task completed successfully and exited. |
| `inactive (dead)` | The service is not currently running. |
| `not-found` | Systemd cannot find the unit definition. |

An inactive service is not necessarily broken. Some services only run when scheduled or requested.

Likewise, `active (exited)` is normal for services that perform a task and then terminate.

**Screenshot**
![``](/screenshots/all_loaded_services.png)

---

## 9. Inspecting the Cron service

Cron is a background service responsible for executing scheduled tasks.

Command:

```bash
systemctl status cron
```

Observed result:

```text
● cron.service - Regular background program processing daemon
     Loaded: loaded (/usr/lib/systemd/system/cron.service; enabled; preset: enabled)
     Active: active (running)
   Main PID: 1364 (cron)
      Tasks: 1
     Memory: 508K
```

The logs also displayed:

```text
cron.service: Referenced but unset environment variable evaluates to an empty string: EXTRA_OPTS
```

**Explanation:**

Cron was successfully loaded and running.

The `EXTRA_OPTS` message is a warning about an unset environment variable referenced by the service configuration. It did not prevent cron from starting.

The service remained operational.

**Technical explanation:**

Cron runs in the background and checks scheduled task definitions. These can be configured through user crontabs and system-wide cron directories.

**Screenshot**
![``](/screenshots/cron_service_status.png)

---

## 10. Stopping a service

To understand service management, we temporarily stopped cron.

Command:

```bash
sudo systemctl stop cron
```

then checked the service:

```bash
systemctl status cron
```

Observed result:

```text
○ cron.service - Regular background program processing daemon
     Loaded: loaded (/usr/lib/systemd/system/cron.service; enabled; preset: enabled)
     Active: inactive (dead)
```

The logs confirmed:

```text
Stopping cron.service...
cron.service: Deactivated successfully.
Stopped cron.service.
```

**Explanation:**

The service changed from `active (running)` to `inactive (dead)`.

This demonstrates that `systemctl stop` stops a running service.

Notice that the service remained `enabled`.

Stopping a service does not disable its automatic startup configuration.

**Screenshot**
![``](/screenshots/stopped_cron_service.png)

---

## 11. Starting a service

After stopping cron, we started it again.

Command:

```bash
sudo systemctl start cron
```

verified the result using:

```bash
systemctl status cron
```

Observed result:

```text
● cron.service - Regular background program processing daemon
     Loaded: loaded (/usr/lib/systemd/system/cron.service; enabled; preset: enabled)
     Active: active (running)
   Main PID: 2155 (cron)
```

**Explanation:**

The service returned to the `active (running)` state.

The `start` command starts a service without changing its boot enablement setting.

**Screenshot**
![``](/screenshots/started_cron_service.png)

---

## 12. Checking whether a service supports reload

Command:

```bash
systemctl show cron -p CanReload
```

Observed result:

```text
CanReload=no
```

**Explanation:**

This means cron does not advertise support for reloading its configuration through the systemd reload operation.

A restart may be required when a service-level restart is needed to apply configuration changes.

also checked SSH:

```bash
systemctl show ssh -p CanReload
```

Observed result:

```text
CanReload=yes
```

This confirms that SSH supports reloading through systemd.

**Difference between reload and restart:**

- `reload`: Asks a service to reload its configuration without a full service restart.
- `restart`: Stops and starts the service again.
- `reload-or-restart`: Reloads when supported; otherwise restarts.

Not every configuration change can be applied through reload.

---

## 13. Understanding SSH reload configuration

Command:

```bash
systemctl cat ssh
```

Important configuration lines:

```ini
[Service]
ExecStartPre=/usr/sbin/sshd -t
ExecStart=/usr/sbin/sshd -D $SSHD_OPTS
ExecReload=/usr/sbin/sshd -t
ExecReload=/bin/kill -HUP $MAINPID
```

**Explanation:**

- `ExecStartPre`: Validates SSH configuration before startup.
- `ExecStart`: Starts the SSH daemon.
- First `ExecReload`: Checks the SSH configuration syntax.
- Second `ExecReload`: Sends the `SIGHUP` signal to the main SSH daemon process.

The `SIGHUP` signal tells SSH to reload its configuration.

Before changing SSH configuration, it is important to validate it:

```bash
sudo sshd -t
```

No output indicates that the configuration passed the syntax check.

**Security note:**

SSH is essential for remote administration. Always maintain an existing working connection or another recovery method when changing SSH configuration.

**Screenshot**
![``](/screenshots/ssh_service_unit_configuration.png)

---

## 14. Checking service properties

Command:

```bash
systemctl show cron
```

This command displayed detailed properties of the Cron service.

Important properties observed:

```text
Id=cron.service
Names=cron.service
Requires=sysinit.target system.slice
WantedBy=multi-user.target
Description=Regular background processing daemon
LoadState=loaded
ActiveState=active
SubState=running
FragmentPath=/usr/lib/systemd/system/cron.service
UnitFileState=enabled
UnitFilePreset=enabled
CanStart=yes
CanStop=yes
CanReload=no
NeedDaemonReload=no
```

**Explanation:**

- `Id`: Internal unit name.
- `Requires`: Units required by cron.
- `WantedBy`: Target associated with its boot enablement.
- `ActiveState`: General runtime state.
- `SubState`: More detailed runtime state.
- `FragmentPath`: Location of the service unit file.
- `UnitFileState`: Current enablement state.
- `CanStart`: Indicates whether systemd permits starting the unit.
- `CanStop`: Indicates whether systemd permits stopping it.
- `CanReload`: Indicates whether systemd supports reloading it.
- `NeedDaemonReload`: Indicates whether systemd needs to reload unit definitions.

**Technical explanation:**

`systemctl show` exposes systemd's internal properties for a unit. It is useful for troubleshooting and understanding dependencies and service behavior.

**Screenshot**
![``](/screenshots/cron_service_properties.png)

---

## 15. Inspecting service logs with journalctl

Systemd uses the journal to collect logs from services and other system components.

To display all available Cron service logs:

```bash
sudo journalctl -u cron
```

The output included:

- Cron service startup events.
- Cron service stop events.
- The `EXTRA_OPTS` warning.
- Scheduled maintenance tasks.
- Hourly cron jobs.
- PAM session events.

**Explanation:**

The `-u` option filters journal entries by unit.

This makes it easier to investigate a specific service instead of reading the entire system log.

**Screenshot**
![``](/screenshots/cron_service_logs.png)


### 15.1 Displaying the latest log entries

Command:

```bash
sudo journalctl -u cron -n 10
```

**Explanation:**

The `-n 10` option displays the latest ten journal entries for cron.

The output showed service startup information and scheduled jobs, including hourly maintenance tasks.

### 15.2 Displaying logs from the current boot

Command:

```bash
sudo journalctl -u cron -b
```

**Explanation:**

The `-b` option filters the logs to the current system boot.

Our output showed cron starting, stopping, restarting, and executing scheduled tasks during the current boot.

This is useful when troubleshooting a service after a reboot.

**Screenshot**
![``](/screenshots/cron_service_logs_1.png)

---

## 16. Checking failed systemd units

Command:

```bash
systemctl --failed
```

Observed result:

```text
0 loaded units listed.
```

**Explanation:**

This confirms that systemd did not report any currently failed units.

A failed unit may indicate that a service could not start or encountered an error during execution.

Checking failed units is an important system administration and troubleshooting practice.

**Screenshot**
![``](/screenshots/failed_systemd_units.png)

---

## 17. Checking the overall system state

Command:

```bash
systemctl is-system-running
```

Observed result:

```text
running
```

**Explanation:**

The result `running` indicates that systemd considers the system to be operating normally.

Other possible results include:

- `degraded`: One or more units have failed.
- `maintenance`: The system is in a maintenance state.
- `starting`: The system is still starting.
- `stopping`: The system is shutting down.

---

## 18. Understanding service dependencies

Systemd units can depend on other units.

To inspect the dependencies of cron:

```bash
systemctl list-dependencies cron
```

The output showed:

```text
cron.service
● ├─system.slice
● └─sysinit.target
```

The dependency tree continued with units required by the system initialization target.

**Explanation:**

- `system.slice`: Contains system services.
- `sysinit.target`: Represents an important system initialization milestone.
- `●`: Indicates an active unit.
- `○`: Indicates an inactive unit.

This command helps administrators understand which units are involved in starting a service.

### 18.1 Checking reverse dependencies

Command:

```bash
systemctl list-dependencies --reverse cron
```

Observed result:

```text
cron.service
● └─multi-user.target
●   └─graphical.target
```

**Explanation:**

Reverse dependencies show which units depend on the selected unit.

In this case:

- `multi-user.target` includes cron.
- `graphical.target` includes `multi-user.target`.

This helps explain how cron fits into the system's boot process.

**Screenshot 15: Cron dependencies**
![``](/screenshots/cron_dependencies.png)

![``](/screenshots/cron_dependencies_1.png)

---

## 19. Understanding systemd targets

A systemd target groups other units together to represent a system state or boot milestone.

To check the default target:

```bash
systemctl get-default
```

Observed result:

```text
graphical.target
```

**Explanation:**

The server's default boot target is `graphical.target`.

This means systemd is configured to reach the graphical operating mode during normal boot.

It does not necessarily mean that a graphical desktop or display manager is running.

### 19.1 Inspecting the active targets

Command:

```bash
systemctl list-units --type=target
```

The output showed 29 active targets.

Important examples included:

| Target | Purpose |
|---|---|
| `basic.target` | Basic system initialization. |
| `sysinit.target` | System initialization milestone. |
| `local-fs.target` | Local filesystems are ready. |
| `network.target` | Network initialization milestone. |
| `network-online.target` | Network-online milestone. |
| `multi-user.target` | Normal multi-user operation. |
| `graphical.target` | Graphical operating mode. |
| `timers.target` | Groups systemd timer units. |

### 19.2 Listing active and inactive targets

Command:

```bash
systemctl list-units --type=target --all
```

The output showed both active and inactive targets.

Examples of inactive targets included:

- `emergency.target`
- `rescue.target`
- `reboot.target`
- `poweroff.target`
- `hibernate.target`
- `halt.target`

**Explanation:**

Inactive targets are not necessarily errors.

For example, `reboot.target` is normally inactive because the server is not currently rebooting.

Our server had the following important targets active:

- `multi-user.target`
- `graphical.target`
- `network.target`
- `network-online.target`

### 19.3 Inspecting multi-user.target

Command:

```bash
systemctl cat multi-user.target
```

Important configuration:

```ini
[Unit]
Description=Multi-User System
Requires=basic.target
Conflicts=rescue.service rescue.target
After=basic.target rescue.service rescue.target
AllowIsolate=yes
```

**Explanation:**

- `Description`: Identifies the target.
- `Requires=basic.target`: Requires basic system initialization.
- `Conflicts`: Defines units that cannot operate alongside this target.
- `After`: Defines startup ordering.
- `AllowIsolate=yes`: Allows systemd to switch directly to this target using isolation.

`Requires` defines a dependency, while `After` defines ordering. They are not interchangeable.

### 19.4 Inspecting graphical.target

Command:

```bash
systemctl cat graphical.target
```

Important configuration:

```ini
[Unit]
Description=Graphical Interface
Documentation=man:systemd.special(7)
Requires=multi-user.target
Wants=display-manager.service
Conflicts=rescue.service rescue.target
After=multi-user.target rescue.service rescue.target display-manager.service
AllowIsolate=yes
```

**Explanation:**

- `Requires=multi-user.target`: Requires the multi-user target.
- `Wants=display-manager.service`: Requests the display manager.
- `After`: Defines startup ordering.
- `AllowIsolate=yes`: Allows direct switching to the target.

A display manager provides graphical login functionality.

**Important observation:**

Although `graphical.target` is the server's default target, the display manager was shown as inactive in the earlier dependency output. Therefore, we should not assume that a graphical desktop is running.

**Screenshot 16: Systemd targets**
![``](/screenshots/systemd_targets.png)

![``](/screenshots/systemd_targets_1.png)

---

## 20. Understanding systemd timers

Systemd timers are used to schedule services to run automatically.

Command:

```bash
systemctl list-timers
```

The server displayed 16 timers.

Examples included:

- `apt-daily.timer`
- `apt-daily-upgrade.timer`
- `logrotate.timer`
- `fstrim.timer`
- `man-db.timer`
- `fwupd-refresh.timer`
- `e2scrub_all.timer`

**Explanation:**

A timer activates an associated service according to a schedule or another timing condition.

Important columns:

- `NEXT`: Next scheduled activation.
- `LEFT`: Time remaining until activation.
- `LAST`: Previous activation.
- `PASSED`: Time since the previous activation.
- `UNIT`: Timer unit.
- `ACTIVATES`: Service or unit activated by the timer.

### 20.1 Inspecting the APT timer

Command:

```bash
systemctl status apt-daily.timer
```

Observed result:

```text
● apt-daily.timer - Daily apt download activities
     Loaded: loaded (/usr/lib/systemd/system/apt-daily.timer; enabled; preset: enabled)
     Active: active (waiting)
     Trigger:  Thu 2026-12-24 09:09:16 CAT; 5h 38min left
     Triggers: ● apt-daily.service
```

**Explanation:**

The timer was enabled and waiting for its next scheduled activation.

It activates `apt-daily.service`, which performs daily package download activities.

### 20.2 Inspecting the timer configuration

Command:

```bash
systemctl cat apt-daily.timer
```

Observed configuration:

```ini
[Unit]
Description=Daily apt download activities

[Timer]
OnCalendar=*-*-* 6,18:00
RandomizedDelaySec=12h
Persistent=true

[Install]
WantedBy=timers.target
```

**Explanation:**

- `OnCalendar`: Defines scheduled activation at 06:00 and 18:00 every day.
- `RandomizedDelaySec=12h`: Adds a randomized delay of up to 12 hours.
- `Persistent=true`: Allows a missed calendar activation to be handled after the system comes back online.
- `WantedBy=timers.target`: Associates the timer with the timers target when enabled.

### 20.3 Inspecting the associated service

Command:

```bash
systemctl cat apt-daily.service
```

Important configuration:

```ini
[Unit]
Description=Daily apt download activities
ConditionACPower=true
After=network.target network-online.target systemd-networkd.service NetworkManager.service connman.service

[Service]
Type=oneshot
ExecStartPre=-/usr/lib/apt/apt-helper wait-online
ExecStart=/usr/lib/apt/apt.systemd.daily update
```

**Explanation:**

- `ConditionACPower=true`: The service requires the AC power condition to be satisfied.
- `After`: Defines startup ordering relative to network-related units.
- `Type=oneshot`: Runs a task and exits after completing it.
- `ExecStartPre`: Performs a preliminary online check.
- `ExecStart`: Runs the daily APT update operation.

The `-` before `ExecStartPre` means systemd ignores failure of that preliminary command.

### 20.4 Checking a calendar expression

Command:

```bash
systemd-analyze calendar '*-*-* 6,18:00'
```

Observed result:

```text
Original form: *-*-* 6,18:00
Normalized form: *-*-* 06,18:00:00
Next elapse: Thu 2026-12-24 06:00:00 CAT
(in UTC): Thu 2026-12-24 04:00:00 UTC
```

**Explanation:**

This command checks whether a systemd calendar expression is valid and shows its next scheduled occurrence.

The output also illustrates the difference between CAT (UTC+2) and UTC.


### 20.5 Inspecting all timers

Command:

```bash
systemctl list-timers --all
```

This displayed 19 timers, including some that were inactive.

Examples included:

- `apport-autoreport.timer`
- `snapd.snap-repair.timer`
- `ua-timer.timer`

Some timers had no next activation because their startup conditions were not met.

### 20.6 Understanding timer conditions

We inspected several timers that were inactive.

**Apport timer**

Command:

```bash
systemctl status apport-autoreport.timer
```

The output indicated:

```text
Active: inactive (dead)
ConditionPathExists=/var/lib/apport/autoreport was not met
```

Its configuration required the file `/var/lib/apport/autoreport` to exist.

**Snap repair timer**

Command:

```bash
systemctl status snapd.snap-repair.timer
```

The output showed that its kernel command-line conditions were not met.

Its configuration included:

```ini
ConditionKernelCommandLine=|snap_core
ConditionKernelCommandLine=|snapd_recovery_mode
```

The `|` prefix indicates a negative condition: the specified kernel parameter must be absent.

**Ubuntu Pro timer**

Command:

```bash
systemctl status ua-timer.timer
```

The output showed:

```text
Active: inactive (dead)
ConditionPathExists=/var/lib/ubuntu-advantage/private/machine-token.json was not met
```

The timer requires the Ubuntu Pro machine token file.

Its service configuration explained that it performs periodic background tasks for attached Ubuntu Pro systems.

**Explanation:**

These examples demonstrate that a timer can be enabled but inactive because a required condition is not satisfied.

This is normal behavior and does not automatically indicate a failure.

**Screenshot 17: Systemd timers**
![``](/screenshots/systemd_timers.png)

![``](/screenshots/systemd_timers_1.png)

---

## 21. Analyzing system boot performance

Systemd provides tools for examining boot duration and identifying services that take time to initialize.

### 21.1 General boot analysis

Command:

```bash
systemd-analyze
```

Observed result:

```text
Startup finished in 3.612s (kernel) + 3.351s (initrd) + 6.529s (userspace) = 13.493s 
graphical.target reached after 6.522s in userspace.
```

**Explanation:**

- `kernel`: Time spent initializing the Linux kernel.
- `initrd`: Time spent in the initial RAM filesystem environment.
- `userspace`: Time spent starting the userspace system.
- `15.443s`: Total reported startup time.

The graphical target was reached after approximately 6.522s seconds of userspace startup.

### 21.2 Identifying services and devices with longer startup times

Command:

```bash
systemd-analyze blame
```

Some of the first results were:

```text
5.588s dev-rfkill.device
5.588s sys-devices-virtual-misc-rfkill.device
3.882s dev-ttyprintk.device
3.882s sys-devices-virtual-tty-ttyprintk.device
3.854s dev-ttyS3.device
3.854s sys-devices-platform-serial8250-serial8250:0-serial8250:0.3-tty-ttyS3.device
```

**Explanation:**

This command lists units by their recorded activation time.

The results included:

- RFKill devices, used for controlling wireless radio functions.
- Virtual terminal and serial devices.
- Disk partitions and other hardware devices.

Some entries refer to different names for the same device.

**Important:** The blame list does not necessarily represent the actual critical boot path. Units can start in parallel, so their durations should not simply be added together.

### 21.3 Inspecting the critical boot chain

Command:

```bash
systemd-analyze critical-chain
```

Important output:

```text
graphical.target @6.522s
└─multi-user.target @6.516s
  └─snapd.seeded.service @3.991s +2.516s
    └─basic.target @3.868s
      └─sockets.target @3.867s
        └─sshd-vsock.socket @3.804s +56ms
          └─sysinit.target @3.713s
            └─snapd.apparmor.service @3.553s +159ms
              └─apparmor.service @2.637s +912ms
```

**Explanation:**

- `@` shows when a unit became active.
- `+` shows the time taken by that unit.

The output identifies the dependency chain leading to the graphical target.

The critical chain displays one important dependency path, not every service that starts during boot.

### 21.4 Generating a boot timeline

Command:

```bash
systemd-analyze plot > ~/boot-analysis.svg
```

This generated an SVG boot timeline in the user's home directory.

We verified the file:

```bash
ls -lh ~/boot-analysis.svg
```

Observed result:

```text
-rw-rw-r-- 1 slt16 slt16 203K Dec 18 13:39 /home/slt16/boot-analysis.svg
```

We also checked its file type:

```bash
file ~/boot-analysis.svg
```

Observed result:

```text
/home/slt16/boot-analysis.svg: SVG XML document
```

**Explanation:**

The generated SVG contains a graphical timeline of systemd unit startup activity.

It can be opened in a web browser or transferred to another machine for viewing.

Our SSH client is the separate Ubuntu client VM (`ubuntu-virtual-machine`), not Windows. The file can be copied from that client using:

```bash
scp slt16@192.168.40.161:/home/slt16/boot-analysis.svg ~/
```

**Screenshot**
[`Boot analysis`](/docs/boot-analysis.svg)

---

## 22. Restarting a service

First, we checked whether cron supported reload:

```bash
systemctl show cron -p CanReload
```

Observed result:

```text
CanReload=no
```

Since cron does not support systemd reload, we demonstrated a restart.

Command:

```bash
sudo systemctl restart cron
```

We then verified the service:

```bash
systemctl is-active cron
```

Observed result:

```text
active
```

**Explanation:**

The `restart` command stops and starts the service again.

The result `active` confirms that cron was running after the restart.

This demonstrates the difference between:

- `start`: Starts a service.
- `stop`: Stops a service.
- `restart`: Stops and starts a service again.
- `reload`: Requests configuration reloading when supported.

**Screenshot**
![``](/screenshots/successful_cron_restart.png)

---


## 23. Conclusion

In this chapter, we learned how systemd manages services and other operating system components in Ubuntu Server.

We practiced checking service status, starting and stopping services, restarting services, checking boot enablement, examining unit files, and inspecting service logs.

We also explored systemd targets, dependencies, timers, and boot performance analysis.

The practical exercises confirmed that:

- SSH was active and enabled.
- Cron could be stopped, started, and restarted successfully.
- SSH supported reload, while cron did not.
- No failed systemd units were reported during our check.
- The systemd manager reported the overall system state as `running`.
- The server's default boot target was `graphical.target`.

**Final lesson:**

Systemd is an essential part of Linux server administration. Understanding how to manage services and inspect their logs helps administrators maintain reliable services, troubleshoot problems, and control the server's behavior.

