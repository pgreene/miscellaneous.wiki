## To use on a PC
_NOTE: OSX by default does NOT provide you with the File System you need to properly boot a Windows 10 USB key on a PC_

**Assumptions**
* You're running OSX High Sierra
* No other USB or External Drive is plugged into your MAC
* Your internal disk has only 1 partition

## High Level Steps
<ol>
<li> Download and Install <a href="https://www.tuxera.com/products/tuxera-ntfs-for-mac/download/">Tuxera</a> so that you can format your USB Key with NTFS </li>
<li> Erase your USB Key formatting it as NTFS with MBR </li>
<li> Add windows ISO onto your newly formatted USB Key</li>
</ol>

## Terminal Commands to Execute

Once Tuxera is installed (free trial works)
```bash
diskutil list # USB key is likely listed as disk2
diskutil eraseDisk "Tuxera NTFS" EXTERNAL MBRFormat /dev/disk2
sudo dd if=/Path/to/your/Windows10.iso of=/dev/disk2s1 bs=8m
```

Alternatively after you format your USB Key with MBR NTFS, you can use UNetbootin to graphically create your boot USB Key. 

```bash
brew cask install --appdir="/Applications" unetbootin
```

https://www.wdiaz.org/how-to-create-a-bootable-windows-10-usb-on-macos-sierra-2/
