# RPi4 Boot Files

## Basic Boot Files

The necessary files were taken: from https://www.raspberrypi.org/documentation/configuration/boot_folder.md.
The file `bootcode.bin` is not used on the Raspberry Pi 4, because it has been
replaced by boot code in the onboard EEPROM.

### `start4.elf`

Download from: https://github.com/raspberrypi/firmware/blob/master/boot/start4.elf
These are binary blobs (firmware) that are loaded on to the VideoCore in the SoC,
which then take over the boot process.

### `fixup4.dat`

Download from: https://github.com/raspberrypi/firmware/blob/master/boot/fixup4.dat
These are linker files and are matched pairs with the `start4.elf` files listed
in the previous section.

### `bcm2711-rpi-4-b.dtb`

Download from: https://github.com/raspberrypi/firmware/blob/master/boot/bcm2711-rpi-4-b.dtb
There are various Device Tree blob files, which have the extension `.dtb`. These
contain the hardware definitions of the various models of Raspberry Pi, and are
used on boot to set up the kernel according to which Pi model is detected. If
this file is missing, U-Boot will only print garbage over UART.

### `u-boot.bin`

The final U-Boot image used in the project is https://github.com/apritzel/u-boot/tree/rpi4-eth-v3
as this version offers support for the new Gigabit Ethernet (GENET) controller
on the RPi4. The source code can be obtained with:

```bash
git clone https://github.com/apritzel/u-boot.git
cd <path/to/u-boot>
git checkout rpi4-eth-v3
```

Compile U-Boot binary for RPi4 in 64-bit mode (`aarch64-linux-gnu-`) with:

```bash
make CROSS_COMPILE=aarch64-linux-gnu- rpi_4_defconfig
make CROSS_COMPILE=aarch64-linux-gnu- -j8
```

### `config.txt`

Contains many configuration parameters for setting up the Pi. Current
configuration for 64-bit platform:

```bash
arm_64bit=1
uart_2ndstage=1
enable_uart=1
kernel=u-boot.bin
```

### Boot script

We use a boot script `boot.scr` to tell U-Boot where to get the executable from, i.e. either from the SD card itself or via TFTP.

#### SD card boot

Content of `boot.cmd`:

```bash
fatload mmc 0 0x10000000 os_image.bin
bootefi 0x10000000
```

Create `boot.scr` for 64-bit platform from `boot.cmd` file:

```bash
mkimage -A arm64 -T script -C none -n "Boot script" -d "boot.cmd" boot.scr
```

#### TFTP Boot

Content of `boot.cmd`:

```bash
setenv serverip <ip-address-of-server>
dhcp 0x10000000
bootefi 0x10000000
```

Create `boot.scr` for 64-bit platform from `boot.cmd` file:

```bash
mkimage -A arm64 -T script -C none -n "Boot script" -d "boot.cmd" boot.scr
```

## seL4 kernel image

The `boot.scr` file specifies the address the kernel image will be loaded in RAM and starts the kernel from this address. The kernel image
represents the seL4 microkernel as well as the application that runs on top of the kernel. In this project, the kernel image is called `os_image.bin`.