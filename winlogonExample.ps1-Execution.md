Local execution (pointless)

	PS C:\> .\winlogonExample.ps1
	VERBOSE: Loading module from path 'C:\Users\vallev1\Desktop\winlogon\winlogonModule.psm1'.
	VERBOSE: Exporting function 'LogInUser'.
	VERBOSE: Exporting function 'LogOffUser'.
	VERBOSE: Importing function 'LogInUser'.
	VERBOSE: Importing function 'LogOffUser'.
	DEBUG:
	   [...]
	DEBUG: Logging In (current user : domain\username)
	DEBUG: Retrieving a token using : user=username domain=domain password=myPassword
	DEBUG: Retrieved a token : 1436
	DEBUG: Logged In (current user : domain\username)
	True
	DEBUG: Logging Off (current user : domain\username)
	DEBUG: Successfully closed the token handle : 1436
	DEBUG: Logged Off (current user : domain\username)
	PS C:\>

Remote execution :

	