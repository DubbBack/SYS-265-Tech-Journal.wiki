## AD Group Policy & SW Deployment
### Objectives: 
- Setup GPO
- Deploy Application 
### Prepare an OU, user & workstation
On mgmt01 create a new Organizational Unit called "Test OU":  
- Open Active Directory Users and Computers
- Add a new Organisational Unit under colin.local
```
Enter-PSSession -ComputerName ad01-colin
```
```
Import-Module ActiveDirectory
```
Create the OU:
```
New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=colin,DC=local"
$ou = "OU=Software Deploy,DC=colin,DC=local"
```
Move the workstation computer object:  
```
Get-ADComputer -Filter 'Name -like "WKS01*"' | Move-ADObject -TargetPath $ou
```
Move the user account:  
```
Get-ADUser -Identity "colin.woodrow-adm" | Move-ADObject -TargetPath $ou
```
Delete the old Test OU
```
Set-ADOrganizationalUnit -Identity "OU=Test OU,DC=colin,DC=local" -ProtectedFromAccidentalDeletion $false
Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=colin,DC=local" -Recursive -Confirm:$false
```
## Problem Encountered:
The first time I tried to remotely connect to ad01-colin in powershell:
```
Test-WSMan ad01-colin
Resolve-DnsName ad01-colin
$cred = Get-Credential
Enter-PSSession -ComputerName ad01-colin.colin.local -Credential $cred
```
## Deploying Software via GPO:
On mgmt01-colin open file explorer and right click "C:\", create a new folder called Software.  
Move the putty-64bit-0.83-installer.msi into the software folder  
- Open folder Properties and Right-click C:\Software
- Click Properties and Share the folder
- Go to the Sharing tab
- Click Share...
- Check: Share this folder
- Share with Domain Computers: Read
- Set the Share name to: Software
- Click Permissions and Set share permissions
- Add Authenticated Users if it is not already there
- Then give Authenticated Users: Read = Allow

On wks01 open file explorer:  
Open \\mgmt01-colin\Software this should show the putty installer.  

## Install Group Policy Management Console (GPMC)
Click-by-click install steps (MGMT01)
- Open Server Manager: Click Manage (top-right)
- Click Add Roles and Features
- add the feature Group Policy Management
- Click Install

Open Group Policy Management and create the "Deploy SW" GPO:  
Edit GPO -> Right Click and select edit  
Right click Software installation -> New -> Package  
Browse to the MSI using the UNC share: \\MGMT01-WU\Software\putty-64bit-0.83-installer.msi  

## Deploy GPO on wks01-colin
On wks01-colin run the following command in powershell as admin:
* gpupdate /force

If this prompts you to restart your computer, then it was deployed successfully.  
### Conflict encountered: time not sync'd
```
w32tm /query /source
w32tm /resync
```
This shows that the time is not sync'd and that it can't resync on it's own  
```
Test-ComputerSecureChannel -Verbose
```
If this returns false
```
Test-ComputerSecureChannel -Repair -Credential colin\Administrator
```
### Look at Event Viewer on wks01-colin:
Find the Event Log that shows the successfully deployed GPO  
<img width="1104" height="774" alt="image" src="https://github.com/user-attachments/assets/188365f9-f9c5-4120-96b2-6a76e142dbef" />

### Take a screenshot in powershell displaying the only single System information event log showing the successful installation:  

```
Get-WinEvent -LogName System | Where-Object { $_.ProviderName -eq "Application Management Group Policy" -and $_.Message -match "PuTTY" -and $_.Message -match "succeeded" } | Select-Object -First 1 TimeCreated, ProviderName, Id, LevelDisplayName, Message | Format-List
```
