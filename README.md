
# Arch Linux Installation

Sami Khandker - CYB 3353 System Administration

## Setting up the VM

I started by checking if I already had an Arch Linux ISO downloaded on my computer. I used the following commands in Windows Command Prompt to search for it.

```cmd
dir C:\*archlinux*.iso /s /b 2>nul
dir "%USERPROFILE%\Downloads\*.iso" /b
```

The first command searched my C drive and the second command only searched my downloads folder since the first one was taking a while. I only found my Ubuntu ISO, so I downloaded the Arch Linux ISO (archlinux-2026.12.01-x86_64.iso) and created a new VM in VirtualBox. I gave it 4 GB of RAM, 2 CPUs, 30 GB of storage and enabled EFI. I kept the network adapter set to NAT.

After starting the VM, I used these commands to make sure everything was working before starting the installation.

```bash
# check if the vm is using 64-bit uefi
cat /sys/firmware/efi/fw_platform_size

# check internet connectivity
ping -c 4 archlinux.org

# check if the system clock is synchronized
timedatectl

# view the available disks
lsblk
```

My internet connection was working and my system clock was synchronized. My 30 GB virtual hard drive showed up as /dev/sda.

## Installing Arch Linux

I followed the Arch Linux installation wiki and manually installed the operating system instead of using archinstall.

```bash
# open the disk partitioning tool
cfdisk /dev/sda
```

I selected GPT and created two partitions. I made the first partition (/dev/sda1) 1 GB and changed its type to EFI System. I used the remaining 29 GB for the second partition (/dev/sda2) and kept its type as Linux filesystem. I decided not to make a separate swap partition. After creating both partitions, I selected Write, typed yes to confirm and then exited.

```bash
# format the efi partition as fat32
mkfs.fat -F 32 /dev/sda1

# format the root partition as ext4
mkfs.ext4 /dev/sda2

# mount the root partition
mount /dev/sda2 /mnt

# create the boot directory and mount the efi partition
mount --mkdir /dev/sda1 /mnt/boot

# check the filesystems and mount points
lsblk -f
```

After formatting and mounting both partitions, I installed the base system along with the Linux kernel, NetworkManager, Nano, sudo, GRUB and efibootmgr. I left out linux-firmware since I was installing Arch Linux in a VM.

```bash
# install the base system and additional packages
pacstrap -K /mnt base linux networkmanager nano sudo grub efibootmgr

# generate the filesystem table
genfstab -U /mnt >> /mnt/etc/fstab

# check the filesystem table
cat /mnt/etc/fstab

# enter the newly installed system
arch-chroot /mnt
```

I then configured the time zone, language, hostname, root password and networking.

```bash
# set the time zone to central time
ln -sf /usr/share/zoneinfo/America/Chicago /etc/localtime

# set the hardware clock using the system clock
hwclock --systohc

# enable the us english locale
sed -i 's/^#en_US.UTF-8 UTF-8/en_US.UTF-8 UTF-8/' /etc/locale.gen

# generate the locale
locale-gen

# set the default system language
echo 'LANG=en_US.UTF-8' > /etc/locale.conf

# set the hostname
echo 'archlinux' > /etc/hostname

# create a password for root
passwd

# enable networking at startup
systemctl enable NetworkManager
```

The last thing I needed to do before booting into my installed operating system was install and configure the bootloader.

```bash
# install grub for uefi
grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB

# generate the grub configuration file
grub-mkconfig -o /boot/grub/grub.cfg

# exit the installed system
exit

# unmount the partitions
umount -R /mnt

# shut down the vm
poweroff
```

After shutting down the VM, I went into the VirtualBox storage settings and removed the ISO from the virtual optical drive. I also increased the video memory to 128 MB since I was going to install a desktop environment. I started the VM again and logged in as root.

```bash
# make sure the internet still works after installation
ping -c 4 archlinux.org
```

## Desktop environment and users

I decided to use XFCE for my desktop environment because it is lightweight and simple. I installed it along with the other software I needed for the assignment using the following command.

```bash
pacman -Syu xorg-server xfce4 lightdm lightdm-gtk-greeter firefox zsh openssh git base-devel virtualbox-guest-utils ttf-dejavu
```

This updated my system and installed XFCE, Xorg for the graphical display, LightDM and its graphical login screen, Firefox, Zsh and OpenSSH. I also installed Git and base-devel for installing packages from the AUR, VirtualBox guest utilities for better integration with my VM, and some fonts. I selected all 14 XFCE packages and chose pipewire-jack when asked which audio package provider I wanted to use.

I then created an account for myself and an account for codi.

```bash
# create my account with a home directory, wheel group membership and zsh
useradd -m -G wheel -s /bin/zsh sami

# set my password
passwd sami

# create the codi account
useradd -m -G wheel -s /bin/zsh codi

# set the password for codi
passwd codi

# open the sudoers file using nano
EDITOR=nano visudo
```

To give both accounts sudo permissions, I uncommented this line in the sudoers file.

```text
%wheel ALL=(ALL:ALL) ALL
```

Since both accounts were added to the wheel group, this gave them permission to use sudo. I kept the NOPASSWD line commented out so both accounts would still need to enter a password.

```bash
# check if the sudoers configuration is valid
visudo -c

# check which users are in the wheel group
getent group wheel

# enable the graphical login manager
systemctl enable lightdm

# make the vm boot into the gui
systemctl set-default graphical.target

# enable the virtualbox guest service
systemctl enable vboxservice

# restart the vm
reboot
```

After restarting the VM, I was brought to a graphical login screen where I logged into my sami account and accessed the XFCE desktop.

## Terminal customization and verification

When I first opened the terminal, Zsh asked me if I wanted to configure it. I selected option 0 to create a .zshrc file so I could configure it myself.

```bash
# open the zsh configuration file
nano ~/.zshrc
```

I added the following to the file to change the colors of my terminal prompt and create some aliases.

```bash
# colored terminal prompt
PROMPT='%F{green}%n@%m%f:%F{cyan}%~%f %# '

# aliases
alias ls='ls --color=auto'
alias ll='ls -lah --color=auto'
alias cls='clear'
alias ipinfo='ip -br addr'
```

I made my username and hostname green and the current directory cyan. The ls alias adds color to file listings, ll shows more detailed information about files including hidden files, cls clears the terminal and ipinfo is a shorter way of displaying my IP address.

After saving the file, I ran the following commands to apply the changes and make sure everything was working.

```bash
# apply the changes to the terminal
source ~/.zshrc

# test the file listing alias
ll

# test the ip address alias
ipinfo

# check if my sudo permissions work
sudo whoami

# check if ssh is installed
ssh -V

# check if firefox is installed
firefox --version

# check the sudo permissions for codi
sudo -l -U codi

# view both user accounts and their default shells
getent passwd sami codi

# open the web browser
firefox
```

My aliases and terminal colors worked and sudo whoami returned root. I was also able to confirm that codi had sudo permissions and that both accounts were using Zsh. I installed SSH but did not enable the SSH server since I did not need remote access for the assignment. I opened Firefox and went to archlinux.org to make sure the internet was working inside the desktop environment.

## AUR package

For the AUR package I chose pokemon-colorscripts-git, which displays colored Pokemon art in the terminal. I successfully installed it during my walkthrough video using the following commands while logged into my sami account.

```bash
# download the package build files
git clone https://aur.archlinux.org/pokemon-colorscripts-git.git

# enter the downloaded directory
cd pokemon-colorscripts-git

# view the package build instructions
cat PKGBUILD

# build and install the package after reviewing the build files
makepkg -si

# display a random pokemon
pokemon-colorscripts -r
```

## Problems I ran into

One of the main problems I had during the installation was figuring out how to copy and paste commands into the VM since I did not have a desktop environment yet. I ended up using a temporary function in Windows PowerShell that allowed me to send whatever I copied to the VM as keyboard input.

```powershell
function pastevm { & "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" controlvm "Arch Linux VM" keyboardputstring (Get-Clipboard -Raw).Trim() }
```

Whenever I copied a command, I would run the following in PowerShell and then press enter inside the VM.

```powershell
pastevm
```

This made the installation a lot easier since I did not have to manually type every command.

Another issue I had was that my laptop ran out of charge while my VM was running. After charging my laptop I checked the VM and made sure the internet, system clock and virtual hard drive were still working properly. Luckily everything was still working and I did not have to restart the installation.

I also received a warning about vconsole.conf not being found while installing the base system. The installation continued using the default console settings. When configuring GRUB I received some warnings about os-prober, but since I only had one operating system installed on the VM this did not cause any problems and I was able to boot into Arch Linux successfully.

## Resources

- https://wiki.archlinux.org/title/Installation_guide
- https://archlinux.org/download/
- https://wiki.archlinux.org/title/Xfce
- https://wiki.archlinux.org/title/GRUB
- https://wiki.archlinux.org/title/LightDM
- https://wiki.archlinux.org/title/Arch_User_Repository
- https://aur.archlinux.org/packages/pokemon-colorscripts-git
