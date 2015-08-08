# Examples

* **[Black Screen Death after third try](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/15)**
* **[Lock screen keeps swiping up](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/39)**
* **[Black screen error](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/56)**
* **[Black Lock Screen After KB3081424 Update](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/98)**
* **[KB3081424 Update After login screen failure](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/101)**
* **[Issue after applying settings with new cummulative update installed](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/102)**
* **[Complet crash using on multie desktop setup](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/103)**
* **[Screen flickers after changing background](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/106)**
* **[Disabling the username/profile pic, while leaving the password box enable, can force Windows in a login screen loop](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/125)**

# To fix this

1. [Obtain a USB installation of Windows 10.](http://www.microsoft.com/en-us/software-download/windows10)
2. Boot from the USB drive on your computer.
3. Click on "Repair your computer"
4. Go to Troubleshoot > Advanced Options > Command Prompt
5. Type in `echo list volume | diskpart` and find your Windows drive letter, **_NOT_** your USB drive letter.
6. Type in `cd [windrive]:\Windows\SystemResources\Windows.UI.Logon\`
 * [windrive] would be your Windows drive letter (lowercase).
7. Type in `[windrive]:`
 * [windrive] would be your Windows drive letter (lowercase).
8. Type in `del Windows.UI.Logon.pri`
 * [windrive] would be your Windows drive letter (lowercase).
9. Type in `copy Windows.UI.Logon.pri.bak Windows.UI.Logon.pri`
 * [windrive] would be your Windows drive letter (lowercase).
10. Reboot into Windows and login.
 * Notice that I said "login"? :stuck_out_tongue_winking_eye: