---
title: "Artix VM Install Guide"
date: "Oct 22, 2025"
layout: post
---

## Preparation
1. Download an installation ISO from [artixlinux.org](https://artixlinux.org/download.php)
	- Weekly ISOs are the most up-to-date, but stable ISOs are PGP signed.
	- Torrent download is recommended.
	- Graphical install ISOs are provided, but this guide covers the manual method for enjoyment and educational purposes. Using a desktop install ISO gives you a basic desktop, but the manual approach gives you greater understanding of how your system works and full control of software and configuration. Even with a desktop install, many/most of these steps still apply.
	- Artix supports 4 init systems: OpenRC, runit, Dinit, and s6. Each represents a different design philosophy and has advantages and disadvantages depending on what you want or need. Init choice can be almost as much religious as it is practical, but if you have no strong preference, probably any of these should work for you. This guide will use s6, but the same steps apply for all; simply substitute any s6 command or package with the equivalent for your chosen init. Refer to the [Artix install guide](https://wiki.artixlinux.org/Main/Installation) for specifics.
		- [**OpenRC**](https://wiki.artixlinux.org/Main/OpenRC): Designed by the [Gentoo](https://www.gentoo.org) team with a first release in 2007, OpenRC was developed around sysvinit. Per the Gentoo wiki [entry](https://wiki.gentoo.org/wiki/OpenRC):
		> OpenRC does not require large, fundamental, changes to the traditional Unix-like system. OpenRC integrates with other system software as a component of a modular and flexible system. It is designed to be fast, lightweight, easily configurable, and adaptable. OpenRC has only a few basic dependencies, on core system components.
		- [**runit**](https://wiki.artixlinux.org/Main/Runit): Created by Gerrit Pape, runit was developed in 2004 as a replacement for dominant but aging sysvinit, but employed similar design concepts. Per the [project site](https://smarden.org/runit/):
			> runit is a cross-platform Unix init scheme with service supervision, a replacement for sysvinit, and other init schemes. runit is optimized for reliability and small size. The amount of code in process no 1 should be minimal.
		- [**Dinit**](https://wiki.artixlinux.org/Main/Dinit): Developed starting in 2015 by  Davin McCall, Dinit is intended to be a modern and approachable init with functionality superior to many extant inits. Per his [introduction](https://davmac.org/projects/dinit/):
			> Dinit fits in the middle ground between extremely simple supervision suites and the more complex service managers. It aims to be functional and configurable, convenient to use, and easy to understand.
		- [**s6**](https://wiki.artixlinux.org/Main/S6): The s6 project, started in 2014 by Laurent Bercot, is a small suite of programs for UNIX to provide modern and lightweight service supervision and management, including a minimal Linux init. s6 follows the design lineage of DJB's [daemontools](https://cr.yp.to/daemontools.html), and is the product of a rigorous philosophical approach to high quality, robust, and regimented system management. s6 as used in Artix is actually the combination of many individual programs. Per the [overview page](https://www.skarnet.org/software/s6/overview.html):
			> s6 is a collection of utilities revolving around process supervision and management, logging, and system initialization.
2. Verify the ISO
	- To verify the integrity of the OS installer, generate the hash: `sha256sum artix-*.iso`. Compare the computed hash to the reference on the download page. (Tip: ctrl+f makes this easy.)
	- If using an official stable ISO, verify the PGP signature: \
	  `gpg --auto-key-retrieve --verify artix-*.iso.sig artix-*.iso`.
3. Configure the VM
	- Being hypervisor and host specific, steps will vary.
	- For KVM libvirt/virsh/virt-manager on Linux, the [RedHat virtualization guide](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/7/html/virtualization_deployment_and_administration_guide/index) is a great resource. The recommended configuration includes:
		- q35 chipset
		- UEFI firmware
		- VirtIO video w/ 3D acceleration
		- Display using Spice server with OpenGL
		- A channel for the [Spice agent](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/configuring_and_managing_linux_virtual_machines/preparing-rhel-to-host-virtual-machines#virtualization-features-that-require-qemu-guest-agent) (com.redhat.spice.0) for clipboard sharing and display resizing
		- A channel for `qemu-guest-agent` for [VM management](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/configuring_and_managing_linux_virtual_machines/preparing-rhel-to-host-virtual-machines#virtualization-features-that-require-qemu-guest-agent)
		- A shared folder via virtiofs
		- VirtIO device type for all other hardware.

## Live Boot & System Prep
1. Startup
	- Select the GRUB ISO boot entry
	- Login as `root`. We could use the `artix` user, but `root` is less hassle. Credentials are on-screen.
2. Verify connectivity
	- Ensure the link is `UP`: `ip -c link`. The `eth0` interface should be automatically configured and active. If not, the host is likely not configured correctly or the hypervisor may not be exposing a NIC. Good luck.
	- Test connectivity: `ping artixlinux.org`
3. Update the system clock
	- Activate `ntpd`: `s6-rc -u change ntpd`
4. Prepare the disks
	- Identify the target disk: `fdisk -l`. `loop0` is the live ISO; the virtual drive is likely named something similar to `vda`.
	- Partition the disk: `fdisk /dev/XdY`. Use GPT. The OS should fill most of the disk, with only minimal swap. Swap is optional, but [aids in memory management](https://chrisdown.name/2018/01/02/in-defence-of-swap.html), even on VMs. \
	Potential layout:

		| Part | Path  | ID | Size |
		|------|-------|----|------|
		| ESP  | /boot | 1	| 512M |
		| OS   | /	   | 23 | -    |
		| Swap | -	   | 19 | 2G   |
	- Format the partitions. Adjust for your layout and chosen FS.
```bash
mkfs.fat -F 32 /dev/XdYZ
fatlabel /dev/XdYZ ESP
mkfs.btrfs -L ARTIX /dev/XdYZ
mkswap -L SWAP /dev/XdYZ
```
	- If using BTRFS, subvolumes are recommended. Mount the root partition and create them now. A sample layout may look like this:

		| Subvol | Path		  |
		|--------|------------|
		| @root  | /		  |
		| @home  | /home	  |
		| @log	 | /var/log   |
		| @cache | /var/cache |
		| @tmp	 | /var/tmp   |

	   For simplicity, once the subvols are created, unmount the fs from `/mnt` and re-mount with each subvol at its path: \
	   `mount -t btrfs -o subvol=<subvol>,relatime -m /dev/XdYZ /mnt/<subvolpath>`.
	- Mount the remaining partitions. Adjust for your layout.
```bash
mount /dev/XdYZ /mnt #if not mounted from previous step
mount -m /dev/XdYZ /mnt/boot
swapon /dev/XdYZ
```

## Installation
- Select fastest mirrors
	- Edit `/etc/pacman.d/mirrorlist` with `vim` or `nano` to remove all entries but the ones in your region.
	- Optionally, speed rank the remaining ones.
		- `pacman -Sy pacman-contrib`
		- `rankmirrors -n 5 -v -m 4 /etc/pacman.d/mirrorlist | tee /etc/pacman.d/mirrorlist-rankmirrors`
		- Edit the repo entries in `/etc/pacman.conf` to use the new file.
- Install the base system
	- `basestrap /mnt base linux s6-base elogind-s6 qemu-guest-agent{,-s6} spice-vdagent{,-s6}`
	- The above is the bare minimum. Add any desired software to the list. Suggestions: \
	  `vim opendoas btrfs-progs dhcpcd{,-s6} openresolv chrony{,-s6} mandoc htop less efibootmgr bash-completion xdg-user-dirs`.
	- Make sure to install the service provider packages for any software that needs. Packages match the format `base-init`; e.g. `dhcpcd-s6`.

## Configuration
- Generate fstab \
  `fstabgen -U /mnt >> /mnt/etc/fstab`
- Chroot to the system \
  `artix-chroot /mnt`
- Set the timezone \
  `ln -sf /usr/share/zoneinfo/Region/City /etc/localtime`
- Set the system clock and generate	`/etc/adjtime` \
  `hwclock -w`
- Generate localization \
  `vim /etc/locale.gen && locale-gen`
- Configure localization using the value from `/etc/locale.gen` \
  `echo "LANG=<xx_xx.XXX-XX>" > /etc/locale.conf`
- Set hostname \
  `echo "<hostname>" > /etc/hostname`
- Users
	- Lock the root user account \
	  `passwd -l root`
	- Create a regular user \
	  `useradd -mG wheel <user>`
	- Optionally set a password \
	  `passwd <user>`
	- Configure the root helper \
	  E.g. for `doas` \
		- `echo "permit persist :wheel" > /etc/doas.conf`
		- Enable completion by adding `complete -F _command doas` inside the guard in `/etc/bash/bashrc`
- Shared folder setup
```bash
mkdir /mnt/<shareName>
chgrp storage <path>
mount -t virtiofs <shareName> <path>
usermod -aG storage <user>
# add fstab entry
cat >> /etc/fstab <<EOF
# host share
shareName    /mnt/shareName    virtiofs    defaults    0 0
EOF
```
- Enable auto-start for installed services
```bash
s6-service add default qemu-guest-agent spice-vdagent chrony dhcpcd
s6-db-reload
```
- GUI Desktop
	- Install the desired DE (or WM) and display manager
	- E.g. for XFCE and LightDM
```bash
pacman -S xfce4{,-notifyd,-screensaver,-whiskermenu-plugin} lightdm{,-s6,-gtk-greeter{,-settings}}
s6-service add default lightdm
s6-db-reload
```
- Register the EFI boot stub in the UEFI
```bash
efibootmgr --create \
	--disk /dev/XdY --part Z \
	--label "Artix Linux" --loader /vmlinuz-linux \
	--unicode 'root=/dev/XdYZ rw loglevel=3 quiet initrd=\initramfs-linux.img'
```
- Exit chroot and reboot!

## AUR
- Many [AUR helpers](https://wiki.archlinux.org/title/AUR_helpers) are available with various design goals and functionality. Here we will use [aurutils](https://github.com/aurutils/aurutils). Make sure to read and understand the usage guidelines and warnings from the Arch Wiki [AUR Page](https://wiki.archlinux.org/title/Arch_User_Repository).
- Clone repo
```bash
doas pacman -S base-devel
git clone https://aur.archlinux.org/aurutils
cd aurutils
```
- Build and install
```bash
makepkg -scir
```
- Aurutils configuration
```bash
REPO_DIR=/home/aurutils
doas install -d $REPO_DIR -o $USER
cp *.pkg* $REPO_DIR
repo-add -n $REPO_DIR/aurutils.db.tar.gz $REPO_DIR/*.pkg*
mkdir ~/.local/bin
echo 'PATH=$PATH:~/.local/bin' >> ~/.bashrc
echo 'export AUR_PACMAN_AUTH=doas' >> ~/.bashrc
. ~/.bashrc
for f in $(find /usr/share/doc/aurutils/examples/ -not -name '*.*' -type f); do doas chmod +x $f; ln -s $f .local/bin/aur-$(basename $f); done
```
- Pacman configuration
	- Edit the last lines of `/etc/pacman.conf` to uncomment the example repo and change the name and path to `aurutils`. Change the `SigLevel` to `Never`.
	- In the `[options]` section at the top, add the `$REPO_DIR` to `CacheDir`.
	- Sync the database: `doas pacman -Sy`.
- Be sure to read the documentation: `man aur`.

## Addt'l Reqs
- Create Codi a user \
  `useradd -mG wheel codi`
- Install a different shell \
  `doas pacman -S elvish`
- Install openssh
```bash
doas pacman -S openssh
doas s6-rc -u change sshd
doas s6-service add sshd
```
- Add aliases
```bash
echo "[[ -f .bash_aliases ]] && . ./.bash_aliases" >> .bashrc
cat > .bash_aliases <<EOF
alias ip='ip -c' 
alias ll='ls -lh'
alias la='ls -a'
alias ..='cd ..'
alias mv='mv -i'
alias free='free -h'
EOF
. .bashrc
```

## Difficulties
- Configuring spice support with virgil was a runaround in sorting out dependencies on the host. Ultimately this was solved by installing `qemu-desktop` instead of `qemu-base`.

## Further references
Guides:
- [Artix official install guide](https://wiki.artixlinux.org/Main/Installation)
- [Arch official install guide](https://wiki.archlinux.org/title/Installation_guide)

Other reading:
- [Init System Features and Benefits](https://www.troubleshooters.com/linux/init/features_and_benefits.htm)
- [Comparison of init systems](https://wiki.gentoo.org/wiki/Comparison_of_init_systems)
- [s6 Overview](https://www.skarnet.org/software/s6/index.html)
- [s6 Justification](https://www.skarnet.org/software/s6/why.html)
- [s6-rc Justification](https://skarnet.org/software/s6-rc/why.html)
- [Dinit design philosophy](https://github.com/davmac314/dinit/blob/master/doc/DESIGN)
- [Dinit's comparison with other inits](https://github.com/davmac314/dinit/blob/master/doc/COMPARISON)
- [Dependency specification](https://utcc.utoronto.ca/~cks/space/blog/sysadmin/InitDependencyUnclear)
- [On the vagaries of init systems](https://davmac.wordpress.com/2018/10/26/on-the-vagaries-of-init-systems/)

Talks:
- [The Tragedy of systemd](https://www.youtube.com/watch?v=o_AIw9bGogo)
- [The s6 supervision suite](https://archive.fosdem.org/2017/schedule/event/s6_supervision/)

