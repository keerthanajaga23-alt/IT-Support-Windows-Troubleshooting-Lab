# Lab 3 – DNS Troubleshooting

## 1. Overview

This lab demonstrates DNS troubleshooting techniques using Windows Command Prompt.

## 2. Problem Scenario

A simulated user reports difficulty accessing websites by domain name. The investigation focuses on DNS resolution and DNS server communication.

## 3. Tools and Commands

- Command Prompt
- `nslookup`
- `ipconfig /displaydns`
- `ipconfig /flushdns`
- `ping`

## 4. Troubleshooting Procedure

### Step 1 – Understand DNS Resolution

Compared communication using a known IP address with communication using a domain name.

### Step 2 – Simulate DNS Server Communication Failure

Command:
`nslookup google.com 192.0.2.1`

Result: DNS query timed out as expected because the reserved test address is not a functioning DNS server.

### Step 3 – Test a Working DNS Server

Command:
`nslookup google.com 8.8.8.8`

Result: DNS resolution successful.

### Step 4 – Inspect DNS Cache

Command:
`ipconfig /displaydns`

Result: Cached DNS entries were displayed.

### Step 5 – Clear DNS Cache

Command:
`ipconfig /flushdns`

Result: Not confirmed during this exercise.

### Step 6 – Verify DNS Resolution

Command:
`nslookup google.com`

Result: DNS resolution successful.

## 5. Findings

- DNS queries to the reserved test address timed out.
- Queries to Google's DNS server returned DNS records.
- The local DNS cache was accessible.
- Normal DNS resolution was successful during the final check.

## 6. Skills Demonstrated

- DNS resolution concepts
- DNS server testing
- DNS cache inspection
- Windows command-line troubleshooting
- Basic network diagnosis

## 7. Conclusion

This exercise provided practical experience in identifying DNS server communication failures and testing DNS resolution using Windows tools.

**Project Type:** Self-initiated learning and practice lab. Not a paid customer engagement.
