 # How to Re-Flash Zero's OS

### 1. Download UUU

### 2. Download Re-Flash Image
1) Download a Drift-OS Flash Image from the [Builds](https://github.com/drift-dj/zero-bugs/blob/main/release/BUILDS.md) page
2) Ensure you're using a Drift-OS Flash image, not a Zero Update image.  Drift-OS Flash images are .zip files ~200MB in size and are titled driftos-flash-[version].img.zip. Zero Update images are ~100MB in size and are titled zero-update-[version].img.  Zero Update images cannot be used to re-flash Zero's OS.

### 3. Disassemble Zero's Back Panel
Use appropriate ESD protection measures. Zero's exposed PCB will be vulnerable to static shock damage during this process.

1) Ensure Zero is powered off
2) Use a hex wrench to unbolt Zero's Back Panel
3) Take care to avoid bending, denting or puncturing Zero's LiPo cell
4) Do not remove Knob or Fader Caps

### 4. Load Image onto Zero
1) Use a paperclip to move the Boot Mode switch into Reflash Mode
    ![Boot Mode|420](https://raw.githubusercontent.com/wiki/drift-dj/zero-bugs/reflash/images/boot-mode.jpg)<br>
    ![Paperclip|420](https://raw.githubusercontent.com/wiki/drift-dj/zero-bugs/reflash/images/boot-mode-paperclip.jpg)
2) Connect Zero via USB to your Host Computer
3) Run UUU command:
    uuu -b [path/to/image/bootloader.bin] [path/to/image/]
4) When uuu enters [waiting for known device] state, power Zero on
5) uuu should begin reflashing Zero's internal eMMC with the new drift-os image
6) Wait for uuu to complete reflashing process
7) Use a paperclip to move the Boot Mode switch into Normal Mode
8) Hold On/Off button for 7 seconds to power Zero off
9) Hold On/Off button for 1 second to power Zero on
8) Verify the expected OS version to appears on the boot screen

### 5. Re-assemble Zero's Back Panel
1) Seat the LiPo cel in its detent
2) Carefully seat the Battery Holder into place, ensuring the battery holder will keep the LiPo cel centered in its area and no part of the Holder will puncture the silver skin of the LiPo cel when assembled
3) Re-attach the Back Panel
4) IMPORTANT! The Back Panel should easily seat into place. If you have to force the enclosure together, the Battery Holder and LiPo cel may not be properly seated.