# Examples
<sup>⁽ᵗᵒᵒ ᵐᵃᶰʸ ᵒᶠ ᵗʰᵉᵐ⁾</sup>

* **[Black Screen Death after third try](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/15)**
* **[Lock screen keeps swiping up](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/39)**
* **[Black screen error](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/56)**
* **[Black Lock Screen After KB3081424 Update](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/98)**
* **[KB3081424 Update After login screen failure](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/101)**
* **[Issue after applying settings with new cummulative update installed](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/102)**
* **[Complet crash using on multie desktop setup](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/103)**
* **[Screen flickers after changing background](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/106)**
* **[Disabling the username/profile pic, while leaving the password box enable, can force Windows in a login screen loop](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/125)**
* **[Release 1.0.2.0 Screen Flashing Error](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/127)**
* **[Login screen is broken](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/131)**
* **[Screen flickers](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/133)**
* **[Screen flashing error](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/134)**
* **[Login screen is broken](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/135)**
* **[Login screen is broken](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/140)**
* **[Windows 10 is screwed up.](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/141)**
* **[Login screen is broken](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/142)**
* **[Login Screen is Broken](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/166)**
* **[Login Screen is Broken](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/168)**
* **[lock Screen is Broken](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/170)**
* **[Login Screen is Broken](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/171)**
* **[Login Screen is Broken - Upload the .bak possibly?](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/173)**
* **[Login Screen Broke](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/174)**
* **[Login screen broken](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/188)**
* **[Login Screen is Broken](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/190)**
* **[Login Screen is Broken](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/191)**
* **[Login Screen is Broken](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/192)**
* **[Login Screen is Broken](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/207)**
* **[Login Screen Broken on One Machine, Not the Other, Using Same Image, Version, Windows ISO](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/209)**
* **[Thanks for not allowing me enter in my computer](https://github.com/PFCKrutonium/Windows-10-Login-Background-Changer/issues/222)**

# To fix this

**[Video tutorial for those who don't like to read by](https://www.youtube.com/watch?v=J79ihzOKQLU) [@darth62969](https://github.com/darth62969)**

**[Video tutorial for those who don't like to read by](https://www.youtube.com/watch?v=W_eHZZW1ung)  [@Syrexide](https://github.com/Syrexide)**

1. While booting Windows, force restart your computer three times.
 * To force restart, hold down your power button until the computer shuts down. Then turn on your computer again.
2. Click Advanced Options > Troubleshoot > Advanced Options > Command Prompt
3. Type in `echo list volume | diskpart` and find your Windows drive letter.
4. Type in `[win]:`
 * `[win]` would be your Windows drive letter (lowercase).
5. Type in `cd Windows\SystemResources\Windows.UI.Logon\`
6. Type in `del Windows.UI.Logon.pri`
7. Type in `copy Windows.UI.Logon.pri.bak Windows.UI.Logon.pri`
8. Reboot into Windows and login.
 * Notice that I said "login"? :stuck_out_tongue_winking_eye: