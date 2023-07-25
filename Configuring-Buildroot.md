# Preface

This guide contains a bunch of recipes which may be useful while building Linux kernel
for Synopsys ARC processors. Consider reading [the Buildroot user manual](https://buildroot.org/downloads/manual/manual.html) for details.

# Building in a Separate Directory

It's a good practice to build Linux images using Buildroot out of main sources tree:

```shell
$ git clone https://git.busybox.net/buildroot
$ mkdir buildroot/build
$ cd buildroot/build
$ make -C .. O=$(pwd) snps_archs38_haps_defconfig
```

Option `-C ..` points to Buildroot sources tree and `O=$(pwd)` passes an output directory's path to `make`.
Note that if you use relative paths in Buildroot configuration options, then they are relative to Buildroot's
sources tree, but not to build directory.

# Selection a Big Endian Configuration

Select this option in a configuration menu:

```
Target options -> Target Architecture -> (X) ARC (big endian)
```

# Selecting a Prebuilt Toolchain

> ℹ️ Each release of a toolchain may demand a specific set of options which must be selected/deselected manually.
> It happens, because when a custom toolchain is selected, Buildroot cannot detect toolchain's features automatically.
> Follow Buildroot's error messages for details.

By default, Buildroot builds a Linux toolchain for ARC from scratch and may use relatively old sources for tools like
GCC, Binutils, etc. If you want to use the latest available toolchain for ARC processors, then consider using
prebuilt components from [official releases page](https://github.com/foss-for-synopsys-dwc-arc-processors/toolchain/releases).

In addition to the default values, select/deselect these options for the toolchain for ARC HS3x/4x with glibc library
(2023.03 release):

```
Toolchain -> Toolchain type -> (X) External toolchain
Toolchain -> (X) Custom toolchain
Toolchain origin -> (X) Toolchain to be downloaded and installed
Toolchain URL -> https://github.com/foss-for-synopsys-dwc-arc-processors/toolchain/releases/download/arc-2023.03-release/arc_gnu_2023.03_prebuilt_glibc_le_archs_linux_install.tar.gz
External toolchain gcc version -> (X) 12.x
External toolchain kernel headers series -> (X) 5.16.x
External toolchain C library -> (X) glibc
[ ] Toolchain has RPC support?
[X] Toolchain has C++ support?
[X] Toolchain has Fortran support?
```

Additional options for the toolchain for ARC HS3x/4x with uClibc library (2023.03 release):

```
Toolchain -> Toolchain type -> (X) External toolchain
Toolchain -> (X) Custom toolchain
Toolchain origin -> (X) Toolchain to be downloaded and installed
Toolchain URL -> https://github.com/foss-for-synopsys-dwc-arc-processors/toolchain/releases/download/arc-2023.03-release/arc_gnu_2023.03_prebuilt_uclibc_le_archs_linux_install.tar.gz
External toolchain gcc version -> (X) 12.x
External toolchain kernel headers series -> (X) 5.16.x
External toolchain C library -> (X) uClibc/uClibc-ng
[X] Toolchain has locale support?
[ ] Toolchain has RPC support?
[X] Toolchain has C++ support?
[X] Toolchain has Fortran support?
```

# Selecting a Preinstalled Toolchain

A procedure is the same as for selecting a prebuilt toolchain except just one option:

```
Toolchain origin -> (X) Pre-installed toolchain
```