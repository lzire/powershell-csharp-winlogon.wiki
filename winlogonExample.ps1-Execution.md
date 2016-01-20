Local execution (pointless)

	PS C:\> .\winlogonExample.ps1
	VERBOSE: Loading module from path 'C:\winlogonModule.psm1'.
	VERBOSE: Exporting function 'LogInUser'.
	VERBOSE: Exporting function 'LogOffUser'.
	VERBOSE: Importing function 'LogInUser'.
	VERBOSE: Importing function 'LogOffUser'.
	DEBUG:
	   [...]
	DEBUG: Logging In (current user : domain\username)
	DEBUG: Retrieving a token using : user=username domain=domain password=mypassword
	DEBUG: Retrieved a token : 1436
	DEBUG: Logged In (current user : domain\username)
	True
	
	SerialNumber
	------------
	
	CVDA4101055A1802GN
	DEBUG: Logging Off (current user : domain\username)
	DEBUG: Successfully closed the token handle : 1436
	DEBUG: Logged Off (current user : domain\username)
	PS C:\>

Remote execution :

	PS C:\> Enter-PSSession -ComputerName hostname -Credential (Get-Credential)

	cmdlet Get-Credential at command pipeline position 1
	Supply values for the following parameters:
	Credential
	[hostname]: PS C:\Users\Administrator\Documents> cd .\winlogon
	[hostname]: PS C:\Users\Administrator\Documents\winlogon> .\winlogonExample.ps1
	VERBOSE: Loading module from path 'C:\Users\Administrator\Documents\winlogon\winlogonModule.psm1'.
	VERBOSE: Exporting function 'LogInUser'.
	VERBOSE: Exporting function 'LogOffUser'.
	VERBOSE: Importing function 'LogInUser'.
	VERBOSE: Importing function 'LogOffUser'.

	cmdlet LogInUser at command pipeline position 1
	Supply values for the following parameters:
	username: administrator
	password: mypassword
	DEBUG:
		[...]
	DEBUG: Logging In (current user : CORP\Administrator)
	DEBUG: Retrieving a token using : user=administrator domain= password=mypassword!
	DEBUG: Retrieved a token : 1104
	DEBUG: Logged In (current user : CORP\Administrator)
	True

	SerialNumber
	------------
	6000c29764c75cbf4ca35b84918e51c5
	
	DEBUG: Logging Off (current user : CORP\Administrator)
	DEBUG: Successfully closed the token handle : 1104
	DEBUG: Logged Off (current user : CORP\Administrator)


	[hostname]: PS C:\Users\Administrator\Documents\winlogon> exit
	PS C:\>
	