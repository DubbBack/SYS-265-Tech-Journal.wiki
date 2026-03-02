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