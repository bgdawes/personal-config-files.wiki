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