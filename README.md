# Task 9 – Network Vulnerability Scanning

## Tool Used
- Nmap

## Network Configuration
- Network Type: NAT
- Target IP: 10.0.2.2
- Role: Virtual NAT Gateway

## Scan Techniques Used
- Host discovery
- Fast port scanning
- Service and version detection
- OS detection
- Script-based analysis

## Scan Results
Open ports detected:
- Port 135/tcp – MSRPC (Windows RPC service)
- Port 445/tcp – SMB file sharing service

Most other ports were filtered, indicating firewall protection.

## OS Detection
- Detected OS: Windows-based system
- Device Type: VirtualBox/QEMU NAT Gateway
- Network Distance: 1 hop

## Security Analysis
- SMB signing is enabled but not enforced
- Exposed SMB and RPC services could be potential attack vectors in real networks
- Filtered ports reduce external attack surface

## Outcome
This task provided hands-on experience in network reconnaissance, service enumeration,
and basic vulnerability assessment using Nmap in a safe and controlled environment.
