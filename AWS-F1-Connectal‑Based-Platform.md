This design is completely open-source, and can be found at https://github.com/acceleratedtech/ssith-aws-fpga. Below are instructions for how to use pre-built bitstreams (copied from https://github.com/DARPA-SSITH-Demonstrators/SSITH-FETT-Target/issues/356, which may be more up-to-date than this). For how to build your own bitstreams, please see the repository's own README, though you will need the relevant licenses available (for Cambridge people, use `XILINXD_LICENSE_FILE=27020@lmserv-xilinx.cl.cam.ac.uk` from within the CL network and a supported version of Vivado not newer than 2019.12; 2019.1 was used to produce the bitstreams below).

For the Connectal-based design, I have managed to produce the following AFIs that pass timing:

* GFE (called src_AWS_P2): agfi-028129ba2ca8ee549
* SRI-Cambridge (called src_AWS_P2_CHERI): agfi-0f678119e56a8deb3 (SRI/Cambridge people: agfi-00745f6147509dd80 is an experimental bitstream with sentries and medeleg legalisation for the new PTE exception codes, but no LC/SC enforcement)

Both AFIs should be public, and in both us-east-1 (where I have been working) and us-west-2.

For running these bitstreams:

1. Spin up an 18.04 F1 VM, `apt update`, `apt upgrade` and reboot[1]
2. Clone https://github.com/acceleratedtech/ssith-aws-fpga
3. Follow "Setting up development tools" in the README
4. Follow "Setting up FPGA" in the READ (aws-fpga should be cloned somewhere from https://github.com/aws/aws-fpga)
5. Follow "Install connectal and load drivers" in the README (the pre-packaged versions should be up-to-date, or you can install from source, which requires the `hw/connectal` submodule to be initialised)
6. Follow "Building and running ssith_aws_fpga on FPGA" (you will need the `src/RISCV_gdbstub` submodule initialised), taking note of the comment about compiling the right device tree

[1] The AMI has a significantly older kernel than what is currently in their archive, and currently the Connectal drivers are not compatible with the older kernel. Moreover, the first time you reboot you will have the newer kernel, so if you build any modules _before_ doing so, they will no longer work once rebooted into the new kernel. Installing the packages will auto-rebuild for newer kernels so that is no longer a problem, but you still need to be on the newer kernel.

For 6, you should also pass `--block rootfs.img` to create a VirtIO block device backed by the given raw disk image when booting a full OS. By default, you will get user-mode networking (i.e. a SLiRP-based "NAT", which notably lacks support for raw ICMP, so do not bother trying to ping across it), but you can pass `--tun tap0` to use a real TUN/TAP interface instead (see the section later). My full command line is:

```
build/ssith_aws_fpga --dtb build/devicetree.dtb --elf bbl --block rootfs.img --tun tap0
```

More recently, I have added support for loading multiple ELF files (and doing so with a proper ELF loader that supports kernels with a mix of virtual and physical addresses). This allows BBL to be configured using `--without-payload` (added upstream earlier this year by me), which then behaves in the same way as OpenSBI's fw_jump for those who know how that works. Essentially, the kernel is no longer embedded in BBL, and instead is linked and loaded at a pre-defined address (DRAM + 2 MiB on RV64, so 0xC0200000) so that BBL can just jump to it. This is far nicer for development, and is how we always boot CheriBSD on QEMU and the VCU118 (as I deliberately added a multiple file feature to netboot for this). The SRI/Cambridge files committed to SSITH-FETT-Binaries are configured in this way, so both BBL and the kernel must be provided on the command line like so:

```
build/ssith_aws_fpga --dtb build/devicetree.dtb --elf bbl --elf kernel --block rootfs.img --tun tap0
```

~Do *not* send Ctrl-C etc to the root console; the host's terminal is left in cooked mode and so that will deliver SIGINT to the host software and kill it, rather than sending a raw ^C over the emulated UART.~ As of commit 93b9cd8, ssith_aws_fpga now provides a QEMU-like experience. The terminal is put into raw mode so control sequences pass through unaffected, except for Ctrl-A, which is used as a prefix; Ctrl-A X will exit, and Ctrl-A Ctrl-A will send a Ctrl-A to the UART.

GFE-configured kernels and BBLs should work on the hardware, as the same SoC map is in use (in terms of where memory is), but of course you should make sure to include VirtIO drivers if they aren't already, otherwise you will only have a UART. I have been using the following FreeBSD kernel config based on the existing GENERIC config:

```
#NO_UNIVERSE

include "GENERIC"

ident FETT

device		virtio_random	# VirtIO Entropy device

options 	HZ=100
options 	ROOTDEVNAME=\"ufs:/dev/vtbd0\"

makeoptions 	KERNEL_LMA=0xc0200000

options 	BREAK_TO_DEBUGGER
options 	ALT_BREAK_TO_DEBUGGER
```

A few things that come to mind for troubleshooting issues:

1. Make sure to reprogram the FPGA every time, as there is no support for any kind of reset, both in terms of the FPGA itself, but also because Connectal (or the host software's use of it) can behave strangely when you run it a second time (it will sometimes allocate new sets of its "portals" because it thinks the first set are still in use, or something like that).

2. Early in development I managed to get the drivers and/or the PCI parts stuck, requiring a host reboot (which got stuck trying to shutdown until AWS timed out and hard killed the host). Since then I have always made sure to unload the kernel modules before reprogramming the FPGA and have had no such issues since. I suspect (and hope) it's no longer necessary, but if everything seems to get stuck or broken in a way that looks like it might be due to that, try unloading the modules first and seeing if that makes things more robust.

3. If you are using a CHERI AFI and FreeBSD kernel panics very early in boot, check you are using the right device tree. FreeBSD will allocate from the end of the memory region at boot, and that is reserved for our tag controller's own data, so such writes are black-holed and reads return zeroes. Our device tree decreases the end of the memory region reported to the OS accordingly.

## TUN/TAP Networking

The FETT tool has its own scripts to set something up, but this is how I have configured my machine:

1. Install `ifupdown` and add `source /etc/network/interfaces.d/*` to `/etc/network/interfaces` (and grumble about Canonical's love of NIH in using their own YAML-based netplan rather than the widely-understood ifupdown configuration format)
2. Create `/etc/network/interfaces.d/tap0` with the following contents:

```
iface tap0 inet manual 
        pre-up ip tuntap add tap0 mode tap user ubuntu
        pre-up ip addr add 10.0.2.2/24 dev tap0
        up ip link set dev tap0 up
        post-down ip link del dev tap0
```

3. Run `sudo ifup tap0` (or whatever your favourite tool is)

This won't give you NAT, DHCP, the interface will remain purely local. If you want those you can set up a bridge interface etc (which the FETT tool currently has code to do). You can, however, reach the host via 10.0.2.2 from the FPGA, provided you manually set up the interface on the FPGA with an address in 10.0.2.0/24 (I use 10.0.2.15 as it matches what you get with user-mode networking's DHCP server).

# Using GDB

Recent versions can optionally provide a GDB server to connect to. Specify the port to listen on with `--gdb-port <port>` (can be 0, in which case the port bound to will be printed) and connect with GDB using `target remote :<port>` (if your GDB does not default to riscv64 and you do not provide an ELF file on the command line, you will first need to `set architecture riscv:rv64`). You can also pass the `--start-halted` flag to not automatically resume the core after loading the ELF file(s).