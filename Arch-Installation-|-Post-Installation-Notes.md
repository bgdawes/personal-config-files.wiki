## Install Xorg Display Server, XDG user directories, Display Manager, and Desktop Environment
Log in as you.  
Update system by typing the following command [pacman won't work if you don't do this]  
This command will force the database to sync:  
`# pacman -Syy`  
This command will update the database:  
`# pacman -Syu`  
### Install xdg-user-dirs by typing the following command:  
`# pacman -S xdg-user-dirs`  
To confirm no files exist on the current system type `ls` and you won't see anything.  
Create default home folders by running `xdg-user-dirs` by typing the following command:  
`$ xdg-user-dirs-update`  
Type ls again to see the new folders that were created.  
### Install Xorg by typing the following command:  
`# pacman -S xorg`  
The `xorg` package group should be the only package you need to install to get a working Xorg installation on the system. `xorg-xinit` is only needed if you intend to start the X server manually, without a display manager. I prefer using display managers.  

### Install XFCE (DE) and LightDM (DM)
Install DE, in this case, XFCE by typing the following command:  
`# pacman -S xfce4 xfce4-goodies`  
Install DM, in this case, LightDM Display Manager by typing the following command:  
`# pacman -S lightdm-gtk-greeter`  
Install LightDM settings editor by typing the following command:  
`# pacman -S lightdm-gtk-greeter-settings`  
Enable DM automatic startup by typing the following command:  
`# systemctl enable lightdm.service`  
Reboot and go!  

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

## Other Tips  
### Set up time  
`# timedatectl set-timezone America/Chicago`  
### As needed, chown additional storage drives  
https://bbs.archlinux.org/viewtopic.php?id=23793  
`# chown -R bgdawes:users /storage` 
### Install 'reflector' and add pacman hooks
Reminder to install reflector and add pacman hooks
### Automatically recognize USB devices in Thunar (XFCE Only?)  
Install these packages for XFCE, not sure if they're needed for Plasma; check to see how Dolphin behaves before installing  
`thunar-volman`  
`gvfs'   
### Audio setup
Try installing `pulseaudio` before doing anything else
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