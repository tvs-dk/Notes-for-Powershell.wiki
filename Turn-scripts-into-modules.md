### Put your script into a function. The name of the function in this example is "Get-Myscript"

```Powershell
function Get-Cal {
#put your script here 
}
```
### then save this script in your user folder as myscript.ps1
```
C:\Users\your-user-name>
```
### then insert your script as a module in your Powershell profile. 
```Powershell
# Open your Powershell Profile
ise $profile
```
See more detail about Powershell profile here: [Setting-up-the-Powershell-profile](https://github.com/tvs-dk/Notes-for-Powershell/wiki/Setting-up-the-Powershell-profile)

### Insert this line in your Powershell profile and save the profile
```Powershell
# Import my own script as a module
Import-Module .\myscript.ps1
```
### Then you can always load the script in a new Powershell window with the command:
```Powershell
Get-Myscript
```