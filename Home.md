# FGAs (Frequently Given Answers)
- List item 1
- List item 2
  - Sub-item 2.1
### Help, I'm a noob.
### Special issues when compiling on Windows.
### Sonix Flasher doesn't detect my keyboard.
### How to OpenRGB.
### OpenRGB is not working.
### VIA
-  #### VIA is not working.
-  #### Lighting with VIA.
### Bootloader
-  #### How do I get into the bootloader?
-  #### Why can't I click "Reboot to bootloader" after installing QMK?
-  #### How do I flash a SN32F248 MCU?
-  #### How do I get back to stock firmware?
-  #### What firmware can I use for my Tecware Phantom 87?
-  #### X keyboard has the same MCU and number of keys as my keyboard.  Can I flash its firmware?

## Help, I'm a noob.
Start by installing the QMK MSYS environment and doing 'qmk setup' on the SonixQMK tree as described at https://sonixqmk.github.io/SonixDocs/install/.

## Special issues when compiling on Windows.
  - If you're using Windows, you're going to get an error when you run `qmk compile` and make.exe will crash.  To fix it, you'll need to delete all the keyboards then restore the ones you want to compile.  
```
cd qmk_firmware
(if you've made changes you want to save, run `git stash`)
rm -r keyboards
git checkout keyboards/my_brand
(if you've made changes you want to now restore, run `git stash pop`)
```
Where `my_brand` is something like `keychron`, `redragon`, and so on. 

## Sonix Flasher doesn't detect my keyboard
Keyboard manufacturers change layouts and MCUs used for their keyboards between revision or even with a single revision.  If your keyboard is not recognized by the [Sonix Flasher](https://github.com/SonixQMK/sonix-flasher), then it probably isn't a SONiX keyboard.  Congratulations.
## How to OpenRGB.
- You need to checkout the sn32_master_openrgb branch and add `OPENRGB_ENABLE = yes` to your `rules.mk`
```
cd ~/qmk_firmware
git checkout snn32_master_openrgb 
make git-submodule
(edit rules.mk)
(compile and flash)
```

## OpenRGB is not working.
- Two things are necessary for OpenRGB to work.  It has to be enabled in the firmware, and in the OpenRGB software itself.
- Step 1:
```
cd ~/qmk_firmware
git checkout sn32_master_openrgb
make git-submodule
``` 
Edit `rules.mk` in your your keyboard directory and add `OPENRGB_ENABLE = yes`, recompile and flash.
- Step 2:
Open OpenRGB, go to the settings tab, and click the QMK settings tab on the left side.
Enter in your keyboard PID and VID like 0C45 and 5004.
Save and restart OpenRGB.
![image](https://user-images.githubusercontent.com/107945489/186057857-4b435337-1191-41bb-a0dc-462f75dcb9c2.png)

## VIA is not working.
- If you've compiled a VIA `keymap` and VIA/VIAL hangs when detecting your keyboard, you may need to check out an earlier version of SonixQMK for it to work.
```


cd ~/qmk_firmware
git checkout 96d0671481abb3b9c751a1e35b558a86c55d9d92
make git-submodule
```
Then recompile the firmware.  Use the json file in the keyboard directory to sideload into VIA/VIAL.

## Lighting with VIA
- Add this to your via json.  Probably need to make sure it matches the lighting effects you have enabled.  Note that this is sort of a hack, because it will control the rgb matrix lighting even though it specifies "underglow" and "rgblight" here.
```
	"lighting": {
		"extends": "qmk_rgblight",
		"underglowEffects": [ [ "None", 0 ], [ "SOLID_COLOR", 1 ], [ "ALPHAS_MODS", 1 ], [ "GRADIENT_UP_DOWN", 1 ], [ "GRADIENT_LEFT_RIGHT", 1 ], [ "BREATHING", 1 ],
      		[ "BAND_SAT", 1 ], [ "BAND_VAL", 1 ], [ "BAND_PINWHEEL_SAT", 1 ], [ "BAND_PINWHEEL_VAL", 1 ], [ "BAND_SPIRAL_SAT", 1 ], [ "BAND_SPIRAL_VAL", 1 ], [ "CYCLE_ALL", 1 ], [ "CYCLE_LEFT_RIGHT", 1 ],
      		[ "CYCLE_UP_DOWN", 1 ], [ "CYCLE_OUT_IN", 1 ], [ "CYCLE_OUT_IN_DUAL", 1 ], [ "RAINBOW_MOVING_CHEVRON", 1 ], [ "CYCLE_PINWHEEL", 1 ], [ "CYCLE_SPIRAL", 1 ], [ "DUAL_BEACON", 1 ], [ "RAINBOW_BEACON", 1 ],
      		[ "RAINBOW_PINWHEELS", 1 ], [ "RAINDROPS", 1 ], [ "JELLYBEAN_RAINDROPS", 1 ], [ "HUE_BREATHING", 1 ], [ "HUE_PENDULUM", 1 ], [ "HUE_WAVE", 1 ], ["PIXEL_FRACTAL", 1], ["PIXEL_RAIN", 1],
      		[ "TYPING_HEATMAP", 1 ], [ "DIGITAL_RAIN", 1 ], [ "SOLID_REACTIVE_SIMPLE", 1 ], [ "SOLID_REACTIVE", 1 ], [ "SOLID_REACTIVE_WIDE", 1 ], [ "SOLID_REACTIVE_MULTIWIDE", 1 ], [ "SOLID_REACTIVE_CROSS", 1 ],
      		[ "SOLID_REACTIVE_MULTICROSS", 1 ], [ "SOLID_REACTIVE_NEXUS", 1 ], [ "SOLID_REACTIVE_MULTINEXUS", 1 ], [ "SPLASH", 1 ], [ "MULTISPLASH", 1 ], [ "SOLID_SPLASH", 1 ], [ "SOLID_MULTISPLASH", 1 ] ], 
      		"supportedLightingValues": [ 128, 129, 131 ] 
	},
```

## How do I get into the bootloader?
- If you are using QMK, Fn+Esc is the normal way to get into the bootloader.  If it doesn't work, consult your keymap.c file and search for the QK_BOOT or BOOT keycodes.
- Keychron and other keyboards will have ways of getting into bootloader without opening your keyboard.  The most common is to have nothing at all to help, and apart from that, there maybe two VIAs visible when you remove the keyboard you can connect together with tweezers or a similar instrument while plugging the keyboard in to bring it into bootloader mode.  Alternatively, some keyboards have a reset button the back.
- For SN32F248 chips, short pin 3 to ground while plugging the keyboard in.  No lights should turn on, and the Sonix Flasher should indicate the keyboard is in bootloader mode.  Refer to this diagram.
![Screenshot from 2022-05-25 13-27-24](https://user-images.githubusercontent.com/107945489/186056481-1e7845b9-d3ef-4016-bbf6-ac647724a032.png)

- For SN32F268 chips, You should have the jumploader flashed and holding the escape key while plugging the keyboard in should go to bootloader.  The following may be wrong or incomplete.
- If it's bricked, you'll need to do the following.
  - Connect a programmer to the SWDIO and SWDCLK and Ground.  If you're using a fake st-link v2, you'll also need to connect the 5.0v to a + voltage source.  The USB cable is suitable power source to connect to.  Note that the st-link won't be able to power the keyboard all alone, and while powering something with two sources at once is inadvisable, the fake st-link v2 requires it.  It also means you'll need to disconnect the st-link and keyboard if you want to reset the keyboard. 
  - Hold reset to ground and flash your jumploader with a command like `st-flash --area=main  --connect-under-reset write /path/to/jumploader.bin 0`
  - I don't have a 268F keyboard to give more detailed instructions.
![Screenshot from 2022-07-27 19-49-22](https://user-images.githubusercontent.com/107945489/186057349-631c9c82-8b6f-4be4-88bf-f37e8d4b31f0.png)

## How do I flash a SN32F248 MCU?
You have to use the manufacturer-provided ISP flasher.  An example file name is SONiX_USB_MCU_ISP_Tool_V2.3.2.1.exe.

## How do I get back to stock firmware?
A compilation of stock firmwares can be found at https://github.com/SonixQMK/Mechanical-Keyboard-Database.

### Why can't I click "Reboot to bootloader" in the sonix-flasher after installing QMK?
This is intentional to prevent malicious programs from breaking your keyboard.  See the question about getting to the bootloader, above.

## What firmware can I use for my Tecware Phantom 87?
It has been said that the GMMK TKL firmware will work for it.  Please see the following FGA.

## X keyboard has the same MCU and number of keys as my keyboard.  Can I flash its firmware?
It's technically possible to flash the firmware of a keyboard using the same MCU as yours, but you are almost assuredly going to have to open up your keyboard and short pin 3 to go to bootloader.  Each keyboard has its own relatively unique electrical layout that makes it incompatible with almost any other keyboard.  However, using a similar keyboard as a start to port your own keyboard is possible, although the details for that are in the mainline QMK documentation and will require intermediate knowledge or the willing to spend a lot of time reading.