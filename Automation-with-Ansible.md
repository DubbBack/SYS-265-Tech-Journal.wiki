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
Creating the datadog role:  
Edit the inventory.txt add the datadog role over ansible01-colin  
1. Create an encrypted vars file for the API key (best practice)  
From your Ansible project directory:  
```
mkdir -p group_vars
ansible-vault create group_vars/ansible01.yml
```
Password: Ch@mpl@1n!25  
Put this inside the vault file:  
```
datadog_api_key: "123456"
datadog_site: "datadoghq.com"
datadog_agent_major_version: 7
```
2. Create the playbook datadog.yml
```
---
- name: Install and configure Datadog Agent
  hosts: ansible01
  become: true
  gather_facts: true

  roles:
    - role: DataDog.datadog
      vars:
        # Optional nice-to-haves
        datadog_agent_flavor: "datadog-agent"
        datadog_config:
          tags:
            - "env:lab"
            - "role:ansible01"
          log_level: "info"
```