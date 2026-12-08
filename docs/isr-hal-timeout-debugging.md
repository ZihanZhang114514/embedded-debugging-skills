# STM32 中断内阻塞发送与 HAL 超时卡死：排查与使用指南

供机器人战队排查固件卡死、莫名重启和数据丢帧时使用。配套的 agent skill 位于 `.agents/skills/diagnose-isr-hal-timeouts/`：它让 agent 先算超时预算、再查 Tick 来源、然后才谈中断优先级，而不是看到 `HAL_UART_Transmit` 就判定死锁。

> 2026-12 修订：补入一次真实工程的复核结论（H7 + CubeMX + FreeRTOS，HAL 时基在 TIM6、通信中断在优先级 5）。这次复核的价值不在"又抓到一个 bug"，而在于**在代码合入之前就证明了超时参数是死代码**。

## 一句话结论

**在外设 ISR 里调用可能等待硬件标志的阻塞函数；该函数的超时用 `HAL_GetTick()` 计算；而推进这个 tick 的中断优先级数值更大（更不紧急）、抢不进当前 ISR——那么超时判断永远为假，你写多少 ms 都没用。** 但"阻塞调用"本身不等于"死锁"，还必须证实"等待的标志不变"。

而且这类缺陷的症状常常**不是卡死而是重启**：看门狗由一个任务喂，ISR 不返回 → 任务不运行 → 约 0.5 s 后复位。现象是"跑一阵莫名重启"，很难联想到这一行代码。

## 0. 五分钟自检（先做这张表，再谈优先级）

| 检查项 | 命令或位置 | 期望结果 |
| --- | --- | --- |
| 断点停在哪 | 调试器调用栈、`IPSR`、`PRIMASK`、PC | 停在 `while` 轮询标志处，`IPSR != 0` |
| 调用的超时参数 | 调用点 | 记下 `Size` 和 `Timeout` 两个数字 |
| 超时够不够 | `Size × 10 × 1000 / 波特率` | 小于 `Timeout/2` 才安全 |
| Tick 从哪来 | `HAL_GetTick`、`HAL_IncTick`、`stm32*_hal_timebase_tim.c`、`TICK_INT_PRIORITY`、`FreeRTOSConfig.h` | 找到真正递增 Tick 的中断，并记下它的**实际**优先级 |
| Tick 是否在动 | 在等待循环里连续读两次 `uwTick` | 两次相同 = Tick 没在动 |
| 中断优先级 | `NVIC_GetPriority`、优先级分组 | 数值越大优先级越低；15 抢不到 5 |
| 返回值 | 调用点 | 丢弃返回值 = 丢帧无人知道 |
| 看门狗 | `HAL_IWDG_Refresh` 调用点、IWDG 分频/重装、启动时读 `RCC->RSR` | 重置周期多少？复位原因有没有记录？ |

## 1. 案例代码（`refer_code.c`，共 15 行）

```c
 1  void imu_data_transmit_to_pc(float acc[3], float gyr[3])
 2  {
 3      uint8_t tx_buf[30];
 4
 5      tx_buf[0] = 0xEF;
 6      memcpy(&tx_buf[1], acc, 3 * sizeof(float));
 7      memcpy(&tx_buf[13], gyr, 3 * sizeof(float));
 8      tx_buf[25] = 0;
 9      for (int i = 0; i < 25; i++)
10      {
11          tx_buf[25] += tx_buf[i];
12      }
13      tx_buf[26] = 0xFE;
14      HAL_UART_Transmit(&huart10, tx_buf, 27, 3);
15  }
```

帧格式：`0xEF | acc[0..2] | gyr[0..2] | 校验和 | 0xFE`，共 27 字节，第 27–29 字节不用。逐行读下来有九个问题（D8、D9 是这次复核新增的）：

| 编号 | 问题 | 位置 | 后果 |
| --- | --- | --- | --- |
| D1 | 阻塞发送带有限超时，且被优先级 5 的 ISR 调用；HAL 时基 TIM6 在优先级 15，抢不进来 | 第 14 行 | **超时是死代码**：标志不变就永远出不来 |
| D2 | 27 字节 @115200 要 2.34 ms，3 ms 只剩 0.66 ms 余量；≤57600 必然超时 | 第 14 行 | 偶发丢帧，与 D1 独立 |
| D3 | 返回值被丢弃 | 第 14 行 | `HAL_BUSY` / `HAL_TIMEOUT` 静默丢帧 |
| D4 | 接收窗口被吃掉：82 字节 @100 Hz 占满 7.1/10 ms，帧间只剩 2.9 ms | 第 14 行 + 驱动重挂 DMA 的位置 | 下一帧包头丢失、CRC 错误涨 |
| D5 | 只有 8 位校验和，没有序号 | 第 8–13 行 | 上位机能发现"错"，发现不了"丢" |
| D6 | 直接 memcpy 浮点数，隐含 IEEE-754 小端约定 | 第 6–7 行 | ABI/字节序一变，上位机解析全错 |
| D7 | 若改成 `_IT`/`_DMA` 而缓冲区仍是第 3 行的局部数组 | 第 3 行 | 函数返回后缓冲区失效，DMA 发垃圾 |
| D8 | 字段有效性依赖协议模式：模块跑 Modbus 时加速度寄存器根本没读，`acc[]` 一直是初值 | 调用方数据源 | 帧照发，但加速度恒为 0，无任何报错 |
| D9 | 帧头 `0xEF`、帧尾 `0xFE` 会出现在 24 字节 float 数据区里（≈17%） | 第 5–13 行 | 上位机若"遇 0xFE 就断帧"会错位，必须定长 27 字节解析 |

## 2. 复核结论：这套配置里，"3 ms 超时"是死代码

复核对象是一个 STM32H7 + CubeMX + FreeRTOS 工程。关键事实都能从工程文件里读出来：

| 项 | 值 | 出处 |
| --- | --- | --- |
| HAL 时基 | TIM6（`stm32h7xx_hal_timebase_tim.c`） | 工程 HAL 源码 |
| `TICK_INT_PRIORITY` | **15**（4 位优先级里最低） | `stm32h7xx_hal_conf.h` |
| TIM6 中断实际优先级 | **15** | `.ioc` 的 `NVIC.TIM6_DAC_IRQn` |
| UART / DMA / FDCAN 中断优先级 | **5** | 同上 |
| `configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY` | 5 | `FreeRTOSConfig.h` |
| 看门狗 | LSI≈32 kHz、分频 4、重装 4095 → **约 512 ms**；由 1 ms 任务喂 | `iwdg.c` + 任务代码 |
| IMU 链路 | 115200 8N1，`HAL_UARTEx_ReceiveToIdle_DMA`，82 字节二进制帧 @100 Hz | 驱动 |

推导链只有五步：

1. IMU 的 IDLE 事件触发时，HAL **已经停掉接收 DMA**，然后才回调解析函数——解析跑在 USART2 中断（优先级 5）里。
2. 在解析函数末尾加一句阻塞发送：`HAL_UART_Transmit` 先取 `tickstart = HAL_GetTick()`，再轮询 `TXE`/`TC`。
3. `HAL_GetTick()` 只在 TIM6 中断里递增，而 TIM6 优先级 15 **抢不进** 优先级 5。
4. 于是 `HAL_GetTick() - tickstart` 在整个 ISR 里恒等于 0，`Timeout = 3` 永远不成立——**这个参数只是写在代码里的愿望**。
5. 一旦 `TC` 因为任何原因不置位（波特率/时钟/485 方向/错误标志），ISR 永不返回；喂狗任务无法运行 → **约 512 ms 后 IWDG 复位整板**。

### 为什么"症状是重启"也要按这条查

看门狗由任务喂，就意味着**任何"卡在中断里"的问题都会表现为重启**。排查顺序改为：

1. 启动时读复位原因（`RCC->RSR`、`RCC_FLAG_IWDG1RST`），先确认是不是看门狗复位，而不是电源/引脚/软件复位。
2. 若是 IWDG：找 `HAL_IWDG_Refresh` 在哪个任务里，再看有没有 ISR 在该任务能跑之前就卡住。
3. 反过来也要警惕：**把喂狗放进最快的那个任务里**，会把"卡死"伪装成"偶发丢数据"，让真正的 bug 更难被发现。

## 3. 超时预算与接收窗口：两个都要算

### 3.1 超时预算（27 字节，8N1 = 10 bit/字节）

| 波特率 | 整帧时间 | 3 ms 够吗 |
| --- | --- | --- |
| 9600 | 28.1 ms | 不够 |
| 38400 | 7.0 ms | 不够 |
| 57600 | 4.7 ms | 不够 |
| 115200 | 2.34 ms | 只剩 0.66 ms，悬 |
| 460800 | 0.59 ms | 够，但 ISR 里仍不该阻塞 |
| 921600 | 0.29 ms | 够，但 ISR 里仍不该阻塞 |

**这张表本身就是结论**：不管优先级怎么配，≤115200 时这个调用都是欠预算的。HAL 的 `Timeout` 是**整次调用**的总预算，不是每字节预算——等待最后一个停止位发出的 `TC` 也算在里面。

### 3.2 接收窗口（只有驱动用 IDLE + DMA 时才存在）

`HAL_UARTEx_ReceiveToIdle_DMA` 这类驱动：IDLE 来了先停 DMA，处理完才在回调**末尾**重新挂上。中间这段时间接收是"聋"的。

| 参数 | 数值 |
| --- | --- |
| 单帧 | 82 字节 @115200 = **7.1 ms** |
| 周期 | 100 Hz = 10 ms |
| 帧间空隙 | **约 2.9 ms** |

阻塞 2.6 ms（30 字节帧）+ 解析时间，正好把这个空隙吃干 → 下一帧的包头在 DMA 关闭期间到达 → 丢失 → 组帧失步 → CRC 错误计数一路涨。**这条即使不卡死、不重启，也一定会发生。**

## 4. 把发送挪到任务里，还有三件事要处理

"别在中断里发"只是第一步。挪进任务后仍然要回答：

1. **任务周期会被撑长。** 30 字节阻塞 2.6 ms，放在 2 ms 周期的任务里 → 实际变成 4.6 ms；这个任务里靠 `HAL_GetTick()` 判的轮询周期、超时时间全部被拉粗（例如 10 ms 轮询 + 6 ms 回包超时，粒度变成 2.5 ms 以上，可能误判超时）。对策：降采样率、加大任务周期，或单独开一个发送任务。
2. **同一个串口句柄的两条发送路径会互抢。** 回包走 `HAL_UART_Transmit_DMA`，新功能走 `HAL_UART_Transmit`，两者共用 `gState`：一方在发，另一方立即拿到 `HAL_BUSY` 并静默丢帧。要显式判忙 + 计数，并统一成一个发送出口。
3. **字段有效性要按模式确认（D8）。** 同一份驱动常同时支持二进制流和 Modbus：Modbus 模式可能只读角速度寄存器，`acc[]` 永远是初值。此时帧照发、校验照过，上位机看到的是恒 0 的加速度。发之前先打一行 `acc[]` 确认。

## 5. 实际采用的修复

思路：**中断里只搬数据，任务里才阻塞发送**。三段代码，都不需要改驱动结构。

### 第一段：中断侧只发布快照（约 1 µs）

```c
volatile uint8_t g_imu_tx_req = 0u;      /* 1 = 有新快照等任务来取 */
static float     s_imu_snap[6];          /* acc xyz + gyr xyz */

static void imu_publish_snapshot(void)   /* 在解析函数末尾调用 */
{
    s_imu_snap[0] = hi14.acc[0];  s_imu_snap[1] = hi14.acc[1];  s_imu_snap[2] = hi14.acc[2];
    s_imu_snap[3] = hi14.gyro[0]; s_imu_snap[4] = hi14.gyro[1]; s_imu_snap[5] = hi14.gyro[2];
    g_imu_tx_req  = 1u;                  /* 绝不在这里调串口发送 */
}

void imu_take_snapshot(float acc[3], float gyr[3])   /* 调用方负责临界区 */
{
    acc[0] = s_imu_snap[0]; acc[1] = s_imu_snap[1]; acc[2] = s_imu_snap[2];
    gyr[0] = s_imu_snap[3]; gyr[1] = s_imu_snap[4]; gyr[2] = s_imu_snap[5];
}
```

### 第二段：任务侧才真正发（带降采样与忙判断）

```c
#define IMU_TX_DECIM 5u                  /* 100 Hz 采样 → 20 Hz 外发 */

void app_gyro(void *argument)
{
    static uint32_t decim = 0u;

    for (;;)
    {
        gyro_step();                     /* 协议状态机，逻辑不动 */

        if (g_imu_tx_req != 0u)
        {
            g_imu_tx_req = 0u;
            if (++decim >= IMU_TX_DECIM)
            {
                float acc[3], gyr[3];
                decim = 0u;

                taskENTER_CRITICAL();    /* 6 个 float，几微秒 */
                imu_take_snapshot(acc, gyr);
                taskEXIT_CRITICAL();

                /* 与 DMA 回包共用句柄：忙就丢这一帧，不在这里等 */
                if (huart10.gState == HAL_UART_STATE_READY)
                {
                    imu_data_transmit_to_pc(acc, gyr);
                    imu_tx_ok_cnt++;
                }
                else
                {
                    imu_tx_drop_cnt++;
                }
            }
        }
        osDelay(2);
    }
}
```

### 第三段：让下一个人看得懂

在 `imu_data_transmit_to_pc` 的注释里写清三件事：**这个函数会阻塞**、**只能在任务里调用**、**原因（TIM6 优先级 15，USART2 中断优先级 5，Tick 不递增）**。再留 `imu_tx_ok_cnt` / `imu_tx_drop_cnt` 两个计数器在 Live Watch 里看。一段好注释比一条没测过的规范有用。

## 6. 改了代码，还要改 `.ioc`

CubeMX 工程只有一个真相源：**`.ioc`**。改生成出来的代码而不改它，下一次点 "Generate Code" 会静默把修好的东西还原——中断优先级、使能的外设、HAL 时基、`FreeRTOSConfig.h` 里的 `configMAX_SYSCALL_INTERRUPT_PRIORITY` / 堆大小 / tick 频率，全都在列。这类回归最阴的地方是**几周后才复现，而且 diff 里什么都看不到**。

| 你改了什么 | `.ioc` 里对应的位置（不同版本 key 名略有差异） |
| --- | --- |
| 使能/关闭外设 | `Mcu.IPNb` 计数、`Mcu.IPx` 列表、`ProjectManager.functionlistsort` 里的 `MX_<IP>_Init` |
| 改中断抢占优先级 | `NVIC.<IRQn>=true:<prio>:<subprio>:…`（冒号可能被转义成 `\:`） |
| 换 HAL 时基（SysTick ↔ TIM6/TIM7） | `TIM6`/`TIM7` 段 + `NVIC.TIM6_DAC_IRQn`；`TICK_INT_PRIORITY` 会写进 `stm32xx_hal_conf.h` |
| 挪引脚 / 复用功能 / GPIO 标签 | `Pin.<port><pin>.Signal`、`Pin.<port><pin>.GPIO_Label` |
| 新建/删除 RTOS 任务、改堆、改 tick、改 syscall 优先级 | `FREERTOS.*` 一组 key，生成 `freertos.c` 和 `FreeRTOSConfig.h` |

**动 `.ioc` 之前必须先问 user**，不要在没人同意的情况下自己改。原因很实际：

- CubeMX 可能正开着，工程状态在内存里，它一保存就把你的手改覆盖掉；
- 文件可能有人在改，或属于别人负责的工程；
- 它是扁平 `key=value` 格式，写坏一行可能让工程直接打不开。

问的时候说清"准备改哪几个 key、为什么"，等确认。

**找文件**：从被改源码所在目录**逐级往上**找 `*.ioc`，不是只看工程根目录。CubeMX 工程常把它放在 `MDK-ARM/`、`Core/`、`CubeIDE/` 的同一级或上一级：

```powershell
$dir = "D:\path\to\edited\dir"
while ($dir) { Get-ChildItem $dir -Filter *.ioc -File -ErrorAction SilentlyContinue; $dir = Split-Path $dir -Parent }
```

**改完怎么验**：先备份（`R1.ioc.bak-日期`）→ 只动必要的 key → 保证"外设计数 = IP 列表条数、每个新外设都在初始化函数列表里、每条 `NVIC.*` 和 C 代码里的优先级一致、没有重复 key" → **用 CubeMX 重新生成一次（或 diff 生成结果）来验证**，不要只凭"看起来对"。如果 user 说"我在 CubeMX 里改"，就把它记成待办，别自己动——**没同步的 `.ioc` 就是一颗定时回归炸弹**。

## 7. 这套修复的残留风险（要写清，不要藏）

- **3 ms 仍然是欠预算的。** 任务里也会被优先级 5 的中断抢占，累计超过 0.66 ms 就可能在中途返回 `HAL_TIMEOUT`，总线上留下半截帧。建议 `Timeout ≥ 2×帧时间+2`（115200 下取 7 ms），或直接上 `_IT`/`DMA`。
- **标志清得太早。** 先 `g_imu_tx_req = 0` 再进临界区拷贝：ISR 在两者之间发布的一帧会被丢掉。20 Hz 下影响很小，100 Hz 下需要序号或双缓冲。
- **`gState == READY` 只是"看一眼"，不是"占住"。** 判断与调用之间 DMA 回包可能启动，最终靠 `HAL_BUSY` 分支和丢帧计数兜底。
- **只有一个快照槽、只发 20 Hz。** 上位机拿到的是降采样数据，必须写进协议文档，否则算法同学会按 100 Hz 去积分。
- **D8 没被这个修复解决。** 模块跑 Modbus 时，帧里仍然是 0 加速度。

## 8. 验证清单

1. 人为制造"标志不变"（错波特率、拔线），确认修复后**不重启**、ISR 正常返回。
2. 故障期间看 `uwTick` 是否仍在递增——修好后断点处 Tick 不应冻结。
3. 连续跑几分钟后读复位原因：出现 IWDG 标志说明还有别的地方在中断里卡住。
4. 按生产帧率连续跑，`imu_tx_ok_cnt` / `imu_tx_drop_cnt` 应为 0 或有解释；上位机逐帧校验和、统计丢帧序号。
5. 用 GPIO 翻转测量 ISR 进出时间：正确实现是微秒级，不是毫秒级。
6. 在**实际运行模式**下打印一次 `acc[]`，确认 D8 不是恒 0。

## 9. 常见误判

- **"用了 `HAL_UART_Transmit` 就会死锁"**：不对。标志自变时调用会正常返回。
- **"我给了 3 ms 超时，所以安全"**：在 ISR 里，Tick 不动 → 这个参数不起作用。**超时值不是保护，能递增的时基才是保护。**
- **"板子重启不是这个 bug，是电源问题"**：先读 `RCC->RSR`。任务喂狗 + 中断不返回 = 稳定的 0.5 s 复位，看起来非常像电源问题。
- **"`HAL_BUSY` 就是卡死"**：不是。句柄忙时立即返回，是丢帧。
- **"把 TIM6/SysTick 优先级调到最高就好了"**：会踩 FreeRTOS 的坑。时基优先级高于 `configMAX_SYSCALL_INTERRUPT_PRIORITY` 后，`FromISR` 与临界区语义都被破坏，而且只是把设计缺陷盖住。
- **"改成 `_IT`/`_DMA` 就完事"**：缓冲区若是栈上的局部数组，会变成新的内存错误（D7）。
- **"丢帧只是带宽不够"**：先算接收窗口（3.2 节）。带宽够但窗口被阻塞吃干，一样丢。

## 10. 怎么让 agent 用

把整个 `.agents/skills/diagnose-isr-hal-timeouts/` 目录放进工程，在支持 skill 的 Codex / Claude Code / DeepSeek Harness 里说：

> 用 `$diagnose-isr-hal-timeouts` 检查这段通信代码为什么会在中断里卡死或重启。先核对超时预算和 Tick 来源，再谈优先级；给出证据链和最小修复。

尽量同时提供：`stm32*_it.c`、外设驱动、`FreeRTOSConfig.h`、`.ioc`（或实际 NVIC 配置）、对应版本的 HAL 源码、`stm32*_hal_conf.h`（看 `TICK_INT_PRIORITY`）、能稳定复现的操作步骤。只有业务代码时，agent 应把缺失部分标为假设。

## 11. 资料边界与贡献

本文的证据分两级，引用时请区分：

- **A 级（已核对原文）**：`refer_code.c` 15 行，`HAL_UART_Transmit` 在第 14 行，27 字节、3 ms 超时，返回值被丢弃。D2/D3/D5/D6/D7/D9 仅凭该文件与算术即可成立。
- **B 级（已复核工程配置）**：H7 + CubeMX + FreeRTOS、HAL 时基 TIM6 优先级 15、通信中断优先级 5、看门狗约 512 ms 由任务喂、115200 链路与 100 Hz 帧率、`ReceiveToIdle_DMA` 驱动重挂位置。D1/D4/D8 依赖这一级；行号与文件名未在本文出现，因为**该工程的源码没有随仓库提供**。

补充说明：这次是**在合入之前**发现并改掉的设计问题，没有在实际生产代码里触发过死锁。所以请把它当作"可验证的配置分析"，不要写成生产事故。

贡献新案例时请附：最小可复现代码（可脱敏）、实际配置数字（波特率、优先级、HAL 版本、看门狗参数）、观察到的现象、最终修复方式，以及"仍不确定的部分"。宁可写清边界，也不要补一个看起来完整的假结论。
