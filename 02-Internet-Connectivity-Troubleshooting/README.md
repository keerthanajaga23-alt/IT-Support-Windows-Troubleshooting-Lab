# Lab 2 – Internet Connectivity Troubleshooting

## 1. Overview

This lab demonstrates a structured approach to investigating an internet connectivity complaint on a Windows computer.

## 2. Problem Statement

A user reports that their computer is connected to the office network but cannot access the internet.

## 3. Environment

- Operating System: Windows 10 / Windows 11
- Connection Type: Wi-Fi
- Lab Type: Self-initiated practice
- Scenario: Simulated IT Support incident

## 4. Tools and Commands Used

- Network Connections (`ncpa.cpl`)
- Command Prompt
- `ipconfig`
- `ping`
- `nslookup`
- PowerShell
- `Test-NetConnection`

## 5. Troubleshooting Procedure

### Step 1 – Check Network Adapter
Verified that the Wi-Fi adapter was enabled and connected.

### Step 2 – Check IP Configuration
Used `ipconfig` to inspect the network configuration, including IPv4 address, subnet mask, default gateway and DNS servers.

### Step 3 – Test Default Gateway
Command:
`ping [Default Gateway]`

Result: Successful response.

### Step 4 – Test Public IP Connectivity
Command:
`ping 8.8.8.8`

Result: Successful response.

### Step 5 – Test DNS Resolution
Command:
`nslookup google.com`

Result: DNS resolution successful. A non-authoritative answer was returned.

### Step 6 – Test HTTPS Connectivity
Command:
`Test-NetConnection google.com -Port 443`

Result: `TcpTestSucceeded : True`

## 6. Results and Diagnosis

All connectivity tests completed successfully.

- Wi-Fi connection was active.
- Default gateway was reachable.
- Public IP connectivity was successful.
- DNS resolution was working.
- HTTPS connectivity on TCP port 443 was successful.

No internet connectivity issue was detected during this investigation.

## 7. Skills Demonstrated

- Windows network troubleshooting
- IP configuration analysis
- Gateway connectivity testing
- DNS resolution testing
- PowerShell network diagnostics
- TCP connectivity testing

## 8. Conclusion

This lab provided practical experience in diagnosing network connectivity using Windows command-line and PowerShell tools.

**Project Type:** Self-initiated IT Support practice lab. Not a paid customer engagement.
