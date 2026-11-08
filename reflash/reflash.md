 # How to Re-Flash Zero's OS

### 1. Download UUU
UUU can be cloned from the nxp-imx repo and built from source. See [nxp-imx uuu repo](https://github.com/nxp-imx/mfgtools/wiki/UUU) for download and build instructions.

### 2. Download Re-Flash Image
1) Download and unzip a Drift-OS Flash Image from the [Releases](https://github.com/drift-dj/zero-bugs/blob/main/release/BUILDS.md) page
2) Ensure you're using a Drift-OS Flash image (not a Zero Update image).  Drift-OS Flash images are ~200MB in size and are titled **driftos-flash-[version].zip**.

### 3. Disassemble Zero
You're going to remvoe Zero's Back Panel. You will not remove the Knobs or Fader Caps during this process, and the Face Panel and PCB will separate from the Back Panel as a single assembly.

☠️⚡️☠️ **Use appropriate ESD protection measures.** ☠️⚡️☠️

Zero's exposed PCB will be vulnerable to damage from static shock during this process.

1) Ensure Zero is powered off
2) Use a 1/16" or 1.5mm hex wrench to unbolt Zero's Back Panel
3) Take care to avoid bending, denting or puncturing Zero's LiPo cell
4) Take care to retain the On/Off Switch Cap
4) Do not remove Knob or Fader Caps

### 4. Load Image onto Zero
1) Ensure Zero is still powered off - removing back panel may trigger Power-On switch
2) Use a paperclip to move the Boot Mode switch into Reflash Mode
    - Note that you will need to reach between the Face Panel and the PCB to flip the switch
    - ![Paperclip|420](https://raw.githubusercontent.com/wiki/drift-dj/zero-bugs/reflash/images/boot-mode-paperclip.jpg)<br>
    - ![Boot Mode|420](https://raw.githubusercontent.com/wiki/drift-dj/zero-bugs/reflash/images/boot-mode.jpg)
3) Connect Zero via USB to your Host Computer
4) Run UUU command:
    - `uuu -b emmc_all path_to_unzipped_image/bootloader.bin path_to_unzipped_image/driftos-[version].img`
    - *Linux/MacOS Example (may require sudo):* 
        `sudo uuu -b emmc_all /Users/drift/Downloads/driftos-flash-0.6.1r15/bootloader.bin /Users/drift/Downloads/driftos-flash-0.6.1r15/driftos-0.6.1r15.img`
    - **Use caution when copy/pasting** - line breaks when entering `uuu` command will cause errors
5) Wait for uuu to enter **waiting for known device** state
6) Power Zero on
7) uuu should begin reflashing Zero's internal eMMC with the new drift-os image
8) Wait for uuu to complete reflashing process
9) Use a paperclip to move the Boot Mode switch into Normal Mode
10) Hold On/Off button for 7 seconds to power Zero off
11) Hold On/Off button for 1 second to power Zero on
12) Verify the expected OS version to appears on the boot screen

### 5. Re-assemble Zero's Back Panel
1) Seat the LiPo cel in its detent
2) Carefully seat the Battery Holder into place, ensuring the battery holder will keep the LiPo cel centered in its area and no part of the Holder will puncture the silver skin of the LiPo cel when assembled
    ![Battery Seat|500](https://raw.githubusercontent.com/wiki/drift-dj/zero-bugs/reflash/images/battery-seat.jpg)
3) Re-attach the Back Panel
4) **IMPORTANT!** The Back Panel should easily seat into place. If you have to force the enclosure together, the Battery Holder and LiPo cel may not be properly seated.