#Ansible Dependences & Install
```
sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version
```
## Ansible config file
```
cat >> ~/.ansible.cfg << EOF                                                               
[defaults]
host_key_checking = false
EOF
```
# PowerCLI Dependences & Install
```
sudo snap install powershell --classic
pwsh

Write-Host $PSVersionTable
```
### Powershell Libraries
```
Install-Module VMware.PowerCLI -Scope CurrentUser
Get-Module VMware.PowerCLI -ListAvailable
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore
Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false
```

#### Install Visual Code
`sudo snap install code --classic`
#### Install Remina
`sudo apt install remmina onboard`
## Test connection to ESXi
```
Connect-VIServer -Server X.X.X.X
Get-VM
exit
```
> If a connection is successful, you will ge this response  
![image](https://user-images.githubusercontent.com/70591825/219445756-426ca74f-f41a-49f1-b270-ff9cf1cda040.png)  
![image](https://user-images.githubusercontent.com/70591825/219445795-b0efcebf-3468-4751-8a7d-7316b38fe6f7.png)  
