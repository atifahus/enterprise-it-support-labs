# Lab 01 — Network Configuration Analysis

## Ticket Information
- Company: Apex Fitness Group (Fictional)
- Ticket ID: AFG-NET-001
- Device: AFG-WS01
- Operating System: Windows 11
- Status: Resolved

## Business Scenario

A new employee received a Windows 11 workstation at the
corporate headquarters. The IT support team was tasked
with validating its network configuration and connectivity
before handing over the device.

## Objective

Establish a working network baseline and verify local
connectivity, external network reachability, DNS
resolution, and website accessibility.

## Lab Environment

- Two Windows 11 computers
- Wi-Fi network
- Router providing gateway, DHCP, and DNS services

## Network Configuration

| Parameter | Result |
|---|---|
| IPv4 Address | 192.168.1.157 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.1.1 |
| DHCP Enabled | Yes |
| DHCP Server | 192.168.1.1 |
| IPv4 DNS Server | 192.168.1.1 |
| Connection Type | Wi-Fi |

## Diagnostic Tools

- ipconfig /all
- ping
- nslookup
- tracert
- Web browser

## Diagnostic Findings

### Network Configuration
Identified the active wireless network adapter and
confirmed that the workstation had a valid DHCP-assigned
IPv4 configuration.

### Gateway Connectivity
Successfully pinged the default gateway.

- Packets sent: 4
- Packets received: 4
- Packet loss: 0%
- Average response time: 2 ms

### Local Device Connectivity
Confirmed successful communication with the second
Windows workstation.

### DNS Resolution
Used nslookup google.com to verify successful
name resolution through the configured DNS server.

### External Connectivity and Network Path
Used tracert -d 8.8.8.8 to verify external network
reachability. The destination was reached in eight hops.

One intermediate hop timed out, but subsequent hops
responded successfully.

### Website Accessibility
Confirmed successful website access through a browser.

## Resolution

No network misconfiguration was identified during
the baseline validation. No configuration changes
were required.

## Final Verification

The workstation passed the network baseline checks
performed in this lab and was considered ready for
normal network use.

## Skills Demonstrated

- Network adapter identification
- IPv4 configuration analysis
- DHCP verification
- Local connectivity testing
- DNS troubleshooting fundamentals
- Network path analysis
- Technical documentation

## Security and Privacy

This exercise was performed in a personal lab
environment using a fictional company scenario.
Sensitive information is redacted from published evidence.
