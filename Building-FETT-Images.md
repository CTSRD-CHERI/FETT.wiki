We publish three main software images for FETT:
* A BBL image
* CheriBSD kernel
* A CheriBSD root disk image

All of these are build with [`cheribuild`](https://github.com/CTSRD-CHERI/cheribuild).  The process is as follows:

## BBL
Build a suitable BBL with the command `cheribuild bbl-feat`.  In a default configuration the built BBL will be installed in `~/cheri/output/sdk/bbl-fett/riscv64-purecap/bbl`.

## CheriBSD kernel
Built as part of the root filesystem below and installed by default at `~/cheri/output/rootfs-riscv64-purecap/boot/kernel.CHERI_FETT/kernel`

## CheriBSD root filesystem
In principle `cheribuild disk-image-fett --cheribsd/auto-var-init=zero -d` should build everything strictly required.  In practice that's a lot of things to build and that results in a disk image that does not contain `gdb`. A less automatic process breaks out the core steps (note that you will want to add `-d` to the first `cheribsd-riscv64-purecap` to get a toolchain:
```
$ cheribuild cheribsd-riscv64-purecap --cheribsd/build-fett-kernels --cheribsd/auto-var-init=zero --cheribsd/with-manpages
$ cheribuild cheribsd-riscv64-hybrid --cheribsd/auto-var-init=zero
$ cheribuild bash-riscv64-purecap
$ cheribuild gdb-riscv64-hybrid
$ cheribuild fett-zlib fett-openssl fett-sqlite fett-openssh fett-nginx fett-sqlbox fett-kcgi fett-voting fett-config
$ cheribuild disk-image-fett --clean
```
This this will result in an image and kernel suitable for booting with QEMU or on an F1 instance.  Booting in QEMU can be done with
```
$ cheribuild run-fett
```
The completed image can be found at `~/cheri/output/fett-cheribsd-riscv64-purecap.img`.  Make sure to save a copy before `run-fett` if you want to publish an image.

Note: while it looks like a bug, we gdb-riscv64-hybrid installs a hybrid `gdb` in the purecap rootfs.  We don't currently support purecap `gdb`, but the hybrid version can debug purecap binaries.

The `fett-config` and `fett-voting` targets currently require repos which are not open source.  We hope to correct this in the future.  If they are skipped a bootable image will result, but the voting system will not run and startup and configure files for FETT binaries will be missing.

### Host system specific issues
On some Ubuntu systems /usr/bin/cc confuses the FreeBSD (and thus CheriBSD) build system's attempt to determine if it is GCC or Clang.  You can work around this by first building LLVM:
```
$ cheribuild llvm
```
and then adding the following to the cheribuild command line when invoking `cheribsd-*` and `disk-image-*` targets:
```
$ --clang-path=~/cheri/build/llvm-project-build/bin/clang --clang++-path=~/cheri/build/llvm-project-build/bin/clang++ --clang-cpp-path=~/cheri/build/llvm-project-build/bin/clang-cpp
```

# Publishing images
We've typically distributed BBL and kernels uncompressed as they aren't enormous. File system images exceed 2GiB and compress fairly well.  For best performance, the ZStandard compression algorithm is recommended.  When simply transferring from one system to another the default compression level is a good compromise.  For storage and use by many, `zstd -7` is a decent choice.