If the PC is protected from running Powershell script, you can deactivate that by running the command
```
Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope CurrentUser
```
Or write the following command. Followed by "Bypass"
```
Set-ExecutionPolicy -Scope CurrentUser
```

or run a specific trusted script by the command:
```
powershell.exe -noprofile -executionpolicy bypass -file .\script.ps1
```