Configure a remote host :
- Create a new user
- Configure WinRM with the command :
    
winrm quickconfig
    
- Grant rights to use powershell for your user :

Set-PSSessionConfiguration -ShowSecurityDescriptorUI Microsoft.Powershell

- Grant rights to WinRM for your user :

winrm configSDDL RootSDDL
