# Lab 03 — DNS Troubleshooting

## Ticket Information
- Company: Apex Fitness Group (Fictional)
- Ticket ID: AFG-NET-003
- Device: AFG-WS02
- Environment: Windows 11 Enterprise, Hyper-V
- Status: Resolved

## Business Scenario

An employee reported being connected to the network
but unable to access websites and web-based resources.

## Objective

Differentiate between general network connectivity
and DNS resolution failures.

## Issue Simulation

Manually configured an incorrect IPv4 DNS server
while retaining the DHCP-assigned IP configuration.

## Diagnostic Tools

- ipconfig /all
- ipconfig /flushdns
- ping
- nslookup

## Diagnostic Findings

Pinging 8.8.8.8 was successful, confirming external
IP connectivity.

However, nslookup google.com returned a DNS request
timeout, indicating a name resolution failure.

## Root Cause

Incorrect DNS server configuration prevented the
workstation from resolving domain names.

## Resolution

1. Opened the Ethernet adapter's IPv4 properties.
2. Selected Obtain DNS server address automatically.
3. Cleared the DNS cache using ipconfig /flushdns.
4. Verified the restored DNS server using ipconfig /all.

## Verification

| Test | Before Resolution | After Resolution |
|---|---|---|
| External IP connectivity | Successful | Not affected by DNS setting |
| DNS server | 192.0.2.53 | 172.27.224.1 |
| DNS resolution | Failed | Successful |

The nslookup command successfully resolved google.com
using the restored DHCP-provided DNS server.

## Skills Demonstrated

- DNS configuration and troubleshooting
- Network connectivity testing
- DNS cache management
- Root cause analysis
- Resolution verification
- Technical documentation
