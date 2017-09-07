## Install RetroArch and XMB menu assets
`sudo pacman -S retroarch retroarch-assets-xmb`  

## Setup Config. Files  
RetroArch provides a very well commented skeleton configuration file located at /etc/retroarch.cfg.  
Copy the skeleton configuration file to your home directory  
`$ cp /etc/retroarch.cfg ~/.config/retroarch/retroarch.cfg`  

## Emulator Cores
RetroArch comes pre-installed with several emulator cores. Downloading additional cores is a little confusing. You can download cores from the Arch Repo's and you can also download cores directly within RetroArch. I didn't have any luck following the ArchWiki

sudo chown xfcebspwm /usr/lib/libretro
sudo chown xfcebspwm /usr/share/libretro/info
sudo chown xfcebspwm /usr/share/retroarch/assets
sudo chown xfcebspwm /usr/share/libretro/shaders
sudo chown xfcebspwm /usr/share/retroarch/autoconfig

## UI Navigation  
Use arrow keys to navigate RetroArch UI  
Hit 'Enter' to select a menu  
Hit 'Backspace' to exit out of a selected menu (the button to the left of the Insert key you idiot)  

Reference: <https://www.libretro.com/index.php/getting-started-with-retroarch/>