# Ugreen-proxmox-homelab-setup
Transitioning Ugreen NAS hardware to a Proxmox hypervisor for scalable self-hosting and automation.

Replacing UGOS with Proxmox (UGREEN DXP6800 Pro)

Part 1 of the homelab series on Davey-80. This page covers the very first step: backing up/documenting the stock UGOS, fabric settings restore, and installing Proxmox VE — with Xpenology coming back afterwards as a VM.

🔰 New to this?

UGOS	The NAS operating system that ships by default on the UGREEN DXP6800 Pro (comparable to Synology's DSM, but UGREEN's own).
Proxmox (VE)	A hypervisor: an OS that has no NAS features of its own, but lets you run multiple virtual machines (VMs) and containers side by side. Instead of "one fixed NAS OS", you get a platform that can host several systems at once.
Xpenology	An unofficial way to run Synology's DSM (the OS that runs on real Synology NAS devices) on non-Synology hardware — in this case, as a VM inside Proxmox.

In short: you remove UGREEN's fixed NAS software and replace it with a flexible platform (Proxmox), on which you then run DSM functionality (via Xpenology) alongside other services (Docker, LXC, etc.) on the same hardware.

Advanced users: jump straight to the quick steps.

⚠️ Before you start
All data on the OS disk is lost the moment Proxmox is installed over UGOS. Back up everything important first.
This is not reversible with a simple "restore" button. Once UGOS is gone, going back means reinstalling from a UGOS recovery image.
Xpenology is not officially supported by Synology. Use at your own risk.
Tested on the UGREEN DXP6800 Pro (Intel i5-1235U, 10 cores / 12 threads, iGPU Iris Xe / Quick Sync, 8 GB Samsung RAM @ 5600 MHz). Other UGREEN models may differ in BIOS access and network chipset.

✅ Requirements
I have decided to install 2 extra NVMe drives in the Ugreen: 1.) a 128GB purely for the Proxmox OS itself. 2.) a 512GB drive for the images running in Proxmox. Therefore, I left UGOS on the (non-removable) drive and disabled this drive in the BIOS.

USB stick (min. 4 GB) for the Proxmox installer
Proxmox VE ISO
Rufus (Windows) or balenaEtcher (cross-platform) to write the ISO to USB
A second USB stick with Rescuezilla — a live, Clonezilla-based imaging tool with a friendly GUI — for making a full disk image of the factory UGOS installation before wiping it
Keyboard + monitor (or IPMI/KVM access), or at minimum network access for a headless install
Full backup of existing data
Xpenology loader (e.g. Redpill or another known-working loader) + DSM .pat file, for when Xpenology is reinstalled as a VM

🚀 Quick steps
Back up the UGOS configuration (Control Panel → Configuration backup & restore)
Make a full disk image of the UGOS OS disk with Rescuezilla
Adjust BIOS settings
Disable/disconnect the old UGOS disk
Write the Proxmox ISO to USB and boot from it
Install Proxmox onto the dedicated NVMe drive(s)
Basic Proxmox configuration (network, storage, updates)
Create the Xpenology VM (loader, vCPU/RAM)
Pass the data disks through to the VM (disk passthrough)
Install DSM via find.synology.com
Restore data/services from backup

🔧 Detailed steps
1. Back up the UGOS configuration

Before touching anything, save a configuration backup so UGOS settings can be restored quickly if ever needed again (new install, different device, etc.).

Go to Control Panel → Update → Configuration backup & restore, then choose Cloud backup (saved to your UGREEN account) or Local backup (downloads a .ugb file to your PC).

Show Image

If you ever need to restore it — on this device or a replacement — use Restore configuration and pick the source:

Show Image

Restoring works either from your UGREEN cloud account or from a local .ugb backup file. Both use the same Restore Configuration button on the Configuration backup & restore tab shown above.

2. Document the hardware/software baseline

Worth screenshotting once, for reference: Control Panel → Hardware & Power → General shows the model, serial number, CPU, RAM, and network config as UGOS sees it — handy to compare against later once Proxmox is running.

Show Image

In my case: DXP6800 Pro, 12th Gen Intel Core i5-1235U (10 cores / 12 threads), 8 GB Samsung RAM @ 5600 MHz, LAN1 on a 1 Gbps link.

3. (Optional) Factory reset to verify the backup/restore flow

To confirm the configuration backup actually works — and to leave UGOS in a clean, known state before imaging it — I ran a factory reset from Control Panel → Restore & Reset:

Show Image

Clicking Factory reset shows a confirmation dialog warning that all user data and system configuration will be wiped (drive data is kept):

Show Image

The reset itself takes about 10 minutes:

Show Image

Afterwards, UGOS boots into the first-time setup wizard again, confirming the reset completed cleanly:

Show Image

This step is optional — skip it if you don't need to verify the backup/restore flow and just want to move straight to imaging and wiping the disk.

4. Full disk image with Rescuezilla

For a complete safety net beyond the configuration backup, boot the DXP6800 Pro from a Rescuezilla USB stick and create a full image of the UGOS OS disk. This preserves the exact factory state, including anything the configuration backup doesn't cover, in case a full rollback is ever needed.

Boot from the Rescuezilla USB stick (see BIOS boot menu in the next step)
Select the UGOS disk as the source
Save the image to an external drive or network share — not to the same disk you're about to wipe
5. BIOS settings
Connect a keyboard + monitor.
Power on the DXP6800 Pro and enter the boot menu (commonly F7, F11, or Del — check the splash screen for the exact key on your BIOS version).
Adjust boot order as needed and confirm secure boot / AHCI settings are compatible with Proxmox (disable Secure Boot if the installer complains).
6. Disable the old UGOS disk

Since UGOS lived on its own disk, I disabled/disconnected that disk in BIOS (rather than wiping it outright) so it stays available as a fallback until the Proxmox setup is proven stable. It can be removed for good later.

7. Storage layout for this install

Standard DXP6800 Pro hardware otherwise, with these additions:

Disk	Size	Purpose
NVMe 1	128 GB	Proxmox VE OS
NVMe 2	128 GB	Proxmox VE OS (mirror, if configured as ZFS/RAID1 during install)
NVMe 3	512 GB	VM disks / LXC container storage (e.g. Xpenology loader, Tdarr, other containers)
3.5" bays (6x)	—	Reserved for the DSM/Xpenology data volume (BTRFS/SHR), untouched by this install

Keeping Proxmox's OS and VM storage on dedicated NVMe drives, separate from the 6-bay array, avoids extra wear on the data disks and keeps the SHR/BTRFS volume fully intact for Xpenology to pick back up later.

8. Write and boot the Proxmox installer

Download the latest Proxmox VE ISO and write it to USB with Rufus or balenaEtcher (GPT/UEFI mode if the tool asks). Boot from it via the BIOS boot menu and run through the installer, selecting the NVMe drive(s) from step 7 as the install target — not any of the 3.5" bay disks.

9. Basic configuration after install

Log in to the web interface at https://<ip-address>:8006

bash
# Switch to the no-subscription repository after installation
nano /etc/apt/sources.list.d/pve-enterprise.list   # comment out this line
echo "deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription" > /etc/apt/sources.list.d/pve-no-subscription.list
apt update && apt full-upgrade -y
10. Create the Xpenology VM
Create a new VM in the Proxmox web interface.
Machine type: q35, BIOS: OVMF (UEFI) — required by most Redpill loaders.
Add an empty EFI disk.
Attach the loader image (.img) as the boot disk.
Assign RAM and vCPUs as needed, keeping enough headroom for other services on the same host.
11. Pass the data disks through

Because the disks were already initialized in DSM (BTRFS/SHR), the goal is to pass them through as-is so DSM recognizes the existing volume instead of presenting them as fresh virtual disks.

bash
# Find the stable disk IDs (never /dev/sda etc., which can change)
ls -l /dev/disk/by-id/

# Attach a physical disk directly to the VM (example: VM 100, extra disk)
qm set 100 -scsi1 /dev/disk/by-id/ata-<your-disk-id>

Repeat for every disk belonging to the SHR/BTRFS volume. Always use /dev/disk/by-id/…, never /dev/sdX.

12. Install DSM
Start the VM.
From another device on the same network, go to find.synology.com or use Synology Assistant.
Follow the setup wizard. With the existing BTRFS/SHR disks attached, DSM should recognize the volume instead of asking to format it — double-check this carefully before confirming anything destructive.
13. Restore data and services

Restore data from backup and reconfigure shared folders, users, and services as they were under the old UGOS/DSM environment.

📝 Notes to self (DXP6800 Pro specific)
8 GB total RAM: plan a fixed RAM allocation for the Xpenology VM and leave enough headroom for LXCs/Docker.
The iGPU (Quick Sync) is shared across workloads — no exclusive passthrough to a single VM.
NFS is the protocol used to connect Proxmox containers to the NAS storage.
Proxmox OS and VM storage sit on dedicated NVMe drives; the 6-bay array is reserved for the Xpenology/DSM data volume.
