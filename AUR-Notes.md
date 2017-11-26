# Read the wiki! Only use these for reference  
## Install `pacaur`  
Create AUR directory: `/home/bgdawes/aur/`  
Create temp directory: `/home/bgdawes/aur/temp/`  
Install dependency packages first (in this case → pacaur needs cower)  
Copy tar ballz to temp directory and makepkgs:  
### Install cower  
Navigate to AUR package on AUR website, click ‘download snapshot’ and save the corresponding tar ball to your `/home/bgdawes/aur/temp/` directory  
Extract tar ball to `temp` and navigate to directory in terminal
`$ makepkg -sic`
Got an error when installing cower (needed for pacaur)  
After a quick Google search found this https://aur.archlinux.org/packages/cower/?comments=all  
Enter this command (exit out of terminal and enter at user home dir)  
`curl "https://pgp.mit.edu/pks/lookup?op=get&amp;search=0x1EB2638FF56C0C53" -o - | gpg -- import`  
reran makepkg -sic and it worked  
now install pacaur → make sure dependencies (cower) are installed  
download and extract tar ball  
navigate to directory and run `makepkg -sic`  
## Handling gpg keys from packages in AUR
There may be instances when packages fail to install or update using pacaur because makepkg can’t verify PGP signatures. By default, pacman is set-up to verify every package using a PGP signature. It has its own keychain for this purpose, located at /etc/pacman.d/gnupg/. This keychain is initialized during the Arch Linux install – a root key is created and the Arch Linux master keys are locally signed by the root key. The master keys sign all Arch Developer and Trusted User keys, creating an effective web-of- trust from your pacman root key to each of the packager keys allowing verification of package files (http://allanmcrae.com/2015/01/two-pgp-keyrings-for-package-management-in-arch-linux/)  
The AUR is different (at least, it is after I’ve created another user and started using pacaur). The AUR doesn’t use the same keyring as pacman and there are some instances when you have to import a gpg key to your user keyring manually. The most effective way to do this that I’ve found is to use the curl command noted above. Whenever you run into the error(s)
`ERROR: One or more PGP signatures could not be verified!`
`:: failed to verify ***AUR Package Name*** integrity`
Follow the steps below to add the PGP signatures to your local keyring:  
View the PKGBUILD in the AUR  
Find the hexadecimal KeyID (look for code similar to the example below)  
validpgpkeys=(&#39;8657ABB260F056B1E5190839D9C4D26D0E604491&#39;) # Matt Caswell  
Search for the public key block on the MIT PGP Public Key Server (https://pgp.mit.edu/)  
Enter the hexadecimal KeyID you found in the PKGBUILD script as the search string – MAKE SURE TO PREFIX THE ID WITH 0x !!!!  
Copy and paste the URL to the following shell command to add the key to your keyring:  
`curl "URL" -o - | gpg -- import`  
Make sure there are two dashes before ‘import’ !!!! (libreoffice auto corrected to a single dash and bash returned an error  