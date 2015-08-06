# To fix this (Option 1)

1. Obtain a USB installation of Windows 10.
2. Copy [this .pri file](https://files.gitter.im/PFCKrutonium/Windows-10-Login-Background-Changer/GPSW/Windows.UI.Logon.pri) to the root of your USB drive.
3. Boot from the USB drive on your computer.
4. Click on "Repair your computer"
5. Click on Troubleshoot
6. Click on Advanced Options
7. Click on Command Prompt
8. Type in `echo list volume | diskpart` and find your USB drive's drive letter, and your windows install drive letter
9. Type in `takeown /f \"[windrive]:\Windows\SystemResources\Windows.UI.Logon\Windows.UI.Logon.pri" && icacls \"[windrive]:\Windows\SystemResources\Windows.UI.Logon\Windows.UI.Logon.pri" /grant administrators:F`
 * [windrive] would be your windows install drive letter
10. Type in `del [windrive]:\Windows\SystemResources\Windows.UI.Logon\Windows.UI.Logon.pri`
 * [windrive] would be your windows install drive letter
11. Type in `copy [usbdrive]:\Windows.UI.Logon.pri [windrive]:\Windows\SystemResources\Windows.UI.Logon\`
* [windrive] would be your windows install drive letter
* [usbdrive] would be your usb drive letter
12. Reboot into windows and login.
 * Note how I said login :stuck_out_tongue_winking_eye: 
13. [Now use the newest version that _**actually works**_ and doesn't leave you with a 0 byte file!](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/releases/tag/4)