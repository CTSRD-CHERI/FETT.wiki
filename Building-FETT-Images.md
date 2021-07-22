We publish three main software images for FETT:
* A BBL image
* CheriBSD kernel
* A CheriBSD root disk image

All of these are build with [`cheribuild`](https://github.com/CTSRD-CHERI/cheribuild).  The process is as follows:

## BBL
Build a suitable BBL with the command `cheribuild bbl-fett`.  In a default configuration the built BBL will be installed in `~/cheri/output/sdk/bbl-fett/riscv64-purecap/bbl`.

## CheriBSD kernel
Built as part of the root filesystem below and installed by default at `~/cheri/output/rootfs-fett-init-zero-riscv64-purecap/boot/kernel.CHERI_FETT/kernel`

## CheriBSD root filesystem
Ideally we'd have a single target, but due to gdb being hybrid, the first two steps must be performed before the others. The three between `cheribsd-fett-riscv64-hybrid` and `disk-image-fett` may be combined into a single command. To build pure capability kernels, add `--cheribsd-fett/pure-cap-kernel` to the first command line.  Likewise, to support temporal safety, add `--cheribsd-fett/caprevoke-kernel`.
```
$ cheribuild cheribsd-fett
$ cheribuild cheribsd-riscv64-hybrid
$ cheribuild kgdb-riscv64-hybrid
$ cheribuild fett-bash
$ cheribuild fett-zlib fett-openssl fett-sqlite fett-openssh fett-nginx fett-openradtool fett-sqlbox fett-kcgi fett-voting fett-config
$ cheribuild disk-image-fett
```
This this will result in an image and kernel suitable for booting with QEMU or on an F1 instance.  Booting in QEMU can be done with
```
$ cheribuild run-fett
```
The completed image can be found at `~/cheri/output/fett-cheribsd-riscv64-purecap.img`.  Make sure to save a copy before `run-fett` if you want to publish an image.

Note: while it looks like a bug, `kgdb-riscv64-hybrid` installs a hybrid `kgdb` and `gdb` in the purecap rootfs.  We don't currently support purecap `gdb`, but the hybrid version can debug purecap binaries. If building on an non-FreeBSD system, it will be necessary to use the `gdb-riscv64-hybrid` target instead as `kgdb` does not build without some FreeBSD headers.

The `fett-config` and `fett-voting` targets currently require repos which are not open source.  We hope to correct this in the future.  If they are skipped a bootable image will result, but the voting system will not run and startup and configure files for FETT binaries will be missing.

### Host system specific issues
#### Unable to find `makefs`
Sometimes `cheribuild` can't find the `makefs` command when building disk images. You can work around this putting something like the following in the environment (you can search the `~/cheri/build` directory for `makefs` installed under `.../tmp/usr/sbin/` as it will be built for the host):
```
MAKEFS_CMD=/home/USERNAME/git/cheri/build/cheribsd-fett-init-zero-riscv64-purecap-build/home/USERNAME/cheri/cheribsd/riscv.riscv64c/tmp/usr/sbin/makefs
```
#### Ubuntu `/usr/bin/cc`
On some Ubuntu systems /usr/bin/cc confuses the FreeBSD (and thus CheriBSD) build system's attempt to determine if it is GCC or Clang.  You can work around this by first building LLVM:
```
$ cheribuild llvm
```
and then adding the following to the cheribuild command line when invoking `cheribsd-*` and `disk-image-*` targets:
```
$ --clang-path=~/cheri/build/llvm-project-build/bin/clang --clang++-path=~/cheri/build/llvm-project-build/bin/clang++ --clang-cpp-path=~/cheri/build/llvm-project-build/bin/clang-cpp
```

# Publishing images
We've typically distributed BBL and kernels uncompressed as they aren't enormous. File system images are currently 10GiB with about 2GiB of contents and compress extremely well.  For best performance, the ZStandard compression algorithm is recommended.  When simply transferring from one system to another the default compression level is a good compromise.  For storage and use by many, `zstd -7` is a decent choice.