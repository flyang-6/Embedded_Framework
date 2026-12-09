# Embedded Framework — STM32 C++17 分层框架

基于 STM32F103C8T6 的嵌入式软件框架：**C++17 + 面向接口 + FreeRTOS + CMake**。
外设只通过统一接口暴露，业务代码不直接调用 HAL；换芯片只改一个组合根文件。

> 已在 **STM32F103C8T6** 与 **STM32F407VET6** 两块板子上实机验证。

## 考核任务索引

本仓库是**主仓库**，其他任务的仓库以 **git submodule** 形式挂在下面：

| 目录 | 对应仓库 | 内容 |
|---|---|---|
| 仓库根目录 | `Embedded_Framework` | 任务一：C++17 分层框架（UART / I2C / CAN / TIM / PWM + FreeRTOS） |
| `My_framework_F407/` | `Embedded_Framework_F407` | 任务一·移植：同一套框架跑在 STM32F407VET6 上 |
| `tasks/task02_gimbal_hw/` | `Gimbal_F407_Hardware` | 任务二：云台硬件工程 |
| `tasks/task03_cartpole/` | `Helios27_T3_CartPole` | 任务三：CartPole |
| `tasks/task04_helios/` | `helios-task04` | 任务四 |

```powershell
# 一次拉全（含所有子模块）
git clone --recursive https://github.com/flyang-6/Embedded_Framework.git

# 已经 clone 过的
git submodule update --init --recursive
```


---

## 特性

- **三层架构**：`Common/`（Module，零 HAL 依赖）→ `Bsp/`（板级驱动）→ `App/`（应用/任务）
- **统一接口**：`IUart` / `II2c` / `ICan` / `ITimer` / `IPwm`，纯虚基类 + 虚析构
- **统一错误码**：11 种 `ErrorCode`，初始化失败 / 超时 / 校验失败都有明确返回值
- **统一日志**：`Logger` 通过 `IUart*` 输出，不依赖 `printf` 重定向
- **外设多方式**：UART（阻塞 + DMA/IDLE）、I2C（阻塞 + 中断）、CAN（阻塞 + 中断）、TIM/PWM（中断）
- **FreeRTOS**：4 个任务，队列 / 信号量两种通信方式，优先级与栈大小有明确依据
- **帧协议**：`AA 55 LEN PAYLOAD CRC8`，校验失败返回 `ERR_CHECKSUM_FAIL`
- **可移植**：F1 ↔ F4 共用 `Common/` 与 `Bsp/`，移植只改 `App/AppInit.cpp` + `Core/`

---

## 架构

```
┌──────────────────────────────────────────────┐
│ Application (App/)                           │
│   AppInit  UartEchoTask  CanEchoTask         │
│   HeartbeatTask  ServoTask                   │
└───────────────────┬──────────────────────────┘
                    │ 只依赖接口（IUart& / ICan& …）
┌───────────────────▼──────────────────────────┐
│ Module (Common/)   零 HAL 依赖                │
│   ErrorCode  Logger  FrameCodec              │
│   IUart  II2c  ICan  ITimer  IPwm  Servo     │
└───────────────────▲──────────────────────────┘
                    │ 实现（override）
┌───────────────────┴──────────────────────────┐
│ BSP (Bsp/)   唯一允许包含 HAL 的地方           │
│   Stm32Uart  Stm32I2c  Stm32Can              │
│   Stm32Timer  Stm32Pwm  BoardLed             │
└───────────────────┬──────────────────────────┘
                    │
              STM32 HAL / CMSIS
```

---

## 目录

| 目录 | 内容 |
|---|---|
| `Common/` | 接口、错误码、日志、帧协议、舵机模型（Module 层） |
| `Bsp/` | STM32 外设驱动实现（BSP 层） |
| `App/` | 组合根与 FreeRTOS 任务（Application 层） |
| `Core/` `Drivers/` `Middlewares/` | STM32CubeMX 生成 / ST HAL / FreeRTOS |
| `docs/` | 文档（见下） |

---

## 快速开始

### 编译

```powershell
cmake -S . -B build -G "Ninja" `
  -DCMAKE_TOOLCHAIN_FILE=cmake/gcc-arm-none-eabi.cmake
cmake --build build
```

需要 `arm-none-eabi-gcc`（本文用 14.3）与 Ninja。

### 烧录（DAP-LINK / pyOCD）

```powershell
pyocd flash -t stm32f103c8 build/My_framework.elf
pyocd reset  -t stm32f103c8
```

### 串口

115200 / 8N1，接 PA9(TX) / PA10(RX)。上电应看到：

```text
[INFO ][APP] framework boot
[INFO ][APP] i2c ready (100000Hz)
[INFO ][APP] can ready
[INFO ][APP] timer ready (1000ms)
[INFO ][APP] servo ready (2x SG90 on TIM2 CH1/CH2)
[INFO ][APP] framework ready
```

发一帧 `AA 55 03 01 02 03 72`（HEX）应原样返回。

---

## 演示视频

| 视频 | 内容 | 链接 |
|---|---|---|
| F103 全功能 | 启动日志、串口回显、CRC 校验失败、CAN 回环、心跳灯 | [media/demo_f103.mp4](media/demo_f103.mp4) |
| F407 移植 | 同一套框架在 168MHz 上的启动日志、回显、CRC 错误 | [F407 仓库](https://github.com/flyang-6/Embedded_Framework_F407) 的 `media/demo_f407.mp4` |

---

## 文档

| 文档 | 内容 |
|---|---|
| [Architecture.md](docs/Architecture.md) | 架构图、分层原则、目录树 |
| [Interface_and_Porting.md](docs/Interface_and_Porting.md) | 接口契约、三种通信方式对照、移植八步 |
| [CubeMX_Config_Guide.md](docs/CubeMX_Config_Guide.md) | 每个 CubeMX 选项的含义（时钟树、DMA、CAN 位时序、FreeRTOS） |
| [File_Map.md](docs/File_Map.md) | 逐文件说明（`.h`/`.cpp`/`.s`/`.ld` 各是什么） |
| [Cpp_Keywords_Guide.md](docs/Cpp_Keywords_Guide.md) | 面向 C 程序员的 C++ 关键字说明 |
| [Board_Bringup_Guide.md](docs/Board_Bringup_Guide.md) | 拿到新板子 + CubeMX 从零配到能跑 |
| [F407_Porting_Report.md](docs/F407_Porting_Report.md) | F407 移植报告（任务书第 5 条的证据） |
| [Step2_Layering_Refactor.md](docs/Step2_Layering_Refactor.md) | 分层重构记录与踩坑 |
| [AI_Agent_Session_Log.md](docs/AI_Agent_Session_Log.md) | **AI Agent 协作记录**：分工、决策、验证方式 |
| [Interview_QnA.md](docs/Interview_QnA.md) | **面试题库**：六大主题 31 题，含口语化答案 |
| [Cpp17_Guide.md](docs/Cpp17_Guide.md) | **C++17 详解**：新特性、嵌入式可用性、本工程用在哪 |
| [Glossary.md](docs/Glossary.md) | **术语表 + 文件名释义 + 本工程中断清单** |
| [Pin_Map.md](docs/Pin_Map.md) | **引脚分配表**：F103 / F407 每个脚干什么、谁配置的 |
| [Self_Check.md](docs/Self_Check.md) | **自检清单**：动手 9 项 + 30 道题（含答案） |
| [Interview_Brief.md](docs/Interview_Brief.md) | **面试速览**：10 条必背 + 口述稿 + 追问速答 |
| [Video_Script.md](docs/Video_Script.md) | 测试视频拍摄脚本 |
| [Journey_Log.md](docs/Journey_Log.md) | 学习过程问答 |

---

## 资源占用

| 板子 | RAM | FLASH |
|---|---|---|
| STM32F103C8T6（全功能） | 16488 B / 20KB（80.5%） | 58360 B / 64KB（89.1%） |
| STM32F407VET6（最小移植） | 21208 B / 128KB（16.2%） | 38556 B / 512KB（7.4%） |

---

## 仓库结构：主仓库 + 子模块

本仓库是**主仓库**，F407 移植工程作为 **git submodule** 挂在 `My_framework_F407/` 下：

```powershell
# 克隆时连子模块一起拉
git clone --recursive https://github.com/flyang-6/Embedded_Framework.git

# 已经 clone 过的，补拉子模块
git submodule update --init --recursive
```

| 仓库 | 说明 |
|---|---|
| **Embedded_Framework**（本仓库） | STM32F103C8T6 全功能框架 + 全部文档 + 演示视频 |
| [Embedded_Framework_F407](https://github.com/flyang-6/Embedded_Framework_F407) | 作为子模块挂载，对应任务书第 5 条"换型号最小移植"，证据见 [docs/F407_Porting_Report.md](docs/F407_Porting_Report.md) |
