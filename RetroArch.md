## Install RetroArch, XMB menu assets, and Libretro core info files    
`# pacman -S retroarch retroarch-assets-xmb libretro-core-info`  

## Copy config. files and initialize RetroArch folder in home directory  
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

## Update databases and download cores
Navigate to 'Online Updater'    
Select 'Update Databases'    
Navigate to 'Load Core'    
Select 'Download Core'    
Select core to download      

## Scan rom-set to create a playlist for downloaded cores and update thumbnails    
Navigate to 'Import Content'    
Select 'Scan Directory'    
Navigate to directory containing roms    
Scan directory    
Navigate to 'Online Updater'    
Select 'Thumbnails Updater'    
Select system    
Have fun!    
  
## Notes    
### UI Navigation    
Use arrow keys to navigate RetroArch UI    
Hit 'Enter' to select a menu    
Hit 'Backspace' to exit out of a selected menu    
Reference (I know this is for windows, however, the hotkeys also apply to Linux: <https://buildbot.libretro.com/.docs/guides/windows/#basic-navigation>    
### Deleting playlists
If you ever need to delete a playlist, simply delete the file in the playlist folder on your home directory:    
`~/.config/retroarch/playlists/`    
