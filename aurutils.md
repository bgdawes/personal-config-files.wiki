aurutils is the AUR helper to use. As expected, I made stupid mistakes setting this up. I eventually got things working by doing this:  

# Install aurutils and create repository
## Install aurutils from the AUR  
Just read the wiki and make the package you idiot  
Install `devtools` and `vifm`  

## Create the file /etc/pacman.d/aurpkgs  
Create the file  
`sudo touch /etc/pacman.d/aurpkgs`  
Write the file  
`#`  
`# /etc/pacman.d/aurpkgs`  
`#`  
`# See the pacman.conf(5) manpage for option and repository directives`  
  
`#` 
`# GENERAL OPTIONS`  
`#`  
`[options]`  
`CacheDir = /var/cache/pacman/pkg`  
`CacheDir = /var/cache/pacman/aurpkgs`  
`CleanMethod = KeepCurrent`  
  
`[aurpkgs]`  
`SigLevel = Optional TrustAll`  
`Server = file:///var/cache/pacman/aurpkgs`  


## Update /etc/pacman.conf
Add this line to the bottom of the file  
`Include = /etc/pacman.d/aurpkgs`  
  
## Create the repository root and database  
`$ sudo install -d /var/cache/pacman/aurpkgs -o $USER`  
`$ repo-add /var/cache/pacman/aurpkgs/aurpkgs.db.tar`  

## Synchronize pacman  
`sudo pacman -Syu`  

# Install AUR package
## Build foo and its dependencies in an nspawn container  
`aursync -c foo`  
TIP: to quit vifm, type `:q`
## Synchronize pacman  
`sudo pacman -Syu`  
## Install package
`sudo pacman -S foo`

# Update AUR packages
`aursync -u`

# Removing AUR packages
## First, uninstall the package    
`# pacman -Rsn foo`    
Confirm the package is no longer installed    
`# pacman -Sl aurpkgs`    
## Once the package is no longer installed, remove the package from the repository    
`repo-remove /var/cache/pacman/aurpkgs/aurpkgs.db.tar foo`    
Refresh package databases    
`sudo pacman -Syu`    
AUR package removed!    

# Migrate existing AUR packages
Find the package tar.xz file  
`~/builds/aurutils/aurutils-1.5.3-5-any.pkg.tar.xz`  
Add the package file to the AUR local repository  
`repo-add /var/cache/pacman/aurpkgs/aurpkgs.db.tar ~/builds/aurutils/aurutils-1.5.3-5-any.pkg.tar.xz`  

# Query explicitly installed AUR packages
`# pacman -Sl repo aurpkgs`