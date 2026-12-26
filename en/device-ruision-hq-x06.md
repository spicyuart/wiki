# OpenIPC Wiki
[Table of Content](../README.md)

Ruision HQ-X06
--------------

Wi-Fi-only camera, sold under several brands. This page is for
experimenters. It records a port that is still in progress: the firmware
package and the builder profile are in the OpenIPC/firmware and
OpenIPC/builder pull requests, and no published OpenIPC image exists for
this camera. On a test image, the camera booted from flash, joined Wi-Fi and
streamed video over RTSP. Several parts are untested
(see [Known gaps](#known-gaps)).

Do not use `sysupgrade` on this camera. It is not set up for this flash
layout. Flash only with the U-Boot steps below, and take a backup first.

Check your unit first. Other units sold under the same name may use a
different SoC, sensor or Wi-Fi chip, and the steps below would not apply.

### Device info

| System   | Description                                            |
|----------|--------------------------------------------------------|
| SoC      | HiSilicon Hi3516CV610                                  |
| RAM      | 64 MB                                                  |
| Flash    | 16 MB NOR, GigaDevice GD25Q128                         |
| Sensor   | OmniVision OS04D10, MIPI 2 lanes, I2C bus 0, address 0x3c |
| Wi-Fi    | HiSilicon WS73V100, USB id `ffff:3733`                 |
| Ethernet | None                                                   |
| Board    | Board type string `H4-50POM-S/W/BT`, version `V1.5.1_20251104` |
| Stock U-Boot | XRS U-Boot 2022.07                                 |

You can read the board type and version from the U-Boot `printenv` output
(`boardtype`, `boardver`) on your own unit.

Build the image with the OpenIPC/builder profile
`hi3516cv6xx_lite_ruision-hq-x06`. It needs the changes in the
OpenIPC/firmware and OpenIPC/builder pull requests.

### UART

3.3 V TTL, 115200 8N1. You need a USB to TTL adapter. The console is
`ttyAMA0` under OpenIPC. After a failed stock boot the stock U-Boot
rewrites the console in the boot arguments to `ttyAMA9`, so output can
vanish. See the traps below.

### Flash layout (stock)

From the stock U-Boot `mtdparts`:

| Partition   | Offset    | Size   | Content                             |
|-------------|-----------|--------|-------------------------------------|
| uboot       | 0x000000  | 256K   | boot table, DDR parameters, U-Boot  |
| env         | 0x040000  | 64K    | U-Boot environment                  |
| rootfs      | 0x050000  | 13952K | squashfs, then a FIT kernel image   |
| data        | 0xDF0000  | 2M     | jffs2 settings                      |
| devinfo     | 0xFF0000  | 64K    | device info                         |

The stock kernel is a FIT image inside `rootfs`, at flash 0xA3E000. The
OpenIPC layout keeps this: the squashfs at 0x50000 and the FIT at
0xA3E000. The bootloader, env and devinfo partitions are never written.

### Stock U-Boot traps

- **Kernel check.** The stock `bootcmd` is `sdupgrade;load_kernel`. A
  custom rootfs fails the check in `load_kernel`. The serial log shows:

  ```
  CRC32 check failed, wanted(...) got(...).
  [ERR] rootfs check failed!
  Wrong Image Format for bootm command
  ```

  Use your own `bootcmd` (below).
- **Console rewrite.** When that check fails, U-Boot rewrites the console
  in the boot arguments to `ttyAMA9`. After a failed boot, `printenv` showed
  `console=ttyAMA9,115200` in `bootargs`, and a `saveenv` stores it. OpenIPC
  boots look silent. Keep your boot arguments in `ipcargs` with `ttyAMA0`
  and have `bootcmd` set `bootargs` from it.
- **Boot counter.** With `restart_times` in the environment above 3, U-Boot
  prints these lines and `mmc` stops working:

  ```
  MMC: [MMC] restart times 4 > 3, skip init mmc.
  [SD-UP] restart times 4 > 3, skip sdupgrade.
  ```

  Each failed boot adds one. Reset it with `setenv restart_times 0; saveenv`,
  then power cycle. The `bootcmd` below also resets it.
- **No `fw_setenv` in Linux.** The image has no `fw_env.config`, so the
  environment can only be changed from the U-Boot prompt.

### Install

You need serial access, a microSD card and a Mac or Linux computer. There
is no network flashing path because the camera has no Ethernet. Any wrong
number below can leave the camera unbootable, and only serial can recover
it.

On this U-Boot, `mmc read` and `mmc write` take the device number first:
`mmc read <dev> <addr> <blk> <cnt>`. This is the form the camera accepted.
For example `mmc read 0 0x42000000 0x2000 0x2E80` printed
`MMC read: dev # 0, block # 8192, count 11904 ... OK`. Sizes are in 512-byte
sectors.

**1. Back up first.** Put a FAT or blank microSD card in the camera. At the
U-Boot prompt, read the whole 16 MB flash into RAM and write it to the card
(0x8000 sectors = 16 MB):

```
mmc dev 0
sf probe 0
sf read 0x42000000 0 0x1000000
mmc write 0 0x42000000 0 0x8000
```

Put the card in your computer, copy the first 16 MB to a file
(`bs=1m count=16` from `/dev/rdiskN` on macOS) and compare it with a
second copy. Do not continue without a verified backup. Every restore
below comes from this file.

**2. Write the images to the SD card.** Raw, no filesystem. This erases the
card. Run `diskutil list` first and make sure `diskN` is the SD card and
not a system disk. Offsets are in MB units for `dd`:

| Image                         | SD sector | dd `seek` (MB) | Sectors  | Flash target      |
|-------------------------------|-----------|----------------|----------|-------------------|
| FIT kernel (flash 0xA30000..0xC60000, with stock bytes around the FIT) | 0 | 0 | 0x1180 (4480) | 0xA30000, 0x230000 bytes |
| squashfs rootfs (padded to 64K) | 8192    | 4              | 0x2E80 (11904) | 0x50000, 0x5D0000 bytes |
| your backup file              | 32768     | 16             | 0x8000 (32768) | restore source    |

```
diskutil unmountDisk force /dev/diskN && dd if=<fit-image> of=/dev/rdiskN bs=1m seek=0
diskutil unmountDisk force /dev/diskN && dd if=<rootfs-image> of=/dev/rdiskN bs=1m seek=4
diskutil unmountDisk force /dev/diskN && dd if=<backup> of=/dev/rdiskN bs=1m seek=16
```

Check each image against its SHA-256 before you write it.

**3. Stop U-Boot on the serial console. Read-only check first.** The FIT
magic `d0 0d fe ed` must be at flash 0xA3E000. If it is not, stop.

```
sf probe 0
sf read 0x42000000 0xA3E000 0x40
md.b 0x42000000 8
```

**4. Write the kernel (reversible), then the rootfs.**

```
mmc dev 0
mmc read 0 0x42000000 0 0x1180
sf probe 0
sf erase 0xA30000 0x230000
sf write 0x42000000 0xA30000 0x230000
mmc read 0 0x42000000 0x2000 0x2E80
sf erase 0x50000 0x5D0000
sf write 0x42000000 0x50000 0x5D0000
```

Erase lengths must be a multiple of 64K. Optionally erase the data
partition so OpenIPC starts with a clean overlay. This deletes the stock
settings (they are in your backup):

```
sf erase 0xDF0000 0x200000
```

**5. Set boot arguments and a boot command that bypasses `load_kernel`.**
`ipcargs` renames the data partition to `rootfs_data`, so OpenIPC uses it
as its jffs2 overlay:

```
setenv sensor os04d10
setenv ipcargs 'mem=44204K console=ttyAMA0,115200 clk_ignore_unused rw root=/dev/mtdblock2 rootfstype=squashfs mtdparts=sfc:256K(uboot),64K(env),13952K(rootfs),2M(rootfs_data),64K(devinfo) mmz_allocator=ot mmz_zones=anonymous,0,0x42B2B000,21332K'
setenv bootcmd 'setenv bootargs ${ipcargs}; setenv restart_times 0; saveenv; sf probe 0; sf read 0x42000000 0xA3E000 0x220000; bootm 0x42000000'
saveenv
```

These are the commands that booted the camera. The boot log then shows:

```
device 0 offset 0xa3e000, size 0x220000
SF: 2228224 bytes @ 0xa3e000 Read: OK
## Loading kernel from FIT Image at 42000000
```

The image reads the sensor name from the `sensor` U-Boot variable.

The memory values come from the stock boot arguments of this 64 MB board.
Keep them.

**Undo.** Restore the stock `bootcmd` and the stock `mtdparts`:

```
setenv bootcmd 'sdupgrade;load_kernel'
saveenv
```

Then write the stock `rootfs` partition back from the backup on the card
(sector 32768 + 0x50000/512 = 0x8280, 0x6D00 sectors):

```
mmc dev 0
mmc read 0 0x42000000 0x8280 0x6D00
sf probe 0
sf erase 0x50000 0xDA0000
sf write 0x42000000 0x50000 0xDA0000
reset
```

Because the bootloader is never overwritten, a bad image is recoverable
from serial.

### Wi-Fi (WS73)

The WS73 is a full-MAC chip on USB. It needs a platform driver that uploads
the chip firmware, then the Wi-Fi driver that creates `wlan0`, loaded in
that order. Both are built from the
[ws73v100-wifi](https://github.com/gtxaspec/ws73v100-wifi) sources against
the OpenIPC kernel, with wireless extensions switched off. The chip
firmware files come from the same driver package source. The licence of
that source is not stated, so treat it as personal use only. The kernel
needs `CONFIG_WIRELESS` and `CONFIG_CFG80211` enabled, which the default
`hi3516cv6xx` kernel config does not have. `wpa_supplicant` connects
through nl80211. Wi-Fi worked on a test image. No published image
includes it.

### Video

Video starts only when the vendor power-management module is replaced by a
small stub module. With the vendor module the board froze hard and needed a
power cycle. Without any power module, the video server does not start.
With the stub, the video server streamed H.265 2560x1440 over RTSP on a
test image.

Do not unload the vendor modules at runtime. Unloading them froze the
camera.

### Known gaps

- The device tree is the OpenIPC demonstration-board tree, not this board's
  tree. Pin assignments are not matched to this hardware.
- IR-cut, IR LEDs, status LED and audio are untested.
- Bluetooth is not used.
- `sysupgrade` and the builder upgrade URL are not set up for this layout.
  Do not use them.
- The 2 MB data partition leaves little room for the overlay.
- Free RAM is low (about 12 MB with video running).
- Wi-Fi and video were seen on a test image only, not on a
  published image.
