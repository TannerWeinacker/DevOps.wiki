# What is INvoke-VMScript
Invoke-VMScript runs scripts on the Guest OS for the specified VM. To use Invoke-VMScript, you need to have read access to the folder containing the virtual machine and a console. The virtual machine must have VMware tools installed. The guest account used must have admin-level privileges.  

# How does Invoke-VMScript interact with the following?
1. -VM  
Specifies the virtual machines on whose guest operating systems you want to run the script.  
2. -ScriptText:   
Provides the text of the script you want to run. You can also pass to this parameter a string variable containing the path to the script  
3. -GuestUser  (e.g. deployer)  
Specifies the user name you want to use for authenticating with the virtual machine guest OS.  
4. -GuestPassword  (e.g. deployer’s password)  
Specifies the password you want to use for authenticating with the virtual machine guest OS.  
5. -ScriptType  
Specifies the type of the script. The valid values are PowerShell, Bat, and Bash. If the virtual machine OS is Windows, the default value is PowerShell. If the virtual machine OS is Linux, the default value is Bash  

# Sources
Invoke-VMScript  
https://developer.vmware.com/docs/powercli/latest/vmware.vimautomation.core/commands/invoke-vmscript/#Default  
https://docs.vmware.com/en/VMware-Cloud-on-AWS/services/com.vmware.vsphere.vmc-aws-manage-data-center-vms.doc/GUID-FE3B00A4-83F5-45AF-9B16-40008BC39E6F.html  
