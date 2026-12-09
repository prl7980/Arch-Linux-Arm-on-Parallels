*** KDE Wayland ***

sudo pacman -S --needed plasma kde-applications

sudo systemctl enable plasmalogin

Allow to work on users within KDE (https://bbs.archlinux.org/viewtopic.php?id=137998)

sudo sed -i 's/\trwh/\tfrwh/' /etc/login.defs

reboot and log into KDE

install parallels tools
