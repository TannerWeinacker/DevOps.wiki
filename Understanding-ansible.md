## Become methods

Become: yes
set to yes to activate privilege escalation

Become_user:  
set to user with desired privileges — the user you become, NOT the user you login as. Does NOT imply become: yes, to allow it to be set at host level. Default value is root.  

become_method: su  

## Command Line syntax:

-k = --ask-pass  
-K = --ask-pass-become  