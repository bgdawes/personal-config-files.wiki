Getting KDE Plasma set up on a laptop with a docking station running synergy across two computers was tricky. There were a ton of inconsistencies. Following the steps below worked that were executed IMMEDIATELY after a fresh install.  

### Install KDE (DE) and SDDM (DM)
Install KDE Plasma group  
`# pacman -S plasma`  
Install KDE Applications group  
`# pacman -S kde-applications`  
Install DM, in this case, SDDM by typing the following command:  
`# pacman -S SDDM`  
Enable DM automatic startup by typing the following command:  
`# systemctl enable sddm.service`  
Reboot and go! 

## Network Management  
There are several network manager applications available to manage network connections. During the initial Arch installation you set up and enabled `netctl`. While `netctl` is a nice network manager, it uses a CLI and it's just simpler tweaking network connection settings via GUI (imho). I tried WICD but don't like it. Instead, use Gnome Network Manager.  
### Install `networkmanager`, `network-manager-applet`, `xfce4-notifyd`  
`# pacman -S networkmanager network-manager-applet xfce4-notifyd`  
### Disable netctl  
`# systemctl stop netctl-auto@wlp3s0.service`  
`# systemctl disable netctl-auto@wlp3s0.service`  
### Enable NetworkManager  
`# systemctl enable NetworkManager.service`  
`# systemctl start NetworkManager.service`  
To switch back to netctl, simply execute the enable / disable commands above again and swap out `netctl-auto@wlp3s0.service` with `NetworkManager.service`  

Setup static ip to match Synergy Server  

Installed synergy

Ran `sudo synergyc symphonic`

Edit hosts file on client  

Edit sddm Xsetup using NANO on the Terminal  
`# nano /usr/share/sddm/scripts/Xsetup`  

Added line `synergyc symphonic`  

Executed `sudo synergyc symphonic`  
Not sure if that made any difference.  

But everything works. Had to play around with display settings because plasmashell would crash when docking / undocking. Finally got everything to work but if plasmashell crashes, hit alt-F2 then type `kquitapp5 plasmashell && kstart plasmashell` to restart plasma shell.