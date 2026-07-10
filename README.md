# ARM Cortex-M0 DesignStart Evaluation FPGA 项目

## 项目概述

本项目是基于 **ARM Cortex-M0 DesignStart r2p0-00rel0** 处理器的 FPGA 评估系统，目标平台为 **V2M-MPS2** FPGA 开发板。项目包含完整的硬件 RTL 设计（Verilog）、软件例程、CMSIS 驱动以及 Quartus 综合脚本，旨在提供一个完整的 SoC 参考设计。

- **处理器**: ARM Cortex-M0 DesignStart (r2p0)
- **目标板**: V2M-MPS2 (Rev C)
- **FPGA 型号**: Altera Cyclone V (基于 Quartus 编译脚本)
- **应用笔记**: AN387
- **版本**: Build 03, Rev 03

---

## 目录结构

```
├── RevC/                          # Rev C 板级 FPGA 顶层设计
│   └── SMM_M0DS/
│       ├── fpga_top/verilog/      # 顶层 RTL 代码
│       └── synthesis/             # Quartus 综合与仿真脚本
├── cores/                         # Cortex-M0 DesignStart 处理器核 RTL
│   └── cortexm0_designstart_r2p0/
│       └── logical/
│           └── cortexm0_integration/verilog/
├── logical/                       # CMSDK 外设 IP 库 (AHB/APB)
│   ├── cmsdk_ahb_*               # AHB 总线外设
│   ├── cmsdk_apb_*               # APB 总线外设
│   ├── cmsdk_mcu_mtx4x2/         # 4x2 总线矩阵
│   ├── cmsdk_debug_tester/       # 调试测试器
│   └── models/                   # 行为模型 (存储器、时钟门控、协议检查器)
├── smm_common/verilog/            # 板级专用外设 (FPGA 特定)
│   ├── fpga/                     # FPGA 专用模块 (PLL, SRAM, VGA, I/O 等)
│   ├── apb_i2s/                  # I2S 音频接口
│   ├── pl022_ssp/                # SSP (同步串行端口) PL022
│   ├── spi2apb3/                 # SPI 转 APB3 桥接
│   ├── vga_edk/                  # VGA 显示控制器
│   ├── cxapbasyncbridge/         # APB 异步桥接 (CDC)
│   └── ds703_scc_r0p3/           # 系统配置控制器 (SCC)
├── software/                      # 软件 (固件、驱动、演示)
│   ├── cmsis/                    # CMSIS 标准 (Cortex-M0 内核头文件)
│   ├── common/                   # 通用软件
│   │   ├── bootloader/           # 启动加载器
│   │   ├── demos/                # 外设演示程序
│   │   ├── dhry/                 # Dhrystone 基准测试
│   │   ├── fpga_defs/            # FPGA 定义 (I2S, V2MM1)
│   │   ├── retarget/             # printf 重定向 (UART)
│   │   ├── scripts/              # 链接脚本
│   │   └── validation/           # 外设验证测试
│   └── debug_tester/             # 调试测试器固件
├── documentation/                 # 用户手册 PDF
├── Recovery/                      # 恢复文件 (bitstream、固件、配置)
│   ├── MB/                       # MPS2 主板配置
│   └── SOFTWARE/                 # 固件镜像
├── README.md
└── LICENSE
```

---

## 1. 硬件设计 (RevC)

### 1.1 顶层模块

| 文件 | 模块 | 功能 |
|------|------|------|
| `fpga_top.v` | `fpga_top` | FPGA 顶层，例化 PLL、复位同步、系统模块、ZBT SRAM 控制器 |
| `fpga_system.v` | `fpga_system` | 系统级集成，包含 Cortex-M0 子系统、FPGA 专用外设、VGA、I2S、SSP 等 |
| `user_partition.v` | `user_partition` | 用户可配置分区，包含 CPU 参数、存储器类型、外设选择 |
| `cmsdk_mcu_system.v` | `cmsdk_mcu_system` | MCU 系统核心，集成 Cortex-M0 处理器、总线矩阵、存储器、外设 |
| `cmsdk_mcu_defs.v` | — | 系统配置宏定义 (CPU 选择、DMA、MTB、IOP 等) |
| `fpga_options_defs.v` | — | FPGA 设计选项 (Rev C、PSRAM、VGA、BlockRAM) |
| `cmsdk_mcu_addr_decode.v` | `cmsdk_mcu_addr_decode` | AHB 地址译码，生成各外设 HSEL 选择信号 |
| `cmsdk_mcu_sysctrl.v` | `cmsdk_mcu_sysctrl` | 系统控制器 (REMAP、PMU、复位信息) |
| `cmsdk_mcu_stclkctrl.v` | `cmsdk_mcu_stclkctrl` | SysTick 时钟控制与校准 |
| `cmsdk_ahb_cs_rom_table.v` | `cmsdk_ahb_cs_rom_table` | CoreSight ROM Table (4 入口，含 CID/PID) |

### 1.2 存储器映射

| 地址范围 | 大小 | 描述 |
|----------|------|------|
| `0x0000_0000` - `0x0000_FFFF` | 64 KB | Flash / Boot 固件 (REMAP 后) |
| `0x0100_0000` - `0x0100_FFFF` | 64 KB | Boot 加载器 (BootROM) |
| `0x2000_0000` - `0x207F_FFFF` | 8 MB | SRAM (ZBT SRAM) |
| `0x4000_0000` - `0x4000_FFFF` | 64 KB | APB 子系统外设 |
| `0x4001_0000` - `0x4001_FFFF` | 64 KB | AHB 外设 (GPIO) |
| `0xF000_0000` - `0xF000_0FFF` | 4 KB | System ROM Table (CoreSight) |

### 1.3 中断向量

| 中断号 | 外设 |
|--------|------|
| 0 | UART0 RX |
| 1 | UART0 TX |
| 2 | UART1 RX |
| 3 | UART1 TX |
| 4 | UART2 RX |
| 5 | UART2 TX |
| 6 | PORT0_ALL / UART3 RX |
| 7 | PORT1_ALL / UART3 TX |
| 8 | Timer0 |
| 9 | Timer1 |
| 10 | Dual Timer |
| 11 | SPI (综合) |
| 12 | UART 溢出 (综合) |
| 13 | Ethernet |
| 14 | I2S 音频 |
| 15 | DMA / 触摸屏 |
| 16-31 | GPIO 独立引脚中断 (PORT0_0 ~ PORT0_15) |

---

## 2. CMSDK 外设 IP 库 (logical/)

### 2.1 AHB 总线组件

| 模块 | 文件 | 功能 |
|------|------|------|
| `cmsdk_ahb_busmatrix` | `cmsdk_ahb_busmatrix.v` | 可配置 AHB 总线矩阵 (支持 burst、固定/轮询仲裁) |
| `cmsdk_ahb_busmatrix_lite` | `cmsdk_ahb_busmatrix_lite.v` | AHB Lite 总线矩阵 |
| `cmsdk_ahb_master_mux` | `cmsdk_ahb_master_mux.v` | AHB 主设备多路复用器 |
| `cmsdk_ahb_slave_mux` | `cmsdk_ahb_slave_mux.v` | AHB 从设备多路复用器 |
| `cmsdk_ahb_default_slave` | `cmsdk_ahb_default_slave.v` | AHB 默认从设备 (处理未映射地址) |
| `cmsdk_ahb_timeout_mon` | `cmsdk_ahb_timeout_mon.v` | AHB 超时监视器 |
| `cmsdk_ahb_bitband` | `cmsdk_ahb_bitband.v` | Bit-band 地址映射 |

### 2.2 AHB 外设

| 模块 | 文件 | 功能 |
|------|------|------|
| `cmsdk_ahb_gpio` | `cmsdk_ahb_gpio.v` | AHB GPIO 控制器 |
| `cmsdk_ahb_eg_slave` | `cmsdk_ahb_eg_slave.v` | AHB 示例从设备 (含寄存器接口) |
| `cmsdk_ahb_to_iop` | `cmsdk_ahb_to_iop.v` | AHB 转 IOP (I/O 端口) 桥接 |

### 2.3 AHB 存储器接口

| 模块 | 文件 | 功能 |
|------|------|------|
| `cmsdk_ahb_to_sram` | `cmsdk_ahb_to_sram.v` | AHB 转 SRAM 控制器 |
| `cmsdk_ahb_to_flash16` | `cmsdk_ahb_to_flash16.v` | AHB 转 16-bit Flash 控制器 |
| `cmsdk_ahb_to_flash32` | `cmsdk_ahb_to_flash32.v` | AHB 转 32-bit Flash 控制器 |
| `cmsdk_ahb_to_extmem16` | `cmsdk_ahb_to_extmem16.v` | AHB 转 16-bit 外部异步存储器 |
| `cmsdk_ahb_upsizer64` | `cmsdk_ahb_upsizer64.v` | 64 位升位宽转换器 |
| `cmsdk_ahb_downsizer64` | `cmsdk_ahb_downsizer64.v` | 64 位降位宽转换器 |

### 2.4 AHB 时钟域桥接

| 模块 | 功能 |
|------|------|
| `cmsdk_ahb_to_ahb_sync` | 同步 AHB 到 AHB 桥接 |
| `cmsdk_ahb_to_ahb_sync_up` | 同步升频 AHB 桥接 |
| `cmsdk_ahb_to_ahb_sync_down` | 同步降频 AHB 桥接 (含错误取消) |
| `cmsdk_ahb_to_ahb_apb_async` | 异步 AHB/APB 桥接 (含 CDC 同步器) |
| `cmsdk_ahb_to_apb` | AHB 到 APB 桥接 |
| `cmsdk_ahb_to_apb_async` | 异步 AHB 到 APB 桥接 |

### 2.5 APB 外设

| 模块 | 文件 | 功能 |
|------|------|------|
| `cmsdk_apb_uart` | `cmsdk_apb_uart.v` | APB UART 控制器 |
| `cmsdk_apb_timer` | `cmsdk_apb_timer.v` | APB 定时器 |
| `cmsdk_apb_dualtimers` | `cmsdk_apb_dualtimers.v` | APB 双定时器 (含帧计数) |
| `cmsdk_apb_watchdog` | `cmsdk_apb_watchdog.v` | APB 看门狗 (含帧计数) |
| `cmsdk_apb_gpio` | (通过 AHB GPIO) | 无独立 APB GPIO 版本 |
| `cmsdk_apb_slave_mux` | `cmsdk_apb_slave_mux.v` | APB 从设备多路复用器 |
| `cmsdk_apb_timeout_mon` | `cmsdk_apb_timeout_mon.v` | APB 超时监视器 |
| `cmsdk_apb_subsystem` | `cmsdk_apb_subsystem.v` | APB 子系统集成 |
| `cmsdk_apb3_eg_slave` | `cmsdk_apb3_eg_slave.v` | APB3 示例从设备 |
| `cmsdk_apb4_eg_slave` | `cmsdk_apb4_eg_slave.v` | APB4 示例从设备 |

### 2.6 总线矩阵 (4x2)

| 模块 | 文件 | 功能 |
|------|------|------|
| `cmsdk_mcu_mtx4x2` | `cmsdk_mcu_mtx4x2.v` | 4 主设备 x 2 从设备总线矩阵 |
| — `_arb_M0/M1` | — | 仲裁器 (M0/M1 端口) |
| — `_dec_S0~S3` | — | 地址译码器 |
| — `_default_slave` | — | 默认从设备 |
| — `_ip` | — | 输入级 |
| — `_op_M0/M1` | — | 输出级 |
| `cmsdk_mcu_mtx4x2_lite` | `cmsdk_mcu_mtx4x2_lite.v` | Lite 版本 |

### 2.7 调试

| 模块 | 文件 | 功能 |
|------|------|------|
| `cmsdk_debug_tester` | `cmsdk_debug_tester.v` | 调试测试器 (AHB 互联 + Trace 捕获) |
| `cmsdk_debug_tester_ahb_interconnect` | — | 调试测试器 AHB 互联 |
| `cmsdk_debug_tester_trace_capture` | — | Trace 数据捕获 |

### 2.8 存储器模型

| 文件 | 功能 |
|------|------|
| `cmsdk_ahb_ram.v` | AHB RAM 行为模型 |
| `cmsdk_ahb_ram_beh.v` | AHB RAM 行为模型 (备用) |
| `cmsdk_ahb_rom.v` | AHB ROM 行为模型 |
| `cmsdk_sram256x16.v` | 256x16 SRAM 模型 |
| `cmsdk_ahb_memory_models_defs.v` | 存储器模型类型定义 |

### 2.9 协议检查器

| 文件 | 功能 |
|------|------|
| `AhbLitePC.v` | AHB-Lite 协议检查器 |
| `ApbPC.v` | APB 协议检查器 |

---

## 3. 板级专用外设 (smm_common/)

### 3.1 FPGA 专用模块

| 文件 | 功能 |
|------|------|
| `fpga_apb_subsystem.v` | FPGA APB 子系统 (LED、按键、SBCON、SSP、I2S、VGA、PLL 控制、时钟生成) |
| `fpga_pll.v` / `fpga_pll_mux.v` / `fpga_pll_slave.v` / `fpga_pll_speed.v` | PLL 配置与速度选择 |
| `fpga_rst_sync.v` | 复位同步器 |
| `fpga_100hz_gen.v` | 100Hz 时钟生成器 |
| `fpga_io_regs.v` / `fpga_sync_regs.v` | I/O 寄存器与同步寄存器 |
| `fpga_sys_bus_mux.v` | 系统总线复用器 |
| `ahb_blockram_32.v` / `ahb_zbtram_32.v` / `ahb_zbtram_64.v` | AHB BlockRAM / ZBT SRAM 控制器 |
| `SBCon.v` | I2C (SBCON) 控制器 |
| `audio_pll.v` | 音频 PLL |
| `ddr_out.v` / `meta_regs.v` | DDR 输出 /  metastability 寄存器 |
| `cmsdk_clock_gate.v` | 时钟门控单元 |

### 3.2 I2S 音频接口

| 文件 | 功能 |
|------|------|
| `apb_i2s_top.v` | I2S 顶层 (APB 接口) |
| `i2s_apb_if.v` | I2S APB 寄存器接口 |
| `i2s_if.v` | I2S 核心接口 |
| `i2s_fifo_4.v` | 4 深度 FIFO |
| `i2s_async_dest.v` / `i2s_async_src.v` | 异步时钟域同步 |
| `i2s_pulse_sync.v` / `i2s_sync_cell.v` | 脉冲同步 / 同步单元 |

### 3.3 SSP (PL022)

完整 PL022 同步串行端口控制器实现，包含：

- `Ssp.v` - 顶层
- `SspApbif.v` - APB 接口
- `SspDMA.v` - DMA 接口
- `SspFIFO.v` / `SspRxFIFO.v` / `SspTxFIFO.v` - FIFO 控制器
- `SspRegCore.v` - 寄存器核心
- `SspMTxRxCntl.v` / `SspSTxRxCntl.v` - 主/从收发控制

### 3.4 VGA 显示

| 文件 | 功能 |
|------|------|
| `AHBVGA.v` | AHB VGA 控制器 |
| `vga_sync.v` | VGA 同步时序生成 |
| `vga_console.v` | 控制台显示 |
| `vga_image.v` | 图像显示 |
| `font_rom.v` | 字库 ROM |
| `dual_port_ram_sync.v` | 双端口同步 RAM |

### 3.5 其他

| 模块 | 功能 |
|------|------|
| `cxapbasyncbridge` | APB 异步桥接 (完整 CDC 策略) |
| `SPI2APB3` | SPI 转 APB3 桥接 |
| `cmsdk_ahb_to_extmem16_psram` | AHB 转 PSRAM 16-bit 控制器 |
| `scc.v` | 系统配置控制器 (DS703) |

---

## 4. 软件

### 4.1 CMSIS 层

| 文件 | 功能 |
|------|------|
| `core_cm0.h` | Cortex-M0 内核寄存器与外设定义 |
| `core_cmFunc.h` / `core_cmInstr.h` | CMSIS 内联函数与指令 |
| `CMSDK_CM0.h` | 设备级头文件 (中断号、外设基地址、寄存器结构体) |
| `CMSDK_driver.h` | 外设驱动 API (UART、Timer、GPIO) |
| `system_CMSDK_CM0.h` / `.c` | 系统初始化与时钟配置 |

### 4.2 启动代码

| 路径 | 编译器 |
|------|--------|
| `software/cmsis/Device/ARM/CMSDK_CM0/Source/ARM/startup_CMSDK_CM0.s` | ARM RealView / Keil MDK |
| `software/cmsis/Device/ARM/CMSDK_CM0/Source/GCC/startup_CMSDK_CM0.s` | GCC |

### 4.3 驱动

| 文件 | 功能 |
|------|------|
| `CMSDK_driver.c` | UART、Timer、GPIO 驱动实现 |
| `system_CMSDK_CM0.c` | 系统初始化 (时钟、外设) |

### 4.4 通用软件

| 模块 | 文件 | 功能 |
|------|------|------|
| **Bootloader** | `bootloader.c` | 启动加载器 (初始化 UART、显示消息、跳转到用户 Flash) |
| **Demos** | `dualtimer_demo.c` | 双定时器演示 |
| | `interrupt_demo.c` | 中断演示 |
| | `self_reset_demo.c` | 自复位演示 |
| | `sleep_demo.c` | 睡眠模式演示 |
| | `watchdog_demo.c` | 看门狗演示 |
| **Dhrystone** | `dhry_1.c` / `dhry_2.c` | 基准测试 |
| **FPGA 定义** | `i2s_funcs.c/h` | I2S 音频功能 |
| | `v2mm1.h` | V2M-MPS2 板级定义 |
| **Retarget** | `retarget.c` | printf 重定向到 UART |
| | `uart_stdout.c/h` | UART 标准输出 |
| **Validation** | `gpio_tests.c` / `gpio_driver_tests.c` | GPIO 验证 |
| | `timer_tests.c` / `timer_driver_tests.c` | 定时器验证 |
| | `uart_tests.c` / `uart_driver_tests.c` | UART 验证 |
| | `memory_tests.c` | 存储器验证 |
| | `apb_mux_tests.c` | APB 多路复用验证 |
| | `default_slaves_tests.c` | 默认从设备验证 |

### 4.5 链接脚本

| 文件 | 功能 |
|------|------|
| `cmsdk_cm0.ld` | Cortex-M0 标准链接脚本 |
| `cmsdk_bootloader.ld` | Bootloader 链接脚本 |
| `lib-nosys.ld` / `lib-rdimon.ld` | 半主机 (semihosting) 配置 |
| `sections.ld` / `sections-nokeep.ld` | 段定义 |

### 4.6 调试测试器

| 文件 | 功能 |
|------|------|
| `debugtester.c` | 调试测试器主程序 |
| `cmsdk_debugtester.h` / `debugtester.h` | 调试测试器头文件 |
| `debugtester_functions.h` | 功能函数声明 |
| `retarget_cmsdk_debugtester.c` | 调试测试器 printf 重定向 |
| `system_cmsdk_debugtester.c/h` | 调试测试器系统初始化 |

---

## 5. 综合与构建

### 5.1 Quartus 项目

- **项目文件**: `SMM_M0DS_AN387.qpf` / `SMM_M0DS_AN387.qsf`
- **时序约束**: `an387_v3.sdc`
- **目标器件**: Altera Cyclone V (基于 Quartus 编译脚本)

### 5.2 构建流程 (makefile)

```
make all   # 执行完整流程: synth -> fit -> assembler -> timequest -> convert
```

各步骤说明：

| 步骤 | 命令 | 功能 |
|------|------|------|
| `synth` | `quartus_map` | 综合 (Logic Synthesis) |
| `fit` | `quartus_fit` | 布局布线 (Fitter / P&R) |
| `assembler` | `quartus_asm` | 汇编 (生成 SOF) |
| `timequest` | `quartus_sta` | 静态时序分析 |
| `convert` | `quartus_cpf` | 生成 RBF 烧录文件 (bitstream compression) |
| `clean` | — | 清理综合数据库 |

### 5.3 输出文件

- `an387_v<rev>.rbf` — FPGA 配置文件 (8:3 文件名格式)
- `output_files/SMM_M0DS_AN387.sof` — Quartus SOF 文件
- ITCM 初始化文件: `itcm0`, `itcm1`, `itcm2`, `itcm3`

---

## 6. 系统配置与恢复 (Recovery/)

### 6.1 MPS2 主板配置

| 文件 | 功能 |
|------|------|
| `config.txt` | MPS2 配置 (自动运行、RTC、USB、看门狗、MAC 地址) |
| `MB/HBI0263C/board.txt` | 主板配置 |
| `MB/HBI0263C/AN387/an387_v5.rbe` / `.txt` | 应用笔记配置 |
| `MB/HBI0263C/mbb_v217.ebf` | 主板固件 |

### 6.2 固件恢复

| 文件 | 功能 |
|------|------|
| `SOFTWARE/dm_v111.axf` | 显示管理器固件 |
| `SOFTWARE/shield.axf` | Shield 固件 |
| `SOFTWARE/st_v112.axf` | 触摸屏固件 |
| `mbed.htm` | mbed 接口页面 |

---

## 7. 设计选项

### 7.1 CPU 选择 (`cmsdk_mcu_defs.v`)

通过宏定义选择处理器核：

```verilog
`define CORTEX_M0DESIGNSTART   // Cortex-M0 DesignStart (当前选择)
// `define CORTEX_M0            // 标准 Cortex-M0
// `define CORTEX_M0PLUS        // Cortex-M0+
```

### 7.2 FPGA 设计选项 (`fpga_options_defs.v`)

```verilog
`define REVC                    // Rev C 板级
`define INCLUDE_PSRAM           // 包含 PSRAM 控制器
`define INCLUDE_VGA             // 包含 VGA 显示
`define INCLUDE_BLOCKRAM        // 包含 BlockRAM
// `define INCLUDE_PLL           // 包含 PLL (默认关闭，用于仿真)
```

### 7.3 系统选项

| 选项 | 描述 |
|------|------|
| `ARM_CMSDK_INCLUDE_JTAG` | 启用 JTAG 调试协议 (v.s. SWD) |
| `ARM_CMSDK_INCLUDE_DMA` | 包含 DMA-230 控制器 |
| `ARM_CMSDK_INCLUDE_BITBAND` | 包含 Bit-band 地址映射 |
| `ARM_CMSDK_INCLUDE_CLKGATE` | 包含时钟门控 |

### 7.4 存储器类型

| 值 | 类型 | 描述 |
|----|------|------|
| 0 | `AHB_ROM_NONE` | 无存储器 |
| 1 | `AHB_ROM_BEH_MODEL` | 行为模型 ROM |
| 2 | `AHB_ROM_FPGA_SRAM_MODEL` | FPGA SRAM 模型 |
| 3 | `AHB_ROM_FLASH32_MODEL` | 32-bit Flash 模型 |

---

## 8. 关键参数

| 参数 | 默认值 | 描述 |
|------|--------|------|
| `BE` | 0 | 字节序 (0: Little-endian) |
| `BKPT` | 4 | 断点比较器数量 |
| `DBG` | 1 | 调试配置 |
| `NUMIRQ` | 32 | 中断数量 |
| `SMUL` | 0 | 乘法器配置 |
| `SYST` | 1 | SysTick 支持 |
| `WIC` | 1 | 唤醒中断控制器 |
| `WICLINES` | 34 | WIC 中断线数 |
| `WPT` | 2 | DWT 比较器数量 |
| `BASEADDR_GPIO0` | `0x4001_0000` | GPIO0 基地址 |
| `BASEADDR_GPIO1` | `0x4001_1000` | GPIO1 基地址 |
| `BASEADDR_SYSROMTABLE` | `0xF000_0000` | 系统 ROM Table 基地址 |

---

## 9. 许可证

本项目基于 ARM Cortex-M0 DesignStart r2p0-00rel0 评估套件，受 ARM 许可协议约束。详情见 `LICENSE` 文件。