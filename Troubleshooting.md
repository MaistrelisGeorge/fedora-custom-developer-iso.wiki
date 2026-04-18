# Troubleshooting

## Known Issues and Fixes

### Problem: Build fails with "No space left on device"
**Cause:** `/var/tmp` runs out of space during the build.  
**Fix:** Free space, or add `--tmp=/path/to/large/partition` to the build command.

### Problem: ISO boots but MOTD doesn't appear in GNOME Terminal
**Cause:** GNOME Terminal doesn't read `/etc/motd` automatically (unlike SSH/TTY).  
**Fix (v1.4):** Add `cat /etc/motd` to `/etc/skel/.bashrc`. GNOME Terminal executes `.bashrc` on every tab, so MOTD appears automatically.

### Problem: `gsettings` fails in `%post`
**Cause:** No D-Bus session in kickstart chroot.  
**Fix:** Use the dconf keyfile approach instead (see Kickstart Reference above).

### Problem: Build hangs indefinitely with `--no-virt`
**Cause:** A previous failed build left stale mounts or lock files.  
**Fix:** Run the cleanup commands (see Build Pipeline, Step 3) before retrying.

### Problem: KDE kickstart fails (RPM transaction error code 5)
**Cause:** Fedora 43 has KF5/KF6 package conflicts in the KDE spin kickstart — both framework versions try to install simultaneously.  
**Fix:** Use GNOME Workstation kickstart (`fedora-live-workstation.ks`) instead. This is why FedDev 43 uses GNOME.

### Problem: ISO is not UEFI-bootable
**Cause:** Missing bootloader packages inside the image.  
**Fix:** Ensure `grub2-pc-modules`, `grub2-efi-x64`, `shim-x64`, `grub2-common` are in `%packages`.

### Problem: `~` in paths causes "file not found" errors with sudo
**Cause:** sudo does not expand `~` in arguments.  
**Fix:** Always use full paths (`/home/username/...`) in livemedia-creator commands.

### Problem: Build succeeds but `results_dir` error on retry
**Cause:** livemedia-creator refuses to use an existing output directory.  
**Fix:** Delete or rename the previous output directory before rebuilding.

---