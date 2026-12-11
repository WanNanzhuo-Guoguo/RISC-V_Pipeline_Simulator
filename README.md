
# RISC-V 五级流水线模拟器

> 基于 C++17 与 Qt6 的 RISC-V 五级流水线模拟器设计与性能优化

## 1. 项目简介

本项目面向计算机体系结构课程，采用 C++ 实现 RISC-V 五级流水线处理器模拟器，并结合 Qt 构建交互式图形化界面。

项目以 RV32I 指令集中的常用指令为基础，通过软件模拟指令执行、流水线寄存器传递、数据冒险处理、数据前递和动态分支预测等机制，实现处理器运行过程的可视化与性能分析。

## 2. 功能设计

### 基础功能

- RISC-V 汇编代码输入与机器码生成
- 37 条常用 RV32I 基础指令支持
- IF、ID、EX、MEM、WB 五级流水线
- 寄存器堆与指令、数据存储器
- 算术逻辑运算与控制信号生成
- 条件分支及跳转控制

### 性能优化

- RAW 数据冒险检测
- 流水线暂停与冲刷
- 数据前递机制
- Load-Use 冒险处理
- 一位动态分支预测
- 二位动态分支预测
- BHT 与 BTB 分支预测结构

### 图形化界面

- 汇编代码编辑与文件管理
- 指令机器码展示
- 单周期执行、连续运行、暂停与复位
- 五级流水线动态展示
- 流水线历史时序图
- 寄存器与数据存储器查看
- 流水线事件日志
- 多种运行模式性能对比

## 3. 技术栈

| 技术 | 用途 |
| --- | --- |
| C++17 | 模拟器核心逻辑 |
| Qt 6.8.3 | 图形化界面 |
| Qt Widgets | 界面组件与交互 |
| Qt Designer | 主窗口布局设计 |
| QPainter | 流水线可视化 |
| CMake | 工程构建管理 |
| MinGW | C++ 编译工具链 |

## 4. 项目目录

```text
riscv-pipeline-simulator/
├── CMakeLists.txt
├── README.md
│
├── config/
│   └── config.h
│
├── include/
│   ├── assembler.h
│   ├── instruction.h
│   ├── cpu.h
│   ├── pipeline.h
│   ├── registers.h
│   ├── memory.h
│   ├── alu.h
│   ├── control_unit.h
│   ├── hazard_unit.h
│   ├── branch_predictor.h
│   └── statistics.h
│
├── src/
│   ├── main.cpp
│   ├── assembler.cpp
│   ├── instruction.cpp
│   ├── cpu.cpp
│   ├── pipeline.cpp
│   ├── registers.cpp
│   ├── memory.cpp
│   ├── alu.cpp
│   ├── control_unit.cpp
│   ├── hazard_unit.cpp
│   ├── branch_predictor.cpp
│   └── statistics.cpp
│
├── gui/
│   ├── mainwindow.h
│   ├── mainwindow.cpp
│   ├── mainwindow.ui
│   ├── pipeline_widget.h
│   └── pipeline_widget.cpp
│
└── tests/
    ├── test_programs.asm
    ├── test_simulator.cpp
    └── test_report.md
```

## 5. 运行模式

| 模式 | 数据前递 | 分支预测 |
| --- | --- | --- |
| Baseline | 关闭 | 静态不跳转 |
| Forwarding | 开启 | 静态不跳转 |
| OneBitPredict | 开启 | 一位动态预测 |
| TwoBitPredict | 开启 | 二位动态预测 |

通过对同一汇编程序采用不同运行模式执行，
比较执行周期、CPI、IPC、暂停次数、
冲刷次数及分支预测准确率等指标。

## 6. 构建与运行

开发环境：

- Windows 10 / Windows 11
- Qt 6.8.3
- MinGW 13.1.0 64-bit
- CMake
- Qt Creator

构建步骤：

1. 使用 Qt Creator 打开根目录下的 CMakeLists.txt。
2. 选择 Desktop Qt 6.8.3 MinGW 64-bit Kit。
3. 完成 CMake 工程配置。
4. 构建并运行 riscv_simulator。

## 7. 测试示例

### 五条独立指令

```asm
addi x1, x0, 10
addi x2, x0, 20
addi x3, x0, 30
addi x4, x0, 40
addi x5, x0, 50
```

基础流水线测试结果：

| 指标 | 结果 |
| --- | --- |
| 完成指令数 | 5 |
| 执行周期 | 9 |
| CPI | 1.80 |
| 最终 PC | 0x00000014 |
| 流水线排空 | Yes |

### 循环累加测试

```asm
addi x1, x0, 1
addi x2, x0, 11
addi x3, x0, 0

loop:
    add  x3, x3, x1
    addi x1, x1, 1
    bne  x1, x2, loop

sw x3, 0(x0)
```

预期结果：

- x1 = 11
- x2 = 11
- x3 = 55
- Memory[0] 对应的32位字 = 55

该程序用于验证数据前递、控制冒险处理、
分支预测及不同运行模式下的性能差异。

## 8. 项目分工

### 成员 A：处理器核心与系统集成

- 汇编器与指令译码
- 寄存器堆与存储器
- ALU 与控制单元
- 五级流水线核心调度
- CPU 统一管理模块
- Qt 主窗口及交互功能
- 工程构建与系统集成

### 成员 B：流水线优化与可视化

- 数据冒险检测
- 数据前递与暂停控制
- 动态分支预测
- 性能统计与周期记录
- 流水线动态可视化
- 性能对比图表
- 综合测试与结果分析

## 9. 项目进度

当前处于开发与系统集成阶段。

基础五级流水线已通过独立指令周期测试。
流水线优化模块、图形化界面及完整系统性能
仍需进行联合调试和验证。

本项目用于计算机体系结构课程学习与实验演示，
不以完整实现全部 RISC-V 指令集为目标。
