# Prepping the Space for Domain Joining

## Part 1

### Networking information

* This step was just to make sure that all of the PC's in the open and training room were Domain Joinable, and easily accessible through a subnet point of view. This turned out to be true as all of the computers in the space are on the same network subnet being ```216.93.156.0/24```.
* This meant that if I could place a server onto the same network, whether through a VM in central IT's datacenter or through a physical box inside of the space using one of the connected ethernet ports, I could start joining PC's to the domain after creation.

***

## Part 2a

### Putting thought into action

* After getting the "O.K" with Christian that I could move forward with this project, I thought of the easiest way to at least get a proof of concept down, Connecting something similar to a mini-pc (with windows server 2022 on it) onto the same network as all the other PC's and join a few to the Domain.
* While on my shift at the space, I found a couple old gaming PC's in the closet that weren't in use and quickly got permission to use one for a startup server. 

## Part 2b

### Initial growing pains

* Once connecting the gaming PC (we'll call this ```champ.dc1```) I was able to install Windows Server Edition 2022 onto it, (Running into hiccups as I kept booting off of the USB in Bios Legacy mode vs UEFI mode). 
* Once into the desktop of W.S 2022, there was no internet, no ethernet controller drivers were being recognized whatsoever, showing as "Ethernet Controller" in the "Unknown Devices" section of Device Manager. 



***
