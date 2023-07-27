# Preface

It's possible to run on QEMU the same Linux images as for nSIM/HAPS. A process of building of Linux
images is completely same.

# Running a Kernel for ARC HS 3x/4x

```
$ qemu-system-arc -M virt -cpu archs -display none -nographic -monitor none -m 2G -kernel vmlinux
```

# Running a Kernel for ARC HS 5x

```
$ qemu-system-arc -M virt -cpu hs5x -M virt,ram_start=0 -m 2G \
                  -display none -nographic -monitor none -kernel loader
```

# Running a Kernel for ARC HS 6x

```
$ qemu-system-arc64 -M virt -cpu hs6x -M virt,ram_start=0 -m 2G \
                    -display none -nographic -monitor none -kernel loader
```