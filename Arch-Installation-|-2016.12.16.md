# Install Arch Linux with XFCE in 10++ easy steps!  

Release: 2016.12.01  
-Main Reference Guide  
<http://www.adonespitogo.com/articles/arch-linux-EFI-installation/>  
-Other References  
<http://blog.felhamed.com/arch-linux/>  
<https://leedev.org/arch-linux-my-install-notes-uefi-boot/>
## Arch Install | STEP 1
=== Create bootable USB stick ===  
Put USB stick in USB slot and turn computer on  
Hit F12 or whatever button required to boot from the USB stick (there are other ways to do this, you can set boot order as well)  
Select the first install option to install Arch Linux (64 Bit)  

!!!!111!!!! MAKE SURE THE SYSTEM IS SET TO BOOT IN UEFI !!!!111!!!!  
-> THIS BURNED ME WHEN I WAS TRYING TO SET UP KATES CRUMPRUTER !!!
I figured out what was wrong by hitting F1 during the startup screen and looking at the
'Startup' menu on the ThinkPad. I made the following setting adjustments under the StartUp
Menu:  

UEFI/Legacy Boot: [UEFI Only]  
CSM Support: [Yes]  

I don't know what 'CSM Support' means. It was defaulted to Yes so I kept it.  
!!!!1111!!!!!!! BOTTOM LINE 'UEFI OR GTFO' !!!!1111!!!!!!!

## Arch Install | STEP 2
=== Check out existing drive setup ===  
Run the following 'list drive' command to identify the drive to partition:  
`# lsblk  `  
This was my old setup after my Ubuntu installation:  
OLD partition list (20161215)  
`bgdawes@wakonda:~$ lsblk`  
`NAME MAJ:MIN RM SIZE RO TYPE MOUNTPOINT`  
`sda 8:0 0 167.7G 0 disk`  
`├─sda1 8:1 0 512M 0 part /boot/efi`  
`├─sda2 8:2 0 159.3G 0 part /`  
`└─sda3 8:3 0 7.9G 0 part [SWAP]`  
`loop0 7:0 0 53.4M 0 loop /snap/keepassx-elopio/1`  
`loop1 7:1 0 74.6M 0 loop /snap/core/641`  

The drive you need to partition is your MAIN drive - NOT the USB drive, in this installation, the drive name appeared as 'sda' | it should always appear as 'sda' - I got screwed on install #2 thinking that it was 'sdb' :[  

## Arch Install | STEP 3
=== Erase all data on drive ===  
Type the following command making note to enter your main drive:  
`# gdisk /dev/sda`  
Press x to enter expert mode. Then press z to zap our drive. Just hit y when prompted about wiping out GPT and blanking out MBR.  
Reenter the lsblk command again to verify zap. The zapped disk (main drive) should have the largest size.

