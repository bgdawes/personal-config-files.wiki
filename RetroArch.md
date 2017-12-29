## Install RetroArch and XMB menu assets
`sudo pacman -S retroarch retroarch-assets-xmb`  

## Setup Config. Files  
RetroArch provides a very well commented skeleton configuration file located at /etc/retroarch.cfg.  
Copy the skeleton configuration file to your home directory  
`$ cp /etc/retroarch.cfg ~/.config/retroarch/retroarch.cfg`  
**It's important to not copy this file via SUDO**

## Emulator Cores  
By default RetroArch will attempt to find cores in `/usr/lib/libretro/`. Cores downloaded using the built-in Online Updater will fail to save unless retroarch is run as root (not recommended, as it may overwrite cores installed by pacman), since the user does not have permission to modify this directory. To use cores from the Online Updater, edit these lines:  
`~/.config/retroarch/retroarch.cfg`  
`libretro_directory = "~/.config/retroarch/cores"`  
`libretro_info_path = "~/.config/retroarch/cores/info"`  

## UI Navigation  
Use arrow keys to navigate RetroArch UI  
Hit 'Enter' to select a menu  
Hit 'Backspace' to exit out of a selected menu (the button to the left of the Insert key you idiot)  

Reference: <https://www.libretro.com/index.php/getting-started-with-retroarch/>