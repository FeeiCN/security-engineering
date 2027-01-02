---
slug: /install-windows-on-macos
title: Install Windows on macOS
icon: terminal-icon
description: Install Windows 11 Arm64 on an Apple silicon Mac using VMware Fusion and an ISO or an existing virtual disk.
---

Open **About This Mac** and check the chip. This guide covers Windows 11 Arm64 in VMware Fusion on Apple silicon.

<!-- truncate -->

## Download Windows 11 Arm64

Download the [Windows 11 Arm64 ISO from Microsoft](https://www.microsoft.com/en-us/software-download/windows11arm64). If you are starting with an ISO, skip the VHDX conversion below.

## Get VMware Fusion

[VMware Fusion overview](https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion)

[Download VMware Fusion from Broadcom](https://support.broadcom.com/group/ecx/productdownloads?subfamily=VMware%20Fusion)

## Optional: Convert an existing VHDX disk to VMDK

This optional example uses an older Insider Preview disk. Conversion writes a separate virtual disk. Renaming the file does not change its format. Keep the source disk until the new VM boots and you have checked your files.

```bash
brew install qemu

qemu-img convert -O vmdk Windows11_InsiderPreview_Client_ARM64_en-us_27718.VHDX Windows11_InsiderPreview_Client_ARM64_en-us_27718.VMDK -p
```

## Install Windows on VMware Fusion

- **ISO:** Create a new virtual machine and select the ISO as installation media.
- **VMDK:** Attach the converted disk as an existing virtual disk.

After setup, restart the virtual machine. It should boot from its virtual disk without returning to the installer.

![](/media/install-windows-on-macos/image-1.png)
![](/media/install-windows-on-macos/image-2.png)
![](/media/install-windows-on-macos/image-3.png)
![](/media/install-windows-on-macos/image-4.png)
![](/media/install-windows-on-macos/image-5.png)
![](/media/install-windows-on-macos/image-6.png)

## Activate Windows 11

Open **Settings → System → Activation** in the guest. Check the installed edition and use a matching digital license or product key. Follow [Microsoft’s activation guide](https://support.microsoft.com/en-us/windows/activation/activate-windows) if the status still shows that Windows is inactive.
