# Set-PowerSetting
## SYNOPSIS
This function sets a power settings for local or remote computer(s) to a new value.
## SYNTAX
```powershell
Set-PowerSetting [-PlanName] <String> [-SettingName] <String> [-SettingType] <String> [[-IndexValue] <Object>] [[-ComputerName] <String>] [<CommonParameters>]
```
## DESCRIPTION
This function sets a power settings for local or remote computer(s) to a new value, it always activates the power plan to ensure this setting takes effect.
All settings values are Index Values that map to human readable values or an integer value that indicate seconds, charge, etc.
In order to best know what values are availabe for a specific setting I strongly recommend using CTRL+Space to see all possible Index values and their human readable names.
## PARAMETERS
### -PlanName &lt;String&gt;
This parameter specifies the plan name of the plan you want to set a power settings for, use tab completion or pipe a power setting object for ease of use.
```
Required?                    true
Position?                    1
Default value
Accept pipeline input?       true (ByPropertyName)
Accept wildcard characters?  false
```
 ### -SettingName &lt;String&gt;
This parameter specifies the name of the power setting you want to set, tab completion is available.
```
Required?                    true
Position?                    2
Default value
Accept pipeline input?       true (ByPropertyName)
Accept wildcard characters?  false
```
 ### -SettingType &lt;String&gt;
This parameter specifies the power type for the setting, options include DC (on battery) or AC (wall power) power.
```
Required?                    true
Position?                    3
Default value
Accept pipeline input?       true (ByPropertyName)
Accept wildcard characters?  false
```
 ### -IndexValue &lt;Object&gt;
This is the value you want to set the power setting to. I highly recommend using CTRL+Space to see all availabe options and to see friendly names for index values.
```
Required?                    false
Position?                    4
Default value
Accept pipeline input?       false
Accept wildcard characters?  false
```
 ### -ComputerName &lt;String&gt;
This parameter specifies the ComputerName for the computer you want to set power setting for. Default value is $ENV:COMPUTERNAME.
```
Required?                    false
Position?                    5
Default value                $env:COMPUTERNAME
Accept pipeline input?       true (ByPropertyName)
Accept wildcard characters?  false
```
## INPUTS
Inputs (if any)
## OUTPUTS
None
## NOTES
Requires Admin
## EXAMPLES
### EXAMPLE 1
```powershell
PS C:\> Get-PowerSetting -ComputerName TEST-LAPTOP02-L -ActivePlanOnly -SettingType AC -SettingName "Console lock display off timeout"

Plan Name: Balanced

ComputerName      Active    Type  SettingName                                        SettingValue                        Range
------------      ------    ----  -----------                                        ------------                        -----
TEST-LAPTOP02-L    True      AC    Console lock display off timeout                   60 Seconds                          {0, 4294967295}


PS C:\> Get-PowerSetting -ComputerName TEST-LAPTOP02-L -ActivePlanOnly -SettingType AC -SettingName "Console lock display off timeout" | Set-PowerSetting -IndexValue 1800
PS C:\> Get-PowerSetting -ComputerName TEST-LAPTOP02-L -ActivePlanOnly -SettingType AC -SettingName "Console lock display off timeout"


    Plan Name: Balanced

ComputerName      Active    Type  SettingName                                        SettingValue                        Range
------------      ------    ----  -----------                                        ------------                        -----
TEST-LAPTOP02-L    True      AC    Console lock display off timeout                   1800 Seconds                        {0, 4294967295}

The first command gets the "Console lock display off timeout" power setting for TEST-LAPTOP02-L and outputs it to the console. We se it is set to 60 seconds.
The second command runs the same command but then pipes it to Set-PowerSetting and provides the value 1800 to the parameter IndexValue. This will set that setting to 1800 seconds (30 minutes).
The last command run the first command again to confirm that the setting was udpated to the new vale, and here we can see that it was.

This particular setting's default value of 60 seconds is pretty low. It will put the computer asleep after 60 seconds a user locking their computer.
If the user is just getting up to for a minutes it can frustrating to come back and have to wake the computer.
```
 ### EXAMPLE 2
```powershell
PS C:\> Set-PowerSetting -SettingName "Lid close action" -SettingType AC -IndexValue 0 -PlanName "HP Optimized (recommended)"
PS C:\> Get-PowerSetting -SettingName "Lid close action" -SettingType AC -PlanName "HP Optimized (recommended)"

Plan Name: HP Optimized (recommended)

ComputerName      Active    Type  SettingName                                        SettingValue                        Range
------------      ------    ----  -----------                                        ------------                        -----
Test-COMPUTER-L   True      AC    Lid close action                                   Do nothing                          {Do nothing, Sleep, Hibernate, Shut down}

The first command set the "Lid close action" setting to the IndexValue of 0 (do nothing). We used ctrl+space tab complettion to see all the options for index values.
The second command confirms the setting was changed to what we want and we can see that it was.
```

