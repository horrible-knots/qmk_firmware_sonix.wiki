# FGAs (Frequently Given Answers)
- List item 1
- List item 2
  - Sub-item 2.1
### What's a horrible knot?
### Help, I'm a noob.
### Sonix Flasher doesn't detect my keyboard.
### OpenRGB is not working.
### VIA is not working.
### How do I get into the bootloader?
### What firmware can I use for my Tecware Phantom 87?
### X keyboard has the same MCU and number of keys as my keyboard.  Can I flash its firmware?

# Frequently Asked Questions
## What's a horrible knot?
See [this](https://youtu.be/CLnADKgurvc?t=50) video for an explanation.  See the image below for a summary.
![image](https://user-images.githubusercontent.com/107945489/186060089-8308e14b-5f1a-427c-9189-c082694f9072.png)

## Help, I'm a noob.
Start by installing the QMK MSYS environment and doing 'qmk setup' on the SonixQMK tree as described at https://sonixqmk.github.io/SonixDocs/install/.

## Sonix Flasher doesn't detect my keyboard
Keyboard manufacturers change layouts and MCUs used for their keyboards between revision or even with a single revision.  If your keyboard is not recognized by the [Sonix Flasher](https://github.com/SonixQMK/sonix-flasher), then it probably isn't a SONiX keyboard.  Congratulations.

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

## How do I get into the bootloader?
- If you are using QMK, Fn+Esc is the normal way to get into the bootloader.  If it doesn't work, consult your keymap.c file and search for the QK_BOOT or BOOT keycodes.
- Keychron and other keyboards will have ways of getting into bootloader without opening your keyboard.  The most common is to have nothing at all to help, and apart from that, there maybe two VIAs visible when you remove the keyboard you can connect together with tweezers or a similar instrument while plugging the keyboard in to bring it into bootloader mode.  Alternatively, some keyboards have a reset button the back.
- For SN32F248 chips, short pin 3 to ground while plugging the keyboard in.  No lights should turn on, and the Sonix Flasher should indicate the keyboard is in bootloader mode.  Refer to this diagram.
![Screenshot from 2022-05-25 13-27-24](https://user-images.githubusercontent.com/107945489/186056481-1e7845b9-d3ef-4016-bbf6-ac647724a032.png)

- For SN32F268 chips, I don't know.  Maybe short pin 25 while plugging in the keyboard.
![Screenshot from 2022-07-27 19-49-22](https://user-images.githubusercontent.com/107945489/186057349-631c9c82-8b6f-4be4-88bf-f37e8d4b31f0.png)


## What firmware can I use for my Tecware Phantom 87?
It has been said that the GMMK TKL firmware will work for it.  Please see the following FGA.

## X keyboard has the same MCU and number of keys as my keyboard.  Can I flash its firmware?
It's technically possible to flash the firmware of a keyboard using the same MCU as yours, but you are almost assuredly going to have to open up your keyboard and short pin 3 to go to bootloader.  Each keyboard has its own relatively unique electrical layout that makes it incompatible with almost any other keyboard.  However, using a similar keyboard as a start to port your own keyboard is possible, although the details for that are in the mainline QMK documentation and will require intermediate knowledge or the willing to spend a lot of time reading.