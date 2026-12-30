---
slug: /install-windows-on-macos
title: Install Windows on macOS
icon: terminal-icon
---



This walkthrough uses VMware Fusion on a Mac with Apple silicon. Check the chip in **About This Mac** before downloading the Windows image. The Arm64 image below is for the Apple silicon path.

<!-- truncate -->

## Download ARM Windows11

Download the [Windows 11 Arm64 ISO from Microsoft](https://www.microsoft.com/en-us/software-download/windows11arm64). If you are starting with an ISO, skip the VHDX conversion below.

## Download VMWare Fusion

[https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion](https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion)

[https://support.broadcom.com/group/ecx/productdownloads?subfamily=VMware%20Fusion](https://support.broadcom.com/group/ecx/productdownloads?subfamily=VMware%20Fusion)

### Convert an existing VHDX disk to VMDK

This optional example uses an older Insider Preview disk. Conversion writes a separate virtual disk. Renaming the file does not change its format. Keep the source disk until the new VM boots and you have checked your files.

```bash
brew install qemu

qemu-img convert -O vmdk Windows11_InsiderPreview_Client_ARM64_en-us_27718.VHDX Windows11_InsiderPreview_Client_ARM64_en-us_27718.VMDK -p
```

## Install Windows on VMware Fusion

For an ISO, create a new VM and select the image as installation media. For a converted VMDK, attach the existing virtual disk instead. After setup, restart the VM and check that it boots from its virtual disk without returning to the installer.

![](/media/install-windows-on-macos/image-1.png)
![](/media/install-windows-on-macos/image-2.png)
![](/media/install-windows-on-macos/image-3.png)
![](/media/install-windows-on-macos/image-4.png)
![](/media/install-windows-on-macos/image-5.png)
![](/media/install-windows-on-macos/image-6.png)

## Activate Windows 11

Open **Settings → System → Activation** in the guest. Check the installed edition and use a matching digital license or product key. Follow [Microsoft’s activation guide](https://support.microsoft.com/en-us/windows/activation/activate-windows) if the status still shows that Windows is inactive.
