After attempting to use ssh, there was a fatal error in the connection to try and use the vyos module
![image](https://user-images.githubusercontent.com/70591825/229953648-bf6627cf-4909-4619-8d07-30528df9aec1.png)


This is solved by adding 
ansible_connection: ansible.netcommon.network_cli




After setting the ansible_connection to ansible.netcommon.network_cli, this error was received
![image](https://user-images.githubusercontent.com/70591825/229953664-e2f3bb6d-db02-45f6-bb29-74f42b809dba.png)

This is caused due to the fact, I was using `commands` instead of `lines`

![image](https://user-images.githubusercontent.com/70591825/229953711-457c2e52-393a-4ea3-87e9-d82856ee4713.png)
