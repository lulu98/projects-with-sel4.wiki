This tutorial gives a step-by-step guide on how to setup a proper development
environment and get started with our seL4-/CAmkES-based OS framework.

## Development with QEMU

QEMU is a system emulator that can emulate a full system, e.g. a `Xilinx ZCU102`
board. Using QEMU allows developers to develop without the need for physical
hardware, while still being able to use real-world data for testing.  

The `Zynq 7000` ARM-based SoC family is one of the better supported QEMU
emulation platforms. We use this QEMU emulation platform as a reference board to
rapidly test our applications during development in case no hardware is available.

### `hello-world` app on `zynq7000`

**Build Instructions:**

1. Adapt the following lines in `.../src/build.sh` script:

```bash
BUILD_APPS_PLATFORMS=(
    "hello-world zynq7000"
)
```

This tells the build system to build the `hello-world` application for the `zynq7000` platform.

2. Build the application:

```bash
./build.sh
```

**Execute instructions:**

```bash
cd .../src/build_hello-world_zynq7000
./simulate
```

**Expected Output:**

```bash
1  ./simulate: qemu-system-arm -machine xilinx-zynq-a9  -nographic -serial null -serial mon:stdio -m size=1024M  -kernel images/capdl-loader-image-arm-zynq7000 
2  ELF-loader started on CPU: ARM Ltd. Cortex-A9 r3p0
3    paddr=[564000..78c6bf]
4  No DTB passed in from boot loader.
5  Looking for DTB in CPIO archive...found at 67aee4.
6  Loaded DTB from 67aee4.
7     paddr=[3c000..3efff]
8  ELF-loading image 'kernel' to 0
9    paddr=[0..3bfff]
10   vaddr=[e0000000..e003bfff]
11   virt_entry=e0000000
12 ELF-loading image 'capdl-loader' to 3f000
13   paddr=[3f000..167fff]
14   vaddr=[10000..138fff]
15   virt_entry=187f8
16 Enabling MMU and paging
17 Bootstrapping kernel
18 Warning: Could not infer GIC interrupt target ID, assuming 0.
19 available phys memory regions: 1
20   [0..40000000]
21 reserved virt address space regions: 4
22   [e0000000..e003c000]
23   [e003c000..e003ee47]
24   [e003f000..e0168000]
25   [ff000000..ff100000]
26 Booting all finished, dropped to user space
27 Hello CAmkES World
```

Explanation to output:
- Line 1: The `simulate` script auto-generates a QEMU command as stated in this line. A short explanation: We use the ARM version of QEMU (`qemu-system-arm`) and specify to use the emulated machine `Xilinx Zynq Platform Baseboard for Cortex-A9` (`-machine xilinx-zynq-a9`) and further instruct the guest to have 1GiB (`-m size=1024M`) of RAM. Furthermore, QEMU shall use the terminal window and output on the current console (`-nographic -serial null -serial mon:stdio`). The seL4/CAmkES kernel-/user-space binary `images/capdl-loader-image-arm-zynq7000` is specified as the kernel image (`-kernel images/capdl-loader-image-arm-zynq7000`). For x86 platforms the kernel (passed with `-kernel`) and CapDL loader image (passed with `-initrd`) are separate binaries. For more information about QEMU, consult the [official wiki](https://wiki.qemu.org/Main_Page) or the man pages.
- Line 2-16: The `elfloader` is responsible for preparing the hardware for seL4
on ARM and RISC-V. It loads the kernel and user image (capdl loader) from an
embedded CPIO archive, initialises secondary cores (if SMP is enabled), and sets
up an initial set of page tables together with the MMU for the kernel.
- Line 17-26: seL4 microkernel initialization
- not shown: CapDL loader (root task = first user-space process/thread) output
(can be turned on through compiler flag) -> sets up user space processes, e.g.
our `hello-world` application
- Line 27: output of `hello-world` application

If you want to learn more about the seL4 microkernel, the CapDL loader and
CAmkES, refer to the following pointers:
- [seL4 documentation](https://docs.sel4.systems/)
- [seL4 whitepaper](https://sel4.systems/About/seL4-whitepaper.pdf)
- [CAmkES tutorial](https://github.com/seL4/camkes-tool/blob/master/docs/index.md)
- [CapDL](https://docs.sel4.systems/projects/capdl/)

### `printer` app on `zynq7000`

**Build Instructions:**

1. Adapt the following lines in `.../src/build.sh` script:

```bash
BUILD_APPS_PLATFORMS=(
    "printer zynq7000"
)
```

This tells the build system to build the `printer` application for the `zynq7000` platform.

2. Build the application:

```bash
./build.sh
```

**Execute instructions:**

```bash
cd .../src/build_printer_zynq7000
./simulate
```

**Expected Output:**

```bash
1  ./simulate: qemu-system-arm -machine xilinx-zynq-a9  -nographic -serial null -serial mon:stdio -m size=1024M  -kernel images/capdl-loader-image-arm-zynq7000 
2  ELF-loader started on CPU: ARM Ltd. Cortex-A9 r3p0
3    paddr=[564000..78c6bf]
4  No DTB passed in from boot loader.
5  Looking for DTB in CPIO archive...found at 67aee4.
6  Loaded DTB from 67aee4.
7     paddr=[3c000..3efff]
8  ELF-loading image 'kernel' to 0
9    paddr=[0..3bfff]
10   vaddr=[e0000000..e003bfff]
11   virt_entry=e0000000
12 ELF-loading image 'capdl-loader' to 3f000
13   paddr=[3f000..167fff]
14   vaddr=[10000..138fff]
15   virt_entry=187f8
16 Enabling MMU and paging
17 Bootstrapping kernel
18 Warning: Could not infer GIC interrupt target ID, assuming 0.
19 available phys memory regions: 1
20   [0..40000000]
21 reserved virt address space regions: 4
22   [e0000000..e003c000]
23   [e003c000..e003ee47]
24   [e003f000..e0168000]
25   [ff000000..ff100000]
26 Booting all finished, dropped to user space
27 Component printer saying: My message.
28 Component printer saying: My message.
29 Component printer saying: My message.
30 ...
```

Explanation to output:
- Line 1-26: See explanation for `hello-world` application.
- Line 27-30: output of `printer` application

## Development with Hardware Board

Now we finally come to the fun part of the tutorial and use the actual hardware. Due to availability and general support in the seL4 microkernel itself, I chose to use the Raspberry Pi 4 Model B, abbreviated with `RPi4`. Although QEMU is nice, if there is no emulation available for a specific board, sooner or later you have to work with the actual hardware. The following text should provide a step-by-step guide to get acquainted with the hardware and help you to setup an efficient working environment.

### Equipment (Prerequisites)

To continue with the tutorial, you need at minimum the following hardware components:

- laptop or desktop PC
- Raspberry Pi 4 Model B
- microSD card
- RJ45/Ethernet cable
- USB-to-UART adapter (e.g. CP2102)
- power cable

### (High-Level) Hardware Setup

![hardware_setup](https://github.com/lulu98/projects-with-sel4/assets/38331955/c4e19769-60b7-4a90-a017-9c45c6461309)

- `Laptop/PC`: Development host
- `RPi4`: Raspberry Pi 4 Model B hardware board (target machine).
- `CP2102`: The CP2102 USB-to-TTL adapter is used for console output through UART.
- `RJ45`: Ethernet cable that connects PC with hardware board to exchange files over TFTP/DHCP.
- `USB-C`: connect to power outlet in the wall or simply plug the cable into an ordinary USB port on the PC to power up the board
- `µSD`: microSD card slot -> insert an SD card that stores important (boot) files in non-volatile flash memory

### Console

A good idea when starting to prepare a development setup for a specific hardware board is to test whether the board can write on the local console. Without any textual output, it is almost impossible to work with an embedded board. This steps help to verify whether the console works for the RPi4.

**Hardware Setup:**

The RPi4 has in total 40 GPIO pins that allows external peripherals to interface with the processor. A console is implemented through the UART pins (`GPIO 14 (TXD)`,`GPIO 15 (RXD)`) of the RPi4 as can be seen in the following graphic taken from [here](https://learn.sparkfun.com/tutorials/introduction-to-the-raspberry-pi-gpio-and-physical-computing/gpio-pins-overview):

![image](https://github.com/lulu98/projects-with-sel4/assets/38331955/6f92abbe-d750-466e-be22-a7ba78cb7866)

I use the CP2102 USB-to-TTL converter to provide a console for the RPi4. Other similar adapters can also be used, but the general idea is the same for all of these adapters. More information on how to connect this specific helper circuit to the RPi4 can be found under [this link](https://www.seeedstudio.com/blog/2020/07/08/how-to-use-a-cp2102-usb-to-serial-converter-to-log-in-to-your-raspberry-pi-m/). For good measure, I also included the most relevant graphic below:

![image](https://github.com/lulu98/projects-with-sel4/assets/38331955/16d18c2f-3478-401e-bf92-0afe0f522a0f)

What is important to understand is that we connect the data lines (`RX`,`TX`) and the ground pin (`GND`) with the corresponding GPIO pins on the RPi4 (beware: `RX` and `TX` lines cross). The USB end of the CP2102 can be hooked into an ordinary USB port on the PC. If everything was hooked up properly, we should now be able to receive console output from the RPi4 on a local terminal window on the PC.

**Console Test:**

To verify the console setup, we quickly test whether everything is working properly. We use the `picocom` utility as terminal emulation program to provide a console for our target board. When hooking the CP2102 USB-to-TTL adapter up as described between the PC and the RPi4, you should be able to see the following output when executing the `picocom` command:

```bash
$ sudo picocom -b 115200 /dev/ttyUSB0
picocom v3.1

port is        : /dev/ttyUSB0
flowcontrol    : none
baudrate is    : 115200
parity is      : none
databits are   : 8
stopbits are   : 1
escape is      : C-a
local echo is  : no
noinit is      : no
noreset is     : no
hangup is      : no
nolock is      : no
send_cmd is    : sz -vv
receive_cmd is : rz -vv -E
imap is        : 
omap is        : 
emap is        : crcrlf,delbs,
logfile is     : none
initstring     : none
exit_after is  : not set
exit is        : no

Type [C-a] [C-h] to see available commands
Terminal ready
```

This is the normal `picocom` welcome screen. If you would power up the board in the current state by plugging in the power cord, the board would not print any output. The RPi4 board requires several boot files on a flash device, e.g. a microSD card.

**(micro)SD card preparation:**

Modern laptops/PCs typically have a microSD card slot, where our microSD card can be inserted. Before being able to boot the RPi4, we first need to properly prepare the microSD card:

1. Formatting the microSD card: The first step in preparing the microSD card is to wipe/erase all existing data from the flash device and format the card as a `FAT32` partition. The `gparted` utility is a common Linux tool to format a flash device through a GUI. 

2. Flashing the microSD card: The next step is to copy the required files to the microSD card.

**Boot Files:**

TODO: simply load boot files on SD card

**U-Boot:**

TODO:

### `hello-world` app on `rpi4`

**Build Instructions:**

1. Adapt the following lines in `.../src/build.sh` script:

```bash
BUILD_APPS_PLATFORMS=(
    "hello-world rpi4"
)
```

This tells the build system to build the `hello-world` application for the `rpi4` platform.

2. Build the application:

```bash
./build.sh
```

#### SD Boot

TODO: describe how SD card boot manual and with automate script

**Preparation:**

#### TFTP Boot

TODO: describe advantage, explain DHCP/TFTP setup, do manual work-through, then automated script

**Hardware Setup:**

**Preparation:**

## Summary

TODO: have done both virtualized and RPi4, normal SD card boot, TFTP boot
