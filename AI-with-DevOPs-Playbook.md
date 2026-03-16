```
nano spring_break_ansible_labs_colin.yml
```
```
ansible-playbook -i inventory.txt roles/spring_break_ansible_labs_colin.yml --check --tags group01
```
```
ansible-playbook -i inventory.txt roles/spring_break_ansible_labs_colin.yml --tags group01
```
```
ssh colin.woodrow-adm@mgmt01-colin
ansible mgmt01-colin -i inventory.txt -m ansible.windows.win_ping -vvv
```
```
[datadog]
ansible01-colin

[webmin]
ansible02-colin

[windows_dc]
ad01-colin

[windows_mgmt]
mgmt01-colin

[windows_wks]
wks01-colin ansible_host=10.0.5.150

[windows:children]
windows_dc
windows_mgmt
windows_wks

[windows:vars]
ansible_connection=ssh
ansible_shell_type=powershell
ansible_user=colin.woodrow-adm
ansible_password=DubbBack4Days!
```

```
---
# ============================================================================
# File: spring_break_ansible_labs_colin.yml
#
# Purpose:
#   Five self-learning Ansible lab groups for a mixed Windows / Linux lab.
#
# Environment:
#   - Domain Controller: ad01-colin (Windows Server 2022 Core, AD DS + DNS)
#   - Management Server: mgmt01-colin (Windows Server 2022 GUI)
#   - Client: wks01-colin (Windows 11)
#   - Ubuntu Ansible Controller: controller01-colin
#   - Rocky hosts: ansible01-colin, ansible02-colin
#
# Design goals:
#   - Moderate difficulty for Spring Break learning
#   - One complete YAML file
#   - Includes comments, logic, summaries, blocks, and error handling
#   - Uses GPO PowerShell cmdlets instead of the Group Policy Management Console
#   - Friendly to --check where practical
#
# Suggested usage:
#   ansible-playbook -i inventory.txt spring_break_ansible_labs_colin.yml --check
#   ansible-playbook -i inventory.txt spring_break_ansible_labs_colin.yml
#
# Assumptions:
#   - Inventory contains hostnames exactly as listed above
#   - [windows] contains: ad01-colin, mgmt01-colin, wks01-colin
#   - [rocky] contains: ansible01-colin, ansible02-colin
#   - WinRM / SSH connectivity already works
#   - DNS already works
#
# IMPORTANT:
#   - GPOs are linked to the domain root: DC=colin,DC=local
#   - The lab intent is to affect domain-joined member hosts, especially
#     mgmt01-colin and wks01-colin
#   - Since the GPO is linked to the domain root, ad01-colin may still be in
#     scope unless you later narrow targeting with OU placement, WMI filtering,
#     or security filtering
# ============================================================================

# ----------------------------------------------------------------------------
# Global variables shared by many plays
# ----------------------------------------------------------------------------
- name: "Global variables and friendly preface"
  hosts: localhost
  gather_facts: false
  vars:
    domain_dn: "DC=colin,DC=local"
    domain_fqdn: "colin.local"
    dc_host: "ad01-colin"
    windows_member_hosts:
      - mgmt01-colin
      - wks01-colin
    ubuntu_host: "controller01-colin"
    rocky_hosts:
      - ansible01-colin
      - ansible02-colin
    linux_union_group: "controller01-colin:rocky"
  tasks:
    - name: "Show startup reminder"
      ansible.builtin.debug:
        msg:
          - "Starting Spring Break lab playbook for colin.local."
          - "Recommended workflow: test one group at a time with --check first."
          - "Example: --tags group01"

# ============================================================================
# GROUP 01
# Theme:
#   Baseline folders, report collection, SSH hardening, Windows baseline
#   firewall/SMBv1, and 3 easy GPO hardening settings.
# ============================================================================

# ----------------------------------------------------------------------------
# GROUP 01 - System Administration Element 1 + Hardening Element 1 (Linux)
# ----------------------------------------------------------------------------
- name: "Group 01 - Linux baseline folders, reports, and SSH hardening"
  hosts: "controller01-colin:rocky"
  become: true
  gather_facts: true
  vars:
    ssh_service_name: "{{ 'ssh' if ansible_facts.os_family == 'Debian' else 'sshd' }}"
  tasks:
    - name: "GROUP 01 | Summary"
      ansible.builtin.debug:
        msg:
          - "Group 01 on Linux:"
          - "1) Create learning directories and a host report."
          - "2) Harden SSH by disabling root login and password authentication."

    - name: "Create common learning directories"
      ansible.builtin.file:
        path: "{{ item }}"
        state: directory
        mode: "0755"
      loop:
        - /opt/labtools
        - /opt/labtools/reports
        - /var/log/lab
      tags: ["group01", "sysadmin"]

    - name: "Write a simple host baseline report"
      ansible.builtin.copy:
        dest: /opt/labtools/reports/group01_baseline.txt
        mode: "0644"
        content: |
          Group 01 baseline report
          =======================
          Hostname: {{ inventory_hostname }}
          FQDN: {{ ansible_facts.fqdn | default('unknown') }}
          OS Family: {{ ansible_facts.os_family }}
          Distribution: {{ ansible_facts.distribution }} {{ ansible_facts.distribution_version }}
          Default IPv4: {{ ansible_facts.default_ipv4.address | default('unknown') }}
          Domain Reference: {{ domain_fqdn | default('colin.local') }}
      tags: ["group01", "sysadmin"]

    - name: "Apply SSH hardening settings with a safety block"
      block:
        - name: "Disable SSH root login"
          ansible.builtin.lineinfile:
            path: /etc/ssh/sshd_config
            regexp: '^#?\s*PermitRootLogin\s+'
            line: 'PermitRootLogin no'
            backup: true
          notify: "restart ssh service"
          tags: ["group01", "hardening"]

        - name: "Disable SSH password authentication"
          ansible.builtin.lineinfile:
            path: /etc/ssh/sshd_config
            regexp: '^#?\s*PasswordAuthentication\s+'
            line: 'PasswordAuthentication no'
            backup: true
          notify: "restart ssh service"
          tags: ["group01", "hardening"]

        - name: "Ensure sshd_config permissions are reasonable"
          ansible.builtin.file:
            path: /etc/ssh/sshd_config
            owner: root
            group: root
            mode: "0600"
          tags: ["group01", "hardening"]

      rescue:
        - name: "Explain failure in Linux Group 01 hardening block"
          ansible.builtin.debug:
            msg: "Group 01 Linux hardening hit an issue on {{ inventory_hostname }}. Check sshd_config syntax before retrying."
      always:
        - name: "Group 01 Linux completion note"
          ansible.builtin.debug:
            msg: "Completed Group 01 Linux tasks on {{ inventory_hostname }}."

  handlers:
    - name: "restart ssh service"
      ansible.builtin.service:
        name: "{{ ssh_service_name }}"
        state: restarted

# ----------------------------------------------------------------------------
# GROUP 01 - System Administration Element 2 + Hardening Element 2 (Windows)
# ----------------------------------------------------------------------------
- name: "Group 01 - Windows baseline folders, reports, firewall, SMBv1"
  hosts: windows
  gather_facts: true
  tasks:
    - name: "GROUP 01 | Summary"
      ansible.builtin.debug:
        msg:
          - "Group 01 on Windows:"
          - "1) Create C:\\LabData and write a quick host report."
          - "2) Enforce firewall enabled and disable SMBv1."

    - name: "Create C:\\LabData and C:\\LabData\\Reports"
      ansible.windows.win_file:
        path: "{{ item }}"
        state: directory
      loop:
        - C:\LabData
        - C:\LabData\Reports
      tags: ["group01", "sysadmin"]

    - name: "Write a quick Windows baseline report"
      ansible.windows.win_copy:
        dest: C:\LabData\Reports\group01_baseline.txt
        content: |
          Group 01 baseline report
          =======================
          Hostname: {{ ansible_facts.hostname | default(inventory_hostname) }}
          OS: {{ ansible_facts.os_name | default('Windows') }}
          Domain: {{ ansible_facts.domain | default('colin.local') }}
      tags: ["group01", "sysadmin"]

    - name: "Enable firewall on all profiles"
      ansible.windows.win_shell: |
        Set-NetFirewallProfile -Profile Domain,Private,Public -Enabled True
      changed_when: not ansible_check_mode
      tags: ["group01", "hardening"]

    - name: "Disable SMBv1 feature if present"
      ansible.windows.win_shell: |
        $feature = Get-WindowsOptionalFeature -Online -FeatureName SMB1Protocol
        if ($feature.State -ne 'Disabled') {
          Disable-WindowsOptionalFeature -Online -FeatureName SMB1Protocol -NoRestart
          Write-Output "SMBv1 disabled"
        } else {
          Write-Output "SMBv1 already disabled"
        }
      register: smb1_disable
      changed_when: "'disabled' in (smb1_disable.stdout | lower)"
      tags: ["group01", "hardening"]

    - name: "Group 01 Windows completion note"
      ansible.builtin.debug:
        msg: "Completed Group 01 Windows tasks on {{ inventory_hostname }}."

# ----------------------------------------------------------------------------
# GROUP 01 - AD DS GPO hardening (3 settings) using PowerShell cmdlets
# ----------------------------------------------------------------------------
- name: "Group 01 - AD DS GPO hardening for member Windows hosts"
  hosts: ad01-colin
  gather_facts: false
  vars:
    domain_dn: "DC=colin,DC=local"
    gpo_name: "Lab Group 01 - Easy User + Computer Hardening"
  tasks:
    - name: "Explain Group 01 GPO goals"
      ansible.builtin.debug:
        msg:
          - "Group 01 GPO adds 3 basic settings:"
          - "1) Secure screen saver timeout for users"
          - "2) Require screen saver password"
          - "3) Disable AutoRun for computers"
          - "Lab intent: member Windows hosts such as mgmt01-colin and wks01-colin."

    - name: "Check that the GroupPolicy module exists on ad01-colin"
      ansible.windows.win_shell: |
        if (Get-Module -ListAvailable -Name GroupPolicy) {
          Write-Output "present"
        } else {
          Write-Output "missing"
          exit 1
        }
      register: gp_module_group01
      changed_when: false
      failed_when: "'present' not in gp_module_group01.stdout"

    - name: "Create or update Group 01 GPO"
      ansible.windows.win_shell: |
        Import-Module GroupPolicy

        $gpoName = "{{ gpo_name }}"
        $target  = "{{ domain_dn }}"

        $existing = Get-GPO -Name $gpoName -ErrorAction SilentlyContinue
        if (-not $existing) {
          New-GPO -Name $gpoName | Out-Null
        }

        $link = Get-GPInheritance -Target $target | Select-Object -ExpandProperty GpoLinks | Where-Object { $_.DisplayName -eq $gpoName }
        if (-not $link) {
          New-GPLink -Name $gpoName -Target $target | Out-Null
        }

        Set-GPRegistryValue -Name $gpoName `
          -Key "HKCU\Software\Policies\Microsoft\Windows\Control Panel\Desktop" `
          -ValueName "ScreenSaveActive" -Type String -Value "1"

        Set-GPRegistryValue -Name $gpoName `
          -Key "HKCU\Software\Policies\Microsoft\Windows\Control Panel\Desktop" `
          -ValueName "ScreenSaverIsSecure" -Type String -Value "1"

        Set-GPRegistryValue -Name $gpoName `
          -Key "HKCU\Software\Policies\Microsoft\Windows\Control Panel\Desktop" `
          -ValueName "ScreenSaveTimeOut" -Type String -Value "900"

        Set-GPRegistryValue -Name $gpoName `
          -Key "HKLM\Software\Microsoft\Windows\CurrentVersion\Policies\Explorer" `
          -ValueName "NoDriveTypeAutoRun" -Type DWord -Value 255

        Write-Output "Group 01 GPO configured"
      changed_when: not ansible_check_mode
      tags: ["group01", "gpo", "hardening"]

    - name: "Group 01 GPO summary"
      ansible.builtin.debug:
        msg: "Group 01 GPO configured on ad01-colin."

# ----------------------------------------------------------------------------
# GROUP 01 - Countdown
# ----------------------------------------------------------------------------
- name: "Group 01 - Countdown"
  hosts: localhost
  gather_facts: false
  tasks:
    - ansible.builtin.debug:
        msg: "Group 01 complete... 2"
    - ansible.builtin.pause:
        seconds: 1
    - ansible.builtin.debug:
        msg: "Continuing in... 1"
    - ansible.builtin.pause:
        seconds: 1

# ============================================================================
# GROUP 02
# Theme:
#   Name resolution checks, journald persistence, Windows Defender/firewall
#   logging, and 3 slightly different GPO settings.
# ============================================================================

- name: "Group 02 - Linux DNS checks and journald persistence"
  hosts: "controller01-colin:rocky"
  become: true
  gather_facts: true
  tasks:
    - name: "GROUP 02 | Summary"
      ansible.builtin.debug:
        msg:
          - "Group 02 on Linux:"
          - "1) Record DNS lookup results and resolver config."
          - "2) Enable persistent systemd journal storage with a size limit."

    - name: "Capture resolver configuration"
      ansible.builtin.command: cat /etc/resolv.conf
      register: resolv_conf_group02
      changed_when: false
      tags: ["group02", "sysadmin"]

    - name: "Write DNS troubleshooting notes"
      ansible.builtin.copy:
        dest: /opt/labtools/reports/group02_dns_check.txt
        mode: "0644"
        content: |
          Group 02 DNS / resolver report
          ==============================
          Host: {{ inventory_hostname }}
          Nameserver configuration:
          {{ resolv_conf_group02.stdout | default('No output collected') }}
      tags: ["group02", "sysadmin"]

    - name: "Ensure /var/log/journal exists"
      ansible.builtin.file:
        path: /var/log/journal
        state: directory
        owner: root
        group: systemd-journal
        mode: "2755"
      tags: ["group02", "hardening"]

    - name: "Configure persistent journald storage"
      ansible.builtin.lineinfile:
        path: /etc/systemd/journald.conf
        regexp: '^#?Storage='
        line: 'Storage=persistent'
        backup: true
      notify: "restart journald"
      tags: ["group02", "hardening"]

    - name: "Set a modest journal size limit"
      ansible.builtin.lineinfile:
        path: /etc/systemd/journald.conf
        regexp: '^#?SystemMaxUse='
        line: 'SystemMaxUse=300M'
        backup: true
      notify: "restart journald"
      tags: ["group02", "hardening"]

  handlers:
    - name: "restart journald"
      ansible.builtin.service:
        name: systemd-journald
        state: restarted

- name: "Group 02 - Windows name resolution checks and Defender/firewall logging"
  hosts: windows
  gather_facts: true
  tasks:
    - name: "GROUP 02 | Summary"
      ansible.builtin.debug:
        msg:
          - "Group 02 on Windows:"
          - "1) Record basic DNS resolution results."
          - "2) Confirm Defender real-time monitoring and firewall logging."

    - name: "Resolve ad01-colin and save output"
      ansible.windows.win_shell: |
        "=== Group 02 DNS test ===" | Out-File C:\LabData\Reports\group02_dns_test.txt
        Resolve-DnsName ad01-colin | Out-File C:\LabData\Reports\group02_dns_test.txt -Append
      changed_when: not ansible_check_mode
      tags: ["group02", "sysadmin"]

    - name: "Ensure Microsoft Defender real-time monitoring is enabled"
      ansible.windows.win_shell: |
        Set-MpPreference -DisableRealtimeMonitoring $false
      changed_when: not ansible_check_mode
      tags: ["group02", "hardening"]

    - name: "Enable firewall logging on all profiles"
      ansible.windows.win_shell: |
        Set-NetFirewallProfile -Profile Domain,Private,Public -LogAllowed True -LogBlocked True -LogFileName 'C:\Windows\System32\LogFiles\Firewall\pfirewall.log'
      changed_when: not ansible_check_mode
      tags: ["group02", "hardening"]

- name: "Group 02 - AD DS GPO hardening for member Windows hosts"
  hosts: ad01-colin
  gather_facts: false
  vars:
    domain_dn: "DC=colin,DC=local"
    gpo_name: "Lab Group 02 - Identity and User Restriction Hardening"
  tasks:
    - name: "Explain Group 02 GPO goals"
      ansible.builtin.debug:
        msg:
          - "Group 02 GPO adds 3 settings:"
          - "1) Hide last signed-in username"
          - "2) Disable command prompt for users"
          - "3) Disable registry editing tools for users"
          - "Lab intent: member Windows hosts such as mgmt01-colin and wks01-colin."

    - name: "Create or update Group 02 GPO"
      ansible.windows.win_shell: |
        Import-Module GroupPolicy

        $gpoName = "{{ gpo_name }}"
        $target  = "{{ domain_dn }}"

        if (-not (Get-GPO -Name $gpoName -ErrorAction SilentlyContinue)) {
          New-GPO -Name $gpoName | Out-Null
        }

        $link = Get-GPInheritance -Target $target | Select-Object -ExpandProperty GpoLinks | Where-Object { $_.DisplayName -eq $gpoName }
        if (-not $link) {
          New-GPLink -Name $gpoName -Target $target | Out-Null
        }

        Set-GPRegistryValue -Name $gpoName `
          -Key "HKLM\Software\Microsoft\Windows\CurrentVersion\Policies\System" `
          -ValueName "dontdisplaylastusername" -Type DWord -Value 1

        Set-GPRegistryValue -Name $gpoName `
          -Key "HKCU\Software\Policies\Microsoft\Windows\System" `
          -ValueName "DisableCMD" -Type DWord -Value 1

        Set-GPRegistryValue -Name $gpoName `
          -Key "HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\System" `
          -ValueName "DisableRegistryTools" -Type DWord -Value 1

        Write-Output "Group 02 GPO configured"
      changed_when: not ansible_check_mode
      tags: ["group02", "gpo", "hardening"]

- name: "Group 02 - Countdown"
  hosts: localhost
  gather_facts: false
  tasks:
    - ansible.builtin.debug:
        msg: "Group 02 complete... 2"
    - ansible.builtin.pause:
        seconds: 1
    - ansible.builtin.debug:
        msg: "Continuing in... 1"
    - ansible.builtin.pause:
        seconds: 1

# ============================================================================
# GROUP 03
# Theme:
#   Backup small config files, collect service health, enable auditd and local
#   Windows auditing, plus 3 cloud/UI/security GPO settings.
# ============================================================================

- name: "Group 03 - Linux config backups and auditd"
  hosts: "controller01-colin:rocky"
  become: true
  gather_facts: true
  tasks:
    - name: "GROUP 03 | Summary"
      ansible.builtin.debug:
        msg:
          - "Group 03 on Linux:"
          - "1) Back up small network-related config files."
          - "2) Install and enable auditd."

    - name: "Create backup directory"
      ansible.builtin.file:
        path: /var/backups/lab
        state: directory
        mode: "0755"
      tags: ["group03", "sysadmin"]

    - name: "Back up /etc/hosts"
      ansible.builtin.copy:
        remote_src: true
        src: /etc/hosts
        dest: "/var/backups/lab/hosts.{{ inventory_hostname }}"
        mode: "0644"
      tags: ["group03", "sysadmin"]

    - name: "Back up /etc/resolv.conf"
      ansible.builtin.copy:
        remote_src: true
        src: /etc/resolv.conf
        dest: "/var/backups/lab/resolv.conf.{{ inventory_hostname }}"
        mode: "0644"
      tags: ["group03", "sysadmin"]

    - name: "Install auditd package"
      ansible.builtin.package:
        name: audit
        state: present
      when: ansible_facts.os_family in ['RedHat', 'Rocky', 'Debian']
      tags: ["group03", "hardening"]

    - name: "Enable and start auditd"
      ansible.builtin.service:
        name: auditd
        enabled: true
        state: started
      tags: ["group03", "hardening"]

- name: "Group 03 - Windows service report and local auditing"
  hosts: windows
  gather_facts: false
  tasks:
    - name: "GROUP 03 | Summary"
      ansible.builtin.debug:
        msg:
          - "Group 03 on Windows:"
          - "1) Collect service health information."
          - "2) Enable audit policy for logon success/failure."

    - name: "Write a quick service report"
      ansible.windows.win_shell: |
        Get-Service | Sort-Object Status,DisplayName |
          Select-Object Status,Name,DisplayName |
          Out-File C:\LabData\Reports\group03_services.txt
      changed_when: not ansible_check_mode
      tags: ["group03", "sysadmin"]

    - name: "Enable local auditing for logon success and failure"
      ansible.windows.win_shell: |
        auditpol /set /subcategory:"Logon" /success:enable /failure:enable
      changed_when: not ansible_check_mode
      tags: ["group03", "hardening"]

- name: "Group 03 - AD DS GPO hardening for member Windows hosts"
  hosts: ad01-colin
  gather_facts: false
  vars:
    domain_dn: "DC=colin,DC=local"
    gpo_name: "Lab Group 03 - SmartScreen and Privacy Hardening"
  tasks:
    - name: "Explain Group 03 GPO goals"
      ansible.builtin.debug:
        msg:
          - "Group 03 GPO adds 3 settings:"
          - "1) Enable SmartScreen"
          - "2) Disable Windows consumer features"
          - "3) Disable password reveal button"
          - "Lab intent: member Windows hosts such as mgmt01-colin and wks01-colin."

    - name: "Create or update Group 03 GPO"
      ansible.windows.win_shell: |
        Import-Module GroupPolicy

        $gpoName = "{{ gpo_name }}"
        $target  = "{{ domain_dn }}"

        if (-not (Get-GPO -Name $gpoName -ErrorAction SilentlyContinue)) {
          New-GPO -Name $gpoName | Out-Null
        }

        $link = Get-GPInheritance -Target $target | Select-Object -ExpandProperty GpoLinks | Where-Object { $_.DisplayName -eq $gpoName }
        if (-not $link) {
          New-GPLink -Name $gpoName -Target $target | Out-Null
        }

        Set-GPRegistryValue -Name $gpoName `
          -Key "HKLM\Software\Policies\Microsoft\Windows\System" `
          -ValueName "EnableSmartScreen" -Type DWord -Value 1

        Set-GPRegistryValue -Name $gpoName `
          -Key "HKLM\Software\Policies\Microsoft\Windows\CloudContent" `
          -ValueName "DisableWindowsConsumerFeatures" -Type DWord -Value 1

        Set-GPRegistryValue -Name $gpoName `
          -Key "HKLM\Software\Policies\Microsoft\Windows\CredUI" `
          -ValueName "DisablePasswordReveal" -Type DWord -Value 1

        Write-Output "Group 03 GPO configured"
      changed_when: not ansible_check_mode
      tags: ["group03", "gpo", "hardening"]

- name: "Group 03 - Countdown"
  hosts: localhost
  gather_facts: false
  tasks:
    - ansible.builtin.debug:
        msg: "Group 03 complete... 2"
    - ansible.builtin.pause:
        seconds: 1
    - ansible.builtin.debug:
        msg: "Continuing in... 1"
    - ansible.builtin.pause:
        seconds: 1

# ============================================================================
# GROUP 04
# Theme:
#   Linux user/group management, Windows temp cleanup reports, LLMNR hardening,
#   and 3 removable storage / installer GPO settings.
# ============================================================================

- name: "Group 04 - Linux local administration and file permission hardening"
  hosts: "controller01-colin:rocky"
  become: true
  gather_facts: true
  tasks:
    - name: "GROUP 04 | Summary"
      ansible.builtin.debug:
        msg:
          - "Group 04 on Linux:"
          - "1) Create a local labops group and user."
          - "2) Tighten permissions on sensitive SSH config."

    - name: "Create labops group"
      ansible.builtin.group:
        name: labops
        state: present
      tags: ["group04", "sysadmin"]

    - name: "Create a no-login practice user"
      ansible.builtin.user:
        name: labsvc
        group: labops
        shell: /usr/sbin/nologin
        create_home: false
        state: present
      tags: ["group04", "sysadmin"]

    - name: "Harden sshd_config file permissions"
      ansible.builtin.file:
        path: /etc/ssh/sshd_config
        owner: root
        group: root
        mode: "0600"
      tags: ["group04", "hardening"]

    - name: "Harden authorized_keys directory if root has one"
      ansible.builtin.file:
        path: /root/.ssh
        state: directory
        owner: root
        group: root
        mode: "0700"
      ignore_errors: true
      tags: ["group04", "hardening"]

- name: "Group 04 - Windows temp cleanup report and LLMNR hardening"
  hosts: windows
  gather_facts: false
  tasks:
    - name: "GROUP 04 | Summary"
      ansible.builtin.debug:
        msg:
          - "Group 04 on Windows:"
          - "1) Inventory temp-file locations."
          - "2) Disable LLMNR through local registry hardening."

    - name: "Inventory temp folder contents count"
      ansible.windows.win_shell: |
        $count = (Get-ChildItem $env:TEMP -Recurse -ErrorAction SilentlyContinue | Measure-Object).Count
        "Temp item count: $count" | Out-File C:\LabData\Reports\group04_temp_inventory.txt
      changed_when: not ansible_check_mode
      tags: ["group04", "sysadmin"]

    - name: "Disable LLMNR locally"
      ansible.windows.win_regedit:
        path: HKLM:\Software\Policies\Microsoft\Windows NT\DNSClient
        name: EnableMulticast
        data: 0
        type: dword
      tags: ["group04", "hardening"]

- name: "Group 04 - AD DS GPO hardening for member Windows hosts"
  hosts: ad01-colin
  gather_facts: false
  vars:
    domain_dn: "DC=colin,DC=local"
    gpo_name: "Lab Group 04 - Removable Media and Installer Hardening"
  tasks:
    - name: "Explain Group 04 GPO goals"
      ansible.builtin.debug:
        msg:
          - "Group 04 GPO adds 3 settings:"
          - "1) Deny write access to removable storage"
          - "2) Disable insecure guest SMB auth"
          - "3) Ensure AlwaysInstallElevated is disabled"
          - "Lab intent: member Windows hosts such as mgmt01-colin and wks01-colin."

    - name: "Create or update Group 04 GPO"
      ansible.windows.win_shell: |
        Import-Module GroupPolicy

        $gpoName = "{{ gpo_name }}"
        $target  = "{{ domain_dn }}"

        if (-not (Get-GPO -Name $gpoName -ErrorAction SilentlyContinue)) {
          New-GPO -Name $gpoName | Out-Null
        }

        $link = Get-GPInheritance -Target $target | Select-Object -ExpandProperty GpoLinks | Where-Object { $_.DisplayName -eq $gpoName }
        if (-not $link) {
          New-GPLink -Name $gpoName -Target $target | Out-Null
        }

        Set-GPRegistryValue -Name $gpoName `
          -Key "HKLM\Software\Policies\Microsoft\Windows\RemovableStorageDevices" `
          -ValueName "Deny_Write" -Type DWord -Value 1

        Set-GPRegistryValue -Name $gpoName `
          -Key "HKLM\Software\Policies\Microsoft\Windows\LanmanWorkstation" `
          -ValueName "AllowInsecureGuestAuth" -Type DWord -Value 0

        Set-GPRegistryValue -Name $gpoName `
          -Key "HKLM\Software\Policies\Microsoft\Windows\Installer" `
          -ValueName "AlwaysInstallElevated" -Type DWord -Value 0

        Set-GPRegistryValue -Name $gpoName `
          -Key "HKCU\Software\Policies\Microsoft\Windows\Installer" `
          -ValueName "AlwaysInstallElevated" -Type DWord -Value 0

        Write-Output "Group 04 GPO configured"
      changed_when: not ansible_check_mode
      tags: ["group04", "gpo", "hardening"]

- name: "Group 04 - Countdown"
  hosts: localhost
  gather_facts: false
  tasks:
    - ansible.builtin.debug:
        msg: "Group 04 complete... 2"
    - ansible.builtin.pause:
        seconds: 1
    - ansible.builtin.debug:
        msg: "Continuing in... 1"
    - ansible.builtin.pause:
        seconds: 1

# ============================================================================
# GROUP 05
# Theme:
#   Final health collection, sudo logging, PowerShell transcription, and
#   3 last moderate GPO settings.
# ============================================================================

- name: "Group 05 - Linux health collection and sudo hardening"
  hosts: "controller01-colin:rocky"
  become: true
  gather_facts: true
  tasks:
    - name: "GROUP 05 | Summary"
      ansible.builtin.debug:
        msg:
          - "Group 05 on Linux:"
          - "1) Capture final service and disk-health notes."
          - "2) Enable sudo logging and shorten credential timeout."

    - name: "Collect service facts"
      ansible.builtin.service_facts:
      tags: ["group05", "sysadmin"]

    - name: "Write final Linux health report"
      ansible.builtin.copy:
        dest: /opt/labtools/reports/group05_final_health.txt
        mode: "0644"
        content: |
          Group 05 final Linux health report
          ==================================
          Host: {{ inventory_hostname }}
          Distribution: {{ ansible_facts.distribution }} {{ ansible_facts.distribution_version }}
          Default IPv4: {{ ansible_facts.default_ipv4.address | default('unknown') }}
          Example service keys collected: {{ ansible_facts.services.keys() | list | length }}
      tags: ["group05", "sysadmin"]

    - name: "Enable sudo logging"
      ansible.builtin.lineinfile:
        path: /etc/sudoers
        regexp: '^Defaults\s+logfile='
        line: 'Defaults logfile="/var/log/sudo.log"'
        validate: '/usr/sbin/visudo -cf %s'
      tags: ["group05", "hardening"]

    - name: "Set sudo timestamp timeout to 5 minutes"
      ansible.builtin.lineinfile:
        path: /etc/sudoers
        regexp: '^Defaults\s+timestamp_timeout='
        line: 'Defaults timestamp_timeout=5'
        validate: '/usr/sbin/visudo -cf %s'
      tags: ["group05", "hardening"]

- name: "Group 05 - Windows final report and PowerShell transcription"
  hosts: windows
  gather_facts: false
  tasks:
    - name: "GROUP 05 | Summary"
      ansible.builtin.debug:
        msg:
          - "Group 05 on Windows:"
          - "1) Collect final health data."
          - "2) Enable PowerShell transcription for better visibility."

    - name: "Write final Windows health report"
      ansible.windows.win_shell: |
        "=== Final Windows health report ===" | Out-File C:\LabData\Reports\group05_final_health.txt
        hostname | Out-File C:\LabData\Reports\group05_final_health.txt -Append
        Get-Date | Out-File C:\LabData\Reports\group05_final_health.txt -Append
        Get-NetIPAddress -AddressFamily IPv4 | Out-File C:\LabData\Reports\group05_final_health.txt -Append
      changed_when: not ansible_check_mode
      tags: ["group05", "sysadmin"]

    - name: "Enable PowerShell transcription output directory"
      ansible.windows.win_file:
        path: C:\LabData\Transcripts
        state: directory
      tags: ["group05", "hardening"]

    - name: "Enable PowerShell transcription via registry"
      ansible.windows.win_regedit:
        path: HKLM:\Software\Policies\Microsoft\Windows\PowerShell\Transcription
        name: EnableTranscripting
        data: 1
        type: dword
      tags: ["group05", "hardening"]

    - name: "Set transcript output directory"
      ansible.windows.win_regedit:
        path: HKLM:\Software\Policies\Microsoft\Windows\PowerShell\Transcription
        name: OutputDirectory
        data: C:\LabData\Transcripts
        type: string
      tags: ["group05", "hardening"]

- name: "Group 05 - AD DS GPO hardening for member Windows hosts"
  hosts: ad01-colin
  gather_facts: false
  vars:
    domain_dn: "DC=colin,DC=local"
    gpo_name: "Lab Group 05 - Final Moderate Hardening Set"
  tasks:
    - name: "Explain Group 05 GPO goals"
      ansible.builtin.debug:
        msg:
          - "Group 05 GPO adds 3 settings:"
          - "1) Disable Run menu for users"
          - "2) Prevent access to Control Panel and Settings for users"
          - "3) Disable toast notifications on lock screen"
          - "Lab intent: member Windows hosts such as mgmt01-colin and wks01-colin."

    - name: "Create or update Group 05 GPO"
      ansible.windows.win_shell: |
        Import-Module GroupPolicy

        $gpoName = "{{ gpo_name }}"
        $target  = "{{ domain_dn }}"

        if (-not (Get-GPO -Name $gpoName -ErrorAction SilentlyContinue)) {
          New-GPO -Name $gpoName | Out-Null
        }

        $link = Get-GPInheritance -Target $target | Select-Object -ExpandProperty GpoLinks | Where-Object { $_.DisplayName -eq $gpoName }
        if (-not $link) {
          New-GPLink -Name $gpoName -Target $target | Out-Null
        }

        Set-GPRegistryValue -Name $gpoName `
          -Key "HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\Explorer" `
          -ValueName "NoRun" -Type DWord -Value 1

        Set-GPRegistryValue -Name $gpoName `
          -Key "HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\Explorer" `
          -ValueName "NoControlPanel" -Type DWord -Value 1

        Set-GPRegistryValue -Name $gpoName `
          -Key "HKLM\Software\Policies\Microsoft\Windows\CurrentVersion\PushNotifications" `
          -ValueName "NoToastApplicationNotificationOnLockScreen" -Type DWord -Value 1

        Write-Output "Group 05 GPO configured"
      changed_when: not ansible_check_mode
      tags: ["group05", "gpo", "hardening"]

- name: "Group 05 - Countdown"
  hosts: localhost
  gather_facts: false
  tasks:
    - ansible.builtin.debug:
        msg: "Group 05 complete... 2"
    - ansible.builtin.pause:
        seconds: 1
    - ansible.builtin.debug:
        msg: "Continuing in... 1"
    - ansible.builtin.pause:
        seconds: 1

# ============================================================================
# FINAL SUMMARY
# ============================================================================
- name: "Final summary"
  hosts: localhost
  gather_facts: false
  tasks:
    - name: "Show final learning summary"
      ansible.builtin.debug:
        msg:
          - "All 5 groups are defined for colin.local."
          - "Each group contains:"
          - "  - 2 System Administration exercises"
          - "  - 2 System Hardening exercises"
          - "  - 3 AD DS GPO hardening settings for Windows domain-joined systems"
          - "Recommended next step: run one group at a time with --tags group01, group02, etc."
```