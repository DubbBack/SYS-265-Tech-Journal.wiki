Your Proxmox Environment
Please Power down and say goodbye to web, nmon, and docker.  These systems will be deleted later this week. You keep ad01, fw01, mgmt01 and wks01. 
### Networking:
- controller : 10.0.5.90
- ansible1 : 10.0.5.91
- ansible2 : 10.0.5.92 
### Linux Accounts:
Create the following Linux accounts:  
- On controller, create a named sudo user (your name), & another sudo user named ‘deployer’
- On ansible1 and ansible2, create a sudo user named ‘deployer’
- All deployer passwords should be the same  
deployer password: SYSdep25
