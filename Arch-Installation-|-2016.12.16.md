# Install Arch Linux with XFCE in 10++ easy steps!  

Release: 2016.12.01  
-Main Reference Guide  
<http://www.adonespitogo.com/articles/arch-linux-EFI-installation/>  
-Other References  
<http://blog.felhamed.com/arch-linux/>  
<https://leedev.org/arch-linux-my-install-notes-uefi-boot/>
## Arch Install | STEP 1
=== Create bootable USB stick ===  
Put USB stick in USB slot and turn computer on  
Hit F12 or whatever button required to boot from the USB stick (there are other ways to do this, you can set boot order as well)  
Select the first install option to install Arch Linux (64 Bit)  

!!!!111!!!! MAKE SURE THE SYSTEM IS SET TO BOOT IN UEFI !!!!111!!!!  
-> THIS BURNED ME WHEN I WAS TRYING TO SET UP KATES CRUMPRUTER !!!
I figured out what was wrong by hitting F1 during the startup screen and looking at the
'Startup' menu on the ThinkPad. I made the following setting adjustments under the StartUp
Menu:  

UEFI/Legacy Boot: [UEFI Only]  
CSM Support: [Yes]  

I don't know what 'CSM Support' means. It was defaulted to Yes so I kept it.  
!!!!1111!!!!!!! BOTTOM LINE 'UEFI OR GTFO' !!!!1111!!!!!!!

## Arch Install | STEP 2
=== Check out existing drive setup ===  
Run the following 'list drive' command to identify the drive to partition:  
`# lsblk  `  
This was my old setup after my Ubuntu installation:  
OLD partition list (20161215)  
`bgdawes@wakonda:~$ lsblk`  
`NAME MAJ:MIN RM SIZE RO TYPE MOUNTPOINT`  
`sda 8:0 0 167.7G 0 disk`  
`├─sda1 8:1 0 512M 0 part /boot/efi`  
`├─sda2 8:2 0 159.3G 0 part /`  
`└─sda3 8:3 0 7.9G 0 part [SWAP]`  
`loop0 7:0 0 53.4M 0 loop /snap/keepassx-elopio/1`  
`loop1 7:1 0 74.6M 0 loop /snap/core/641`  

The drive you need to partition is your MAIN drive - NOT the USB drive, in this installation, the drive name appeared as 'sda' | it should always appear as 'sda' - I got screwed on install #2 thinking that it was 'sdb' :[  

## Arch Install | STEP 3
=== Erase all data on drive ===  
Type the following command making note to enter your main drive:  
`# gdisk /dev/sda`  
Press x to enter expert mode. Then press z to zap our drive. Just hit y when prompted about wiping out GPT and blanking out MBR.  
Reenter the lsblk command again to verify zap. The zapped disk (main drive) should have the largest size.

## Arch Install | STEP 4
=== Create drive partitions ===  
Enter the following command:  
`# cgdisk`  
Enter the device filename of your main drive by typing the name of the main drive you identified above:  
/dev/sda  

A screen appears that should list the main drive showing the partition number, partition size, partition type, and partition name. If you see list of partitions, delete all those first.  

=== Create boot partition ===  
Hit New from the options at the bottom.  
Hit enter to select the default option for the first sector.  
Select partition size - Arch wiki recommends 200-300 MB for the boot size. Make it 1024MiB just to be safe. Hit enter.  
Set GUID to EF00. Hit enter.  
Set name to 'boot'. Hit enter.  
Now you should see the new partition in the partitions list with a partition type of EFI System and a partition name of boot. You will also notice there is 1007KB above the created partition. That is the MBR. Don’t worry about that and just leave it there.  

*** NOOB MISTAKE - arrow down to select free space before creating another partition, otherwise you won't be able to use the rest of the disk space  

=== Create swap partition ===  
Hit New again from the options at the bottom of partition list.  
Hit enter to select the default option for the first sector.  
<https://www.howtogeek.com/196238/how-big-should-your-page-file-or-swap-partition-be/>  
<https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/6/html/Installation_Guide/s2-diskpartrecommend-ppc.html#id4394007>  
For 16GiB of RAM, use 18GiB for swap just to be safe.

_Since you ur a n00b, make your swap size 1.5 times the size of your RAM. Since the laptop we're using on this install has 8GB of RAM make the partition size 12GiB. Hit enter.  _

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
Hit Write at the bottom of the partitions list to write the changes to the disk. Type yes to confirm the write command. Now we are done partitioning the disk. Hit Quit to exit cgdisk.  

Confirm the new partition list by typing the following command:  
`# lsblk`  
You should see something like:  

`NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT`  
`sda      8:0    0  477G  0 disk`  
`├─sda1   8:1    0    1G  0 part /boot`  
`├─sda2   8:2    0   12G  0 part [SWAP]`  
`└─sda3   8:3    0  430G  0 part /`  

Look at the size to identify the partition for formatting; mountpoints won't be populated until the disk is formatted.  

## Arch Install | STEP 5  
=== Format and enable partitions ===  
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
  
## Arch Install | STEP 6  
=== Connect to interweb ===  
Connect to internet:  
Type the following command below to view devices  
`# ip link`  
Ethernet devices should begin with the letter 'E' and wireless devices should begin with the letter 'W'  
*** If not hard-wired; jot down device that starts with 'w' (in this case it's 'wlp3s0')  
  
Type the following command to connect to a wireless access point:  
`# wifi-menu -o wlp3s0  `
  
The system will scan for available networks and provide a menu to select a network. Select the appropriate network, use the default name for the new profile (automatically populated), and enter network password when prompted.  
  
Ping google to verify connection:  
`# ping -c 3 google.com`  
  
Verify a configuration file was created by typing the following command:  
`# ls /etc/netctl`  
  
You should 'hopefully' see a file called 'wlp3s0-KA_NET'; you can look at the file by typing the following command:  
`# nano /etc/netctl/wlp3s0-KA_NET`  

## Arch Install | STEP 7
=== Mount partitions ===  
Mount the root partition by typing the following commands:  
`# mkdir /mnt`  
*** received error: cannot create directory /mnt: file exists  
`# mount /dev/sda3 /mnt`  
  
Mount the boot partition by typing the following commands:  
`# mkdir /mnt/boot`  
`# mount /dev/sda1 /mnt/boot`  

## Arch Install | STEP 8  
=== Install Arch Linux! ===  
Type the following command to install base packages:  
`# pacstrap -i /mnt base base-devel`  
Just hit enter/yes for all the prompts that come up. Wait for Arch to finish installing the base and base-devel packages.  
  
Generate the genfstab file by typing the following command:  
`# genfstab -U /mnt >> /mnt/etc/fstab`
  
Copy the config files in the /etc/netctl to the new system in /mnt  
`# cp /etc/netctl/wlp3s0-KA_NET /mnt/etc/netctl`  
  
chroot to the newly installed system:  
`# arch-chroot /mnt /bin/bash`  
The command line prefix should change from 'root@archiso ~ #' to [root@archiso /]#  

## Arch Install | STEP 9  
=== Configure regional settings ===  
Edit Locale file by typing the following command:  
`# nano /etc/locale.gen`  
Uncomment en_US UTF-8 [remove the hashtag '#']  
Save file [Ctrl+O]; hit enter after [Ctrl+O]  
Exit Nano [Ctrl+X]  
  
Type the following commands:  
`# locale-gen`  
`# echo 'LANG=en_US.UTF-8' > /etc/locale.conf`  
`# export LANG=en_US.UTF-8`  
  
List time zones by typing the following command:  
`# ls /usr/share/zoneinfo/`  
  
Set time zone by typing the following command:  
`# ln -s /usr/share/zoneinfo/America/Chicago /etc/localtime`  
  
It is recommended to adjust the time skew, and set the time standard to UTC. To do this, type the following command:  
`# hwclock --systohc --utc`  

## Arch Install | STEP 10  
=== Final configurations ===  
Generate the initramfs image by typing the following command:  
`# mkinitcpio -p linux`  
  
Set the hostname by typing the following command:  
`# echo 'wakonda' > /etc/hostname`  
  
If installing on a wireless connection, install iw, wpa_supplicant, and (for wifi-menu) dialog by typing the following command:  
`# pacman -S iw wpa_supplicant dialog wpa_actiond`  
  
Enable wireless connection by typing the following command:  
`# systemctl enable netctl-auto@wlp3s0.service`  
  
Double check pacman.conf to make sure core, extra, and community repo’s are not commented out:  
`# nano /etc/pacman.conf`  
  
Set password for root by typing the following command:  
`# passwd`  
  
Add a new user with username bgdawes by typing the following command:  
`# useradd -m -g users -G wheel -s /bin/bash bgdawes`  
  
Set password for bgdawes by typing the following command:  
`# passwd bgdawes`  
  
Add the new user to sudoers by typing the following commands:  
`EDITOR=nano visudo`  
Uncomment `# %wheel ALL=(ALL) ALL`  
Save file [Ctrl+O]; hit enter after [Ctrl+O]; Exit Nano [Ctrl+X]  
  
Install the boot loader by typing the following command:  
`# bootctl install`  
  
Create a boot entry /boot/loader/entries/arch.conf by typing the following command:  
`# nano /boot/loader/entries/arch.conf`  
  
Enter the following data for the file and then save the file:  
`title Arch Linux`  
`linux /vmlinuz-linux`  
`initrd  /initramfs-linux.img`  
`options root=/dev/sda3 rw`  
  
Save file [Ctrl+O]; hit enter after [Ctrl+O]  
Exit Nano [Ctrl+X]  
  
Type 'exit', remove USB drive, and then type 'reboot'.  

