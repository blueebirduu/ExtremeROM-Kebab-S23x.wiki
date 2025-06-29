# ExtremeROM Kebab Installation Guide


## Requirements:
* A functional brain
* The phone, S23, ~S23+~ or S23 Ultra (duh)
* USB-C cable with data support
* A computer with the required [Samsung USB Drivers](https://developer.samsung.com/android-usb-driver)
* [Odin3,](https://dl.extremerom.org/Odin3%20v3.14.1_3B_PatcheD.zip) although you can use any Odin, version 3.14x
* [Platform Tools (ADB & Fastboot)](https://dl.google.com/android/repository/platform-tools-latest-windows.zip)
* A copy of [ExtremeROM Kebab](https://github.com/osrott61-gh/ExtremeROM-Kebab/releases) for your device


**⚠️ To complete this guide make sure you have your bootloader unlocked already, If you have not done so yet, you can follow [this guide](https://github.com/ExtremeXT/ExtremeROM/wiki/Bootloader-Unlock-Guide)**
#
Unfortunately, you cannot dirty flash from other ports, although you can back up your data temporarily with [Samsung Smart Switch PC](https://apps.microsoft.com/detail/9nh4f7j77cpd?hl=ru-ru&gl=US)

(This makes it looks like you've never erased it) 
#

## Step 1: Restock your device
Firstly, please flash the latest stock Bootloader (BL) and Modem (CP) on your device with Odin3.

💡 If you are unsure as to where you can get your stock firmware from, we recommend downloading from [Samfw](https://samfw.com).

⚠️ Make sure that your Odin looks like this with all the files in it (S23 Ultra used for example, but it's mostly the same throughout devices.)

⚠️ Be sure to flash the Odinpack for your corresponding device in the HOME_CSC slot!

![An example of how you flash the TAR archives with Odin](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/odin-example3.jpg)

💡 Tip: to save time, turn off Auto Reboot in the options tab in Odin

Once Odin says `Pass!,` carry on to the next step

## Step 2: Reboot to Recovery (TWRP)

On your device, you should see that it's still on the `Downloading...` screen. `(if you turned off auto reboot)`

While the phone is still connected to the computer, hold down the `Power` and `VolDown` button at the same time. After the screen goes black, carry on holding `Power`, but instead of holding `VolDown`, now hold down `VolUp.`

If you don't get into TWRP on your first try, turn it off and try again.

## Step 3: Prepare for flashing

Now that you are in TWRP, navigate to the wipe button, then press format data.

![Navigate to the wipe button](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/TWRPHomeWipe.png)
![Press format data](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/WipeFormatData.png) 

Type `yes` into the prompt with the provided on-screen keyboard, and press the tick button on the keyboard to reset.

![Type in yes](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/FormatData.png)

Go back to the TWRP home page and tap on wipe once again, then slide to factory reset.

![Navigate to the wipe button](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/TWRPHomeWipe.png)
![Slide to factory reset](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/Wipe.png)

Now go back to the TWRP home page once again, and finally press reboot then recovery.

![Tap on reboot](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/Reboot.png)
![Reboot to recovery](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/RebootRecov.png)

## Step 4: Installing the ROM 

Now that your device is properly prepared for this ROM, we can now install the actual ROM itself!

Go into Advanced --> ADB Sideload and swipe to start ADB Sideload.

![TWRP Home with Advanced boxxed](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/TWRPHomeAdvanced.png)
![TWRP Advanced Page](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/Advanced.png)
![Swipe to start adb sideload](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/ADBSideload.png)

Once you have started ADB Sideload, it should look like this.

![ADB Sideload Running](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/ADBSideloadOn.png)

Now that you have ADB Sideload running, plug your phone into the computer you're planning to use.

After that, locate your downloaded `platform-tools` .zip file and extract it.

Once you have extracted the zip file, go into the `platform-tools` directory.

Once you are in that directory go to the top of the file explorer window where the path is, click it and type in `cmd`.

After you have done that a new command prompt window should have opened to that directory.

Now that you have that command prompt open, type in `adb sideload ` and then drag the ExtremeROM Nexus zip onto that command prompt and press enter 

![Installation GIF tutorial](https://github.com/ExtremeXT/ExtremeROM/blob/fifteen/wiki-res/ADBSideloadTutorialGIF.gif)


 

After this you're all done!

Once the zip is finished installing press "Reboot System" and you're good to go!

#



Written originally by @EndaDwagon and @osrott61, _**modified by @blueebirduu**_ (no kang pls)

### End of file :)