# Physical Access
### Windows Virtual Machine Creation
Once you download the Windows 10 VM, you'll need to set it up.
1. In VMware, go to File -> Open and click on the Windows VM image
2. Once it's uploaded, open the CD/DVD settings in the VM and import the Kali download
3. Make sure you check off the "Connect at Power On" setting

Now that it's set up, you're going to need to enter the BIOS so it can launch Kali.
1. Start up your machine and mash f2 until the BIOS opens
2. Go to the "Boot" section and hit + on "CD-ROM Drive" until it's at the top of the list
3. Press f10 to save and exit
4. Launch Kali via "Live System"

Now, your Windows machine should start up on Kali.

![image](https://github.com/tkdkel/SEC-335-01/assets/71239751/92508cff-03c8-43db-81b5-10e82bcb9cfd)

### Changing Things with Physical Access
1. List your disks on the Kali machine: `lsblk`
