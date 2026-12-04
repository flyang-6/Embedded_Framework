# C++17 详解（面向嵌入式）

> 任务书要求"使用现代 C++ 特性（截止到 C++17）"。这篇讲清三件事：
> **C++17 到底加了什么**、**哪些能用在这块 MCU 上**、**本工程实际用了哪些**。

---

## 0. 先看清版本演进

| 标准 | 别称 | 关键新增 | 嵌入式影响 |
|---|---|---|---|
| C++98/03 | C++03 | 模板、STL、异常、RTTI | 太重，早期嵌入式很少用 |
| C++11 | C++0x | `auto`、`nullptr`、`enum class`、**右值引用**、`constexpr`、lambda、`override`/`final`、线程库 | **嵌入式能用 C++ 的起点** |
| C++14 | — | 泛型 lambda、`constexpr` 放宽、变量模板 | 小改进 |
| **C++17** | — | **`if constexpr`**、**结构化绑定**、**`__has_include`**、`inline` 变量、`[[nodiscard]]`、`std::optional/variant/string_view`、CTAD、折叠表达式 | **本工程的目标版本** |
| C++20 | — | 概念（concepts）、协程、模块、`std::span`、三路比较 | 编译器支持不全，MCU 上慎用 |

一句话：**C++11 让它"能用"，C++17 让它"好用"。**

---

## 1. C++17 语言特性（挑嵌入式相关的讲）

### 1.1 `if constexpr` —— 编译期分支

```cpp
template <typename T>
void send(const T& v) {
    if constexpr (std::is_integral_v<T>) {
        write_int(v);       // 只有 T 是整数时，这一支才被编译
    } else {
        write_bytes(&v, sizeof(v));
    }
}
```

普通 `if` 两支都要能编译通过；`if constexpr` 不满足条件的分支**直接被丢弃**，不会报错。
用途：写"一个驱动适配多种参数类型"，不用为每种类型重载。

> 本工程没用（没有模板泛型的需求）。面试问到，说"知道能用来做编译期分支、避免模板实例化无用代码"即可。

### 1.2 结构化绑定

```cpp
auto [code, value] = read_sensor();   // 相当于拆开 pair/tuple/struct
```

零开销，编译器直接映射到成员。适合返回"错误码 + 结果"的组合。

> 本工程用"返回 `ErrorCode` + 出参指针"的写法，没用结构化绑定；但这是可以改造的点。

### 1.3 `__has_include` —— 判断头文件存不存在

```cpp
#if __has_include("can.h")
#  include "can.h"
#  define APP_HAS_CAN 1
#endif
```

**本工程真用了**（`App/AppInit.cpp`）：CubeMX 没配 CAN 时，`can.h` 不存在，整段 CAN 初始化自动跳过——这就是"渐进式开发"能成立的原因。

### 1.4 `inline` 变量

C++17 之前，头文件里定义全局变量会被多个 `.cpp` 包含后"重复定义"报错。
C++17 起，`inline constexpr` 变量可以放头文件：

```cpp
// Common/Config.hpp
inline constexpr uint32_t kUartBaudrate = 115200;
```

> 本工程用"匿名 `namespace` + `constexpr`"达到同样效果（`Stm32Uart.cpp` 的 `kMaxUarts`）。

### 1.5 属性 `[[nodiscard]]` / `[[maybe_unused]]` / `[[fallthrough]]`

```cpp
[[nodiscard]] ErrorCode Init(uint32_t baud);   // 忽略返回值 → 编译警告
```

这是**最契合本工程需求**的 C++17 特性：任务书要求"不允许静默失败"，`[[nodiscard]]` 能在**编译期**抓住"调了但没检查返回值"的情况。

### 1.6 其它（了解即可）

| 特性 | 一句话 |
|---|---|
| 类模板实参推导 CTAD | `std::pair p{1, 2};` 不用写 `<int,int>` |
| 折叠表达式 | 可变参数模板里 `(args + ...)` 一次展开 |
| 嵌套命名空间 | `namespace a::b::c {}` |
| `constexpr` lambda | lambda 也能在编译期求值 |
| 保证复制消除 | `T obj = makeT();` 不再产生临时对象 |
| `std::byte` | 真正的"字节"类型，代替 `unsigned char` |

---

## 2. C++17 标准库（哪些能用、哪些别碰）

| 组件 | 作用 | 嵌入式可用性 | 说明 |
|---|---|---|---|
| `std::optional<T>` | "可能有值，可能没有" | ✅ 可用（小 T） | 不分配堆；大小 ≈ sizeof(T)+1 对齐 |
| `std::variant<...>` | 类型安全的 union | ⚠️ 慎用 | 大小 = 最大成员 + 索引；类型多会膨胀 |
| `std::string_view` | 只读字符串视图（不拷贝） | ⚠️ 慎用 | 零开销，但**不拥有内存**，生命周期容易出错 |
| `std::byte` | 字节类型 | ✅ 可用 | 比 `uint8_t` 语义清楚 |
| `std::clamp` / `std::gcd` / `std::lcm` | 数学小工具 | ✅ 可用 | 头文件里就实现了，无额外开销 |
| `std::size` / `std::data` | 取数组大小/指针 | ✅ 可用 | 比 `sizeof` 安全 |
| `std::apply` / `std::invoke` | 调用封装 | ✅ 可用 | 模板元编程用得到 |
| `std::any` | 任意类型容器 | ❌ 别用 | 需要 RTTI/堆，体积大 |
| `std::filesystem` | 文件系统 | ❌ 别用 | 需要操作系统支持 |
| 并行算法 `std::sort(std::execution::par, ...)` | 多线程 | ❌ 别用 | 需要线程和堆，MCU 上适得其反 |

### 一个必须知道的坑：`optional::value()` 会抛异常

```cpp
std::optional<int> v = get();
int x = v.value();      // 空的时候抛 std::bad_optional_access
```

本工程用 `-fno-exceptions`，抛异常 = 直接 `std::terminate()`（死机）。
**正确写法**：

```cpp
if (v.has_value()) { use(*v); }
int y = v.value_or(0);   // 不抛
```

同理，`variant::get<T>()` 失败也抛——要用 `std::get_if<T>(&v)`。

---

## 3. 本工程实际用到的（有据可查）

| 特性 | 标准 | 位置 | 作用 |
|---|---|---|---|
| `__has_include` | **17** | `App/AppInit.cpp` | CAN/TIM 可选编译 |
| `constexpr` | 11 | `kMaxUarts`、`kUartBaudrate` 等 10 处 | 编译期常量 |
| `enum class` | 11 | `Common/ErrorCode.hpp` | 强类型错误码 |
| `virtual` / `= 0` / `override` | 98/11 | 5 个接口、21 处 override | 接口 + 多态 |
| 虚析构 `= default` | 11 | 每个接口 | 安全 delete |
| `nullptr` | 11 | 71 处 | 空指针 |
| `static_cast` / `const_cast` / `reinterpret_cast` | 11 | 53 处 | 有检查的转型 |
| `using` 别名 | 11 | 回调类型 | 函数指针可读性 |
| 范围 `for` | 11 | 查表循环 | 简化遍历 |

构建配置（`CMakeLists.txt`）：

```cmake
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)            # 严格 ISO，不用 GNU 扩展
target_compile_options(... -fno-exceptions -fno-rtti -fno-threadsafe-statics)
```

---

## 4. 想再"亮"一点：三个低风险补丁

### 补丁 A：`[[nodiscard]]`（最推荐）

```cpp
[[nodiscard]] ErrorCode Init(uint32_t baudrate);
```

调用方忽略返回值 → 编译警告。**直接把"不允许静默失败"变成编译器强制检查**。
成本：零运行时开销；风险：如果现有代码忽略返回值，会多出一堆警告——但那些正是应该修的。

### 补丁 B：`inline constexpr` 常量放头文件

```cpp
// Common/Config.hpp
inline constexpr uint32_t kUartBaudrate = 115200;
inline constexpr uint32_t kHeartbeatMs  = 1000;
```

替代现在分散在各个 `.cpp` 里的常量。

### 补丁 C：`std::optional` 用于"查得到就返回，查不到返回空"

```cpp
[[nodiscard]] std::optional<ErrorCode> LastError() const;
```

比"返回 bool + 出参"干净。但要统一风格，别一半用 optional 一半用出参。

---

## 5. 嵌入式用 C++ 的四个取舍（面试必问）

| 取舍 | 为什么 | 本工程做法 |
|---|---|---|
| **关异常** `-fno-exceptions` | 异常表 + 展开代码占几 KB～几十 KB Flash | 所有错误用 `ErrorCode` 返回 |
| **关 RTTI** `-fno-rtti` | `dynamic_cast`/`typeid` 需要类型信息表 | 接口设计上就不需要向下转型 |
| **关静态变量线程安全** `-fno-threadsafe-statics` | 默认会给每个函数内 static 加锁，浪费 | 所有对象在 `AppInit()` 里构造，单线程 |
| **不用 STL 容器** | 不定时分配堆 → 碎片化、体积不可控 | 固定大小数组 + FreeRTOS 队列，内存编译期确定 |

一句话总结：**C++ 在嵌入式里是"零开销抽象"，前提是把异常、RTTI、动态分配这些"重"的东西关掉。**

---

## 6. 面试问答模板

**问：你项目里哪里用了 C++17？**

> 1. 构建层面：CMake 锁定 `C++17`，并关掉 GNU 扩展，保证跨工具链一致
> 2. 实际用法：`__has_include` 做可选外设的条件编译——CubeMX 没配 CAN 时那段代码自动不参与编译
> 3. 抽象层面：纯虚接口 + 虚析构 + `override`，业务层只依赖接口
> 4. 主动取舍：跑在 64KB Flash 的 F103 上，关掉异常和 RTTI，也没用 STL 容器
> 5. 可以补：`[[nodiscard]]` 能让"忽略错误码"在编译期就报警

**问：为什么不用 `std::vector` / `std::string`？**

> 它们会在运行时申请堆内存，导致碎片化和不可预测的延迟；嵌入式要求内存行为在编译期确定。
> 我们用固定大小数组 + FreeRTOS 队列，所有内存开销编译期就能算出来。

**问：虚函数有开销吗？**

> 有，但很小：对象里多一个虚表指针（4 字节），每次调用多一次间接寻址。
> 换来的是"业务层不依赖具体实现"，这笔账在架构上是划算的。

---

## 7. 一句话总结

> C++17 在嵌入式里的价值不是语法花哨，而是**三件事**：
> 编译期计算（`constexpr`、`if constexpr`）、
> 编译期检查（`[[nodiscard]]`、`override`）、
> 零开销抽象（虚函数、`optional`、`string_view`）。
> 用之前先问一句：**它会不会偷偷分配内存、会不会引入异常？**
