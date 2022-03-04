This page details the steps performed by an automatic installation.  
An automatic installation can be started by pressing <kbd>I</kbd> on the ***Install Arch Linux*** menu.

## Disk Preparation

### Provision Disk

This is the same as option <kbd>1</kbd>—***Partition and format disk***—on the main menu.

1. Set target disk

    1. Check for the `-...` parameter or prompt for a target (eg `/dev/sda`)
    2. If the target isn't a block device, keep prompting
    3. Assign EFI and Data as partitions 1 and 2 respectively (`p1` and `p2` for NVME)

2. Partition disk

    Runs `parted` with a script that will...
    * Create a new GUID Partition Table
    * Create an EFI System Partition using ~260M (offset 1M)
    * Create an OS partition using remaining space
    * Enable the `esp` flag for the first partition

3. Format partitions
    * Formats the ESP as FAT32
    * Formats the OS partition as btrfs with a 32k node size and "ArchRoot" as the label

### Provision Partition

1. Sets target disk (skipped in auto mode; see above)
2. Sets mountpoint

    * If `$mountpoint` (defaults to */mnt*) exists and is empty, use it.
    * If it's missing or non-empty, you'll be prompted for a new path.
    * If the new path doesn't exist, it'll be created automatically.
    * Process repeats until mountpoint exists and is empty.

3. Creates subvolumes
    * Mounts the OS partition into `$mountpoint`
    * Runs `btrfs subvolume create` with the values `@`, `@home`, `@varlog`, `@vbox` and `@snapshots`
    * Recursively unmounts `$mountpoint`

## Host Preparation

* Enables Pacman's parallel downloads feature before running `pacman -Syyu` on the live system
* Installs the `arch-install-scripts` package (has no effect on the Arch ISO)
* Downloads a list of UK mirrors to */etc/pacman.d/mirrorlist*

## Installation

1. Sets target/mount (skipped) and mounts the `@` subvolume to `$mountpoint`
2. Creates `$mountpoint/efi` and mounts the ESP into it
3. Creates the `/home` and `/var/log` directories in the target system
3. Mounts the `@home` and `@varlog` subvolumes
4. Uses `pacstrap` to install the base packages:
    * **base{,-devel}**, **man-{db,pages}** and **sudo**
    * **linux** and—except in VMs—**linux-firmware**
    * **(amd|intel)-ucode** (if a CPU package was chosen)
    * **dhcpcd**, **git**, **refind** and **reflector**

## Post-Install

1. Generates */etc/fstab* using UUIDs to identify partitions
2. Sets the console font to *Lat2-Terminus16*
3. Sets the timezone to *Europe/London*, enables NTP and runs `hwclock --systohc`
4. Generates `en_GB` locales and sets `LANG=en_GB.UTF-8` in */etc/locale.conf*
5. Saves hostname (if set) and enables `dhcpcd.service`
6. Sets up a non-root user:
    1. Creates a user in the `users` group (secondary groups: *users,adm,games,uucp,systemd-journal,wheel*)
    2. Adds an entry for the new user in */etc/sudoers.d*
    3. Deletes the user's password to force reset after reboot
7. Prompts to set the root password
8. Configures Pacman:
    * Enables coloured output, parallel downloads and "chomp" progress bar
    * Adds `multilib` to the enabled repositories
    * Updates mirrors using reflector and refreshes packages
9. Installs the *yay* AUR helper
10. Installs *refind* in /boot
