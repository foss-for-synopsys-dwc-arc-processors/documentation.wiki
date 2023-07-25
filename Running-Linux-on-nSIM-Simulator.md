# Prerequisites

Clone a repository and create a build directory:

```shell
$ Clone the latest Buildroot
$ git clone https://git.busybox.net/buildroot

# ... or use a custom repository for support of ARCv3 targets
$ https://github.com/foss-for-synopsys-dwc-arc-processors/buildroot

# Create a build directory
$ mkdir buildroot/build
$ cd buildroot/build
```

In this guide we suppose that a toolchain is preinstalled in `/tools/toolchains`. Also,
only a limited set of all available toolchains is considered. All releases may be downloaded
from [the official releases page](https://github.com/foss-for-synopsys-dwc-arc-processors/toolchain/releases).
Here is a table of toolchains, which are used in this guide:

| ARC processors family | Standard library | Toolchain's installation path |
| --- | --- | --- |
| ARC HS 6x | glibc | `/tools/toolchains/arc64-linux-gnu` |
| ARC HS 5x | uClibc-ng | `/tools/toolchains/arc32-linux-uclibc` |
| ARC HS 3x/4x | glibc | `/tools/toolchains/arc-linux-gnu` |
| ARC 700 | uClibc-ng | `/tools/toolchains/arc700-linux-uclibc` |

Ensure, that y

# Building and Running a Kernel for ARC HS 3x/4x with glibc

We a going to use the latest Synopsys' development branch of the Linux kernel.
Also, we choose `hasp_hs` configuration file for the Linux kernel - it corresponds to
a single core (UP) configuration. Save a custom configuration file in `build/defconfig`:

```shell
BR2_arcle=y
BR2_archs38=y
BR2_TOOLCHAIN_EXTERNAL=y
BR2_TOOLCHAIN_EXTERNAL_CUSTOM=y
BR2_TOOLCHAIN_EXTERNAL_PATH="/tools/toolchains/arc-linux-gnu"
BR2_TOOLCHAIN_EXTERNAL_HEADERS_5_16=y
BR2_TOOLCHAIN_EXTERNAL_CUSTOM_GLIBC=y
# BR2_TOOLCHAIN_EXTERNAL_INET_RPC is not set
BR2_TOOLCHAIN_EXTERNAL_CXX=y
BR2_TOOLCHAIN_EXTERNAL_FORTRAN=y
BR2_LINUX_KERNEL=y
BR2_LINUX_KERNEL_CUSTOM_GIT=y
BR2_LINUX_KERNEL_CUSTOM_REPO_URL="https://github.com/foss-for-synopsys-dwc-arc-processors/linux"
BR2_LINUX_KERNEL_CUSTOM_REPO_VERSION="arc64"
BR2_LINUX_KERNEL_DEFCONFIG="haps_hs"
BR2_LINUX_KERNEL_VMLINUX=y
BR2_TARGET_ROOTFS_INITRAMFS=y
```

Build a Linux image:

```shell
$ make -C .. O=$(pwd) defconfig DEFCONFIG=build/defconfig
$ make
```