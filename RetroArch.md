## Install RetroArch, XMB menu assets, and Libretro core info files    
`# pacman -S retroarch retroarch-assets-xmb libretro-core-info`  

## Copy config. files and initialize retroarch folder in home directory  
RetroArch provides a very well commented skeleton configuration file located at /etc/retroarch.cfg.  
Copy the skeleton configuration file to your home directory:  
`$ cp /etc/retroarch.cfg ~/.config/retroarch/retroarch.cfg`  
**It's important to not copy this file via SUDO**    
Run RetroArch to initialize the config. file and then quit (press ESC). RetroArch will recognize the config. file in the home directory and will build additional files in the home directory as appropriate.

## Edit config. file    
By default RetroArch will attempt to find cores in /usr/lib/libretro/. Cores downloaded using the built-in Online Updater will fail to save unless RetroArch is run as root (not recommended, as it may overwrite cores installed by pacman), since the user does not have permission to modify this directory. To use cores from the Online Updater, edit these lines:    
`~/.config/retroarch/retroarch.cfg`    
`-----------------------------------------------`    
`libretro_directory = "~/.config/retroarch/cores"`    
`menu_show_core_updater = "true"`    

## Emulator Cores  
By default RetroArch will attempt to find cores in `/usr/lib/libretro/`. Cores downloaded using the built-in Online Updater will fail to save unless retroarch is run as root (not recommended, as it may overwrite cores installed by pacman), since the user does not have permission to modify this directory. To use cores from the Online Updater, edit these lines:  
`~/.config/retroarch/retroarch.cfg`  
`libretro_directory = "~/.config/retroarch/cores"`  
`libretro_info_path = "~/.config/retroarch/cores/info"`  
^^^ This doesn't work!!! ^^^  
Old notes:  
-RetroArch comes pre-installed with several emulator cores. Downloading additional cores is a little confusing. You can download cores from the Arch Repo's and you can also download cores directly within RetroArch. I didn't have any luck following the ArchWiki  
  
-sudo chown xfcebspwm /usr/lib/libretro  
-sudo chown xfcebspwm /usr/share/libretro/info  
-sudo chown xfcebspwm /usr/share/retroarch/assets  
-sudo chown xfcebspwm /usr/share/libretro/shaders  
-sudo chown xfcebspwm /usr/share/retroarch/autoconfig  
  
## UI Navigation  
Use arrow keys to navigate RetroArch UI  
Hit 'Enter' to select a menu  
Hit 'Backspace' to exit out of a selected menu (the button to the left of the Insert key you idiot)  

Reference: <https://www.libretro.com/index.php/getting-started-with-retroarch/>