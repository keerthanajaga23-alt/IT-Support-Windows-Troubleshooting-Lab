
# Lab 4 – Windows User Login Troubleshooting

## 1. Overview

This lab demonstrates how to investigate Windows user login failures using built-in Windows commands and Event Viewer.

## 2. Problem Scenario

A simulated employee reports being unable to log in to a Windows computer because of an incorrect username or password message.

## 3. Tools and Commands Used

- Command Prompt
- `whoami`
- `whoami /user`
- `net user`
- `whoami /groups`
- Event Viewer
- Windows Security Logs

## 4. Troubleshooting Procedure

### Step 1 – Identify the Current User
Command: `whoami`

Result: Displayed the currently signed-in account.

### Step 2 – Identify the User SID
Command: `whoami /user`

Result: Displayed the account Security Identifier.

### Step 3 – Inspect Local User Accounts
Commands:
- `net user`
- `net user "%USERNAME%"`

Result: Listed local accounts and displayed current account information.

### Step 4 – Review Group Membership
Command: `whoami /groups`

Result: Displayed the security groups associated with the current account.

### Step 5 – Investigate Failed Login Events
Opened Event Viewer → Windows Logs → Security and filtered for Event ID 4625.

Result: Failed login entries were found.

### Step 6 – Analyse a Failed Login Event

- Event ID: 4625
- Logon Type: 2 (Interactive)
- Failure Reason: Unknown username or bad password

## 5. Findings

The Security log contained failed interactive login attempts. Windows reported an unknown username or incorrect password.

The exact cause could not be determined from this event alone.

## 6. Recommended IT Support Actions

1. Verify the username.
2. Ask the user to check Caps Lock and keyboard layout.
3. Determine whether the account is local or domain-based.
4. Check account status.
5. Review relevant security events.
6. Follow the organisation's approved account recovery procedure.

## 7. Skills Demonstrated

- Windows account inspection
- User identification and SID
- Security group investigation
- Event Viewer analysis
- Windows login troubleshooting

## 8. Conclusion

This exercise provided practical experience investigating failed Windows login attempts and understanding Security Event ID 4625.

**Project Type:** Self-initiated IT Support practice lab. Not a paid customer engagement.
