| Board | CPU | `-specs=` | Memory map | GCC options |
| --- | --- | --- | --- | --- |
| EMSK 1 | EM4 | `emsk.specs` | `emsk1_em4.x` | `-mcpu=em4_dmips -mmpy-option=wlh5` |
| EMSK 1 | EM6 | `emsk.specs` | `emsk1_em6.x` | `-mcpu=em4_dmips -mmpy-option=wlh5` |
| EMSK 2.0 | EM5D | `emsk.specs` | `emsk2.1_em5d.x` | `-mcpu=em4 -mswap -mnorm -mmpy-option=wlh3 -mbarrel-shifter` |
| EMSK 2.0 | EM7D | `emsk.specs` | `emsk2.1_em7d.x` | `-mcpu=em4 -mswap -mnorm -mmpy-option=wlh3 -mbarrel-shifter` |
| EMSK 2.0 | EM7D + FPU | `emsk.specs` | `emsk2.1_em7d.x` | `-mcpu=em4 -mswap -mnorm -mmpy-option=wlh3 -mbarrel-shifter -mfpu=fpuda_all` |