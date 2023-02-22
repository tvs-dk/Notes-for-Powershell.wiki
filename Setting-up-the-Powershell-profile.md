It is useful to set up a Powershell profile such that scripts that are often used are automatically imported upon opening a Powershell window
There is a good guide in this [link](https://lazyadmin.nl/powershell/powershell-profile/) but the essential stuff is covered here:

* First step is to see if there is already a profile
```Powershell
test-path $profile
```

* If the command returns "True," it means you have a profile, and you can proceed to next step. If it returns "False," you'll need to create a new profile.

```
New-Item -Path $profile -Type File -Force
```

* To edit your profile, enter the following command in the PowerShell console:
```Powershell
ise $profile
```
* This will open your profile in Notepad. You can add any PowerShell commands you want to run every time PowerShell starts up. For example, you can set your import my [quick-add-outlook script](https://github.com/tvs-dk/quick-add-outlook) and change the font color:

```Powershell
#Import the outlook-quick-add script
Import-Module .\calendar.ps1

# Style default PowerShell Console
$shell = $Host.UI.RawUI

$shell.WindowTitle= "PS"

$shell.BackgroundColor = "Black"
$shell.ForegroundColor = "White"

```
* Save the profile and test if it works by opening a new Powershell window and see if the commands in the profile run automatically.