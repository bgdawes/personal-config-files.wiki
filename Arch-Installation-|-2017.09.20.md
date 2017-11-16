# Arch Linux Install - PC Build

## Boot archiso from USB
Two different options were available with this release. Selected the option that specifies 'Partition 1 UEFI'. 

## Verify boot mode
Verify UEFI boot mode  
`# ls /sys/firmware/efi/efivars`  
The directory should exist and return a bunch of files  

## Establish an innernette connection
View devices  
`# ip link`  
Ethernet devices should begin with the letter 'E' and wireless devices should begin with the letter 'W'  
*** If not hard-wired; jot down device that starts with 'w' (in this case it's 'wlp2s0') ***  
Type the following command to connect to a wireless access point:  
`# wifi-menu -o wlp2s0`  
The system will scan for available networks and provide a menu to  select a network. Select the appropriate network, use the default name  for the new profile (automatically populated), and enter network  password when prompted.  
Ping google to verify connection:  
`# ping -c 3 google.com`  

## Update the system clock  
`# timedatectl set-ntp true`  

## View existing drive setup  
`# lsblk`  
sda - SSD 240 GB | System drive [pc build setup]  
sdb - SSD 480 GB | Storage drive [pc build setup]  

## Zap and partition drives  
`# gdisk /dev/sda`  
Press x to enter expert mode. Then press z to zap the drive. Hit y when prompted about wiping out GPT and blanking out MBR.  
Repeat steps above for additional drives.  

## Create primary drive partitions  
Enter the following command:  
`# cgdisk`  
You may be asked to enter the device name of the drive:  
`/dev/sda`  
You then may hit a warning screen - just hit a key to proceed.  
  
=== Create boot partition ===  
Hit New from the options at the bottom.  
Hit enter to select the default option for the first sector.  
Select partition size - Arch wiki recommends 200-300 MB for the boot size. Make it 512MiB just to be safe. Hit enter.  
Set GUID to EF00. Hit enter.  
Set name to 'boot'. Hit enter.  
Now you should see the new partition in the partitions list with a  partition type of EFI System and a partition name of boot. You will also  notice there is 1007KB above the created partition. That is the MBR.  Don?t worry about that and just leave it there.  
*** NOOB MISTAKE - arrow down to select free space before creating  another partition, otherwise you won't be able to use the rest of the  disk space  
  
=== Create swap partition ===  
Hit New again from the options at the bottom of partition list.  
Hit enter to select the default option for the first sector.  
Assign swap space, for RAM between 8GB – 64GB the rule of thumb is to use 1.5 times the amount of RAM for swap space (references below); however, for this desktop installation, I only used 18 GB for SWAP as I don't expect to hibernate often  
https://www.howtogeek.com/196238/how-big-should-your-page-file-or-swap-partition-be/  
https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/6/html/Installation_Guide/s2-diskpartrecommend-ppc.html#id4394007  
Set GUID to 8200. Hit enter.  
Set name to swap. Hit enter.  
Now you should see the new partition in the partitions list with a partition type of Linux swap and a partition name of swap.  
  
=== Create root partition ===  
Hit New again from the options at the bottom of partition list.  
Hit enter to select the default option for the first sector.  
Hit enter again to use the remainder of the disk.  
Hit enter for the GUID to select default.  
Set name of the partition to root.  
  
=== Write partitions ===  
Hit Write at the bottom of the partitions list to write the changes to  the disk. Type yes to confirm the write command. Now we are done partitioning the disk. Hit Quit to exit cgdisk.  


### Create partitions for additional drives  
Enter the following command:  
`# cgdisk`  
Enter the device filename of your 2nd drive by typing the name of the main drive you identified above:  
`/dev/sdb`  

=== Create storage partition ===  
Hit New again from the options at the bottom of partition list.  
Hit enter to select the default option for the first sector.  
Hit enter again to use the remainder of the disk.  
Hit enter for the GUID to select default.  
Set name of the partition to storage.  

=== Write partitions ===  
Hit Write at the bottom of the partitions list to write the changes to  the disk. Type yes to confirm the write command. Now we are done  partitioning the disk. Hit Quit to exit cgdisk.  
  
## Format and enable partitions  
Format the boot partition as FAT32:  
`# mkfs.fat -F32 /dev/sda1`  
Enable the swap partition:  
`# mkswap /dev/sda2`  
`# swapon /dev/sda2`  
Format root partition as ext4:  
`# mkfs.ext4 /dev/sda3`  
*** Wait for command to complete  
Confirm formatting and swap mountpoint by typing the following command:  
`# lsblk`  
Format 2nd drive partition as ext4:  
`# mkfs.ext4 /dev/sdb1`  

## Connect to the Innernette  
Type the following command below to view devices  
`# ip link`  
Ethernet devices should begin with the letter 'E' and wireless devices should begin with the letter 'W'  
*** If not hard-wired; jot down device that starts with 'w'; wireless devices will usually follow a naming convention of 'wlp#s0'  
  
Type the following command to connect to a wireless access point:  
`# wifi-menu -o wlp#s0`  
  
The system will scan for available networks and provide a menu to select a network. Select the appropriate network, use the default name for the new profile (automatically populated), and enter network password when prompted.  
  
Ping google to verify connection:  
`# ping -c 3 google.com`  
  
Verify a configuration file was created by typing the following command:  
`# ls /etc/netctl`  
  
You should 'hopefully' see a file called 'wlp#s0-WIFINETWORKNAME'; you can look at the file by typing the following command:  
`# nano /etc/netctl/wlp#s0-WIFINETWORKNAME` 

## Mount partitions  
Mount the root partition by typing the following commands:  
`# mkdir /mnt`  
*** received error: cannot create directory /mnt: file exists  

Mount root  
`# mount /dev/sda3 /mnt`  

Mount the boot partition by typing the following commands:  
`# mkdir /mnt/boot`  
`# mount /dev/sda1 /mnt/boot`  

Mount storage partition by typing the following commands:  
`# mkdir /mnt/storage`  
`# mount /dev/sdb1 /mnt/storage`  

***Note: I temporarily have the additional drive mounted at `/mnt/storage`. Later, I edited the fstab file to mount the additional drive as displayed below (from current fstab file):  
`#`  
`# /etc/fstab: static file system information`  
`#`  
`# <file system>	<dir>	<type>	<options>	<dump>	<pass>`  
`# /dev/sda3
UUID=6a5b8ffa-d065-4cd4-9a5a-5a6258829c2c	/         	ext4      	rw,relatime,data=ordered	0 1`  
  
`# /dev/sda1`  
`UUID=229C-9EC2      	/boot     	vfat      	rw,relatime,fmask=0022,dmask=0022,codepage=437,iocharset=iso8859-1,shortname=mixed,errors=remount-ro	0 2`  
  
`# /dev/sdb1`  
`UUID=e074688a-5173-4f7c-814f-2e86b2589ea8	/home/bgdawes/storage  	ext4      	rw,relatime,data=ordered	0 2`  

`# /dev/sda2`  
`UUID=2cff430b-b3e6-4718-85c3-673cecf0c9e4	none      	swap      	defaults  	0 0`  

## Install Arch Linux! ===  
Type the following command to install base packages:  
`# pacstrap -i /mnt base base-devel`  
Just hit enter/yes for all the prompts that come up. Wait for Arch to finish installing the base and base-devel packages.  
Generate the genfstab file by typing the following command:  
`# genfstab -U /mnt >> /mnt/etc/fstab`  
Copy the config files in the /etc/netctl to the new system in /mnt  
`# cp /etc/netctl/wlp2s0-KA_NET /mnt/etc/netctl`  
chroot to the newly installed system:  
`# arch-chroot /mnt /bin/bash`  
The command line prefix should change from 'root@archiso ~ #' to [root@archiso /]#  

Step 11  
=== Configure regional settings ===  
Edit Locale file by typing the following command:  
`# nano /etc/locale.gen`  
Uncomment en_US.UTF-8 UTF-8 [remove the hashtag '#']  
Write file [Ctrl+O]; hit enter after [Ctrl+O]  
Exit Nano [Ctrl+X]  
Type the following commands:  
`# locale-gen`  
`# echo 'LANG=en_US.UTF-8' > /etc/locale.conf`  
`# export LANG=en_US.UTF-8`  
List time zones by typing the following command:  
`# ls /usr/share/zoneinfo/`  
Set time zone by typing the following command:  
`# ln -s /usr/share/zoneinfo/America/Chicago /etc/localtime`  
Got error message - failed to create symbolic link ?/etc/localtime?: file exists  
It is recommended to adjust the time skew, and set the time standard to UTC. To do this, type the following command:  
`# hwclock --systohc --utc`  
 
Step 12  
=== Final configurations ===  
Generate the initramfs image by typing the following command:  
`# mkinitcpio -p linux`  
Set the hostname by typing the following command:  
`# echo 'wakonda' > /etc/hostname`  
If installing on a wireless connection, install iw, wpa_supplicant, and (for wifi-menu) dialog by typing the following command:  
`# pacman -S iw wpa_supplicant dialog wpa_actiond`  
Enable wireless connection by typing the following command:  
`# systemctl enable netctl-auto@wlp2s0.service`  
Double check pacman.conf to make sure core, extra, and community repo?s are not commented out:  
`# nano /etc/pacman.conf`  
Set password for root by typing the following command:  
`# passwd`  
Add a new user with username bgdawes by typing the following command:  
`# useradd -m -g users -G wheel -s /bin/bash bgdawes`  
Set password for bgdawes by typing the following command:  
`# passwd bgdawes`  
Add the new user to sudoers by typing the following commands:  
`EDITOR=nano visudo`  
`Uncomment # %wheel ALL=(ALL) ALL`  
Save file [Ctrl+O]; hit enter after [Ctrl+O]; Exit Nano [Ctrl+X]  
Install the boot loader by typing the following command:  
`# bootctl install`  
Create a boot entry /boot/loader/entries/arch.conf by typing the following command:  
`# nano /boot/loader/entries/arch.conf`  
Enter the following data for the file and then save the file:  
`title Arch Linux`  
`linux /vmlinuz-linux`  
`initrd /initramfs-linux.img`  
`options root=/dev/sda3 rw`  
Save file [Ctrl+O]; hit enter after [Ctrl+O]  
Exit Nano [Ctrl+X]  
Type 'exit', remove USB drive, and then type 'reboot'.  