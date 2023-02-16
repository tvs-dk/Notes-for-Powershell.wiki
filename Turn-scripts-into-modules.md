Put your script into a function. The name of the function in this example is "Get-Cal"

```
function Get-Cal {
#put script here script
}
```

and save this script in your user folder as a .ps1
```
C:\Users\your-user-name>
```
and load the script as a module in your Powershell profile. See how to do that here: [Setting-up-the-Powershell-profile](https://github.com/tvs-dk/Notes-for-Powershell/wiki/Setting-up-the-Powershell-profile)
```
Import-Module .\calendar.ps1
```
Then you can always load the script in a new Powershell window with the command:
```
Get-Cal
```