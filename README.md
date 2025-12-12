# TrueNAS Setup Guide & Our NAS Build

Team: bye (Biniam Hailu, Yonatan Bayeh, Eldar Uulu)

[How I Configure TrueNAS (Complete Setup Guide)](https://www.youtube.com/watch?v=67KtKoW4IM0)
[Step-by-Step Guide: How To Setup Tailscale on TrueNAS SCALE](https://www.youtube.com/watch?v=o0Py62k63_c)
## Project Goals  

- Reproduce a working TrueNAS system 


##  What We Did  

| Phase | Description |
|-------|-------------|
| Installation | Installed TrueNAS on custom hardware |
| Storage Pool Setup | Configured disk pools, RAID / ZFS, dataset layout |
| Network Configuration | Set up SMB/NFS shares, user permissions, network access |
| Service Setup | Enabled shares / services to access data over LAN |
| Testing & Verification | Verified file transfer, permissions, data integrity, uptime |

## How We Did It (High-Level Steps)  

1. Boot from TrueNAS installer (USB) → install OS to system disk  
2. On first login: configure network (static IP or DHCP)  
3. Add disks → create ZFS pool (e.g. RAIDZ, mirror, etc.)  
4. Create datasets / permissions / user accounts  
5. Configure sharing services (SMB, NFS)  
6. Mount shares on client machines (Linux / Windows), test file read/write 
