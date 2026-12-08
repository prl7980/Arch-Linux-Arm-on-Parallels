## Notes

* Prepare the build on an existing Linux VM, tested on Debian 12 and another Arch linux built with this procedure
* Do all work as su user
* Assumption of a 64GB disk, size accordingly
* A boot, root and swap partiton are created
* Assumption that the disk being worked on is /dev/sdb, change accordingly
* Build VM needs wget

## Create the disk partitions

cfdisk /dev/sdb

1 &emsp; efi  &emsp; &emsp;1GB  
2 &emsp; linux &emsp; 62GB  
3 &emsp; swap &emsp;1GB

## Format partitions

```bash
mkfs.fat -F32 /dev/sdb1      
mkfs.ext4 /dev/sdb2
``` 

## Mount to the root filesystem

```bash
mkdir /mnt/arch  
mount /dev/sdb2 /mnt/arch  
```

## Create swap partition

```bash
mkswap /dev/sdb3
```

## Deploy files to new disk

```bash
mkdir ~/arch  
cd ~/arch  
wget http://os.archlinuxarm.org/os/ArchLinuxARM-aarch64-latest.tar.gz  
bsdtar -xpf ArchLinuxARM-aarch64-latest.tar.gz -C /mnt/arch
```
install libarchive-tools for bsdstar

## Chroot to new disk

```bash
mount --bind /mnt/arch /mnt/arch && cd /mnt/arch && rm /mnt/arch/etc/resolv.conf && cp /etc/resolv.conf etc && mount -t proc /proc proc && mount --make-rslave --rbind /sys sys && mount --make-rslave --rbind /dev dev && mount --make-rslave --rbind /run run

chroot /mnt/arch /bin/bash

try this arch-chroot /mnt/arch instead
```

```bash
mount /dev/sdb1 /boot/
```

## Pacman keys, settings and update

```bash
pacman-key --init  
pacman-key --populate archlinuxarm  
sed -i 's/#ParallelDownloads = 5/ParallelDownloads = 5/' /etc/pacman.conf  
```

## Install packages and configuration

```bash
pacman -Syu base linux linux-firmware vim arch-install-scripts efibootmgr networkmanager network-manager-applet dialog os-prober mtools dosfstools base-devel linux-headers net-tools inetutils wget sudo

systemctl disable systemd-networkd

systemctl enable NetworkManager 

systemd-machine-id-setup

sed -i 's/# %wheel ALL=(ALL:ALL) NOPASSWD: ALL/%wheel ALL=(ALL:ALL) NOPASSWD: ALL/' /etc/sudoers

echo "kernel.printk = 3 3 3 3" > /etc/sysctl.d/20-quiet-printk.conf
```

## Add fstab entries

```bash
blkid | grep /dev/sdb2 | sed 's/"//g' | awk '{print $5 "  /       ext4    defaults,noatime        0 1"}' >> /etc/fstab   
blkid | grep /dev/sdb1 | sed 's/"//g' | awk '{print $5 "  /boot   vfat    defaults,noatime        0 0"}' >> /etc/fstab   
```

## Timezones and locales
```bash
ln -sf /usr/share/zoneinfo/America/Vancouver /etc/localtime

hwclock --systohc

sed -i 's/#en_US.UTF-8 UTF-8/en_US.UTF-8 UTF-8/g' /etc/locale.gen   
locale-gen

echo "LANG=en_US.UTF-8" >> /etc/locale.conf
```
## Hostname
```bash
echo "arch" > /etc/hostname   
```
Change the name of the machine

## Enable ssh root user

```bash
sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin yes/' /etc/ssh/sshd_config
```
Use this if you want the ability to ssh using root

## Install Boot manager of choice
There are two main methods to install a boot loader, systemd-boot or GRUB2, choose one of these listed below

## Install systemd-boot manager

```bash
bootctl install

sed -i 's/#timeout 3/timeout 10/g' /boot/loader/loader.conf   
echo default arch.conf >> /boot/loader/loader.conf 

echo -e "title    Arch Linux\nlinux       /Image\ninitrd  /initramfs-linux.img" > /boot/loader/entries/arch.conf  
blkid | grep /dev/sdb2 | sed 's/"//g' | awk '{print "options root="$5" rootfstype=ext4 rw rootflags=rw,noatime"}' >> /boot/loader/entries/arch.conf
``` 

## Install GRUB2 boot manager

```bash
pacman -S grub

sed -i 's|for i in /boot/vmlinuz-\*|for i in /boot/Image /boot/vmlinuz-*|' /etc/grub.d/10_linux

sed -i '/version=`echo \$basename | sed -e "s,vmlinuz-,,g"`/a\
if test "x$basename" = xImage; then\
  version=linux\
  alt_version=linux\
fi' /etc/grub.d/10_linux
     
sed -i '/insmod efi_uga/d' /etc/grub.d/00_header

grub-install --target=arm64-efi --bootloader-id=GRUB --efi-directory=/boot

mkdir /boot/EFI/BOOT     
cp /boot/EFI/GRUB/grubaa64.efi /boot/EFI/BOOT/BOOTAA64.EFI

grub-mkconfig -o /boot/grub/grub.cfg
```

## Detach disk

* Exit chroot
* umount -R /mnt/arch
* Shutdown vm
* Remove the build disk without deleting the file 

## Create VM with 

* Create a new VM

## Post install

default login and password root:root
* ssh as root
* change root password
* add new user and set password --  sudo useradd -m username
* add user to wheel --  usermod -G wheel username
* logout and log back in as new user
* update system --  sudo pacman -Syu

## Add entry in EFI

```bash
efibootmgr -c \
  -d /dev/sda \
  -p 1 \
  -L "Arch Linux" \
  -l '\EFI\GRUB\grubaa64.efi'
```
  
## EFISTUB

efibootmgr --create --disk /dev/sda --part 1 --label "Arch Linux EFISTUB" --loader /Image  --unicode 'root='$(blkid | grep sda2 | awk '{print $5}' | sed 's/\"//g')' rootfstype=ext4 rootflags=rw,noatime rw quiet splash initrd=\initramfs-linux.img'














