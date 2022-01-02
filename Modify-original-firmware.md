This page will describe how modifications to an original firmware can be made.

# Part 1: Dissecting an original firmware
1. Download an firmware from Wyze.com for the Wyze Cam v3 from [https://support.wyze.com/hc/en-us/articles/360024852172-Release-Notes-Firmware](https://support.wyze.com/hc/en-us/articles/360024852172-Release-Notes-Firmware). At the time of writing the latest firmware is [v4.36.8.15](https://download.wyzecam.com/firmware/v3/demo_wcv3_4.36.8.15.zip)
1. Extract the .zip file to attain the firmware binary file "demo_wcv3.bin" with a filesize of 9.822.336 bytes.
1. Use an (Debian/Ubuntu) Linux environment and install the Firmware analysis tool [binwalk](https://github.com/ReFirmLabs/binwalk) via: `apt install binwalk`. I personally use Proxmox and create an LXC Containers for these kinds of experiments.
1. Run: `binwalk demo_wvc3.bin`

This will result in:
```
DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
0             0x0             uImage header, header size: 64 bytes, header CRC: 0x882BED06, created: 2021-11-18 08:13:04, image size: 9822208 bytes, Data Address: 0x0, Entry Point: 0x0, data CRC: 0x54DA8AC1, OS: Linux, CPU: MIPS, image type: Firmware Image, compression type: none, image name: "jz_fw"
64            0x40            uImage header, header size: 64 bytes, header CRC: 0xA3BC7407, created: 2021-07-02 12:31:59, image size: 1897077 bytes, Data Address: 0x80010000, Entry Point: 0x80416900, data CRC: 0xB0B2FE38, OS: Linux, CPU: MIPS, image type: OS Kernel Image, compression type: lzma, image name: "Linux-3.10.14__isvp_swan_1.0__"
128           0x80            LZMA compressed data, properties: 0x5D, dictionary size: 67108864 bytes, uncompressed size: -1 bytes
2031680       0x1F0040        Squashfs filesystem, little endian, version 4.0, compression:xz, size: 3853812 bytes, 384 inodes, blocksize: 131072 bytes, created: 2021-11-18 08:13:03
6029376       0x5C0040        Squashfs filesystem, little endian, version 4.0, compression:xz, size: 3790198 bytes, 193 inodes, blocksize: 131072 bytes, created: 2021-11-18 08:13:04
```
* This firmware file is using the uImage-format which is used by u-boot
* At file position 0 an uImage header is found for a "Firmware Image". This header defines an image with a size of 9.822.208bytes. This image size is equal to filesize of demo_wvc3.bin minus the size of two uImage headers (2x64=128 bytes) (9822336-9822208=128).
* At file position 64 an uImage header is found for a "OS Kernel Image". This header defines the image with a size of 1.897.077bytes. The content for this uImage start at file position 128.
* At file position 2031680 a Squashfs file system is found.
* At file position 6029376 another Squashfs file system is found.


