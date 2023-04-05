Command Syntax
Become: yes
set to yes to activate privilege escalation

Become_user:
set to user with desired privileges — the user you become, NOT the user you login as. Does NOT imply become: yes, to allow it to be set at host level. Default value is root.


References
https://docs.vyos.io/en/crux/configuration/service/dhcp-server.html


https://docs.ansible.com/ansible/latest/collections/vyos/vyos/vyos_command_module.html#ansible-collections-vyos-vyos-vyos-command-module



https://docs.ansible.com/ansible/latest/collections/vyos/vyos/vyos_config_module.html
