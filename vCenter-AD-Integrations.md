## Installing Certificate Authority in Powershell for Server 2019
`Install-WindowsFeature Adcs-Cert-Authority -IncludeManagementTools`  
## Generating an EnterpriseRootCA
`Install-AdcsCertificationAuthority -CAType EnterpriseRootCa -CryptoProviderName "ECDSA_P256#Microsoft Software Key Storage Provider" -KeyLength 256 -HashAlgorithmName SHA256`  
> Tags like: -commonname can be used to change the name  
  > The tag `HashAlgorithmName` can be used with other hashing algorithms as well, just remember to change the key length  
> For an EnterpriseRootCA to be created, the user creating the CA will need proper permissions
> Getting an "ErrorId 0" means that there were no errors and it was successful
### Checking on the creation
Through the powershell, if you want to see if the service is installed, you can do a `netstat -ano | findstr 636`  
> Port 636/TCP is the port LDAP uses, along with 389/TCP  

[Source](https://learn.microsoft.com/en-us/powershell/module/adcsdeployment/install-adcscertificationauthority?view=windowsserver2022-ps)

# Enable vCenter SSO
1. Go to the Administration panel
2. Go to Single Sign On and select Configuration
3. Select Active Directory Domain
4. Select Join AD

## Reboot vCenter Node
Instead of taking down vCenter fully, you can reset the vCenter node which will just refresh vCenter
1. Go to the Administrations panel
2. Go to the deployment section and select System Configuration
3. Select the vcenter node and select reboot node
4. This will take down the vCenter web UI since the vCenter node will be rebooting

[Source](https://docs.vmware.com/en/VMware-vSphere/6.7/com.vmware.vsphere.vcsa.doc/GUID-63A3FB6C-9EF5-4AF6-8120-6711799A2CAD.html)  

# Create an Admin account in powershell
`$Password = read-host -AsSecureString`  
`New-ADUser -Name "ChewDavid" -Accountpassword $Password -Enabled $true`  
`Add-ADGroupMember -Identity $Group -Members $User`  
[Source For New-ADUser](https://learn.microsoft.com/en-us/powershell/module/activedirectory/new-aduser?view=windowsserver2022-ps)  
[Source For Add-ADGroupMember](https://learn.microsoft.com/en-us/powershell/module/activedirectory/add-adgroupmember?view=windowsserver2022-ps
)  

# Create OU's in Powershell
`New-ADOrganizationalUnit -Name "UserAccounts" -Path "DC=tanner,DC=local"`  
[Source](https://learn.microsoft.com/en-us/powershell/module/activedirectory/new-adorganizationalunit?view=windowsserver2022-ps)  

# Create LDAP Users
This is the same as creating a normal user, just remember what OU the user is stored in and the name for it.

# Create New-ADGroup
`New-ADGroup -Name "vCenterAdmins" -SamAccountName "Branch1Employees" -GroupCategory Distribution -PassThru`
> SamAccountName is 

# Add LDAP user in vCenter
1. Go to the Administration Panel
2. Go to SSO and select Configuration
3. Select Identity Sources and select Add
4. Change "Identity Source Type" to Active Directory over LDAP
5. Enter the correct information for the user and your AD
> Note: The Primary server URL will be ldap://dc1.tanner.local
>> This can be found in the ADSI Edit tool under "Connect to"
