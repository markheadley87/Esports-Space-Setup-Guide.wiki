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
* Once verified that it is installed, open the whitelisted programs spreadsheet and locate all software possible on this website from chocolatey
```
https://community.chocolatey.org/packages?q=
```
* Here is a list of programs on the whitelist that I found on Chocolatey, there may be some that I am missing once I am gone.
```
choco install leagueoflegends streamlabs-obs obs-studio blender minecraft-launcher ubisoft-connect unityhub blitz.gg overwolf epicgameslauncher spotify razer-synapse-3 icue steam lghub -a
```
_Some will fail due to errors; I will include them in the list below as well_
* Install the remaining programs (Not actual games, but their installers will be installed) with this script:
```
# Define the path to the osu! executable
$osuExecutable = "C:\Program Files (x86)\osu!\osu!.exe"

# Check if the osu! executable exists
if (Test-Path $osuExecutable) {
    # Run osu! with the -uninstall flag
    Write-Host "Uninstalling osu!..."
    Start-Process -Wait -FilePath $osuExecutable -ArgumentList "-uninstall"
    Write-Host "osu! has been uninstalled."
} else {
    Write-Host "osu! executable not found. Please uninstall osu! manually."
}

# Change to the directory containing the installers
Set-Location "E:\Installers"

# Sequentially install each program
1..7 | ForEach-Object {
    Start-Process -FilePath "$_.exe" -Wait
}

# Inform when all programs are installed
Write-Output "All programs installed!"

write-host "Press any key to continue..."
[void][System.Console]::ReadKey($true)

# Restart the computer
Write-Host "Restarting the computer..."
Restart-Computer -Force
```
* _Thanks ChatBot!_
* Here is a list of what should now be installed on the computer after running choco
> - Valorant
> - Rocket League
> - CSGO
> - Overwatch ✓
> - R6
> - Apex Legends
> - OSU ✓
> - Master Plus ✓
> - Bakkes Mod ✓
> - Lunar Client ✓
> - Battle.net ✓
> - Unityhub ✓
> - Ubisoft Connect
> - Overwolf/Insights.gg ✓
* As always, make sure to check that all the programs were installed correctly


