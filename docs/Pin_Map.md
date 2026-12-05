# 引脚分配表（F103 / F407）

> 两个工程的引脚用途、由谁配置、对应代码位置。
> 换板子时先看这张表，再对照新板原理图。

---

## 1. STM32F103C8T6（Blue Pill）

| 引脚 | 功能 | 模式 | 谁配置 | 备注 |
|---|---|---|---|---|
| **PA9** | USART1_TX | AF 推挽 | CubeMX（`usart.c`） | 接 USB-TTL 的 RX |
| **PA10** | USART1_RX | AF 推挽 + 内部上拉 | CubeMX + BSP | 接 USB-TTL 的 TX；上拉在 `Stm32Uart::Init` 里补 |
| **PA13** | SWDIO | 复用（调试） | CubeMX（SYS） | 烧录用 |
| **PA14** | SWCLK | 复用（调试） | CubeMX（SYS） | 烧录用 |
| **PA11** | CAN_RX | 输入，无上下拉 | CubeMX（`can.c`） | 接 CAN 收发器 RXD；回环自测建议加上拉 |
| **PA12** | CAN_TX | AF 推挽 | CubeMX（`can.c`） | 接 CAN 收发器 TXD |
| **PB6** | I2C1_SCL | AF **开漏** | CubeMX（`i2c.c`） | 外部需 4.7k 上拉 |
| **PB7** | I2C1_SDA | AF **开漏** | CubeMX（`i2c.c`） | 同上 |
| **PC13** | 板载 LED | 推挽输出 | CubeMX（`gpio.c`） | **低电平点亮**，所以 `BoardLed(..., true)` |
| **PA0** | TIM2_CH1（舵机 1） | AF 推挽 | **BSP 自初始化** | 不在 `.ioc` 里，`Stm32Pwm` 运行时配置 |
| **PA1** | TIM2_CH2（舵机 2） | AF 推挽 | **BSP 自初始化** | 同上 |
| PD0 / PD1 | HSE 8MHz 晶振 | 振荡器 | CubeMX（RCC） | **本工程没用 HSE**（时钟走 HSI 8MHz），配了但未启用 |

**没分配的引脚**：PA2~PA8、PA15、PB0~PB5、PB8~PB15、PC0~PC12、PC14/15 —— 随便用，但注意 PC14/15 接了 32.768k 晶振的板子别碰。

---

## 2. STM32F407VET6（New-TFT 核心板）

| 引脚 | 功能 | 模式 | 谁配置 | 备注 |
|---|---|---|---|---|
| **PA9** | USART1_TX | AF7 推挽 | CubeMX（`main.c` 的 MspInit） | 接 USB-TTL 的 RX |
| **PA10** | USART1_RX | AF7 推挽 + 内部上拉 | CubeMX + BSP | 上拉同样在 `Stm32Uart::Init` 补 |
| **PA13** | SWDIO | 复用（调试） | CubeMX（SYS） | 烧录 |
| **PA14** | SWCLK | 复用（调试） | CubeMX（SYS） | 烧录 |
| **PH0 / PH1** | HSE 8MHz 晶振 | 振荡器 | CubeMX（RCC） | **本工程用 HSE**（168MHz 靠它倍频） |
| **PA0** | TIM2_CH1（舵机 1） | AF1 推挽 | **BSP 自初始化** | 不在 `.ioc` 里 |
| **PA1** | TIM2_CH2（舵机 2） | AF1 推挽 | **BSP 自初始化** | 同上 |
| **PE0** | LED（占位） | 推挽输出 | **AppInit 传参** | 这块板**没有用户 LED**，只是占位 |

**没有配的外设**：这块板只做了"最小移植"（串口 + 定时器 + 舵机），**I2C 和 CAN 没有启用**。

---

## 3. 按功能对照

| 功能 | F103 | F407 | 差异 |
|---|---|---|---|
| 串口 TX | PA9（AF 推挽） | PA9（AF7 推挽） | 引脚相同，F4 要指定 AF 号 |
| 串口 RX | PA10 | PA10 | 相同 |
| 调试 | PA13/PA14 | PA13/PA14 | 相同 |
| 心跳定时器 | TIM3（内部时钟） | TIM3 | 相同，无外部引脚 |
| 主晶振 | PD0/PD1（**未用**） | PH0/PH1（**在用**） | F4 靠 8MHz 倍频到 168MHz |
| 板载 LED | PC13（低电平亮） | **无** | F407 用 PE0 占位 |
| 舵机 PWM | PA0 / PA1（TIM2 CH1/CH2） | PA0 / PA1 | 相同 |
| I2C | PB6 / PB7 | **无** | 移植时砍掉 |
| CAN | PA11 / PA12 | **无** | 移植时砍掉 |

---

## 4. 三种引脚的"配置者"不同

| 类型 | 谁决定 | 例子 | 换板子改哪 |
|---|---|---|---|
| **外设复用脚** | CubeMX | PA9/PA10、PB6/PB7、PA11/PA12、PH0/PH1 | 改 CubeMX 重新生成 |
| **BSP 自初始化脚** | 代码（BSP） | PA0/PA1（舵机 PWM） | 改 `AppInit.cpp` 构造参数 |
| **普通 GPIO** | 代码（App/BSP） | PC13、PE0（LED） | 改 `AppInit.cpp` 的 `BoardLed(...)` |

**记住**：只有第一种在 `.ioc` 里；后两种在代码里，`CubeMX` 看不到。

---

## 5. 换板子时必须检查的四件事

1. **引脚是否被占**：新板可能把 PA0 接了按键、PA9 接了屏
2. **复用功能对不对**：`TIM2_CH1` 只能是 PA0/PA5/PA15（重映射），不能随便选
3. **电平极性**：LED 是高电平亮还是低电平亮（决定 `BoardLed` 第三个参数）
4. **有没有上下拉**：串口 RX 悬空会收噪声，I2C 必须有外部上拉

---

## 6. 怎么自己查某个引脚能干什么

| 方法 | 步骤 |
|---|---|
| **CubeMX** | 点芯片图上的引脚 → 弹出的列表里只显示"这个脚支持的功能" |
| **数据手册** | 搜 `STM32F407xx datasheet` → "Alternate function mapping" 表格 |
| **参考手册** | 查外设章节，看它支持哪些引脚（RM0090 / RM0008） |
| **板子原理图** | 确认这个脚有没有接别的东西（电阻、按键、屏） |

---

## 7. 一句话

> **F103 用了 11 个脚，F407 只用了 6 个（最小移植）；共用的是 PA9/PA10/PA13/PA14 和 PA0/PA1，差异在晶振（PD vs PH）和外设数量（F407 砍掉了 I2C/CAN）。**
> 引脚分三类：CubeMX 配的、BSP 自初始化的、App 传参的——换板子要分别处理。
