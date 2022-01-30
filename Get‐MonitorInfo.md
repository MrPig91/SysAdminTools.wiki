# Get-MonitorInfo
## SYNOPSIS
This will grab the serial number, monitor name, and year of manufacture of all monitors connected to a computer.
## SYNTAX
```powershell
Get-MonitorInfo [[-ComputerName] <String[]>] [[-Protocol] <Object>] [<CommonParameters>]
```
## DESCRIPTION
This functions grabs the serial number, monitor name, and year of manufacture of all monitors
connected to a computer.
## PARAMETERS
### -ComputerName &lt;String[]&gt;
Use this paramter to specify the computer(s) you want to run the command aganist using its name or IPAddress.
```
Required?                    false
Position?                    1
Default value                $Env:COMPUTERNAME
Accept pipeline input?       true (ByValue, ByPropertyName)
Accept wildcard characters?  false
```
 ### -Protocol &lt;Object&gt;

```
Required?                    false
Position?                    2
Default value                Wsman
Accept pipeline input?       false
Accept wildcard characters?  false
```
## INPUTS
None
## OUTPUTS
PsCustomObject
## NOTES
Does not grab built-in monitor info.
## EXAMPLES
### EXAMPLE 1
```powershell
PS C:\> Get-MonitorInfo

ComputerName    MonitorName  SerialNumber YearOfManufacture
------------    -----------  ------------ -----------------
DESKTOP-RFR3S01 Acer K272HUL T0SAA0014200              2014
DESKTOP-RFR3S01 VX2457       UG01842A1649              2018

This example grabs the monitors connected to the local computer.
```
 ### EXAMPLE 2
```powershell
PS C:\> Get-ComputerMonitor Client01v,Client02v

ComputerName    MonitorName SerialNumber YearOfManufacture
------------    ----------- ------------ -----------------
Client01v       HP HC240    XXXXXXXXXX                2017
Client01v       HP HC240    XXXXXXXXXX                2017
Client02v       HP E243i    XXXXXXXXXX                2018
Client02v       HP E243i    XXXXXXXXXX                2018

This example uses the ComputerName parameter, but it does so positionally which is why it
is not written out. It grabs the info for all monitors connected to Client01v and Client02v.
```

