# TrueNAS Setup Guide & Our NAS Build

Team: bye (Biniam Hailu, Yonatan Bayeh, Eldar Uulu)

Based on video: "How I Configure TrueNAS (Complete Setup Guide)"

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

>  Note: Detailed commands, screenshots, and paths are stored in docs/setup-notes.md — see that file for full step-by-step walkthrough.  

<!-- ##  Artifacts / Screenshots  

Check assets/ — contains screenshots from each major step (installer, pool creation, network config, share access).   -->

##  License  

