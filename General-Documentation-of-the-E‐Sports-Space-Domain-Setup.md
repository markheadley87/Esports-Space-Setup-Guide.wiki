# Prepping the Space for Domain Joining

## Part 1

### Networking information

* This step was just to make sure that all of the PC's in the open and training room were Domain Joinable, and easily accessible through a subnet point of view. This turned out to be true as all of the computers in the space are on the same network subnet being ```216.93.156.0/24```.
* This meant that if I could place a server onto the same network, whether through a VM in central IT's datacenter or through a physical box inside of the space using one of the connected ethernet ports, I could start joining PC's to the domain after creation.

***

## Part 2a

### Getting a Windows Server

* After getting the "O.K" with Christian that I could move forward with this project, I thought of the easiest way to at least get a proof of concept down, Connecting something similar to a mini-pc (with windows server 2022 on it) onto the same network as all the other PC's and join a few to the Domain.
* While on my shift at the space, I found a couple old gaming PC's in the closet that weren't in use and quickly got permission to use one for a startup server. 

## Part 2b

### Prepping the Windows Server

* Once connecting the gaming PC (we'll call this ```champ.dc1```) I was able to install Windows Server Edition 2022 onto it, (Running into hiccups as I kept booting off of the USB in Bios Legacy mode vs UEFI mode). 
* Once into the desktop of W.S 2022, there was no internet, no ethernet controller drivers were being recognized whatsoever, showing as "Ethernet Controller" in the "Unknown Devices" section of Device Manager. 
* This issue persisted until one of my friends (physically can't cite him as a source since I know practically nothing about him) walked me through how it install a select driver from a folder (found [here](https://www.intel.com/content/www/us/en/download/15084/intel-ethernet-adapter-complete-driver-pack.html) as well as [this](https://lowendtalk.com/discussion/181599/network-issues-intel-i219-v-and-windows-server-2022) was also super helpful.)
* Here are some screenshots on how I was able to get the proper ethernet drivers installed. 
![image](https://github.com/markheadley87/Esports-Space-Setup-Guide/assets/71234063/78e26832-4564-447c-ba2f-7d12030f9aa9)
![image](https://github.com/markheadley87/Esports-Space-Setup-Guide/assets/71234063/50a13403-6006-4204-9609-4507de4fcdd3)
![image](https://github.com/markheadley87/Esports-Space-Setup-Guide/assets/71234063/f76a4d3b-af81-4e35-90a0-7024dd09d600)
![image](https://github.com/markheadley87/Esports-Space-Setup-Guide/assets/71234063/d62e8f12-2693-4698-8c7a-4bdf33ad8bb8)
![image](https://github.com/markheadley87/Esports-Space-Setup-Guide/assets/71234063/25e0b978-bcdb-4aa8-8666-abf13d44a3ac)
* This specific image above, I placed the folder in a USB: ```E:\Windows Drivers\Release_28.3\PRO1000\Winx64\WS2022\e1d```
![image](https://github.com/markheadley87/Esports-Space-Setup-Guide/assets/71234063/43d37bd2-e386-498d-9ef8-f65f182454a9)
* All of these steps were just to get internet onto the windows server.

## Step 2c

### Installing Active Directory

* Before installing AD, I sysprepped the system to disable automatic updates, etc, like we have done in our SYS-480 course (Done by pressing F3 at the user creation screen of windows installer, then opening a powershell window once on the desktop then entering ```sconfig```).
* Once sysprepped, reboot into the main device through the user I created during the sysprep phase.
* I then open "Server Manager" and go through the process of installing DNS, DCHP, Fileshares and AD services onto the server. 

![image](https://github.com/markheadley87/Esports-Space-Setup-Guide/assets/71234063/ab41ee80-7f41-4bf7-a6aa-b1f0209bd237)
![image](https://github.com/markheadley87/Esports-Space-Setup-Guide/assets/71234063/12ef0bf1-c421-4919-bde3-2969d215e1da)












***
