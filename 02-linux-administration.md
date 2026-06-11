# Linux Interview Mastery

## Frequently Asked Questions

**Q1: What is the difference between soft link and hard link?**

**Answer:**
```
Hard Link:
- Points directly to file's inode (data location)
- Same inode number as original file
- Cannot link across different filesystems
- File exists until all hard links are deleted
- Created with: ln originalfile hardlink

Soft Link (Symbolic Link):
- Points to the file path, not inode
- Different inode number
- Can link across filesystems
- Becomes broken if original file is deleted
- Created with: ln -s originalfile softlink

Example use: Soft links for creating shortcuts, hard links for backups.
```

**Memory Hook:** "Hard = same house (inode), Soft = address pointer"

---

**Q2: Explain Linux file permissions.**

**Answer:**
```
Linux has three permission types:
- r (read) = 4
- w (write) = 2
- x (execute) = 1

Three user categories:
- Owner (u)
- Group (g)
- Others (o)

Example: 755 means:
- Owner: 7 = rwx (read, write, execute)
- Group: 5 = r-x (read, execute)
- Others: 5 = r-x (read, execute)

Command: chmod 755 script.sh
```

**Memory Trick:** "Read Write Execute" → 4 2 1

---

**Q3: How do you find files larger than 100MB?**

**Answer:**
```
Command:
find / -type f -size +100M

Breakdown:
- find = search command
- / = start from root
- -type f = only files, not directories
- +100M = larger than 100 megabytes

To find and delete:
find /var/log -type f -size +100M -exec rm {} \;

With human readable output:
find / -type f -size +100M -exec ls -lh {} \;
```

---

## Troubleshooting Scenarios

### Scenario 1: Server is slow

**Step-by-Step Troubleshooting:**

**Answer:**
```
Step 1: Check overall system health
```
uptime          # Check load average
top -c          # See processes sorted by CPU
free -h         # Check memory usage
df -h           # Check disk space
```

```
Step 2: If high CPU
```
top             # Identify process using most CPU
ps aux --sort=-%cpu | head  # Top CPU processes
kill -9 <PID>   # Kill if needed (last resort)
```

```
Step 3: If high memory
```
free -h         # Check if swap is being used
ps aux --sort=-%mem | head  # Top memory processes
dmesg | grep -i kill  # Check if OOM killer ran
```

```
Step 4: If disk full
```
df -h           # Find full partition
du -sh /*       # Check directory sizes
du -sh /var/*   # Check /var specifically (logs)
journalctl --vacuum-time=3d  # Clean old logs
```

```
Step 5: If network issue
```
ss -tulpn       # Check listening ports
netstat -rn     # Check routing
ping 8.8.8.8    # Test connectivity
```

**Common Root Causes:**
- Disk full causing application crashes
- Memory leak in application
- Runaway process consuming CPU
- Log files growing without rotation

---

### Scenario 2: Service is not starting

**Answer:**
```
Step 1: Check service status
```
systemctl status nginx
journalctl -u nginx -n 50 --no-pager
```

```
Step 2: Check configuration syntax
```
nginx -t        # Test nginx config
apachectl configtest  # For Apache
```

```
Step 3: Check port availability
```
ss -tulpn | grep :80
lsof -i :80     # See what's using the port
```

```
Step 4: Check dependencies
```
systemctl list-dependencies nginx
```

```
Step 5: Check logs for specific errors
```
tail -f /var/log/nginx/error.log
```

**Common Issues:**
- Port already in use
- Configuration syntax error
- Missing dependency (database not running)
- Permission denied on log or pid file

---

### Scenario 3: Disk space issue

**Answer:**
```
Immediate check:
df -h           # See which partition is full

Find large files:
du -sh /* 2>/dev/null | sort -h
find / -type f -size +100M 2>/dev/null

Common locations to check:
/var/log        # Log files
/var/lib/docker # Docker images and containers
/tmp            # Temporary files
/home           # User files

Clean up commands:
journalctl --vacuum-time=7d    # Remove logs older than 7 days
docker system prune -a         # Clean unused Docker resources
find /tmp -type f -mtime +7 -delete  # Delete old temp files
```

---

## Performance Issues

**Q: How do you troubleshoot high load average?**

**Answer:**
```
1. Check what load average means:
   - Load average shows processes waiting for CPU or I/O
   - Compare to number of CPU cores: nproc

2. Investigate:
```
uptime                    # See load average
cat /proc/loadavg
mpstat -P ALL 1 5         # Per-CPU usage
iostat -x 1 5             # Disk I/O wait
pidstat 1 5               # Per-process CPU usage
```

3. Common causes:
   - Too many processes running
   - I/O wait (disk bottleneck)
   - CPU-bound application
```

---

## Networking Issues

**Q: Server cannot connect to database on another server**

**Answer:**
```
Step 1: Basic connectivity
```
ping <db-server-ip>
telnet <db-server-ip> 3306
nc -zv <db-server-ip> 3306
```

```
Step 2: Check firewall
```
sudo iptables -L -n | grep 3306
sudo ufw status
sudo firewall-cmd --list-all
```

```
Step 3: Check from database server side
```
netstat -tulpn | grep 3306
ss -tulpn | grep 3306
sudo systemctl status mysql
```

```
Step 4: Check DNS resolution
```
nslookup db-server
dig db-server
```

```
Step 5: Check routing
```
ip route
traceroute <db-server-ip>
```

---

## Security-Related Scenarios

**Q: How do you secure an SSH server?**

**Answer:**
```
1. Configuration changes in /etc/ssh/sshd_config:
```
Port 2222                    # Change default port
PermitRootLogin no           # Disable root login
PasswordAuthentication no    # Use key-based only
PubkeyAuthentication yes     # Enable public key auth
MaxAuthTries 3               # Limit login attempts
ClientAliveInterval 300      # Timeout inactive sessions
AllowUsers specificuser      # Whitelist users
```

```
2. Key-based authentication:
ssh-keygen -t rsa -b 4096
ssh-copy-id user@server

3. Firewall rules:
ufw allow 2222/tcp
ufw enable

4. Fail2ban for brute force protection:
sudo apt install fail2ban
```

---

## Common Linux Commands Quick Reference

```
# File operations
ls -la              # List all with details
chmod 755 file      # Set permissions
chown user:group file
cp -r source dest   # Recursive copy
mv source dest      # Move/rename
rm -rf directory    # Remove recursively (careful!)
find / -name "*.log"  # Find files

# Process management
ps aux              # All processes
top                 # Real-time monitoring
htop                # Better top (if installed)
kill -9 PID         # Force kill
killall processname # Kill by name
nice -n 10 command  # Run with priority
nohup command &     # Run in background

# System information
uname -a            # Kernel info
cat /etc/os-release # OS version
uptime              # System uptime and load
whoami              # Current user
id                  # User and group IDs
env                 # Environment variables

# Network
ip addr             # Show IP addresses
ss -tulpn           # Listening ports and processes
netstat -rn         # Routing table
ping -c 4 host      # Test connectivity
curl -I url         # HTTP headers
wget url            # Download file

# Disk and filesystems
df -h               # Disk space (human readable)
du -sh *            # Directory sizes
mount               # Show mounted filesystems
fdisk -l            # List disks
lsblk               # List block devices

# Logs
journalctl -u service -f    # Follow service logs
tail -f /var/log/syslog     # Follow system log
dmesg                       # Kernel messages
last                        # Login history
```

---

## Service Management

```
# Systemd commands
systemctl status service        # Check status
systemctl start service         # Start service
systemctl stop service          # Stop service
systemctl restart service       # Restart service
systemctl enable service        # Enable on boot
systemctl disable service       # Disable on boot
systemctl list-units --type=service  # List all services
journalctl -u service -n 100    # View service logs
```

---

## User and Permission Management

```
# User management
useradd username                # Create user
userdel username                # Delete user
usermod -aG group username      # Add to group
passwd username                 # Change password
chage -l username               # Password aging info

# Group management
groupadd groupname              # Create group
groupdel groupname              # Delete group
groups username                 # Show user groups

# File permissions
chmod 755 file                  # rwxr-xr-x
chmod u+x file                  # Add execute for owner
chmod g-w file                  # Remove write for group
chown user:group file           # Change owner and group
chown -R user directory         # Recursive ownership
```