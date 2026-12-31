# Windows Troubleshooting

## 1. Introduction

Windows troubleshooting is the process of identifying and resolving problems related to the Windows operating system, hardware, software, drivers, and system performance.

**Common responsibilities:**
- Diagnose system errors.
- Resolve startup and login problems.
- Manage applications and Windows services.
- Troubleshoot hardware and driver issues.
- Maintain system performance and security.

## 2. Important Windows Tools

| Tool | Purpose |
|---|---|
| Task Manager | Monitor CPU, RAM, and processes |
| Device Manager | Manage hardware and drivers |
| Event Viewer | Check system and application logs |
| Disk Management | Manage disks and partitions |
| Services | Start, stop, and manage services |
| Control Panel | Configure system settings |
| Windows Security | Check security and protection |

## 3. Essential Windows Commands

Run these commands in Command Prompt:

```cmd
systeminfo
ipconfig /all
ping google.com
sfc /scannow
chkdsk
tasklist
taskkill /PID 1234 /F
ipconfig /flushdns
```

**Note:** Run administrator-level commands in an elevated Command Prompt. Replace the example PID with the actual process ID.

## 4. Common Windows Problems

| Problem | Basic Troubleshooting |
|---|---|
| Slow computer | Check Task Manager and startup apps |
| No internet | Check IP, DNS, and connectivity |
| Application not opening | Restart or repair the application |
| Driver issue | Check Device Manager |
| Windows crashes | Review Event Viewer logs |
| Disk space full | Remove unnecessary files safely |

## 5. Windows Troubleshooting Workflow

1. Understand the reported issue.
2. Check error messages and symptoms.
3. Inspect system settings and logs.
4. Identify the possible cause.
5. Apply the appropriate fix.
6. Restart if required and test the solution.
7. Document the resolution.

## 6. Practical Tasks

- Open Task Manager and inspect CPU and RAM usage.
- Open Device Manager and check device status.
- Explore Windows Event Viewer logs.
- Run `ipconfig /all` and identify your IP configuration.
- Run `sfc /scannow` from an administrator terminal.
- Check available disk space using Disk Management.

## 7. Interview Questions

**Q1. What is Task Manager?**

A tool used to monitor running applications, processes, CPU, memory, and system performance.

**Q2. What is Device Manager?**

A Windows utility used to view and manage hardware devices and their drivers.

**Q3. What is Event Viewer?**

A Windows tool that records system, application, and security events for troubleshooting.

**Q4. What does SFC /scannow do?**

It scans protected Windows system files and attempts to repair corrupted files.

**Q5. What is a device driver?**

Software that allows the operating system to communicate with hardware devices.

## 8. Key Takeaways

Windows troubleshooting is an essential skill for Helpdesk, Desktop Support, Service Desk, and IT Support Engineers.

**Learning focus:** Windows OS | System Administration | Diagnostics | Hardware | Software Troubleshooting
