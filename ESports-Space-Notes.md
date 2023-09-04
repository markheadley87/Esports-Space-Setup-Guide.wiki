# My Personal ESports Space Notes

***

### I wrote this to make things easier on myself

***

### Installing whitelisted programs:
* Login to the PC as an administrator
* Open Powershell as an administrator
* Run this command
```
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```
* Once verified that it is installed, open the whitelisted programs spreadsheet and locate all software you can on this website from chocolatey
```
https://community.chocolatey.org/packages?q=
```
* Here is a list of programs on the whitelist that I found on Chocolatey, there may be some that I am missing once I am gone.
```
- choco install leagueoflegends -y
- choco install osu -y
 -choco install streamlabs-obs -y
 -choco install obs-studio -y
- choco install blender -y
- choco install minecraft-launcher -y
- choco install ubisoft-connect -y
- choco install unityhub -y
- choco install blitz.gg -y
- choco install overwolf -y
- choco install epicgameslauncher -y
- choco install spotify -y
- choco install razer-synapse-3 -y
- choco install icue -y
- choco install steam -y
- choco install lghub -y
```

