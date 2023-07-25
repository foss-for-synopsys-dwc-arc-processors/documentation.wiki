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