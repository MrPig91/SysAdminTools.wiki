# Stop-Shutdown
## SYNOPSIS
This function will abort a scheduled shutdown.
## SYNTAX
```powershell
Stop-Shutdown [[-ComputerName] <String[]>] [-Passthru] [<CommonParameters>]
```
## DESCRIPTION
This function uses the shutdown.exe utility to abort a scheduled shutdown. If no error was given then the abort action was successful.
## PARAMETERS
### -ComputerName &lt;String[]&gt;
Specifies the computers the scheduled shutdown (if any) will be stopped on. Type computer names or IP addresses.
```
Required?                    false
Position?                    1
Default value                $ENV:COMPUTERNAME
Accept pipeline input?       true (ByValue, ByPropertyName)
Accept wildcard characters?  false
```
 ### -Passthru &lt;SwitchParameter&gt;
Returns the results of the command. Otherwise, this cmdlet does not generate any output.
```
Required?                    false
Position?                    named
Default value                False
Accept pipeline input?       false
Accept wildcard characters?  false
```
## INPUTS
System.String
    ComputerName - The name of the computer to abort the action
## OUTPUTS
None
## NOTES
Requires Admin for remote computer abort actions and shutdown.exe
## EXAMPLES
### EXAMPLE 1
```powershell
PS C:\> Stop-Shutdown -ComputerName Client01v -Passthru

ComputerName    ShutdownAborted
------------    ---------------
Client01v       True

This example aborts a scheduled shutdown on computer Client01v and uses the passthru parameter to output an object that tells you if the abort was successful or not.
```

