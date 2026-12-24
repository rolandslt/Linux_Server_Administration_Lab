# SERVER VLAN 40 — Configuration and Troubleshooting Report

## 1. Project Overview

**Project:** Linux Infrastructure Engineering Lab  
**Firewall:** OPNsense  
**Hypervisor:** VMware Workstation  
**Server hostname:** `srv-linux-01`  
**Server operating system:** Ubuntu Server  
**Server network:** VLAN 40 — SERVER

### Objective

Create a dedicated SERVER VLAN on OPNsense, connect the Ubuntu server through the VLAN trunk, obtain an IPv4 address through DHCP, and provide controlled internet access through the OPNsense firewall.

## 2. Network Architecture

| Component | Configuration |
|---|---|
| OPNsense WAN | `192.168.216.131/24` |
| WAN gateway | `192.168.216.2` |
| OPNsense LAN | `192.168.1.1/24` |
| TRUSTED VLAN 10 | `192.168.10.1/24` |
| IOT VLAN 20 | `192.168.20.1/24` |
| GUEST VLAN 30 | `192.168.30.1/24` |
| SERVER VLAN 40 | `192.168.40.1/24` |
| Ubuntu management address | `192.168.1.161` |
| Ubuntu physical interface | `ens33` |
| Ubuntu VLAN interface | `ens33.40` |

### Intended SERVER network

- VLAN ID: `40`
- Network: `192.168.40.0/24`
- Gateway: `192.168.40.1`
- DHCP pool: `192.168.40.100–192.168.40.199`
- DNS server: `192.168.40.1`
- Ubuntu hostname: `ubuntu-server`

## 3. OPNsense Configuration

### 3.1 VLAN creation

The following VLANs were configured on the LAN parent interface `em0`:

| VLAN | Tag | Interface |
|---|---:|---|
| TRUSTED | 10 | `vlan0.10` |
| IOT | 20 | `vlan0.20` |
| GUEST | 30 | `vlan0.30` |
| SERVER | 40 | `vlan0.40` |

The SERVER interface was assigned the static address:

`192.168.40.1/24`

### 3.2 DHCP configuration

The SERVER DHCP scope was configured with:

- Starting address: `192.168.40.100`
- Ending address: `192.168.40.199`
- Router: `192.168.40.1`
- DNS: `192.168.40.1`

### 3.3 Firewall rule

A firewall rule was created under:

**Firewall → Rules → SERVER**

| Parameter | Value |
|---|---|
| Action | Pass |
| Interface | SERVER |
| Direction | In |
| IP version | IPv4 |
| Protocol | Any |
| Source | SERVER net |
| Destination | Any |
| Description | `SERVER_VLAN40_ALLOW_OUTBOUND` |

This rule permits outbound IPv4 traffic from SERVER clients. Internet access also depends on working WAN connectivity, outbound NAT, and DNS configuration.

## 4. Ubuntu VLAN Configuration

### 4.1 Initial network state

The Ubuntu physical interface was:

`ens33`

It initially received its management address:

`192.168.1.161`

The physical interface was connected to the VMware network carrying the OPNsense LAN VLAN trunk.

The objective was to create a tagged VLAN interface without unnecessarily removing the management configuration.

### 4.2 VLAN interface creation

The following commands were executed:

```bash
sudo modprobe 8021q

sudo ip link add link ens33 name ens33.40 type vlan id 40

sudo ip link set ens33.40 up
```

The resulting interface was:

- Physical interface: `ens33`
- VLAN interface: `ens33.40`
- VLAN tag: `40`

### 4.3 DHCP client troubleshooting

Initially, the following command was attempted:

```bash
sudo dhclient -v ens33.40
```

**Problem:** The system returned `dhclient: command not found`.

Installing `dhclient` was not necessary. The alternative was to configure DHCP through **Netplan** and the existing systemd-networkd service.

### 4.4 Network service investigation

The following commands were used:

```bash
systemctl is-active NetworkManager

systemctl is-active systemd-networkd
```

The results established that:

- NetworkManager was inactive.
- systemd-networkd was active.

Therefore, systemd-networkd was selected as the network management service.

### 4.5 Netplan investigation

The following commands were used:

```bash
sudo netplan get

ls -l /etc/netplan/

sudo cat /etc/netplan/00-installer-config.yaml
```

The existing Netplan configuration used:

- Netplan version 2
- Physical interface matching by MAC address
- DHCPv4 enabled
- DHCPv6 enabled
- Interface renamed to `ens33`

The configuration file was:

`/etc/netplan/00-installer-config.yaml`

A backup was created:

```bash
sudo cp -a /etc/netplan /etc/netplan.backup
```

### 4.6 VLAN Netplan configuration

The VLAN definition was added under the `network` section, at the same level as `ethernets`:

```yaml
network:
  version: 2

  ethernets:
    ens3:
      match:
        macaddress: 00:0c:29:16:dc:cc
      dhcp4: false
      dhcp6: false
      set-name: ens33

  vlans:
    ens33.40:
      id: 40
      link: ens33
      dhcp4: true
      dhcp6: false
```

The actual MAC address must match the server's existing configuration.

### 4.7 Netplan validation

The following command was executed:

```bash
sudo netplan try
```

During validation, Netplan displayed:

`cannot find unique matching interface for ens33`

The prompt asked whether to keep the new settings.

The configuration was accepted by pressing Enter before the timeout.

## 5. Troubleshooting Summary

| Problem | Investigation | Outcome |
|---|---|---|
| `ens33.40` did not exist initially | Checked VLAN interface | Created VLAN interface |
| `dhclient` unavailable | Checked installed networking services | Used Netplan/systemd-networkd approach |
| NetworkManager inactive | Checked service status | Continued with systemd-networkd |
| Netplan VLAN configuration error | Reviewed YAML hierarchy | Corrected VLAN structure |
| Interface matching warning | Reviewed exact warning text | Configuration accepted; further verification required |

## 6. Current Implementation Status

| Component | Status |
|---|---|
| OPNsense VLAN 40 | Configured |
| SERVER interface | Configured |
| SERVER gateway | `192.168.40.1` |
| SERVER DHCP scope | Configured |
| SERVER outbound firewall rule | Created |
| Ubuntu VLAN 40 interface | Configured |
| Netplan configuration | Accepted |
| DHCP lease verification | Pending confirmation |
| Gateway connectivity test | Pending |
| DNS resolution test | Pending |
| Internet connectivity test | Pending |

## 7. Remaining Validation

The following tests must be completed before declaring the SERVER VLAN operational.

### Test 1 — VLAN interface

```bash
ip -d link show ens33.40
```
### Test 2 — DHCP address

```bash
ip -br addr show ens33.40
```
### Test 3 — Gateway connectivity

```bash
ping -c 4 192.168.40.1
```
### Test 4 — Internet connectivity by IP

```bash
ping -c 4 1.1.1.1
```
### Test 5 — DNS resolution

```bash
resolvectl query ubuntu.com
```
### Test 6 — Internet connectivity by hostname

```bash
curl -I https://ubuntu.com
```
## screenshots
![`server login`](/screenshots/server_login.png)

![`server login`](/screenshots/server_network_tests.png)

![`server login`](/screenshots/opnsense_vlan.png)

## 8. Conclusion

A dedicated SERVER VLAN 40 was created in OPNsense and assigned to the Ubuntu infrastructure server through the existing VLAN trunk.

The server VLAN interface `ens33.40` was configured through Netplan, and the new configuration was accepted using `netplan try`.




