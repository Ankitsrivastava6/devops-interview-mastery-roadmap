# Linux Commands Quick Reference

## File Operations
```
ls -la              # List all with details
chmod 755 file      # rwxr-xr-x
chown user:group f  # Change owner
cp -r src dest      # Recursive copy
mv src dest         # Move/rename
rm -rf dir          # Remove (careful!)
find / -name "*.log"  # Find files
```

## Process Management
```
ps aux              # All processes
top / htop          # Real-time view
kill -9 PID         # Force kill
killall name        # Kill by name
systemctl status s  # Service status
journalctl -u s -f  # Follow logs
```

## Disk & Memory
```
df -h               # Disk space (human readable)
du -sh *            # Directory sizes
free -h             # Memory usage
iostat -x 1         # Disk I/O
```

## Network
```
ss -tulpn           # Listening ports & processes
ip addr             # IP addresses
ping -c 4 host      # Test connectivity
curl -I url         # HTTP headers
netstat -rn         # Routing table
```

## Permissions (4-2-1)
```
r = 4, w = 2, x = 1
755 = rwxr-xr-x (common for scripts)
644 = rw-r--r-- (common for files)
```

## Memory Hook
- **df** = Disk Free (filesystem overview)
- **du** = Disk Usage (directory sizes)
- **ss** = Socket Statistics (modern netstat)
- **systemctl** = System Control

## Common Paths
```
/var/log            # Log files
/etc                # Configuration
/home               # User directories
/tmp                # Temporary files
/var/lib            # Application data
```