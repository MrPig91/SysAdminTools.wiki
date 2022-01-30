# Test-Credential
## SYNOPSIS
Verifies that a given credential is valid or invalid.
## SYNTAX
```powershell
Test-Credential -Credential <PSCredential> [<CommonParameters>]



Test-Credential -UserName <String> -Password <SecureString> [<CommonParameters>]



Test-Credential [-UserName <String>] [-IsAdmin] [<CommonParameters>]
```
## DESCRIPTION
Will test a given username with a given password and return either true or false.
True if the credentials provided are valid and false if they are not.
## PARAMETERS
### -Credential &lt;PSCredential&gt;

```
Required?                    true
Position?                    named
Default value
Accept pipeline input?       true (ByValue)
Accept wildcard characters?  false
```
 ### -UserName &lt;String&gt;
The username you want to test the credentials for. Accpets pipeline input.
```
Required?                    true
Position?                    named
Default value                $ENV:USERNAME
Accept pipeline input?       true (ByValue, ByPropertyName)
Accept wildcard characters?  false
```
 ### -Password &lt;SecureString&gt;
The password you want to test with the UserName that was provided. Requires a secure string to be inputted.
```
Required?                    true
Position?                    named
Default value
Accept pipeline input?       true (ByValue, ByPropertyName)
Accept wildcard characters?  false
```
 ### -IsAdmin &lt;SwitchParameter&gt;

```
Required?                    false
Position?                    named
Default value                False
Accept pipeline input?       false
Accept wildcard characters?  false
```
## INPUTS
None
## OUTPUTS
Boolean
## NOTES
Requires secure string for password. I made the Output just a simple boolean value since the rest of the cmdlets that have test as the verb do the same.
## EXAMPLES
### EXAMPLE 1
```powershell
PS C:\> Test-Credential -Credential "MrPig"
True

This example shows you can enter in just a username and it will prompt for the password, it return "True" which indicates that the credentials are valid.
```
 ### EXAMPLE 2
```powershell
PS C:\> Test-Credential
cmdlet Test-Credential at command pipeline position 1
Supply values for the following parameters:
Credential
False

If you do not enter in any parameters it will prompt for Credentials.
Since credentials enter in this example were not valid it return a false boolean value.
```
 ### EXAMPLE 3
```powershell
PS C:\> Test-Credential -UserName syrius.cleveland -Password (Read-Host -AsSecureString)
***********
False

This example uses the Read-Host -AsSecureString command to provide the value for the password and filles our the UserName parameter beforehand.
Since credentials enter in this example were not valid it return a false boolean value.
```

