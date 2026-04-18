# Kickstart Reference

## File Lineage

```
fedora-live-workstation.ks  (official Fedora f43 branch)
        ↓ ksflatten
flat-workstation-base.ks    (our foundation — 300+ lines)
        ↓ custom additions
my-dev-workstation.ks       (final custom kickstart — builds v1.4 ISO)
```

## Key Kickstart Directives

```kickstart
bootloader --location=none   # CRITICAL — lorax manages boot, not Anaconda
zerombr                      # clear MBR
clearpart --all              # clear all partitions
part / --size=8576           # 8.4GB root partition (compressed to ~4GB in ISO)
shutdown                     # MUST be shutdown not reboot for live media
url --mirrorlist="..."       # required for --no-virt builds
xconfig --startxonboot       # start GNOME display manager at boot
selinux --enforcing          # enforcing in the final image
```

## Critical Package Discoveries

The following packages **must** be in `%packages` for `--no-virt` builds:

```kickstart
grub2-pc-modules   # BIOS boot support inside the image
grub2-efi-x64      # EFI boot support inside the image
shim-x64           # Secure Boot shim
grub2-common       # Shared GRUB files
```

**Why:** lorax's `--no-virt` mode needs these inside the target image to construct the EFI boot structure in the ISO. Without them, the xorriso/EFI stage fails silently and produces an unbootable ISO or fails the build entirely.

## dconf System Database Approach

To configure GNOME system-wide in `%post` (without a running desktop):

```kickstart
%post
mkdir -p /etc/dconf/db/local.d
mkdir -p /etc/dconf/profile

cat > /etc/dconf/profile/user <<EOF
user-db:user
system-db:local
EOF

cat > /etc/dconf/db/local.d/00-feddev <<EOF
[org/gnome/desktop/interface]
color-scheme='prefer-dark'
clock-show-weekday=true

[org/gnome/nautilus/preferences]
show-hidden-files=true
default-folder-viewer='list-view'

[org/gnome/desktop/peripherals/touchpad]
tap-to-click=true
EOF

dconf update
%end
```

**Why not `gsettings`?** `gsettings` requires an active D-Bus session, which does not exist in the kickstart `%post` chroot environment. The dconf keyfile approach works without a running desktop.

---