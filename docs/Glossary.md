# 术语表 & 文件名释义

> 两大部分：
> **A. 本工程的中断清单**（你到底用了哪些中断）
> **B. 缩写术语表**（ISR、DMA、SPI、I2C…）
> **C. 文件名逐词释义**（ErrorCode、IUart、Stm32Uart…）

---

# A. 本工程的中断清单

你以为"我没写中断"，其实**框架里共有 6 处中断在跑**。

## A.1 使能了哪些中断

| 中断源 | 代码位置 | 谁开的 | 用来干什么 |
|---|---|---|---|
| **USART1** | `Core/Src/usart.c` | CubeMX | 串口空闲（IDLE）判帧、错误处理 |
| **DMA1_Channel5**（F103）/ **DMA2_Stream2**（F407） | `dma.c` / `main.c` | CubeMX | DMA 传完 64 字节时通知（收满缓冲） |
| **TIM3** | `Core/Src/tim.c` | CubeMX | 1 秒定时，给心跳任务发信号量 |
| **USB_LP_CAN1_RX0** | `Core/Src/can.c` | CubeMX | CAN 收到一帧 |
| **I2C1_EV / I2C1_ER** | `Core/Src/i2c.c` | CubeMX | I2C 中断方式传输的完成/错误 |
| **SysTick** | `Core/Src/stm32f1xx_it.c` | 系统 | FreeRTOS 的 1ms 心跳 + `HAL_GetTick` |

## A.2 中断服务函数在哪个文件

所有 ISR 都在 **`Core/Src/stm32f1xx_it.c`**（F407 是 `stm32f4xx_it.c`）：

```
SysTick_Handler()                 → HAL_IncTick() + xPortSysTickHandler()
USART1_IRQHandler()               → Bsp_Uart_IdleIrq(&huart1) + HAL_UART_IRQHandler()
DMA1_Channel5_IRQHandler()        → HAL_DMA_IRQHandler(&hdma_usart1_rx)
TIM3_IRQHandler()                 → HAL_TIM_IRQHandler(&htim3)
USB_LP_CAN1_RX0_IRQHandler()      → HAL_CAN_IRQHandler(&hcan)
I2C1_EV_IRQHandler() / ER         → HAL_I2C_EV_IRQHandler / ER_IRQHandler
```

## A.3 中断里真正跑的代码（顺着往下）

```
① USART1_IRQHandler
   └─ Bsp_Uart_IdleIrq()              ← 读 CNDTR 算出帧长，交付给回调
       └─ UartEchoTask::OnRxFromIsr() ← xQueueSendFromISR 丢队列

② DMA1_Channel5_IRQHandler
   └─ HAL_DMA_IRQHandler()
       └─ HAL_UART_RxCpltCallback()   ← 我们重写的（Stm32Uart.cpp）
           └─ Stm32Uart::NotifyDmaComplete() → 重新武装 DMA

③ TIM3_IRQHandler
   └─ HAL_TIM_IRQHandler()
       └─ HAL_TIM_PeriodElapsedCallback()  ← 我们重写的（Stm32Timer.cpp）
           └─ HeartbeatTask::OnTimerFromIsr() → xSemaphoreGiveFromISR

④ USB_LP_CAN1_RX0_IRQHandler
   └─ HAL_CAN_IRQHandler()
       └─ HAL_CAN_RxFifo0MsgPendingCallback()  ← 我们重写的（Stm32Can.cpp）
           └─ CanEchoTask::OnRxFromIsr() → xQueueSendFromISR

⑤ SysTick_Handler（每 1ms）
   └─ xPortSysTickHandler()  → FreeRTOS 调度器决定要不要切任务
```

## A.4 为什么你"感觉没写中断"

因为 **CubeMX 帮你生成了 ISR 的壳**，你只在两个地方动了手：

1. `USART1_IRQHandler` 里加了一行 `Bsp_Uart_IdleIrq(&huart1);`（IDLE 判帧，CubeMX 没这个勾选项）
2. 重写了三个 HAL 弱回调（`HAL_UART_RxCpltCallback`、`HAL_TIM_PeriodElapsedCallback`、`HAL_CAN_RxFifo0MsgPendingCallback`）

**HAL 的设计就是"中断壳归 CubeMX，业务归你"**——所以你写的是"回调"，不是"ISR"。

## A.5 中断优先级（全部是 5）

```c
HAL_NVIC_SetPriority(USART1_IRQn, 5, 0);
HAL_NVIC_SetPriority(DMA1_Channel5_IRQn, 5, 0);
HAL_NVIC_SetPriority(TIM3_IRQn, 5, 0);
HAL_NVIC_SetPriority(USB_LP_CAN1_RX0_IRQn, 5, 0);
```

因为 FreeRTOS 的 `configMAX_SYSCALL_INTERRUPT_PRIORITY = 5`，**在中断里调用 `xxxFromISR` 的，优先级数值必须 ≥ 5**，否则触发断言死机。

---

# B. 缩写术语表

## B.1 中断与内核

| 缩写 | 全称 | 中文 | 说明 |
|---|---|---|---|
| **ISR** | Interrupt Service Routine | 中断服务函数 | 中断发生时 CPU 跳去执行的函数 |
| **IRQ** | Interrupt Request | 中断请求 | `USART1_IRQn` 就是"串口 1 的中断号" |
| **NVIC** | Nested Vectored Interrupt Controller | 嵌套向量中断控制器 | Cortex-M 里管中断优先级和分发的硬件 |
| **SyS**/**SysTick** | System Tick | 系统节拍 | 每 1ms 触发一次，FreeRTOS 靠它调度 |
| **PendSV** | Pendable Service | 可挂起系统调用 | FreeRTOS 用它做**任务切换** |
| **SVC** | Supervisor Call | 超级调用 | 启动调度器时用 |
| **HardFault** | — | 硬件错误 | 空指针/越界/栈溢出最终都掉这 |
| **MSP / PSP** | Main / Process Stack Pointer | 主栈 / 进程栈 | FreeRTOS 任务用 PSP，中断用 MSP |

## B.2 外设与总线

| 缩写 | 全称 | 中文 | 特点 |
|---|---|---|---|
| **UART** | Universal Asynchronous Receiver/Transmitter | 通用异步收发器 | 2 线、点对点、无时钟线 |
| **USART** | Universal Synchronous/Asynchronous R/T | 通用同步/异步收发器 | UART 的加强版，可同步 |
| **I2C** | Inter-Integrated Circuit | 集成电路总线 | 2 线、开漏、带地址、一主多从 |
| **SPI** | Serial Peripheral Interface | 串行外设接口 | 4 线（SCK/MISO/MOSI/CS）、全双工、最快 |
| **CAN** | Controller Area Network | 控制器局域网络 | 差分、多主、带仲裁、抗干扰 |
| **PWM** | Pulse Width Modulation | 脉宽调制 | 用占空比表达模拟量 |
| **ADC / DAC** | Analog-to-Digital / Digital-to-Analog Converter | 模数 / 数模转换 | 电压 ↔ 数字 |
| **GPIO** | General Purpose Input/Output | 通用输入输出 | 普通引脚 |
| **AF** | Alternate Function | 复用功能 | 引脚交给外设用（`GPIO_MODE_AF_PP`） |
| **HAL** | Hardware Abstraction Layer | 硬件抽象层 | ST 官方的驱动库 |
| **LL** | Low Layer | 底层库 | 比 HAL 更接近寄存器，更快 |
| **CMSIS** | Cortex Microcontroller Software Interface Standard | 内核软件接口标准 | ARM 定的寄存器/内核访问规范 |

> 你提到的 **"SISO"**：标准术语里没有这个缩写。可能你想说的是 **SPI**（串行外设接口）、**I2S**（音频总线）或 **SISO**（控制论里的单输入单输出）。本工程都没用到。

## B.3 传输方式

| 缩写 | 全称 | 中文 | 一句话 |
|---|---|---|---|
| **DMA** | Direct Memory Access | 直接内存访问 | 不占 CPU，硬件自己搬数据 |
| **IDLE** | Idle Line | 空闲中断 | 线路空闲时触发，用来判一帧结束 |
| **FIFO** | First In First Out | 先进先出 | CAN 的接收缓冲，3 层 |
| **ISR（数据）** | — | 中断服务 | 见上 |
| **Polling** | — | 轮询 | 一直查状态位，占 CPU |
| **Blocking** | — | 阻塞 | 等结果才返回 |
| **Buffer** | — | 缓冲区 | 存数据的数组 |
| **Payload** | — | 有效载荷 | 帧里真正的数据部分 |
| **CRC** | Cyclic Redundancy Check | 循环冗余校验 | 检错 |
| **Checksum** | — | 校验和 | 比 CRC 弱的检错 |

## B.4 RTOS

| 缩写 | 全称 | 中文 | 说明 |
|---|---|---|---|
| **RTOS** | Real-Time Operating System | 实时操作系统 | FreeRTOS 就是 |
| **TCB** | Task Control Block | 任务控制块 | 每个任务的"身份证" |
| **Tick** | — | 系统节拍 | 1 tick = 1ms（本项目） |
| **Heap** | — | 堆 | 任务栈/队列从这里分配 |
| **Stack** | — | 栈 | 每个任务私有的局部变量空间 |
| **Semaphore** | — | 信号量 | 传"事件" |
| **Mutex** | Mutual Exclusion | 互斥量 | 保护共享资源，带优先级继承 |
| **Queue** | — | 队列 | 传"数据" |
| **ISR-safe API** | — | 中断安全 API | `xxxFromISR` 系列 |

## B.5 工程与工具

| 缩写 | 全称 | 中文 |
|---|---|---|
| **CMake** | — | 构建系统（生成编译脚本） |
| **Ninja** | — | 一个很快的构建工具 |
| **SWD** | Serial Wire Debug | 串行调试接口（2 线） |
| **JTAG** | Joint Test Action Group | 老式 4~5 线调试接口 |
| **RCC** | Reset and Clock Control | 复位与时钟控制 |
| **MSP**（CubeMX） | MCU Support Package | 外设底层初始化回调 |
| **HSE / HSI / LSI / LSE** | High/Low Speed External/Internal | 外部/内部高速/低速时钟 |
| **PLL** | Phase Locked Loop | 锁相环（倍频） |
| **AHB / APB1 / APB2** | Advanced High-performance Bus / Peripheral Bus | 总线分级 |
| **BOOT0** | — | 启动模式选择脚 |

---

# C. 文件名逐词释义

## C.1 三条命名规律

| 规律 | 含义 | 例子 |
|---|---|---|
| 开头 `I` | **I**nterface，接口（纯虚，只有声明） | `IUart` = 串口接口 |
| 开头 `Stm32` | STM32 上的具体实现（会调 HAL） | `Stm32Uart` = 串口实现 |
| 结尾 `Task` | FreeRTOS 任务 | `UartEchoTask` = 串口回显任务 |

## C.2 Module 层（Common/）

| 文件 | 拆词 | 释义 | 干什么 |
|---|---|---|---|
| `ErrorCode.hpp` | Error + Code | 错误**码** | 定义 OK / TIMEOUT / CHECKSUM_FAIL… |
| `IUart.hpp` | I + UART | 串口接口 | 定"串口要有哪些方法" |
| `II2c.hpp` | I + I2C | I2C 接口 | 同上 |
| `ICan.hpp` | I + CAN | CAN 接口 | 同上 |
| `ITimer.hpp` | I + Timer | 定时器接口 | 同上 |
| `IPwm.hpp` | I + PWM | PWM 接口 | 同上 |
| `Logger.hpp/.cpp` | Log + -er | **日志器** | 格式化 `[INFO ][APP] ...` 并输出 |
| `FrameCodec.hpp` | Frame + **Co**der/**Dec**oder | 帧编解码器 | `AA 55 LEN DATA CRC8` 打包/拆包 |
| `Servo.hpp/.cpp` | Servo | 舵机 | 角度 → 500~2500us 脉宽 |

## C.3 BSP 层（Bsp/）

| 文件 | 拆词 | 释义 |
|---|---|---|
| `Stm32Uart.hpp/.cpp` | STM32 + UART | STM32 串口驱动（阻塞发 + DMA/IDLE 收） |
| `Stm32I2c.hpp/.cpp` | STM32 + I2C | I2C 驱动（阻塞 + 中断） |
| `Stm32Can.hpp/.cpp` | STM32 + CAN | CAN 驱动（滤波器 + FIFO0 中断） |
| `Stm32Timer.hpp/.cpp` | STM32 + Timer | 定时器驱动（周期中断） |
| `Stm32Pwm.hpp/.cpp` | STM32 + PWM | PWM 驱动（自初始化 TIM2） |
| `BoardLed.hpp/.cpp` | Board + LED | 板载 LED（On/Off/Toggle） |

## C.4 Application 层（App/）

| 文件 | 拆词 | 释义 |
|---|---|---|
| `AppInit.cpp` | App + Init(initialize) | 应用初始化（组合根，唯一认句柄的地方） |
| `UartEchoTask` | Uart + Echo(回声) + Task | 串口回显任务 |
| `CanEchoTask` | Can + Echo + Task | CAN 回显任务 |
| `HeartbeatTask` | Heartbeat(心跳) + Task | 心跳任务（每秒翻灯） |
| `ServoTask` | Servo + Task | 舵机扫描任务 |

## C.5 CubeMX 生成的文件

| 文件 | 说明 |
|---|---|
| `main.c` | 入口：HAL_Init → 时钟 → 各外设初始化 → 启动调度器 |
| `main.h` | 公共头，包含 `stm32f1xx_hal.h` |
| `stm32f1xx_it.c` | **所有中断服务函数**（见 A 节） |
| `stm32f1xx_hal_msp.c` | 外设底层初始化（时钟、GPIO、DMA、NVIC） |
| `stm32f1xx_hal_conf.h` | HAL 模块开关 + HSE 频率 |
| `usart.c` / `i2c.c` / `can.c` / `tim.c` / `gpio.c` / `dma.c` | 各外设的初始化函数（F407 全在 main.c 里） |
| `freertos.c` | FreeRTOS 任务创建（F103 有，F407 在 main.c 里） |
| `FreeRTOSConfig.h` | FreeRTOS 全部配置 |
| `syscalls.c` | newlib 系统调用桩（`_write` 等） |
| `sysmem.c` | `_sbrk` 堆实现 |
| `system_stm32f1xx.c` | `SystemInit()` 与 `SystemCoreClock` |
| `startup_stm32f103xb.s` | 启动汇编：中断向量表 + 复位入口 |
| `STM32F103xx_FLASH.ld` | 链接脚本：Flash/RAM 地址与段布局 |

## C.6 常见英文单词（读文档时遇到）

| 英文 | 中文 | 出现场合 |
|---|---|---|
| Interface | 接口 | `IUart` 的 I |
| Implementation | 实现 | "BSP 是具体实现" |
| Driver | 驱动 | 驱动文件 |
| Callback | 回调函数 | `RxCallback` |
| Handle | 句柄 | `UART_HandleTypeDef*` |
| Buffer | 缓冲区 | `rx_buf` |
| Timeout | 超时 | `ERR_TIMEOUT` |
| Blocking | 阻塞 | "阻塞发送" |
| Asynchronous | 异步 | UART |
| Interrupt | 中断 | ISR |
| Reset | 复位 | `pyocd reset` |
| Flash | 闪存 | 烧录目标 |
| Peripheral | 外设 | "外设初始化" |
| Init / Initialize | 初始化 | `App_Init` |
| Config | 配置 | `CubeMX_Config_Guide` |
| Decode / Encode | 解码 / 编码 | `FrameCodec` |
| Round-robin | 轮转 | 调度算法 |
| Preemption | 抢占 | 抢占式调度 |

---

## 一句话

> 你"没写中断"是错觉：**CubeMX 生成了 ISR 的壳，你写的是壳里被回调的那几个函数**。
> 记住链路：`硬件事件 → ISR 壳 → HAL 分发 → 你的回调 → 丢队列/给信号量 → 任务处理`。
