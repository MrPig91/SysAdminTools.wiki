# Get-BatteryStatus
## SYNOPSIS
This functions get the current state of both internal and external (UPS) batteries.
## SYNTAX
```powershell
Get-BatteryStatus [[-ComputerName] <String[]>] [<CommonParameters>]
```
## DESCRIPTION
This functions get the current state of both internal and external (UPS) batteries. Including their charging state, charge remaining, estimated run time, etc.
## PARAMETERS
### -ComputerName &lt;String[]&gt;

```
Required?                    false
Position?                    1
Default value                $ENV:COMPUTERNAME
Accept pipeline input?       true (ByValue, ByPropertyName)
Accept wildcard characters?  false
```
## INPUTS
System.String
    -ComputerName
## OUTPUTS
SysAdminTools.BatteryStatus
## NOTES
This function uses WsMan by default and Dcom protocol if that fails.
## EXAMPLES
### EXAMPLE 1
```powershell
PS C:\> Get-BatteryStatus

ComputerName    Name    Charge (%)                  Run Time Battery Status  Status
------------    ----    ----------                  -------- --------------  ------
DESKTOP-RFR3S01 GX1500U [XXXXXXXXXXXXXXXXXXXX] 100% 55       Connected_To_AC OK

This example gets the local computer's battery status. The view built for this function shows the charge as bar graph (colored in the console).
```

