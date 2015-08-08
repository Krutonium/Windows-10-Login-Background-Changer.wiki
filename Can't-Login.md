# To fix this

1. [Obtain a USB installation of Windows 10.](http://www.microsoft.com/en-us/software-download/windows10)
2. Boot from the USB drive on your computer.
3. Click on "Repair your computer"
4. Go to Troubleshoot > Advanced Options > Command Prompt
5. Type in `echo list volume | diskpart` and find your Windoes install drive letter.
6. Type in `[windrive]:`
 * [windrive] would be your windows install drive letter
7. Type in `cd [windrive]:\Windows\SystemResources\Windows.UI.Logon\`
 * [windrive] would be your windows install drive letter
8. Type in `del Windows.UI.Logon.pri`
9. Type in `copy Windows.UI.Logon.pri.bak Windows.UI.Logon.pri`
10. Reboot into Windows and Login.
 * Note how I said login :stuck_out_tongue_winking_eye: 