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

Thanks ![@Bryan-Devenish](https://github.com/Bryan-Devenish) for writing this!!


<b>IMPORTANT, please read!</b>
Now before you begin attempting to use this guide to fix your computer, please follow this at your own discretion. Please give the entire guide a proper read over, before committing to these steps. As this might not work for everyone's computer/laptop. But as for me, this is how I fixed my issue in regards to having a missing .bak file.

![divider 2](https://cloud.githubusercontent.com/assets/9061213/9234132/e10c837e-412e-11e5-831f-6a68d9b08337.png)
<b>Part one -</b> "Determine whether you have the .bak file or not."

<b>Step 1:</b>

<b>Option 1:</b>
If you have access to your desktop screen after doing a fresh reset, that restored Windows to its default settings. Open up File explorer and follow this path <b>"C:\Windows\SystemResources\Windows.UI.Logon"</b>. If you're lucky, you might see two files. <b>Windows.UI.Logon.pri & Windows.UI.Logon.pri.bak</b>, but the chances are the .bak file wont be there. If the .bak is indeed there, go ahead and skip to <b>Part 2, Step 1</b> below.
![divider](https://cloud.githubusercontent.com/assets/9061213/9232456/a85d986e-4125-11e5-8975-44991fde965f.png)

<b>Option 2:</b>
If you're unable to access the desktop, you can hard reset you PC by holding the power button 3 times after you've loaded the Login screen. This will start up Windows Recovery Options, once loaded you'll be introduced to limited options. Follow this path to load the Command Prompt, <b>Troubleshoot>Advanced Options>CommandPrompt.</b>

Once loaded, you'll need to figure out which partition contains your Windows Files. For example mine are installed on my C: Drive, however on Command Prompt it can be given an alternate name. The easiest way to recognise this is to check the storage size, for example my Windows drive is 435Gb. So it'll be listed as <b>Volume ? ? NTFS Partition 435GB Healthy Boot.</b>
![divider](https://cloud.githubusercontent.com/assets/9061213/9232710/15877aee-4127-11e5-98f8-09a8e2567651.png)

<b>Type in the following command lines once you know where your Windows is installed, to find where the .bak might be on your Windows drive:</b>

<b>1.</b> echo list volume | diskpart
<b>2.</b> c: <b>(Replace "c" everytime with whatever partition your Windows is installed on)</b>
<b>3.</b> CD c:\Windows\SystemResources\Windows.UI.Logon\ <b>(Press Enter)</b>
<b>4.</b> DIR <b>(Add DIR on the end of the new line that appears)</b>
<b>5. After entering DIR, you'll see the contents of this folder where the .pri and .bak should be.</b> If you only see the .pri and no .bak continue on with this guide.

<b>Note -</b> If you don't have the <b>|</b> & <b> \ </b> keys like me. Hold Alt and press the following codes with the right numberpad on your keyboard.

<b>ALT</b> + <b>124</b> = |
<b>ALT</b> + <b>92</b> = \

If you end up not being able to navigate the command prompt easily, do not worry. Continue towards to the next step to get the Desktop back. By doing this you can check for the .bak in the Windows folders and if it's still not there. You can still fix your problem via being on the desktop.
![divider](https://cloud.githubusercontent.com/assets/9061213/9232463/b07d1664-4125-11e5-95f4-2355f36e6436.png)

<b>Step 2:</b> Getting to the Desktop <b>(SKIP this step if you already have access to the desktop)</b>

Now if you're currently unable to return to the desktop follow the steps below. But before I begin to explain the following steps, I want to warn you that theres a possibility of losing personal files. Therefore attempt this option at your own risk, you've been warned. However I've tried all types of the resets before and you should be able to keep your personal files. First things first, follow this path <b>Troubleshoot>Reset Your PC.</b> You should then see the following -

![reset 2](https://cloud.githubusercontent.com/assets/9061213/9231638/1e8835f8-4121-11e5-969a-25bb9077e6f9.png)

<b> Keep my Files -</b>
Saves your personal files and resets Windows to the fresh upgrade version

<b> Remove Everything -</b>
This will remove everything by completely resetting your Windows and will offer you the screen below to clean out any other drives. <b> Don't worry too much about doing a complete wipe,  just reseting and keeping your personal files should be enough.</b>

![divider 2](https://cloud.githubusercontent.com/assets/9061213/9232808/acc07654-4127-11e5-87a1-650e1396413e.png)
![reset 3](https://cloud.githubusercontent.com/assets/9061213/9231639/1e88b956-4121-11e5-9aff-f32a4e03f7da.png)

<b>WARNING - Proceed with these options at your own discretion. As you might lose personal files</b>

<b>Note -</b> It might ask you to login into your Microsoft account, simply login and click reset.
![divider](https://cloud.githubusercontent.com/assets/9061213/9232339/08e5c0cc-4125-11e5-9704-32257a326938.png)
Once you're done choosing, you should see your computer restarting and the Windows Logo should appear. Let it reset your PC and within no time you should be back at a functional login screen. But it's very important <b>NOT TO UPDATE</b> your Windows at this time. As you're still at risk of the bug returning.

![divider 2](https://cloud.githubusercontent.com/assets/9061213/9234464/dd3d710c-4130-11e5-8034-f43d81f095ac.png)


<b>Part Two -</b> Replacing the .bak file

The next step requires you to re-run the Background Changer application but with certain files provided below that should produce a .bak file. But make sure you stay away from Windows Update for the time being.

<b>Step 1:</b>
Download the following items from MediaFire link below which should contain two items. The first being a wallpaper and the second being the Background Changer Application. 

https://www.mediafire.com/folder/4uonlnng94y5t/Background_Changer_Fix

<b>Wallpaper Image: (Just in case the Media Fire one messes up)</b>
![b8361874-3fb3-11e5-8550-3ae58d3484aa](https://cloud.githubusercontent.com/assets/9061213/9232166/152a32c4-4124-11e5-8832-f3c5d9a31a6e.jpg)
![divider](https://cloud.githubusercontent.com/assets/9061213/9233694/6db3b5f2-412c-11e5-94ca-51112430a3b0.png)


<b>Step 2:</b>
Extract all the contents to the desktop, so you should have the wallpaper Image and the extracted Background Changer Zip folder contents (the .dll files and the .exe). Run the <b>WIN10 BG Logon Changer.exe</b> and use the image supplied as your new lock screen. Click browse, find the wallpaper image on the desktop and apply the changes.
![divider](https://cloud.githubusercontent.com/assets/9061213/9233686/66b6b218-412c-11e5-818f-e0e81fdfc795.png)

<b>Step 3:</b>
Now go to settings <b>(Start > Cog Icon)</b> and click on <b>"Update and Security"</b>, then click check for updates. Before closing this window, at the bottom it should say "Advanced Options". Click on that option and change the way it'll update underneath <b>"Choose how updates are installed".</b> Change it from <b>Automatic (Recommended)</b> to <b>Notify to schedule restart.</b> This will stop Windows from automatically restarting the pc when the updates are downloaded and installed. 

Now whilst they're downloading and installing. Do nothing else at this time, other than setting up a backup plan just in case the next step gets difficult. Grab a burnable disk or USB Thumbstick and download the exact same OS of Windows you're currently running on. To find out which version you're running go back into settings and click on <b>Update and Security</b> and click on <b>Activation</b>. Here it should label what version of Windows 10 you're running. Once you know what Windows OS you have, follow the link below.

• https://www.microsoft.com/en-gb/software-download/windows10

Download the correct 32bit or 64bit installer onto either the disk or USB stick. Once downloaded follow the steps provided whilst running the installer, to create an installation boot media that corresponds to the version of windows you're using. 
![divider](https://cloud.githubusercontent.com/assets/9061213/9233663/47415578-412c-11e5-8793-bf75bbcbada3.png)

<b>Step 4: NOTICE -</b> In the event of not being able to return to the recovery screen. Go to Option 2.

<b>Option 1:</b>
Once you have all the Windows Updates installed and you have the Backup installation boot media on a disk/USB. You can now restart your computer. Allowing Windows to apply and configure the latest updates. Once it's done installing, you'll return to the login screen with the bug. This is meant to happen as you've just created a logon screen that should provide a .bak to repair it.

Now hard reset your PC three times and return to the recovery options screen. Follow the path <b>Troubleshoot>Advanced Options>Command Prompt</b>.  Then follow either the text example below or watch the video provided by Syrexide and reproduce the same steps.

<b>Video Example -</b> 
https://www.youtube.com/watch?v=W_eHZZW1ung

Or try,

<b>Text Example -</b> 
![command line example](https://cloud.githubusercontent.com/assets/9061213/9233474/2cf8c080-412b-11e5-9415-26b2f42920ec.png)

<b>Note - </b> See Part 1, Option 2 to figure out how to find your Windows Partition letter.
![divider](https://cloud.githubusercontent.com/assets/9061213/9233566/b1642b7a-412b-11e5-922d-69771fc533ed.png)
Now once you've followed the steps from either the video or text example, you should now be able login, complete all windows update, restart you computer and then still be able to login. You should be all good to go from here on out! Congrats! :D 
![divider](https://cloud.githubusercontent.com/assets/9061213/9233805/049c749a-412d-11e5-9943-2c08c6e1af2e.png)

<b>Option 2:</b>

<b>Step 1:</b>
Now in the event of the recovery options menu not loading after 3+ hard resets, you'll need that handy disk/USB stick backup plan you made. Like me, for when I attempted it, I wasn't able to get the recovery options menu to load at all. However to resolve this, when my computer initially loads I'm given a splash screen that tells me what F key to press to get to my boot menu. 

By pressing F12 (That's for my system, might not be the same for you) my screen shows a very basic menu with all my drives listed. Look for the one labeled as Disk or USB and press enter on it (Navigate to it by using the arrow keys). This will restart your system and it'll attempt to load the installation boot media you created earlier and you'll be presented with a screen like this:

![repair](https://cloud.githubusercontent.com/assets/9061213/9233886/8fc1004a-412d-11e5-9002-7dc929dd53e7.png)
<b>Yes I know it says Windows 8, but the Windows 10 has the exact same layout</B>
![divider](https://cloud.githubusercontent.com/assets/9061213/9233928/bb24da36-412d-11e5-88bf-c6144bc28c54.png)

<b>Step 2:</b>
On the bottom on left of the window shown above you'll see <b>"Repair your computer"</b>. Click no this option and you should be taken to a purple Recovery Options menu. Follow this path to get to the command prompt, Troubleshoot>Advanced Options> Command Prompt. Once the command prompt has loaded, return to <b>Step 4 and follow Option 1.</b>

![divider 2](https://cloud.githubusercontent.com/assets/9061213/9234283/c3a5c2ea-412f-11e5-883c-3a2f6d567f9a.png)

Sorry if this didn't work out for you or if it made it worse, but I did state at the start that this might not work or worsen your situation. However if it didn't and it did solve it! Avoid this app as for the near future, until Windows 10 has become more stable itself.
