# Wazuh-SOCLab
# SOC Home Lab — Wazuh, Sysmon, and Kali Linux

## Overview

This project builds a virtual Security Operations Center (SOC) home lab to practice security monitoring, log analysis, and incident investigation.

Wazuh collects security information from a Windows virtual machine. Sysmon provides detailed Windows activity logs, while Kali Linux generates controlled network-testing activity.

## Project Goals

- Build and configure a virtual lab network.
- Collect and analyze Windows security logs.
- Investigate suspicious activity and file changes.
- Create and test a custom detection rule.
- Identify monitoring gaps and troubleshoot problems.
- Document investigations with screenshots and evidence.

## Tools Used

| Tool | Purpose |
|------|---------|
| VirtualBox | Hosts the virtual machines |
| Ubuntu Server | Runs the Wazuh server |
| Wazuh | Collects and analyzes security events |
| Windows 11 | Acts as the monitored endpoint |
| Wazuh Agent | Sends endpoint data to Wazuh |
| Sysmon | Records detailed Windows system activity |
| Kali Linux | Performs controlled network testing |
| Nmap | Checks selected ports on the Windows lab VM |

## Lab Network

The virtual machines communicate through a host-only network. A temporary NAT adapter provides internet access for installation and updates.

| Machine | Lab IP Address |
|---------|----------------|
| Wazuh Server | 192.168.56.10 |
| Windows Endpoint | 192.168.56.20 |
| Kali Linux | 192.168.56.30 |

All testing is limited to designated lab machines. Host-only networking also permits communication with the physical host.

## What This Repository Will Include

- Hardware requirements and software versions.
- Virtual machine installation instructions.
- Network configuration and an architecture diagram.
- Wazuh server and Windows agent setup.
- Sysmon configuration and Windows audit settings.
- File integrity monitoring configuration.
- Sanitized configuration examples.
- Custom detection rules and validation results.
- Investigation reports with screenshots.
- Troubleshooting notes and lessons learned.

## Planned Test Scenarios

| Scenario | Investigation Focus |
|----------|---------------------|
| Failed and successful logins | Authentication activity |
| System-discovery commands | Process creation and command lines |
| File creation, modification, and deletion | File integrity monitoring |
| Local account creation and deletion | Account-management events |
| Kali port scan | Network visibility and monitoring gaps |
| Custom detection testing | Positive and negative test results |
| Agent disconnection and recovery | Monitoring availability |

Each report will explain the test steps, expected behavior, observed evidence, detection results, cleanup, and limitations.

An event appearing in logs does not necessarily mean a security alert was generated.

## Repository Organization

| Location | Contents |
|----------|----------|
| `docs/` | Setup instructions and troubleshooting |
| `configs/` | Sanitized configuration examples |
| `detections/` | Custom rules and testing notes |
| `investigations/` | Scenario reports and findings |
| `screenshots/` | Supporting visual evidence |

## Skills Practiced

Virtualization, networking, Windows administration, Linux administration, SIEM configuration, log analysis, detection testing, troubleshooting, and technical documentation.

## Purpose

This lab provides hands-on experience with the security-monitoring workflow: generate activity, collect evidence, investigate findings, and explain the results.

It serves as a portfolio project demonstrating practical skills relevant to IT support and entry-level cybersecurity roles.

## Documentation and Safety

Only completed and verified results will be presented as accomplishments. Passwords, enrollment tokens, private keys, personal data, and virtual machine disks will not be included
