# Lab 02 — DHCP and APIPA Troubleshooting

## Ticket Information
- Company: Apex Fitness Group (Fictional)
- Ticket ID: AFG-NET-002
- Device: AFG-WS02
- Environment: Windows 11 Enterprise, Hyper-V
- Status: Resolved

## Business Scenario

An employee reported that their workstation could not
access the internet or company network resources.

## Objective

Diagnose a DHCP assignment failure, identify an APIPA
address, restore DHCP connectivity, and verify resolution.

## Lab Environment

- Hyper-V virtual machine
- Default Switch with DHCP services
- Isolated private virtual switch without DHCP

## Diagnostic Findings

The workstation initially had a valid DHCP-assigned
IPv4 configuration. A DHCP connectivity failure was
simulated by connecting the VM to an isolated private
virtual switch.

The DHCP renewal attempt returned the following error:

"Unable to contact your DHCP server.
Request has timed out."

Windows subsequently assigned itself an APIPA address.

## Network Configuration Comparison

| Parameter | Before Failure | During Failure | After Resolution |
|---|---|---|---|
| IPv4 Address | 172.27.233.215 | 169.254.133.22 | 172.27.233.215 |
| Subnet Mask | 255.255.240.0 | 255.255.0.0 | 255.255.240.0 |
| Default Gateway | 172.27.224.1 | Missing | 172.27.224.1 |
| DHCP Enabled | Yes | Yes | Yes |

## Diagnostic Tools

- ipconfig /all
- ipconfig /release
- ipconfig /renew
- ping
- nslookup

## Root Cause

The workstation was connected to an isolated virtual
network without access to a DHCP server.

DHCP remained enabled on the workstation, but it was
unable to obtain a valid lease.

## Resolution

1. Reconnected the virtual machine to the Default Switch.
2. Renewed the DHCP lease using ipconfig /renew.
3. Confirmed that a valid IPv4 address, subnet mask,
   gateway, and DNS configuration were restored.

## Verification

- Valid DHCP lease: Successful
- External IP connectivity (8.8.8.8): Successful
- DNS resolution (google.com): Successful
- Website accessibility: Successful

The gateway did not respond to ICMP ping requests.
However, successful external connectivity, DNS resolution,
and website access confirmed that network services were
functioning. The cause of the missing ICMP response was
not independently verified.

## Skills Demonstrated

- DHCP troubleshooting
- APIPA identification
- Virtual network configuration
- IP lease release and renewal
- Root cause analysis
- Connectivity verification
- Technical documentation
