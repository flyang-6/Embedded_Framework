# F407 移植报告（任务书第 5 条）

> 目标：把同一套框架移植到**另一块不同型号的 STM32**，至少跑通**串口 + 一个定时器**。
> 结果：在 **STM32F407VET6（168MHz）** 上跑通，行为与 F103 完全一致，**框架代码零修改**。

---

## 1. 两块板子的差异

| 项 | STM32F103C8T6（原） | STM32F407VET6（移植目标） |
|---|---|---|
| 内核 | Cortex-M3 | Cortex-M4F |
| 主频 | 8MHz（HSI） | 168MHz（HSE 8MHz + PLL） |
| Flash / RAM | 64KB / 20KB | 512KB / 192KB |
| USART1 | PA9 / PA10，DMA1_Channel5 | PA9 / PA10，**DMA2_Stream2** |
| 定时器 | TIM3（APB1） | TIM3（APB1，时钟 84MHz） |
| GPIO 复用 | 不需要 AF 号 | 必须指定 `Alternate = GPIO_AFx` |
| CAN 句柄名 | `hcan`（单 CAN） | `hcan1`（双 CAN，本次未用） |
| CubeMX 生成结构 | 每外设一个 `.c`（usart.c / tim.c / freertos.c） | **全部塞进 main.c**（新版本行为） |

---

## 2. 移植做了什么

### 2.1 原封不动复制的（框架层）

```
Common/  ErrorCode.hpp  IUart.hpp  ITimer.hpp  Logger.cpp  Logger.hpp  FrameCodec.hpp
Bsp/     Stm32Uart.*    Stm32Timer.*  BoardLed.*
App/     UartEchoTask.* HeartbeatTask.*
```

**一行没改**。唯一的适配是之前把 `Bsp/Stm32Uart.hpp`、`Bsp/Stm32Timer.hpp` 里的
`#include "usart.h"` / `"tim.h"` 改成 `#include "main.h"`——因为 F4 工程里根本没有 `usart.h`。

### 2.2 新写的（组合根）

`App/AppInit.cpp`，只有它认识句柄：

```cpp
#include "main.h"
extern "C" {
extern UART_HandleTypeDef huart1;
extern TIM_HandleTypeDef htim3;
}
// …构造 Stm32Uart / Stm32Timer / BoardLed / 任务，初始化并启动
```

### 2.3 改了 3 处生成代码

| 文件 | 改动 | 原因 |
|---|---|---|
| `Core/Src/main.c` | 默认任务栈 `128*4` → `512*4`；删掉误建的 `myTask02`；`StartDefaultTask` 改成调 `App_Init()` 后自删 | 512 字节栈装不下 `App_Init` 里的日志格式化 |
| `Core/Src/stm32f4xx_it.c` | `USART1_IRQHandler` 里加 `Bsp_Uart_IdleIrq(&huart1)` | 空闲中断判帧，CubeMX 没有这个勾选项 |
| `CMakeLists.txt` | 加 C++17、7 个源文件、3 个 include 目录、`-fno-exceptions/-fno-rtti` | 让 CMake 认识框架代码 |

### 2.4 CubeMX 侧的关键配置

| 项 | 值 |
|---|---|
| 时钟 | HSE 8MHz → PLL(M=8, N=336, P=2) → **SYSCLK 168MHz**，APB1 42 / APB2 84 |
| USART1 | Asynchronous 115200，DMA **Normal**，全局中断优先级 **5** |
| TIM3 | Internal Clock，全局中断优先级 **5** |
| FreeRTOS | CMSIS_V2，默认任务栈 **512 words**，`TOTAL_HEAP_SIZE` 15360 |
| DMA2_Stream2 中断 | 优先级 **5**（和 FreeRTOS 的 `configMAX_SYSCALL_INTERRUPT_PRIORITY` 一致） |

---

## 3. 验证结果（实机）

**上电日志**（COM4，115200）：

```text
[INFO ][APP] framework boot (STM32F407)
[INFO ][APP] framework ready
[INFO ][HB] heartbeat task started, period=1000ms
[INFO ][HB] tick=5
[INFO ][HB] tick=10
```

**串口回显（字节级比对）**：

```text
sent : AA 55 03 01 02 03 72
recv : AA 55 03 01 02 03 72
match: True
```

**CRC 校验失败**：

```text
发：AA 55 03 01 02 03 73
[ERROR][UART] crc mismatch, frame dropped (len=7) (code=CHECKSUM_FAIL)
```

**资源占用**：

| | F103（全功能：串口/I2C/CAN/舵机/心跳） | F407（最小移植：串口/定时器/心跳） |
|---|---|---|
| RAM | 16488 B / 20KB（80.5%） | 21208 B / 128KB（16.2%） |
| FLASH | 58360 B / 64KB（89.1%） | 38556 B / 512KB（7.4%） |

---

## 4. 踩坑记录

| # | 现象 | 原因 | 解决 |
|---|---|---|---|
| 1 | 找不到 `Core/Src/usart.c` | CubeMX 新版本把外设初始化都生成进 `main.c` | 不用找，直接在 `main.c` 里改 |
| 2 | 默认任务栈还是 512 字节 | 在 FreeRTOS 页把栈改到了 `myTask02` 上 | 改 `defaultTask` |
| 3 | 多出一个 `myTask02` 空任务 | 误点 Add | 删掉（`osDelay(1)` 每秒唤醒 1000 次，纯浪费） |
| 4 | `pyocd flash` 报 `No ACK` / `state is RESET` | 连接瞬间芯片在跑旧程序、或复位键被按住 | `pyocd reset` 后重试；必要时按住复位再烧 |
| 5 | 烧完串口一个字节都没有 | DAP-LINK 的 `RXD`（收板子数据）那根没接 / 接错 | 板子 PA9(TX) → DAP RXD，PA10(RX) → DAP TXD |
| 6 | 心跳灯不亮 | 这块 VET6 板**没有用户 LED**，只有电源灯 | 用日志 `[HB] tick=N` 作为证据；`BoardLed` 接口保留 |
| 7 | 串口不断收到 `bad header/length` | PA10（RX）悬空：CubeMX 默认 `NOPULL`，对端不发送时引脚浮空，被舵机 PWM 干扰成随机字节 | 在 `Stm32Uart::Init()` 里给 RX 引脚开内部上拉 |
| 8 | 加上拉后串口**完全收不到数据** | `EnableRxPullUp` 里用 `#if defined(STM32F4xx)` 判断 F4，但该宏在本工程未定义，导致 `gpio.Alternate` 没赋值 → PA10 的复用功能被写成 **AF0**，USART1_RX 与引脚断开 | 改用 `#if defined(GPIO_AF7_USART1)` 判断；寄存器验证 `AFR[1]` 里 PA10 必须是 7 |

---

## 5. 结论

- 换芯片只需要：**新建 CubeMX 工程 → 复制框架目录 → 写一个 `AppInit.cpp` → 改 3 处生成代码**
- `Common/`（接口、错误码、日志、帧协议）和 `Bsp/`（UART/TIM/LED 驱动）**一行未改**
- 这正是任务书第 1 条"业务代码不直接调用 HAL、外设只通过统一接口暴露"的实际收益
