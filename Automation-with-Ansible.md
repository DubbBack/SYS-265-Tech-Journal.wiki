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
controller:  
```
sudo adduser colin
sudo usermod -aG sudo colin
sudo adduser deployer
sudo usermod -aG sudo deployer
```
ansible01 and 02:  
```
sudo adduser deployer
sudo passwd deployer
sudo usermod -aG wheel deployer
```
## Installing Ansible:
```
sudo apt update
sudo apt install -y ansible
ansible --version
```
Create /etc/sudoers.d/sys265 on all Linux systems:  
<img width="743" height="113" alt="image" src="https://github.com/user-attachments/assets/0ee431df-7471-4fce-927b-358d8d95b67b" />

On controller:  
```
sudo nano /etc/sudoers.d/sys265
```
On ansible01 and 02:
```
sudo vi /etc/sudoers.d/sys265
```

As the deployer user on controller, create an RSA keypair with a passphrase protected private key and using ssh-copy-id, add deployer@controller's public key to the deployer accounts on ansible1 and ansible2.  
```
eval $(ssh-agent)
ssh-keygen -t rsa -b 4096 -C "deployer"
```
Copy the public key to the remote server  
```
ssh-copy-id deployer@ansible01-colin
exit
ssh-copy-id deployer@ansible02-colin
```
## First run with ansible:
```
pwd
mkdir -p ansible/roles
cd ansible/
echo ansible01-colin >> inventory.txt
echo ansible02-colin >> inventory.txt
cat inventory.txt
ansible all -m ping -i inventory.txt
```
Now edit the inventory.txt file puting the webmin label under ansible02-colin  
Try a few ad-hoc operating system commands similar to the use of id below.  
ad-hoc commands:  
- ping
- shell
- dnf
- service
- user
- command  

#Note command will allow you run Linux commands with their normal arguments
```
ansible all -m command -a "ip a" -i inventory.txt
```
### Install Webmin:
```
mkdir -p ansible/roles
ansible-galaxy role install semuadmin.webmin -p ansible/roles
```
Next:
```
ls roles
```
If the roles directory does not show semuadmin.webmin go to the following directory, else skip:
```
cd /home/deployer/.ansible/
```
```
sudo nano roles/webmin.yml
```
Copy this:
```
---
- name: webmin SYS265
  hosts: webmin
  become: true

  vars:
    install_utilities: false
    enable_firewalld: true

  roles:
    - semuadmin.webmin

  # Optional “belt and suspenders” for RHEL/Rocky/CentOS: make sure firewalld is present/running
  tasks:
    - name: Ensure firewalld + python-firewall are installed (RHEL family)
      ansible.builtin.dnf:
        name:
          - firewalld
          - python3-firewall
        state: present
      when: ansible_facts.os_family == "RedHat"

    - name: Ensure firewalld is running (RHEL family)
      ansible.builtin.service:
        name: firewalld
        state: started
        enabled: true
      when: ansible_facts.os_family == "RedHat"

    - name: Open Webmin port (10000/tcp) via firewalld
      ansible.posix.firewalld:
        port: 10000/tcp
        permanent: true
        state: enabled
        immediate: true
      when: ansible_facts.os_family == "RedHat"
```
```
ansible-playbook -i inventory.txt roles/webmin.yml --syntax-check
```
Browse to http://ansible02-colin.colin.local:10000  

### Create a role on ansible01-colin
Creating a role that installs vim and curl  
1) Create the role skeleton  
From your Ansible project directory:  
```
mkdir -p roles/rocky_simple/{tasks,defaults,meta}
```
2) Create roles/rocky_simple/meta/main.yml  
```
cat > roles/rocky_simple/meta/main.yml <<'EOF'
---
galaxy_info:
  role_name: rocky_simple
  author: colin
  description: Simple baseline setup for Rocky Linux (packages + motd + chrony)
  license: MIT
  min_ansible_version: "2.12"
  platforms:
    - name: EL
      versions:
        - "8"
        - "9"
dependencies: []
EOF
```
3) Create roles/rocky_simple/defaults/main.yml
```
cat > roles/rocky_simple/defaults/main.yml <<'EOF'
---
rocky_simple_packages:
  - vim
  - curl

rocky_simple_motd_file: /etc/motd.d/99-ansible-managed
rocky_simple_motd_text: |
  Managed by Ansible.
  Host: {{ inventory_hostname }}
EOF
```
4) Create roles/rocky_simple/tasks/main.yml
```
cat > roles/rocky_simple/tasks/main.yml <<'EOF'
---
- name: Ensure this role only runs on Rocky/RHEL family
  ansible.builtin.assert:
    that:
      - ansible_facts.os_family == "RedHat"
    fail_msg: "This role is intended for Rocky/RHEL-family systems."

- name: Install baseline packages
  ansible.builtin.dnf:
    name: "{{ rocky_simple_packages }}"
    state: present

- name: Ensure /etc/motd.d exists
  ansible.builtin.file:
    path: /etc/motd.d
    state: directory
    mode: "0755"

- name: Add a small Ansible-managed MOTD snippet
  ansible.builtin.copy:
    dest: "{{ rocky_simple_motd_file }}"
    content: "{{ rocky_simple_motd_text }}\n"
    owner: root
    group: root
    mode: "0644"

- name: Ensure chrony is installed
  ansible.builtin.dnf:
    name: chrony
    state: present

- name: Enable and start chronyd
  ansible.builtin.service:
    name: chronyd
    state: started
    enabled: true
EOF
```
5) Create a tiny playbook to run the role  
Create roles/rocky_simple.yml (or site.yml):  
```
cat > roles/rocky_simple.yml <<'EOF'
---
- name: Apply simple Rocky baseline role
  hosts: ansible01-colin
  become: true
  gather_facts: true

  roles:
    - rocky_simple
EOF
```
6) Run it
```
ansible-playbook -i inventory.txt roles/rocky_simple.yml
```
7) Quick verification commands
```
ansible ansible01-colin -i inventory.txt -b -m shell -a "rpm -q vim curl chrony && systemctl is-active chronyd && ls -l /etc/motd.d/99-ansible-managed && cat /etc/motd.d/99-ansible-managed"
```
### Windows Automation Preparing MGMT01 for Ansible
Run on controller:  
```
nano ~/.ansible/inventory.txt
```
Use this Windows section and replace <your_passwd>:  
```
[windows_mgmt]
mgmt01-colin.colin.local
[windows_mgmt:vars]
ansible_connection=ssh
ansible_shell_type=powershell
ansible_user=colin.woodrow-adm
ansible_password=<your_passwd>
```
Install sshpass:  
```
sudo apt update
sudo apt install sshpass -y
```
Run on MGMT01 Admin PowerShell:  
```
New-NetFirewallRule -DisplayName "Allow ICMPv4 Echo" -Protocol ICMPv4 -IcmpType 8 -Direction Inbound -Action Allow
```
Install OpenSSH Server on MGMT01  
```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
```
Force SSH to launch PowerShell (important for Ansible)  
```
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
Restart-Service sshd
```
SSH from controller  
```
ssh colin.woodrow-adm@colin.local@mgmt01-colin
exit
```
win_ping to MGMT01  
Fix: Add MGMT01 fingerprint to known_hosts
Run on controller:
```
cd ~/.ansible
ssh-keyscan -H mgmt01-colin.colin.local >> ~/.ssh/known_hosts
ssh-keyscan -H 10.0.5.10 >> ~/.ssh/known_hosts
```
Run win_ping:
```
ansible windows_mgmt -i inventory.txt -m win_ping
```
### Setup win_ping for BOTH MGMT01 and WKS01  
11.1 Confirm WKS01 network config  
Run on WKS01:
```
ipconfig /all
```
Confirm WKS01 shows 10.0.5.150, GW 10.0.5.2, DNS 10.0.5.5, domain colin.local.

Allow ping to WKS01  
Run on WKS01 Admin PowerShell:  
```
New-NetFirewallRule -DisplayName "Allow ICMPv4 Echo" -Protocol ICMPv4 -IcmpType 8 -Direction Inbound -Action Allow
```
11.3 Install OpenSSH Server on WKS01 and fix BITS
Check OpenSSH state:  
Add wks1 to your inventory  
```
[windows_wks]
wks01-colin.colin.local

[windows:children]
windows_mgmt
windows_wks

[windows_wks:vars]
ansible_connection=ssh
ansible_shell_type=powershell
ansible_user=colin.woodrow-adm
ansible_password=<your_passwd>
```
Check OpenSSH state:
```
Get-WindowsCapability -Online | Where-Object Name -like "OpenSSH.Server*" | Select Name, State
```
Expected: NotPresent  
Confirm internet:  
```
Test-NetConnection download.windowsupdate.com -Port 443
Test-NetConnection www.microsoft.com -Port 443
```
Expected: TcpTestSucceeded : True  
Check services:  
```
sc.exe query bits
sc.exe query wuauserv
```
In my run, BITS was STOPPED, which caused install hangs.  
Fix and start BITS:  
```
sc.exe config bits start= delayed-auto
sc.exe start bits
sc.exe query bits
```
Expected after fix: STATE : 4 RUNNING  
### Install OpenSSH:  
```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
```
## Problem Encountered:
sshd.server was not installed or not present instead it says staged  
The fix requires restarting the computer so it can update, which will take forever.  

Start sshd + enable:
```
Start-Service sshd
Set-Service sshd -StartupType Automatic
Get-Service sshd
```
Allow inbound TCP 22:
```
New-NetFirewallRule -Name "OpenSSH-Server-In-TCP" -DisplayName "OpenSSH Server (sshd)" -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22
```
Verify listening:
```
netstat -ano | findstr ":22"
```
Verify from controller:
```
nc -vz 10.0.5.150 22
```
11.4 Add WKS01 fingerprint to controller known_hosts
```
ssh-keyscan -H wks01-colin.colin.local >> ~/.ssh/known_hosts
ssh-keyscan -H 10.0.5.150 >> ~/.ssh/known_hosts
```
11.5 Fix "Parameter format not correct - ;" (CMD vs PowerShell)
Force PowerShell as the SSH default shell:
```
New-Item -Path HKLM:\SOFTWARE\OpenSSH -Force | Out-Null
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
Restart-Service sshd
```
Final Dev 11 command:
```
ansible windows -i inventory.txt -m win_ping
```
Expected: both pong
### Install apps using Chocolatey
Run on WKS01 Admin PowerShell:  
```
net localgroup administrators
net localgroup administrators "COLIN\colin.woodrow-adm" /add
```
12.2 NEW inventory for Deliverable 12 installs
Run on controller:
```
nano ~/.ansible/inventory.txt
```
Update the user to admin for install time:
```
[windows]
mgmt01-colin
wks01-colin

[windows_wks:vars]
ansible_connection=ssh
ansible_shell_type=powershell
ansible_user=colin.woodrow-adm
ansible_password=<your_passwd>
```
### Create windows software playbook
Run on controller:  
```
nano ~/.ansible/roles/windows_software.yml
```
Paste:
```
- name: Install Windows applications with Chocolatey
  hosts: windows
  tasks:
    - name: Install Firefox, 7zip, and Notepad++
      win_chocolatey:
        name:
          - firefox
          - 7zip
          - notepadplusplus
        state: present
```
### Run playbook
```
cd ~/.ansible
ansible-playbook -i inventory.txt roles/windows_software.yml
```
12.5 Chocolatey BROKE on WKS01 (what happened + fix)
Problem: Ansible bootstrap said choco.exe missing.

Check file:
```
ansible wks01-colin.colin.local -i inventory.txt -m win_shell -a "dir C:\ProgramData\chocolatey\bin\choco.exe"
```
### Run on WKS01 Admin PowerShell:
```
Remove-Item -Recurse -Force C:\ProgramData\chocolatey -ErrorAction SilentlyContinue
Remove-Item -Recurse -Force "$env:ALLUSERSPROFILE\chocolatey" -ErrorAction SilentlyContinue
Remove-Item -Recurse -Force "$env:TEMP\chocolatey" -ErrorAction SilentlyContinue
shutdown /r /t 0
```
After reboot reinstall:
```
Set-ExecutionPolicy Bypass -Scope Process -Force;
[System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072;
iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```
Verify from controller:  
```
ansible wks01-colin.colin.local -i inventory.txt -m win_shell -a "dir C:\ProgramData\chocolatey\bin\choco.exe"
```
Re-run playbook:  
```
ansible-playbook -i inventory.txt roles/windows_software.yml
```
### Verify Notepad++ installed on MGMT01
Chocolatey v2.6 removed --local-only. Use:  
Run on MGMT01 PowerShell:  
```
C:\ProgramData\chocolatey\bin\choco.exe list
```
Expected: notepadplusplus appears in the installed packages list.