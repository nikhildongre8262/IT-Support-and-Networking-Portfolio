# Linux System Administration

## 1. Introduction

Linux is an open-source operating system widely used in servers, cloud infrastructure, networking, and cybersecurity.

Linux system administration involves managing users, files, permissions, services, processes, and system resources.

## 2. Popular Linux Distributions

| Distribution | Common Use |
|---|---|
| Ubuntu | Desktop, servers, learning |
| Debian | Stable servers |
| Red Hat Enterprise Linux | Enterprise environments |
| Fedora | Development and testing |
| Kali Linux | Security testing |

## 3. Essential Linux Commands

| Command | Purpose |
|---|---|
| `pwd` | Display current directory |
| `ls -la` | List files and directories |
| `cd` | Change directory |
| `mkdir` | Create a directory |
| `touch` | Create an empty file |
| `cp` | Copy files |
| `mv` | Move or rename files |
| `rm` | Remove files |
| `cat` | Display file contents |
| `grep` | Search text |
| `df -h` | Check disk space |
| `free -h` | Check memory usage |
| `top` | Monitor processes |

## 4. User and Group Management

Linux supports multiple users and groups to manage system access.

Important commands:

```bash
whoami
id
sudo adduser username
sudo usermod -aG groupname username
sudo passwd username
sudo groupadd groupname
```

**Note:** Use administrator privileges only when required. Replace example usernames and group names with valid values.

## 5. File Permissions

Linux permissions control who can read, write, or execute files.

| Permission | Meaning | Value |
|---|---|---|
| Read (r) | View contents | 4 |
| Write (w) | Modify contents | 2 |
| Execute (x) | Execute a file | 1 |

Example:

```bash
ls -l
chmod 755 script.sh
chmod 644 notes.txt
sudo chown user:group notes.txt
```

## 6. Process and Service Management

```bash
ps aux
top
kill PID
systemctl status ssh
sudo systemctl restart ssh
sudo systemctl enable ssh
```

These commands help monitor processes and manage system services. Service names can differ between distributions.

## 7. Linux Networking Commands

```bash
ip addr
ip route
ping google.com
nslookup google.com
ss -tuln
hostname
```

Useful for checking IP addresses, routing, connectivity, DNS, and listening ports.

## 8. Practical Tasks

- Check your Linux username using `whoami`.
- Create a directory and a text file.
- Create a test user in a lab environment.
- Practise file permissions using `chmod`.
- Check disk and memory usage.
- Inspect running processes using `top`.
- Check network interfaces using `ip addr`.

## 9. Interview Questions

**Q1. What is Linux?**

Linux is an open-source operating system based on the Linux kernel.

**Q2. What is sudo?**

It allows an authorized user to execute commands with elevated privileges.

**Q3. What is the difference between chmod and chown?**

chmod changes file permissions, while chown changes file ownership.

**Q4. What is SSH?**

Secure Shell is a protocol used for secure remote access to systems.

**Q5. What is systemctl?**

A command-line utility used to manage services under systemd.

## 10. Key Takeaways

Linux administration is important for managing servers, troubleshooting systems, and supporting IT infrastructure.

**Learning focus:** Linux Commands | User Management | File Permissions | Processes | Services | Networking
