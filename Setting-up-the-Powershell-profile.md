# Welcome to the Notes-for-Powershell wiki!
### There is a good guide in this [link](https://lazyadmin.nl/powershell/powershell-profile/)


## It is useful to set up a Powershell profile such that scripts that are often used are automatically imported upon opening a Powershell window

* First step is to see if there is already a profile
```
test-path $profile
```