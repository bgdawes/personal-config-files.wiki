# Synergy Configuration - SDDM - Ethernet
## Ethernet Server
Setup static ip on ethernet device (make sure device is set to e* if using NetworkManager on a DE other than KDE)  
Set manual IP address  
Address: 10.20.0.75  
Netmask: 255.255.255.0  
Gateway: NULL  
## Ethernet Client
Setup static ip on ethernet device (make sure device is set to e* if using NetworkManager on a DE other than KDE)  
Set manual IP address  
Address: 10.20.0.76  
Netmask: 255.255.255.0  
Gateway: NULL  
  
### I hit issues trying to connect devices using addresses outside of 10.xx.xx.xx  

## Edit hosts files  
### Server `etc/hosts/`
`#`  
`# /etc/hosts: static lookup table for host names`  
`#`  

`#<ip-address>	<hostname.domain.org>	<hostname>`  
`127.0.0.1	localhost.localdomain	localhost`  
`::1		localhost.localdomain	localhost`  
`10.20.0.76	giant.localdomain	giant`  

`# End of file`  

### Client `etc/hosts/`
`#`  
`# /etc/hosts: static lookup table for host names`  
`#`  

`#<ip-address>	<hostname.domain.org>	<hostname>`  
`127.0.0.1	localhost.localdomain	localhost`  
`::1		localhost.localdomain	localhost`  
`10.20.0.75	symphonic.localdomain	symphonic`  

`# End of file`  

## Autostart Synergy  
[If you are using a display manager (GDM, SDDM, ...), or a stand-alone window manager (Openbox, ...), you could exploit its start-up script](https://wiki.archlinux.org/index.php/Synergy#Autostart)  
`usr/share/sddm/scripts/Xsetup`  
`#!/bin/sh`  
`# Xsetup - run as root before the login dialog appears`  
`synergyc symphonic`  

# Synergy Configuration - LightDM - WiFi

## Edit host files on both computers (server and client)  
Server host file  
`#`  
`# /etc/hosts: static lookup table for host names`  
`#`  
  
`#<ip-address>   <hostname.domain.org>   <hostname>`  
`127.0.0.1       localhost.localdomain   localhost`  
`10.0.0.75       symphonic.localdomain   symphonic`  
`::1             localhost.localdomain   localhost`  
`10.0.0.168      giant.localdomain       giant`  
  
`# End of file`  
 
Client host file  
`#`  
`# /etc/hosts: static lookup table for host names`  
`#`  
  
`#<ip-address>   <hostname.domain.org>   <hostname>`  
`127.0.0.1       localhost.localdomain   localhost`  
`10.0.0.168      giant.localdomain       giant`  
`::1             localhost.localdomain   localhost`  
`10.0.0.75       symphonic.localdomain   symphonic`  
  
`# End of file`  

## Open port on server
[According to Arch Wiki: Make sure the server port is not blocked. By default, synergy uses port 24800.](https://wiki.archlinux.org/index.php/Synergy)  
Set up port-forwarding on the server computer; you should know how to do this you fuckin' lame. Set up a static IP on the server computer and then open port 24800 on that static IP.

## Test that it worked by pinging each of the crumpurters
`ping symphonic`  
`ping giant`  

## Create config file on server
/etc/synergy.conf  
`# sample synergy configuration file`  
`#`  
`# comments begin with the # character and continue to the end of`  
`# line.  comments may appear anywhere the syntax permits.`  
  
`section: screens`  
        `# three hosts named:  moe, larry, and curly`  
        `symphonic:`  
        `giant:`  
`end`  
`section: links`  
        `symphonic:`  
                `left = giant`  
        `giant:`  
                `right = symphonic`  
`end`  
`section: options`  
        `screenSaverSync = true`  
`end`  
 
## Enable and start synergys on server (I think?)  
`# systemctl --user enable synergys`  
`$ systemctl --user start synergys`  

## Update lightdm file to begin on startup  
Add this to the end of the server file /etc/lightdm/lightdm.conf  
`[SeatDefaults]`  
`display-setup-script=/usr/bin/synergys -c /etc/synergy.conf`  
  
Add this to the end of the client file /etc/lightdm/lightdm.conf  
  
`[SeatDefaults]`  
`greeter-setup-script=/usr/bin/synergyc wakonda`  


https://help.ubuntu.com/community/SynergyHowto