# Chapter 01 – Ubuntu Server Installation, Initial Verification and Server Network Configuration

## 1. Introduction

This chapter covers the installation and initial assessment of Ubuntu Server, followed by network configuration and verification.

The objective is to establish a working Ubuntu Server environment, understand its network interfaces, configure VLAN connectivity, and verify communication with other networks and the internet.

## 2. Server Environment

Our lab server has the following configuration:

| Component | Configuration |
|---|---|
| Operating system | Ubuntu Server 26.04.1 LTS |
| Codename | Resolute Raccoon |
| Kernel | 7.0.0-48-generic |
| Architecture | x86_64 |
| Hostname | ubuntu-server |
| Main user | slt16 |
| Home directory | /home/slt16 |
| IPv4 address | 192.168.40.161 |
| Network interface | ens33 |
| VLAN interface | ens33.40 |
| VLAN ID | 40 |

### 2.1 Initial System Assessment

Commands used:

```bash
whoami
pwd
uname -a
cat /etc/os-release
hostname -I
```

These commands identify the logged-in user, working directory, kernel, operating system and assigned IP addresses.

**Screenshot**
![``](/screenshots/Initial_ubuntu_server_information.png)


## 3. Network Interface Identification

We used:

```bash
ip -br addr
```

Our main interfaces were:

- `lo`: loopback interface used for local communication.
- `ens33`: parent Ethernet interface connected to the virtual network.
- `ens33.40`: VLAN 40 virtual interface.

The parent interface carries the underlying Ethernet connection. The VLAN interface provides logical network separation using VLAN tagging.


## 4. VLAN Configuration

Our server uses VLAN 40 with the IEEE 802.1Q tagging standard.

We verified it using:

```bash
ip -d link show ens33.40
```

The output confirmed:

- Interface: `ens33.40`
- Parent interface: `ens33`
- VLAN protocol: `802.1Q`
- VLAN ID: `40`
- MTU: `1500`

This confirms that Linux created a VLAN interface on top of the parent Ethernet interface.

## 5. Netplan Configuration

Ubuntu uses Netplan to define network configuration.

Our configuration file is:

`/etc/netplan/00-installer-config.yaml`

Its contents are:

```yaml
network:
  ethernets:
    ens33:
      dhcp4: false
      dhcp6: false
      match:
        macaddress: 00:0c:29:16:dc:cc
      set-name: ens33
      accept-ra: false
  version: 2

  vlans:
    ens33.40:
      id: 40
      link: ens33
      dhcp4: true
      dhcp6: false
```

**Configuration explanation:**

- `ens33`: defines the parent Ethernet interface.
- `dhcp4: false`: disables IPv4 DHCP on the parent.
- `dhcp6: false`: disables IPv6 DHCP on the parent.
- `match`: identifies the interface using its MAC address.
- `set-name`: assigns the interface name.
- `accept-ra: false`: disables IPv6 router advertisement acceptance.
- `vlans`: defines VLAN interfaces.
- `id: 40`: assigns VLAN ID 40.
- `link: ens33`: connects the VLAN to its parent interface.
- `dhcp4: true`: enables IPv4 DHCP on VLAN 40.

We checked the effective configuration using:

```bash
sudo netplan get
```

This confirmed that the configuration was being read correctly.

**Screenshot**
![`Netplan configuration`](/screenshots/netplan_configuration.png)

## 6. Network Management Services

Our server uses `systemd-networkd` to manage network interfaces and `systemd-resolved` for DNS resolution.

We checked the network service with:

```bash
systemctl status systemd-networkd
```

The service was active and enabled.

- **Active:** the service is currently running.
- **Enabled:** the service is configured to start automatically during boot.

The VLAN interface was also verified using:

```bash
networkctl status ens33.40
```

It showed that the interface was routable and online, with its IP address obtained through DHCP.

**Screenshot**
![``](/screenshots/network_management_service.png)

![``](/screenshots/VLAN_status.png)


## 7. IPv4 Address and DHCP

We used:

```bash
ip -4 addr show ens33.40
```

The server received:

| Parameter | Value |
|---|---|
| IPv4 address | 192.168.40.161 |
| Prefix | /24 |
| Subnet mask | 255.255.255.0 |
| Broadcast | 192.168.40.255 |
| Address assignment | DHCP |

The `/24` prefix means the network uses a subnet mask of `255.255.255.0`.

The `dynamic` label indicates that the address was assigned through DHCP rather than manually configured.

We examined the DHCP lease:

```bash
sudo cat /run/systemd/netif/leases/3
```

The lease confirmed:

- Assigned address: `192.168.40.161`
- DHCP server: `192.168.40.1`
- Gateway: `192.168.40.1`
- DNS server: `192.168.40.1`
- Lease lifetime: 24 hours
- Renewal time (T1): 12 hours
- Rebinding time (T2): 21 hours

DHCP automatically provides network configuration information to the server.

## 8. Routing and Default Gateway

We examined the routing table using:

```bash
ip route
```

The main routes confirmed that:

- The default gateway is `192.168.40.1`.
- The server's local network is `192.168.40.0/24`.
- Traffic leaving the local network uses VLAN interface `ens33.40`.

The default route tells Linux where to send traffic when no more specific route matches the destination.

**Screenshot**
![``](/screenshots/ipv4_address_and_dhcp_lease.png)


## 9. DNS Configuration

DNS translates domain names into IP addresses.

We examined the resolver configuration:

```bash
resolvectl status
```

Our upstream DNS server is:

`192.168.40.1`

The local resolver uses:

`127.0.0.53`

Applications send DNS requests to the local resolver, and `systemd-resolved` forwards them to the configured upstream DNS server.

We also checked:

```bash
ls -l /etc/resolv.conf
```

The file is a symbolic link to the systemd-resolved stub configuration.

This confirms that DNS resolution is managed by `systemd-resolved`.

**Screenshot 8**
![``](/screenshots/dns_resolver_configuration.png)

## 10. Network Connectivity Verification

We performed three connectivity tests.

### Test 1: Gateway connectivity

```bash
ping -c 4 192.168.40.1
```

This tested communication between the server and its default gateway.

### Test 2: Internet connectivity by IP

```bash
ping -c 4 8.8.8.8
```

This tested external IP connectivity without depending on DNS name resolution.

### Test 3: DNS and internet connectivity

```bash
ping -c 4 google.com
```

This tested whether the server could resolve a domain name and communicate with the resulting IP address.

All three tests eventually succeeded.

**Screenshot**
![``](/screenshots/server_network_tests.png)

## 11. Interface Status and Traffic Statistics

We examined interface details using:

```bash
ip -s link show ens33
ip -s link show ens33.40
```

These commands display received and transmitted packet statistics, including errors and dropped packets.

At the time of inspection, both interfaces reported zero errors and drops.

We also confirmed the VLAN interface was operational, with its administrative and lower-layer link states up.

**Screenshot**
![``](/screenshots/network_interface_statistics.png)

## 12. Final Netplan Validation

Before completing the chapter, we validated the network configuration:

```bash
sudo netplan generate
```

The command returned no output, indicating that Netplan generated the configuration without reporting errors.

## 13. Chapter Summary

By completing this chapter, we established and verified a working Ubuntu Server environment.

We learned how to:

1. Identify the operating system, kernel, architecture and logged-in user.
2. Identify network interfaces and understand their roles.
3. Understand VLANs and IEEE 802.1Q tagging.
4. Configure network interfaces using Netplan.
5. Understand the relationship between Netplan and `systemd-networkd`.
6. Obtain an IPv4 address through DHCP.
7. Identify the default gateway and understand routing.
8. Understand local and upstream DNS resolution.
9. Verify network connectivity.
10. Inspect interface status and traffic statistics.

**Final result:** Ubuntu Server is operational on VLAN 40, using the address `192.168.40.161/24`, with gateway and upstream DNS server `192.168.40.1`.

The server's network configuration has been generated and verified successfully.