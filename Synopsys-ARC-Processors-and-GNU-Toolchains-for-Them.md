# Synopsys ARC Processors

Synopsys ARC processors are represented by three generations of Instruction Set Architectures (ISA).
Each ISA consists of one or more processor families with different microarchitectures. All cores may be
configured to support little or big endianness. All families except ARC EM family may be configured to support
running complex operation systems like Linux. Some of them are listed here:

1. ARCv1 ISA:

    * [ARC 600 Processor Family of 32-bit cores](https://www.synopsys.com/designware-ip/processor-solutions/arc-600-family.html)
    * [ARC 700 Processor Family of 32-bit cores](https://www.synopsys.com/designware-ip/processor-solutions/arc-700-family.html)

2. ARCv2 ISA:

    * [ARC EM Processor Family of 32-bit cores](https://www.synopsys.com/designware-ip/processor-solutions/arc-em-family.html)
    * [ARC HS Processor Family of 32-bit cores (HS3x, HS4x, HS4xD)](https://www.synopsys.com/designware-ip/processor-solutions/arc-hs-family.html)

3. ARCv3 ISA:

    * [ARC HS Processor Family of 32-bit cores (HS5x, HS5xD)](https://www.synopsys.com/dw/ipdir.php?ds=arc-HS5x-processors)
    * [ARC HS Processor Family of 64-bit cores (HS6x)](https://www.synopsys.com/dw/ipdir.php?ds=arc-HS5x-processors)

You can find programmer's reference manuals and datasheets for each core on corresponding web pages.

# Toolchains for Baremetal Targets

GNU toolchains for ARC processors consist of GCC, Binutils and GDB. [Newlib](https://sourceware.org/newlib/) standard library is used for building baremetal applications. This table depicts which GCC driver should be used depending on ISA:

| ISA    | Driver/Triplet |
|--------|----------------|
| ARCv1  | `arc-elf32-gcc`|
| ARCv2  | `arc-elf32-gcc`|
| ARCv3  | `arc64-elf-gcc`|

In addition to the common options, GCC also supports a set of `-m<value>` target specific options. Each of them
configures a particular feature or an extension. For example, `-mno-code-density` option disables generating code
density instructions.

`-mcpu=<core>` selects a particular ISA and CPU family and enables/disables a set of other `-m` options.
Each `-mcpu` value leads to linking with a prebuilt library which corresponds to this particular
`-mcpu=<value>` and is built using this `-mcpu=<value>`.

For example, option combination `-mcpu=em4 -mno-code-density` will generate code that doesn't
use code density instructions, however it will be linked with standard library that has been built
with just `-mcpu=em4`, which uses code density instructions - therefore a final application still may
use code density instructions.

## Values of `-mcpu` for ARC HS Family

| `-mcpu=`     | `-mdiv-rem` | `-matomic` | `-mll64` | `-mmpy-option=` | `-mfpu=`   |
| ------------ | ----------- | ---------- | -------- | --------------- | ---------- |
| `hs`         |             | Y          |          |                 |            |
| `hs34`       |             | Y          |          | `mpy`           |            |
| `archs`      | Y           | Y          | Y        | `mpy`           |            |
| `hs38`       | Y           | Y          | Y        | `plus_qmacw`    |            |
| `hs4x`       | Y           | Y          | Y        | `plus_qmacw`    |            |
| `hs4xd`      | Y           | Y          | Y        | `plus_qmacw`    |            |
| `hs38_linux` | Y           | Y          | Y        | `plus_qmacw`    | `fpud_all` |

## Values of `-mcpu` for ARC EM Family

| `-mcpu`    | `-mcode-density` | `-mnorm` | `-mswap` | `-mbarrel-shifter` | `-mdiv-rem` | `-mmpy-option=` | `-mfpu=` | `-mrf16` |
| ---------- | ---------------- | -------- | -------- | ------------------ | ----------- | --------------- | -------- | -------- |
| `em`       |                  |          |          |                    |             |                 |          |          |
| `em_mini`  |                  |          |          |                    |             |                 |          | Y        |
| `em4`      | Y                |          |          |                    |             |                 |          | Y        |
| `arcem`    | Y                |          |          | Y                  |             | `wlh1`          |          | Y        |
| `em4_dmips`| Y                | Y        | Y        | Y                  | Y           | `wlh1`          |          | Y        |
| `em4_fpus` | Y                | Y        | Y        | Y                  | Y           | `wlh1`          | `fpus`   | Y        |
| `em4_fpuda`| Y                | Y        | Y        | Y                  | Y           | `wlh1`          | `fpuda`  | Y        |
