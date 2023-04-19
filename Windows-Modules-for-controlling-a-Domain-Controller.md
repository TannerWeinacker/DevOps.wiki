# Collections Needed:
ansible-galaxy collection install ansible.window
ansible-galaxy collection install community.windows

## Windows User Module
```
- name: Ensure user bob is present in OU ou=test,dc=domain,dc=local
  community.windows.win_domain_user:
    name: bob
    password: B0bP4ssw0rd
    state: present
    path: ou=test,dc=domain,dc=local
    groups:
      - Domain Admins
```
[Source](https://docs.ansible.com/ansible/latest/collections/community/windows/win_domain_user_module.html)

#### Windows Admin Password
```
- name: Admin_Password
  ansible.windows.win_user:
    prompt: "Enter your admin password"
    private: true
- name: Ensure user bob is present
  ansible.windows.win_user:
    name: deployer
    password: '{{ Admin_Password}}'
    state: present
    groups:
      - Users
```
[Source](https://docs.ansible.com/ansible/latest/collections/community/windows/win_domain_user_module.html)
## Windows Hostname
```
- name: Change the hostname to dc-blue1
  ansible.windows.win_hostname:
    name: dc-blue1
  register: res

- name: Reboot
  ansible.windows.win_reboot:
  when: res.reboot_required
```
[Source](https://docs.ansible.com/ansible/latest/collections/ansible/windows/win_hostname_module.html)
## Windows Domain Controller
```
 name: Premote Server
    ansible.windows.win_domain_controller:
      dns_domain_name: blue1.local
      domain_admin_user: '{{ansible_user}}'
      domain_admin_password: '{{adminpassword}}'
      safe_mode_password: '{{safe_mode_password}}'
      state: domain_controller
    register: dc_promotion
```
[Source](https://docs.ansible.com/ansible/latest/collections/ansible/windows/win_domain_controller_module.html#ansible-collections-ansible-windows-win-domain-controller-module)
## Join Domain Windows
```
- hosts: winclient
  gather_facts: no
  tasks:
  - ansible.windows.win_domain_membership:
      dns_domain_name: ansible.vagrant
      hostname: mydomainclient
      domain_admin_user: testguy@ansible.vagrant
      domain_admin_password: '{{ admin_password }}'
      domain_ou_path: "OU=Windows,OU=Servers,DC=ansible,DC=vagrant"
      state: domain
    register: domain_state

  - ansible.windows.win_reboot:
    when: domain_state.reboot_required
```
[Source](https://docs.ansible.com/ansible/latest/collections/ansible/windows/win_domain_membership_module.html)
## Create OU
```
- name: domainpassword
  ansible.windows.win_domain:
    prompt: "Enter Password Here"
    private: true
- name: Create new Windows domain in a new forest with specific parameters
  ansible.windows.win_domain:
# Defines if there should be a DNS delegation that references the new DNS server
    create_dns_delegation: false
# The directory on a fixed disk of the Windows host where the domain database will be created
    database_path: C:\Windows\NTDS
# Domain Name (Required)
    dns_domain_name: blue1.local
# Specifies the domain functional level of the first domain in the creation
    domain_mode: Win2012R2
# Defines the NetBIOS name for the root domain in the forest
    domain_netbios_name: ANSIBLE
    forest_mode: Win2012R2
# 
    safe_mode_password: "{{ domainpassword }}"

    sysvol_path: C:\Windows\SYSVOL
  register: domain_install
```
[Source](https://docs.ansible.com/ansible/latest/collections/community/windows/win_domain_ou_module.html)
## Configuring Ansible for SSH on Windows
To configure Ansible to use SSH for Windows hosts, you must set two connection variables:  
* set ansible_connection to ssh
* set ansible_shell_type to cmd or powershell

The ansible_shell_type variable should reflect the DefaultShell configured on the Windows host. Set ansible_shell_type to cmd for the default shell. Alternatively, set ansible_shell_type to powershell if you changed DefaultShell to PowerShell.  
[Source](https://docs.ansible.com/ansible/latest/os_guide/windows_setup.html#windows-ssh-setup)
## Other Helpful documentation
[Reboot](https://docs.ansible.com/ansible/latest/collections/ansible/windows/win_reboot_module.html#ansible-collections-ansible-windows-win-reboot-module)  
[Ansible Loop](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_loops.html)  
[Managing DNS](https://docs.ansible.com/ansible/latest/collections/community/windows/win_dns_record_module.html)


