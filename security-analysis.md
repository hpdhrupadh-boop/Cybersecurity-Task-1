# SECURITY ANALYSIS REPORT
## Task 1: Scan the Local Network for Open Ports

**Internship:** Cyber Security Internship  
**Tool:** Nmap 7.993  
**Operating System:** Windows 11  
**Scan type:** TCP SYN scan  
**Network range:** Private local network (redacted)

## 1. Objective

The objective was to identify active devices and open TCP ports on the local network using Nmap, then review the services found and consider basic security precautions.

## 2. Tools Used

- Nmap 7.993
- Windows 11 Command Prompt
- Notepad

## 3. Command Used

```bash
nmap -sS -oN "%USERPROFILE%\\Desktop\\scan-results.txt" [LOCAL NETWORK RANGE REDACTED]
```

## 4. Scan Summary

- Total IP addresses scanned: 256
- Active devices discovered: 4
- Scan duration: 55.42 seconds
- Scan type: TCP SYN scan

## 5. Discovered Devices

| Device label | Observation |
|---|---|
| Router | 5 open TCP ports |
| Device 1 (Samsung) | No open ports detected in the 1,000 TCP ports scanned |
| Device 2 | No open ports detected in the 1,000 TCP ports scanned |
| My Laptop | 3 open TCP ports |

All IP addresses and MAC addresses have been redacted in this submission copy.

## 6. Open Port Analysis

### Router

| Port | Service | Description |
|---|---|---|
| 53/tcp | domain (DNS) | Domain Name System |
| 80/tcp | http | Web communication |
| 139/tcp | netbios-ssn | NetBIOS session service |
| 443/tcp | https | Secure web communication |
| 445/tcp | microsoft-ds | Commonly associated with SMB file sharing |

### My Laptop

| Port | Service | Description |
|---|---|---|
| 135/tcp | msrpc | Microsoft Remote Procedure Call |
| 139/tcp | netbios-ssn | NetBIOS session service |
| 445/tcp | microsoft-ds | Commonly associated with SMB file sharing |

## 7. Potential Security Considerations

- Review whether router DNS and web services need to be accessible from the local network.
- Prefer HTTPS rather than HTTP for router administration when supported.
- Disable NetBIOS, RPC exposure, or file-sharing features only if they are not required; check the impact before changing settings.
- Restrict SMB/file sharing to trusted devices and networks.
- Identify all devices connected to the network and investigate any device that is not recognized.

These scan observations alone do not establish that a device is vulnerable or compromised. The scan tested the 1,000 TCP ports reported by Nmap; a device with no open ports in this result may still expose other services or ports.

## 8. Recommendations

1. Keep Windows and router firmware updated.
2. Use a strong, unique router administrator password.
3. Review router and Windows Firewall rules.
4. Disable services and sharing features that are not needed.
5. Limit network access to trusted devices.
6. Re-scan after approved configuration changes to verify the result.

## 9. Conclusion

Nmap 7.993 was used to perform a TCP SYN scan of the local network. The scan reported four active devices. Five open TCP ports were reported on the router and three on the laptop. The two other devices had no open ports among the 1,000 TCP ports scanned.

This exercise provided practical experience with network discovery, TCP port states, common network services, and basic security review.

## 10. Evidence

The accompanying screenshots show Nmap version verification, IP configuration with identifying values hidden, and the network scan with IP and MAC addresses redacted.

**Privacy:** This report is a redacted submission copy. The original unredacted scan output should be kept private and not uploaded.
