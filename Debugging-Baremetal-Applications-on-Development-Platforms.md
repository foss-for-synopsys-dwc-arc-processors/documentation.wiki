# Build Applications for HS Development Kit

Build with support of UART:

    cp <path-to-toolchain>/arc-*/lib/hsdk.x memory.x
    arc-elf32-gcc -mcpu=hs38_linux -specs=hsdk.specs main.c -o main.elf

Build without support of UART, but if you are going to use interrupts (it allows
to catch memory errors):

    cp <path-to-toolchain>/arc-*/lib/hsdk.x memory.x
    arc-elf32-gcc -mcpu=hs38_linux -specs=nosys.specs -marcv2elfx \
                  --defsym=ivtbase_addr=0x90000000 main.c -o main.elf

A simple build if you are not going to use interrupts:

    arc-elf32-gcc -mcpu=hs38_linux -specs=nosys.specs main.c -o main.elf

# Development Platforms

| Board | Core | `-specs=` | Memory map | GCC options |
| --- | --- | --- | --- | --- |
| EMSK 1 | EM4 | `emsk.specs` | `emsk1_em4.x` | `-mcpu=em4_dmips -mmpy-option=wlh5` |
| EMSK 1 | EM6 | `emsk.specs` | `emsk1_em6.x` | `-mcpu=em4_dmips -mmpy-option=wlh5` |
| EMSK 2.0 | EM5D | `emsk.specs` | `emsk2.1_em5d.x` | `-mcpu=em4 -mswap -mnorm -mmpy-option=wlh3 -mbarrel-shifter` |
| EMSK 2.0 | EM7D | `emsk.specs` | `emsk2.1_em7d.x` | `-mcpu=em4 -mswap -mnorm -mmpy-option=wlh3 -mbarrel-shifter` |
| EMSK 2.0 | EM7DFPU | `emsk.specs` | `emsk2.1_em7d.x` | `-mcpu=em4 -mswap -mnorm -mmpy-option=wlh3 -mbarrel-shifter -mfpu=fpuda_all` |
| EMSK 2.1 | EM5D | `emsk.specs` | `emsk2.1_em5d.x` | `-mcpu=em4_dmips -mmpy-option=wlh3` |
| EMSK 2.1 | EM7D | `emsk.specs` | `emsk2.1_em7d.x` | `-mcpu=em4_dmips -mmpy-option=wlh3` |
| EMSK 2.1 | EM7DFPU | `emsk.specs` | `emsk2.1_em7d.x` | `-mcpu=em4_fpuda -mmpy-option=wlh3` |
| EMSK 2.2 | EM7D | `emsk.specs` | `emsk2.2_em9d.x` | `-mcpu=em4_dmips` |
| EMSK 2.2 | EM9D | `emsk.specs` | `emsk2.2_em9d.x` | `-mcpu=em4_fpus -mfpu=fpus_all` |
| EMSK 2.2 | EM11D | `emsk.specs` | `emsk2.2_em11d.x` | `-mcpu=em4_fpuda -mfpu=fpuda_all` |
| EMSK 2.3 | EM7D | `emsk.specs` | `emsk2.2_em9d.x` | `-mcpu=em4_dmips` |
| EMSK 2.3 | EM9D | `emsk.specs` | `emsk2.2_em9d.x` | `-mcpu=em4_fpus -mfpu=fpus_all` |
| EMSK 2.3 | EM11D | `emsk.specs` | `emsk2.2_em11d.x` | `-mcpu=em4_fpuda -mfpu=fpuda_all` |
| HSDK | HS3x | `hsdk.specs` | `hsdk.x` | `-mcpu=hs38_linux` |
| HSDK 4x/4xD | HS4x/HS4xD | `hsdk.specs` | `hsdk.x` | `-mcpu=hs38_linux` |