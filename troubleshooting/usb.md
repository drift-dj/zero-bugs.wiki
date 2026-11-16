# USB Troubleshooting

## Diagnose Issues While Using Drive Mode to Connect to Host Computer
- Run [USB Connectivity Smoke Test](https://github.com/drift-dj/zero-bugs/blob/main/SMOK/USB_Connect.md)
MacOS
- USB-A to C cable
- Try setting Device Attach Always Allow
- Connect to tty shell device (/dev/cu.d003xxx)
    - Write files via `sz`
- Clear dirty filesystem bit
- Check for /dev/sd[x] device
- `diskutil -list`


## Using USB Thumb Drives to Load Files

## Connecting to USB Audio Devices

## Connecting to USB Midi Devices