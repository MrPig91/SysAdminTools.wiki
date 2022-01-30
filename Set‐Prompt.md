# Set-Prompt
## SYNOPSIS
This function will set the Powershell prompt with some predefined functions like the CPU/Mem, Random Command, etc.
## SYNTAX
```powershell
Set-Prompt [-Name <String>] [-Prefix <String[]>] [-ForegroundColor {Black | DarkBlue | DarkGreen | DarkCyan | DarkRed | DarkMagenta | DarkYellow | Gray | DarkGray | Blue | Green | Cyan | Red | Magenta | Yellow | White}] [-BackGroundColor {Black | DarkBlue | DarkGreen | DarkCyan | DarkRed | DarkMagenta | DarkYellow | Gray | DarkGray | Blue | Green | Cyan | Red | Magenta | Yellow | White}] [<CommonParameters>]



Set-Prompt [-ForegroundColor {Black | DarkBlue | DarkGreen | DarkCyan | DarkRed | DarkMagenta | DarkYellow | Gray | DarkGray | Blue | Green | Cyan | Red | Magenta | Yellow | White}] [-BackGroundColor {Black | DarkBlue | DarkGreen | DarkCyan | DarkRed | DarkMagenta | DarkYellow | Gray | DarkGray | Blue | Green | Cyan | Red | Magenta | Yellow | White}] -ScriptBlock <ScriptBlock> [<CommonParameters>]
```
## DESCRIPTION
This function uses the "function Prompt {}" function to set the powershell prompt with a new function. You can add a prefix to your main
 prompt display, change the color of the foreground or background. Save this command to your powershell profile to have your custom prompt ready to go every time you open up powershell.
## PARAMETERS
### -Name &lt;String&gt;
This paramter sets the prompt to a predefined funtion like showing the last commands execution time or a random fact.
```
Required?                    false
Position?                    named
Default value
Accept pipeline input?       false
Accept wildcard characters?  false
```
 ### -Prefix &lt;String[]&gt;
This paramter prefixes the prompt with a prefined function that is enclosed with [] and can be added together. The order you place them when you run the command is the order they will appear on the prompt.
```
Required?                    false
Position?                    named
Default value
Accept pipeline input?       false
Accept wildcard characters?  false
```
 ### -ForegroundColor &lt;ConsoleColor&gt;
This is the color the foreground text will be.  You can set this color by calling $prompt_FGColor at anytime after calling the function for the first time.
```
Required?                    false
Position?                    named
Default value                $host.UI.RawUI.ForegroundColor
Accept pipeline input?       false
Accept wildcard characters?  false
```
 ### -BackGroundColor &lt;ConsoleColor&gt;
This is the color that the background text will be. You can set this color by calling $prompt_BGColor at anytime after calling the function for the first time.
```
Required?                    false
Position?                    named
Default value                $host.UI.RawUI.BackgroundColor
Accept pipeline input?       false
Accept wildcard characters?  false
```
 ### -ScriptBlock &lt;ScriptBlock&gt;
This paramter allows you to set your custom scriptblock to run every time the prompt function is called.
```
Required?                    true
Position?                    named
Default value
Accept pipeline input?       false
Accept wildcard characters?  false
```
## INPUTS
None
## OUTPUTS
None
## NOTES
The CPU_Memory prompt does create a job that runs in the background to grab the most current reading of the CPU usage. This job is removed whenver a new prompt is set.
Three global variables are created with the use of this function prompt_FGColor,prompt_BGColor, and Prompt_Prefixblock. These are necessary to be in the global scope
so that the prompt function can read them.
## EXAMPLES
### EXAMPLE 1
```powershell
PS C:\> Set-Prompt -Name CPU_Memory -Prefix Admin -ForegroundColor Red -BackGroundColor Blue
[Non-Admin]CPU: 100% | Mem: 37%:\>

Tthis function sets the prompt to display the current CPU and memory usage. Also lets you know if the user is an admin or not. Also changed the color of the prompt.
```
 ### EXAMPLE 2
```powershell
PS C:\> Set-Prompt -Name Measure_Command -Prefix Error_Count,Admin -ForegroundColor Red -BackGroundColor Green
[7][Non-Admin]0 milliseconds:\> 1.. 100  | foreach {Get-CimInstance -ClassName Win32_Process | where name -eq "Explorer.exe"} | Out-Null
[7][Non-Admin]4.18 seconds:\> 1.. 100  | foreach {Get-CimInstance -ClassName Win32_Process -Filter "Name='Explorer.exe'"} | Out-Null
[7][Non-Admin]3.05 seconds:\>

This example sets the prompt to show the amount of time it took the last command to run and displays the number of errors as a prefix. Here you can see
that filtering with the Filter paramter of Get-CimInstance is faster than filtering on the left. Always filter left when possible. This particular prompt is useful
when creating new functions and trying to optmize them.
```
 ### EXAMPLE 3
```powershell
PS C:\> Set-Prompt -ScriptBlock {"$((Get-NetIPAddress -AddressState Preferred -AddressFamily IPv4 -PrefixOrigin Dhcp).IPAddress):\>"}
10.0.0.63:\>

This example show you how to set your own prompt funtion by making the prompt your current IP Address of your prefferred DHCP connection.
```

