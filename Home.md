### FGAs (Frequently Given Answers)
- List item 1
- List item 2
  - Sub-item 2.1
- Help, I'm a noob.
- Sonix Flasher doesn't detect my keyboard.
- OpenRGB is not working.
- VIA is not working.

#### Help, I'm a noob.
Start by installing the QMK MSYS environment and doing 'qmk setup' on the SonixQMK tree as described at https://sonixqmk.github.io/SonixDocs/install/.

#### Sonix Flasher doesn't detect my keyboard
Keyboard manufacturers change layouts and MCUs used for their keyboards between revision or even with a single revision.  If your keyboard is not recognized by the [Sonix Flasher](https://github.com/SonixQMK/sonix-flasher), then it probably isn't a SONiX keyboard.  Congratulations.

#### OpenRGB is not working.
- Two things are necessary for OpenRGB to work.  It has to be enabled in rules.mk, and in the OpenRGB software itself.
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
Restart OpenRGB.

#### VIA is not working.
- If you've compiled a VIA `keymap` and VIA/VIAL hangs when detecting your keyboard, you may need to check out an earlier version of SonixQMK for it to work.  This probably cannot be copy and pasted and still work.
```
cd ~/qmk_firmware
git checkout 96d0671481abb3b9c751a1e35b558a86c55d9d92
make git-submodule
```
Then recompile the firmware.  Use the json file in the keyboard directory to sideload into VIA/VIAL.