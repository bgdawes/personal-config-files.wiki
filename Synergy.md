# Synergy Install - LightDM

## Edit hosts files on both computers (server and client)  
(paste examples here from both crumputers)  

## Open port on server

## Test that it worked by pinging each of the crumpurters
`ping symphonic`  
`ping giant`  

## Create config file on server
/etc/synergy.conf  
(paste example from wakonda)  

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