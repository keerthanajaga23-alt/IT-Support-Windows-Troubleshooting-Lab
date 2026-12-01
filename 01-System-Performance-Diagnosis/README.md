# Lab 1 – Windows System Performance Diagnosis

## 1. Overview

This lab demonstrates how to investigate a Windows computer that is reported to be running slowly.

The objective is to identify possible performance issues using built-in Windows diagnostic and monitoring tools.

## 2. Problem Statement

A user reports that their computer is running slowly and applications take longer than expected to respond.

## 3. Environment

- Operating System: Windows 10 / Windows 11
- Lab Type: Self-initiated practice
- Scenario: Simulated desktop support incident

## 4. Tools Used

- System Information (`msinfo32`)
- Task Manager
- Windows Startup Apps
- File Explorer
- Event Viewer (`eventvwr.msc`)

## 5. Troubleshooting Procedure

### Step 1 – Collect System Information
Opened System Information using `msinfo32` and reviewed the computer's operating system and hardware details.

### Step 2 – Monitor System Performance
Used Task Manager's Performance tab to inspect CPU, Memory, and Disk usage.

### Step 3 – Identify Resource-Heavy Applications
Reviewed running processes and checked CPU and Memory usage to identify applications consuming system resources.

### Step 4 – Check Disk Space
Inspected the C: drive storage capacity and available space.

**Finding:** Approximately 33% of the C: drive was used.

### Step 5 – Review Startup Applications
Checked startup applications and their startup impact.

**Finding:** No applications with High startup impact were identified.

### Step 6 – Check Windows System Logs
Opened Event Viewer and reviewed Windows Logs → System.

**Finding:** No recent Critical or Error events were identified during the inspection.

## 6. Results and Diagnosis

The initial investigation did not identify an obvious cause of the reported slow performance.

Further monitoring and investigation would be needed to identify the root cause.

## 7. Skills Demonstrated

- Windows system information collection
- CPU, Memory, and Disk monitoring
- Process investigation
- Storage inspection
- Startup application analysis
- Event Viewer inspection
- Technical documentation

## 8. Evidence

Screenshots documenting the troubleshooting process are stored in the project's `Screenshots` folder.

## 9. Conclusion

This exercise provided practical experience in investigating Windows performance complaints using built-in diagnostic tools and following a structured troubleshooting approach.

**Project Type:** Self-initiated IT Support practice lab. Not a paid customer engagement.
