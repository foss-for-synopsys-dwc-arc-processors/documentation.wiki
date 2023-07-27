# Preface

It's possible to run on QEMU the same Linux images as for nSIM/HAPS. A process of building of Linux
images is completely same.

# Running a Kernel for ARC HS 3x/4x

```
$ qemu-system-arc -M virt -cpu archs -display none -nographic -monitor none -m 2G -kernel vmlinux
```

# Running a Kernel for ARC HS 5x

```
$ qemu-system-arc -M virt -cpu hs5x -M virt,ram_start=0 -m 2G -display none -nographic -monitor none -kernel loader
```

# Running a Kernel for ARC HS 6x

```
$ qemu-system-arc64 -M virt -cpu hs6x -M virt,ram_start=0 -m 2G -display none -nographic -monitor none -kernel loader
```

# Networking in QEMU Using a User Level Network Interface

Firstly, it's necessary to enable `BR2_SYSTEM_DHCP` option in Buildroot configuration.
Just use `BR2_SYSTEM_DHCP=eth0` in your configuration file or use this option in a
configuration menu:

```
System configuration -> Network interface to configure through DHCP -> eth0
```

You can connect a QEMU machine to a network using a user level network interface by passing
these additional options:

```
-netdev user,id=net0 -device virtio-net-device,netdev=net0
```

You can enable port forwarding for a set of ports. Here is an example for
forwarding ports for FTP and SSH:

```
-netdev user,id=net0,hostfwd=tcp::2021-:21,hostfwd=tcp::2022-:22 -device virtio-net-device,netdev=net0
```

Here is a full command line for running QEMU with support of networking and forwarding of ports for FTP and SSH:

```
qemu-system-arc -M virt -cpu archs -m 2G -display none -nographic -monitor none -kernel vmlinux \
                -netdev user,id=net0,hostfwd=tcp::2021-:21,hostfwd=tcp::2022-:22 -device virtio-net-device,netdev=net0
```