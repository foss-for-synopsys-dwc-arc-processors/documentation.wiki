# Preface

This guide is tested on VDK HS38x4 2020.09. VDK itself requires nSIM Pro license.
ARC GNU toolchain 2023.03 based on uClibc-ng library is used for building a Linux kernel.

# Prerequisites

Make sure that 32-bit `libSDL` is installed:

```shell
# For RedHat/CentOS/Fedora with yum package manager
$ sudo yum install SDL.i686

# For RedHat/CentOS/Fedora with dnf package manager
$ sudo yum install SDL.i686
```

Setup an environment:

```shell
$ source <VDK-directory>/setup.sh
```

# Build Linux Kernel and Filesystem Image

Clone the latest Buildroot:

```shell
$ git clone https://git.busybox.net/buildroot
$ cd buildroot
```

Filesystem images must not be linked against Linux kernel for running on VDK. Also,
`vdk_hs38_smp` configuration file must be used for the Linux kernel. Create
a `vdk_defconfig` configuration file in `configs` directory with a correct configuration:

```shell
BR2_arcle=y
BR2_archs38=y
BR2_TOOLCHAIN_EXTERNAL=y
BR2_TOOLCHAIN_EXTERNAL_CUSTOM=y
BR2_TOOLCHAIN_EXTERNAL_DOWNLOAD=y
BR2_TOOLCHAIN_EXTERNAL_URL="https://github.com/foss-for-synopsys-dwc-arc-processors/toolchain/releases/download/arc-2023.03-release/arc_gnu_2023.03_prebuilt_uclibc_le_archs_linux_install.tar.gz"
BR2_TOOLCHAIN_EXTERNAL_LOCALE=y
BR2_TOOLCHAIN_EXTERNAL_HAS_SSP=y
BR2_TOOLCHAIN_EXTERNAL_CXX=y
BR2_TOOLCHAIN_EXTERNAL_FORTRAN=y
BR2_TOOLCHAIN_EXTERNAL_HEADERS_5_16=y
BR2_GCC_VERSION_12_X=y
BR2_LINUX_KERNEL=y
BR2_LINUX_KERNEL_DEFCONFIG="vdk_hs38_smp"
BR2_LINUX_KERNEL_VMLINUX=y
BR2_TARGET_ROOTFS_EXT2=y
```

Build images:

```shell
$ make vdk_defconfig
$ make
```

Linux kernel and filesystem images reside in `output/images` now:

```shell
$ ls output/images/
rootfs.ext2  rootfs.tar  vmlinux
```

# Running Linux on VDK

ARC HS VDK already includes Linux kernel image and root file system image.
Save old images and replace them with your newly generated files:

```shell
$ cd <VDK-directory>/skins/ARC-Linux
$ mv rootfs.ARCv2.ext2{,.orig}
$ cp <Buildroot-source-tree>/output/images/rootfs.ext2 rootfs.ARCv2.ext2
$ mv ARCv2/vmlinux_smp{,.orig}
$ cp <Buildroot-source-tree>/output/images/vmlinux ARCv2/vmlinux_smp
```