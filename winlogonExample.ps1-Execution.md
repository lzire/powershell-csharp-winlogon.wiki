Configure a remote host :
- Create a new user
- Configure WinRM with the command : winrm quickconfig
- Grant rights to the user :  Set-PSSessionConfiguration -ShowSecurityDescriptorUI Microsoft.Powershell
