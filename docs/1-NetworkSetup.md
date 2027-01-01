# Lab Network Setup

## Objective

Connect the Wazuh server, Windows endpoint, and Kali Linux VM using a host-only network. Use a second NAT adapter for downloads and updates.

## Network Adapters

Each VM uses the following configuration:

| Adapter | Type | Purpose |
|---------|------|---------|
| Adapter 1 | Host-only | Communication between lab VMs and the physical PC |
| Adapter 2 | NAT | Internet access for installation and updates |

## IP Address Plan

| Device | IP Address | Subnet Mask |
|--------|------------|-------------|
| Physical PC — VirtualBox adapter | `192.168.56.1` | `255.255.255.0` |
| Wazuh Server | `192.168.56.10` | `255.255.255.0` |
| Windows Endpoint | `192.168.56.20` | `255.255.255.0` |
| Kali Linux | `192.168.56.30` | `255.255.255.0` |

## Configuration Notes

- **Host-only:** Assign static IP addresses; leave gateway and DNS blank.
- **NAT:** Obtain IP addresses and DNS automatically through DHCP.
- **During testing:** Disconnect NAT and keep the host-only adapter connected.
- **Testing scope:** Target only lab VMs. The host-only network also allows access to the physical PC.
- **Subnet conflicts:** If your home network or VPN uses `192.168.56.0/24`, choose another private subnet and update the address plan.
<img width="901" height="559" alt="image" src="https://github.com/user-attachments/assets/3c18838c-3221-48c6-a3bb-3d2c22441e04" />
