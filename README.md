# Embedded Framework 鈥?STM32 C++17 鍒嗗眰妗嗘灦

鍩轰簬 STM32F103C8T6 鐨勫祵鍏ュ紡杞欢妗嗘灦锛?*C++17 + 闈㈠悜鎺ュ彛 + FreeRTOS + CMake**銆?澶栬鍙€氳繃缁熶竴鎺ュ彛鏆撮湶锛屼笟鍔′唬鐮佷笉鐩存帴璋冪敤 HAL锛涙崲鑺墖鍙敼涓€涓粍鍚堟牴鏂囦欢銆?
> 宸插湪 **STM32F103C8T6** 涓?**STM32F407VET6** 涓ゅ潡鏉垮瓙涓婂疄鏈洪獙璇併€?
## 鑰冩牳浠诲姟绱㈠紩

鏈粨搴撴槸**涓讳粨搴?*锛屽叾浠栦换鍔＄殑浠撳簱浠?**git submodule** 褰㈠紡鎸傚湪涓嬮潰锛?
| 鐩綍 | 瀵瑰簲浠撳簱 | 鍐呭 |
|---|---|---|
| 浠撳簱鏍圭洰褰?| `Embedded_Framework` | 浠诲姟涓€锛欳++17 鍒嗗眰妗嗘灦锛圲ART / I2C / CAN / TIM / PWM + FreeRTOS锛?|
| `My_framework_F407/` | `Embedded_Framework_F407` | 浠诲姟涓€路绉绘锛氬悓涓€濂楁鏋惰窇鍦?STM32F407VET6 涓?|
| `tasks/task02_gimbal_hw/` | `Gimbal_F407_Hardware` | 浠诲姟浜岋細浜戝彴纭欢宸ョ▼ |
| `tasks/task03_cartpole/` | `Helios27_T3_CartPole` | 浠诲姟涓夛細CartPole |
| `tasks/task04_helios/` | `helios-task04` | 浠诲姟鍥?|

```powershell
# 涓€娆℃媺鍏紙鍚墍鏈夊瓙妯″潡锛?git clone --recursive https://github.com/flyang-6/Embedded_Framework.git

# 宸茬粡 clone 杩囩殑
git submodule update --init --recursive
```


---

## 鐗规€?
- **涓夊眰鏋舵瀯**锛歚Common/`锛圡odule锛岄浂 HAL 渚濊禆锛夆啋 `Bsp/`锛堟澘绾ч┍鍔級鈫?`App/`锛堝簲鐢?浠诲姟锛?- **缁熶竴鎺ュ彛**锛歚IUart` / `II2c` / `ICan` / `ITimer` / `IPwm`锛岀函铏氬熀绫?+ 铏氭瀽鏋?- **缁熶竴閿欒鐮?*锛?1 绉?`ErrorCode`锛屽垵濮嬪寲澶辫触 / 瓒呮椂 / 鏍￠獙澶辫触閮芥湁鏄庣‘杩斿洖鍊?- **缁熶竴鏃ュ織**锛歚Logger` 閫氳繃 `IUart*` 杈撳嚭锛屼笉渚濊禆 `printf` 閲嶅畾鍚?- **澶栬澶氭柟寮?*锛歎ART锛堥樆濉?+ DMA/IDLE锛夈€両2C锛堥樆濉?+ 涓柇锛夈€丆AN锛堥樆濉?+ 涓柇锛夈€乀IM/PWM锛堜腑鏂級
- **FreeRTOS**锛? 涓换鍔★紝闃熷垪 / 淇″彿閲忎袱绉嶉€氫俊鏂瑰紡锛屼紭鍏堢骇涓庢爤澶у皬鏈夋槑纭緷鎹?- **甯у崗璁?*锛歚AA 55 LEN PAYLOAD CRC8`锛屾牎楠屽け璐ヨ繑鍥?`ERR_CHECKSUM_FAIL`
- **鍙Щ妞?*锛欶1 鈫?F4 鍏辩敤 `Common/` 涓?`Bsp/`锛岀Щ妞嶅彧鏀?`App/AppInit.cpp` + `Core/`

---

## 鏋舵瀯

```
鈹屸攢鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹?鈹?Application (App/)                           鈹?鈹?  AppInit  UartEchoTask  CanEchoTask         鈹?鈹?  HeartbeatTask  ServoTask                   鈹?鈹斺攢鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹攢鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹?                    鈹?鍙緷璧栨帴鍙ｏ紙IUart& / ICan& 鈥︼級
鈹屸攢鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈻尖攢鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹?鈹?Module (Common/)   闆?HAL 渚濊禆                鈹?鈹?  ErrorCode  Logger  FrameCodec              鈹?鈹?  IUart  II2c  ICan  ITimer  IPwm  Servo     鈹?鈹斺攢鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈻测攢鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹?                    鈹?瀹炵幇锛坥verride锛?鈹屸攢鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹粹攢鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹?鈹?BSP (Bsp/)   鍞竴鍏佽鍖呭惈 HAL 鐨勫湴鏂?          鈹?鈹?  Stm32Uart  Stm32I2c  Stm32Can              鈹?鈹?  Stm32Timer  Stm32Pwm  BoardLed             鈹?鈹斺攢鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹攢鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹€鈹?                    鈹?              STM32 HAL / CMSIS
```

---

## 鐩綍

| 鐩綍 | 鍐呭 |
|---|---|
| `Common/` | 鎺ュ彛銆侀敊璇爜銆佹棩蹇椼€佸抚鍗忚銆佽埖鏈烘ā鍨嬶紙Module 灞傦級 |
| `Bsp/` | STM32 澶栬椹卞姩瀹炵幇锛圔SP 灞傦級 |
| `App/` | 缁勫悎鏍逛笌 FreeRTOS 浠诲姟锛圓pplication 灞傦級 |
| `Core/` `Drivers/` `Middlewares/` | STM32CubeMX 鐢熸垚 / ST HAL / FreeRTOS |
| `docs/` | 鏂囨。锛堣涓嬶級 |

---

## 蹇€熷紑濮?
### 缂栬瘧

```powershell
cmake -S . -B build -G "Ninja" `
  -DCMAKE_TOOLCHAIN_FILE=cmake/gcc-arm-none-eabi.cmake
cmake --build build
```

闇€瑕?`arm-none-eabi-gcc`锛堟湰鏂囩敤 14.3锛変笌 Ninja銆?
### 鐑у綍锛圖AP-LINK / pyOCD锛?
```powershell
pyocd flash -t stm32f103c8 build/My_framework.elf
pyocd reset  -t stm32f103c8
```

### 涓插彛

115200 / 8N1锛屾帴 PA9(TX) / PA10(RX)銆備笂鐢靛簲鐪嬪埌锛?
```text
[INFO ][APP] framework boot
[INFO ][APP] i2c ready (100000Hz)
[INFO ][APP] can ready
[INFO ][APP] timer ready (1000ms)
[INFO ][APP] servo ready (2x SG90 on TIM2 CH1/CH2)
[INFO ][APP] framework ready
```

鍙戜竴甯?`AA 55 03 01 02 03 72`锛圚EX锛夊簲鍘熸牱杩斿洖銆?
---

## 婕旂ず瑙嗛

| 瑙嗛 | 鍐呭 | 閾炬帴 |
|---|---|---|
| F103 鍏ㄥ姛鑳?| 鍚姩鏃ュ織銆佷覆鍙ｅ洖鏄俱€丆RC 鏍￠獙澶辫触銆丆AN 鍥炵幆銆佸績璺崇伅 | [media/demo_f103.mp4](media/demo_f103.mp4) |
| F407 绉绘 | 鍚屼竴濂楁鏋跺湪 168MHz 涓婄殑鍚姩鏃ュ織銆佸洖鏄俱€丆RC 閿欒 | [F407 浠撳簱](https://github.com/flyang-6/Embedded_Framework_F407) 鐨?`media/demo_f407.mp4` |

---

## 鏂囨。

| 鏂囨。 | 鍐呭 |
|---|---|
| [Architecture.md](docs/Architecture.md) | 鏋舵瀯鍥俱€佸垎灞傚師鍒欍€佺洰褰曟爲 |
| [Interface_and_Porting.md](docs/Interface_and_Porting.md) | 鎺ュ彛濂戠害銆佷笁绉嶉€氫俊鏂瑰紡瀵圭収銆佺Щ妞嶅叓姝?|
| [CubeMX_Config_Guide.md](docs/CubeMX_Config_Guide.md) | 姣忎釜 CubeMX 閫夐」鐨勫惈涔夛紙鏃堕挓鏍戙€丏MA銆丆AN 浣嶆椂搴忋€丗reeRTOS锛?|
| [File_Map.md](docs/File_Map.md) | 閫愭枃浠惰鏄庯紙`.h`/`.cpp`/`.s`/`.ld` 鍚勬槸浠€涔堬級 |
| [Cpp_Keywords_Guide.md](docs/Cpp_Keywords_Guide.md) | 闈㈠悜 C 绋嬪簭鍛樼殑 C++ 鍏抽敭瀛楄鏄?|
| [Board_Bringup_Guide.md](docs/Board_Bringup_Guide.md) | 鎷垮埌鏂版澘瀛?+ CubeMX 浠庨浂閰嶅埌鑳借窇 |
| [F407_Porting_Report.md](docs/F407_Porting_Report.md) | F407 绉绘鎶ュ憡锛堜换鍔′功绗?5 鏉＄殑璇佹嵁锛?|
| [Step2_Layering_Refactor.md](docs/Step2_Layering_Refactor.md) | 鍒嗗眰閲嶆瀯璁板綍涓庤俯鍧?|
| [AI_Agent_Session_Log.md](docs/AI_Agent_Session_Log.md) | **AI Agent 鍗忎綔璁板綍**锛氬垎宸ャ€佸喅绛栥€侀獙璇佹柟寮?|
| [Interview_QnA.md](docs/Interview_QnA.md) | **闈㈣瘯棰樺簱**锛氬叚澶т富棰?31 棰橈紝鍚彛璇寲绛旀 |
| [Video_Script.md](docs/Video_Script.md) | 娴嬭瘯瑙嗛鎷嶆憚鑴氭湰 |
| [Journey_Log.md](docs/Journey_Log.md) | 瀛︿範杩囩▼闂瓟 |

---

## 璧勬簮鍗犵敤

| 鏉垮瓙 | RAM | FLASH |
|---|---|---|
| STM32F103C8T6锛堝叏鍔熻兘锛?| 16488 B / 20KB锛?0.5%锛?| 58360 B / 64KB锛?9.1%锛?|
| STM32F407VET6锛堟渶灏忕Щ妞嶏級 | 21208 B / 128KB锛?6.2%锛?| 38556 B / 512KB锛?.4%锛?|

---

## 浠撳簱缁撴瀯锛氫富浠撳簱 + 瀛愭ā鍧?
鏈粨搴撴槸**涓讳粨搴?*锛孎407 绉绘宸ョ▼浣滀负 **git submodule** 鎸傚湪 `My_framework_F407/` 涓嬶細

```powershell
# 鍏嬮殕鏃惰繛瀛愭ā鍧椾竴璧锋媺
git clone --recursive https://github.com/flyang-6/Embedded_Framework.git

# 宸茬粡 clone 杩囩殑锛岃ˉ鎷夊瓙妯″潡
git submodule update --init --recursive
```

| 浠撳簱 | 璇存槑 |
|---|---|
| **Embedded_Framework**锛堟湰浠撳簱锛?| STM32F103C8T6 鍏ㄥ姛鑳芥鏋?+ 鍏ㄩ儴鏂囨。 + 婕旂ず瑙嗛 |
| [Embedded_Framework_F407](https://github.com/flyang-6/Embedded_Framework_F407) | 浣滀负瀛愭ā鍧楁寕杞斤紝瀵瑰簲浠诲姟涔︾ 5 鏉?鎹㈠瀷鍙锋渶灏忕Щ妞?锛岃瘉鎹 [docs/F407_Porting_Report.md](docs/F407_Porting_Report.md) |
