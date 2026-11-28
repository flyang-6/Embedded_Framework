# 新板子上手手册：拿到一块 STM32 + CubeMX，自己从零配到能跑

> 适用：任意 STM32 板子（本文用 STM32F407VET6 举例）。
> 目标：不看别人现成工程，也能独立配出一套"能点灯、能串口收发、能定时"的最小系统。

---

## 0. 先建立一个顺序

```
认板子 → CubeMX 配 → 生成 → 先点灯 → 再串口发 → 再串口收 → 再定时器 → 最后接框架
```

**顺序不能乱**。一次性把所有外设配完再烧，出问题你分不清是哪一层坏的。
每加一个功能烧一次，坏了立刻知道是刚加的那个。

---

## 1. 认板子（10 分钟，别跳）

拿到板子先查这 6 件事，全部记在纸上：

| # | 查什么 | 在哪查 | 影响什么 |
|---|---|---|---|
| 1 | **芯片完整型号** | 芯片丝印第三行，如 `STM32F407VET6` | CubeMX 选型 |
| 2 | **外部晶振频率** | 板子上银色金属壳，丝印 `8.000` / `25.000` | **时钟树全部参数**，填错直接跑飞 |
| 3 | **LED 接哪个脚** | 原理图，或万用表量（LED 一端经电阻到某 PA/PB） | `BoardLed` 的引脚 |
| 4 | **调试口** | 20 针 JTAG 或 4 针 SWD（SWDIO/SWCLK/GND/3V3） | 能不能烧录 |
| 5 | **串口在哪** | 原理图找 USART1_TX/RX 接到哪个排针；没有的话用 USB-TTL 接 PA9/PA10 | 日志输出 |
| 6 | **供电方式** | USB 口 / DC 座 / 5V 排针；注意 3.3V 和 5V 别接反 | 上电烧板 |

> ⚠️ **第 2 条最容易翻车**：F407 板子有 8MHz 和 25MHz 两种晶振，配错的话
> 时钟树算出来的频率是错的，现象是"程序烧进去了但串口全是乱码"或"直接不跑"。

---

## 2. CubeMX 七步（通用流程）

### 第 1 步：新建 + 选型

- 首页 `New Project` → 标签页选 **MCU/MPU Selector**（不是 Board Selector）
- 搜索框输完整型号（如 `STM32F407VE`）→ 回车 → 双击结果
- 弹窗 "Initialize all peripherals with their default Mode?" → **No**

### 第 2 步：RCC（时钟源）

`System Core → RCC → High Speed Clock (HSE)` → **Crystal/Ceramic Resonator**

✅ 检查点：芯片图上 OSC_IN/OSC_OUT 变绿

### 第 3 步：SYS（调试口 + 时基）

- `Debug` → **Serial Wire**（只占 2 个脚，别选 JTAG）
- `Timebase Source` → **SysTick**（用 FreeRTOS 时若弹窗劝你用 TIM，点 Cancel 保持 SysTick）

✅ 检查点：SWDIO/SWCLK 变绿

### 第 4 步：时钟树（**别手填，让它算**）

点 `Clock Configuration`：

1. `Input frequency` 填**晶振实际频率**（8 或 25）
2. `PLL Source Mux` 选 **HSE**
3. **直接在右边的 `HCLK (MHz)` 框里输入目标频率**（F407 填 168），回车
4. CubeMX 自动反推 PLLM / PLLN / PLLP / Q 和各级分频

✅ 检查点：底部 SYSCLK = 目标值，APB1 / APB2 是它的 1/4 和 1/2（F407：42 / 84）

> 手算规律（想理解的话）：`VCO = HSE / M × N`，`SYSCLK = VCO / P`。
> 让 `M = 晶振MHz数`（VCO 输入 1MHz），`N = 336`，`P = 2`，任何 8M/25M 晶振都能得到 168MHz。

### 第 5 步：外设（用到哪个配哪个）

**串口（USART1）**
- `Mode` → `Asynchronous`
- 参数：115200 / 8 Bits / None / 1 Stop
- `DMA Settings` 页 → Add → `USART1_RX` → Mode = **Normal**
- `NVIC Settings` 页 → 勾 `USART1 global interrupt` → Priority = **5**

**定时器（TIM3）**
- `Clock Source` → `Internal Clock`
- `NVIC Settings` → 勾 `TIM3 global interrupt` → Priority = **5**

✅ 检查点：对应引脚变绿；DMA 页出现一行

> 为什么优先级一律 5：FreeRTOS 的 `configMAX_SYSCALL_INTERRUPT_PRIORITY = 5`，
> 比它数值更小的中断里不能调用 `xQueueSendFromISR`，否则断言死循环。

### 第 6 步：FreeRTOS

- `Middleware → FREERTOS → Interface` = **CMSIS_V2**
- `Tasks and Queues` 页：`defaultTask` 的 **Stack Size 改 512**（默认 128 会栈溢出）
- `Config parameters` 页：`TOTAL_HEAP_SIZE` 改 **10240**

✅ 检查点：Tasks 页显示 512；Config 页堆是 10240

### 第 7 步：生成

`Project Manager`：
| 项 | 值 |
|---|---|
| Project Name | 自己起，如 `My_framework_F407` |
| Project Location | 工程父目录 |
| Toolchain / IDE | **CMake** |
| Code Generator | 勾 "Copy only the necessary library files" |

→ `GENERATE CODE`

✅ 检查点：生成目录里有 `Core/`、`Drivers/`、`CMakeLists.txt`、`cmake/gcc-arm-none-eabi.cmake`

---

## 3. 编译（命令行版）

```powershell
cd <工程目录>
cmake -S . -B build -G "Ninja" ^
  -DCMAKE_MAKE_PROGRAM="<ninja.exe 的绝对路径>" ^
  -DCMAKE_TOOLCHAIN_FILE="<工程目录>\cmake\gcc-arm-none-eabi.cmake"
cmake --build build
```

> 找不到 ninja：`where.exe ninja`；或者用 VS Code 的 CMake 插件点 Build 按钮，它自己管这些路径。

✅ 成功标志：

```
Memory region   Used Size  Region Size  %age Used
         RAM:      xxx B      128 KB      x%
       FLASH:      xxx B      512 KB      x%
```

---

## 4. 硬件 bring-up 的五个阶段（每阶段烧一次）

| 阶段 | 做什么 | 通过标志 | 失败先查 |
|---|---|---|---|
| 1 | 只点灯：GPIO 输出 + `while(1)` 翻转 | LED 闪 | 引脚号、推挽/开漏、时钟使能 |
| 2 | 串口**只发**：`HAL_UART_Transmit` 发一句话 | 串口助手收到 | 波特率、TX 接对、共地 |
| 3 | 串口**只收**（轮询）：`HAL_UART_Receive` 收 1 字节再发回 | 发什么回什么 | RX 接对、`PS` 是否被占用 |
| 4 | DMA + 空闲中断收**不定长帧** | 发 5 字节立刻回 5 字节 | IDLE 中断有没有手动开、DMA 是否 Normal |
| 5 | 上 FreeRTOS：任务 + 队列 | 灯和串口同时正常 | 堆/栈大小、NVIC 优先级 5 |

**第 4 阶段是最容易卡住的地方**，因为 CubeMX 界面里**没有**"空闲中断"这个勾选项，
必须在代码里手动：

```c
__HAL_UART_ENABLE_IT(huart, UART_IT_IDLE);   // 启动接收时开
```

然后在 `USARTx_IRQHandler` 里先判 IDLE 再交给 `HAL_UART_IRQHandler`。

---

## 5. 接进现有框架（复用 Common / Bsp / App）

**复制**（不改内容）：

```
Common/  ErrorCode.hpp  IUart.hpp  ITimer.hpp  Logger.hpp  Logger.cpp  FrameCodec.hpp
Bsp/     Stm32Uart.*    Stm32Timer.*  BoardLed.*
App/     UartEchoTask.* HeartbeatTask.*
```

**自己写一个** `App/AppInit.cpp`（组合根），只有它认识 `huart1` / `htim3`：

```cpp
#include "main.h"
extern "C" {
extern UART_HandleTypeDef huart1;
extern TIM_HandleTypeDef htim3;
}
// ... 构造 Stm32Uart / Stm32Timer / BoardLed / 任务，初始化并启动
```

**改 3 处**：

1. `CMakeLists.txt`：把上面这些 `.cpp` 加进 `target_sources`，三个目录加进 `target_include_directories`
2. `main.c` 的 `StartDefaultTask`：调 `App_Init()` 后 `vTaskDelete(NULL)`
3. `stm32f4xx_it.c` 的 `USART1_IRQHandler`：加 `Bsp_Uart_IdleIrq(&huart1)` 钩子

---

## 6. 常见坑清单（都是真实踩过的）

| 现象 | 原因 | 处理 |
|---|---|---|
| 烧进去只打印几行就死 | 启动任务栈默认 128 words = 512B，`App_Init` 里 `vsnprintf` 撑爆 | 栈改 512 words |
| `xTaskCreate` 都失败但没人报错 | 堆 3072 字节不够 | `TOTAL_HEAP_SIZE` 改 ≥10240 |
| 串口偶发乱码 | 晶振频率填错 → 波特率算错 | 核对 HSE 是 8 还是 25 |
| 短帧收不到，要凑满缓冲才回调 | 没开 IDLE 中断，只有 DMA 满回调 | `__HAL_UART_ENABLE_IT(..., UART_IT_IDLE)` |
| 中断里调用 FreeRTOS API 直接死机 | NVIC 优先级 < 5 | 优先级一律设 5 |
| F1 上 CAN 编译报 `hcan1` 未声明 | F1 单 CAN 句柄叫 `hcan`，F4 才叫 `hcan1` | 看 `can.h` 里的 `extern` 名字 |
| 手写 GPIO 复用没输出 | F4 必须填 `GPIO_InitStruct.Alternate = GPIO_AFx_XXX` | 查数据手册 AF 表 |
| 改了 `can.c` / `FreeRTOSConfig.h` 后又变回去了 | 在生成区 | 改到 `USER CODE` 区，或每次生成后重改 |
| 重新生成后 CMake 找不到源文件 | `cmake/stm32cubemx/CMakeLists.txt` 被重写 | 重新 `cmake -S . -B build` |

---

## 7. STM32F407VET6 参考信息

| 项 | 值 |
|---|---|
| 内核 / 主频 | Cortex-M4F / 168MHz |
| Flash / RAM | 512KB / 192KB（128K SRAM + 64K CCM） |
| 调试口 | PA13=SWDIO、PA14=SWCLK |
| USART1 | PA9=TX、PA10=RX（AF7） |
| **LED 引脚** | **因板而异，必须看原理图**（常见 PA6/PA7、PE0/PE1、PD12~PD15 都有） |
| 常用定时器 | TIM2/3/4/5 在 APB1（42MHz，定时器时钟 84MHz）；TIM1/8 在 APB2 |
| 时钟配置 | 8MHz 晶振：M=8 N=336 P=2；25MHz 晶振：M=25 N=336 P=2 |

> LED 引脚怎么确定：板子到手先用万用表二极管档量 LED 两端，看限流电阻另一端连到哪个 PA/PB。

---

## 8. 一页 checklist（打印贴桌上）

```
□ 芯片型号抄下来
□ 晶振频率抄下来（8 / 25）
□ LED 引脚找到
□ SWD 四根线接好
□ CubeMX: RCC=HSE Crystal
□ CubeMX: SYS=Serial Wire + SysTick
□ CubeMX: HCLK 输入目标频率，自动算 PLL
□ CubeMX: USART + DMA(Normal) + 中断优先级 5
□ CubeMX: TIM + 中断优先级 5
□ CubeMX: FreeRTOS 栈 512 / 堆 10240
□ CubeMX: Toolchain=CMake → GENERATE
□ cmake 配置 + 编译通过（看 RAM/FLASH 占用）
□ 烧录 → 点灯通过
□ 串口发通过
□ 串口收（轮询）通过
□ DMA + IDLE 通过
□ 接框架，日志出现 framework ready
```
