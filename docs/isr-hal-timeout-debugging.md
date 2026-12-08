# STM32 中断内阻塞发送与 HAL 超时卡死：排查与使用指南

供机器人战队排查固件卡死时使用。配套的 agent skill 位于 `.agents/skills/diagnose-isr-hal-timeouts/`，它会让 agent 先算超时预算、再查 Tick 来源、最后才对优先级下结论，而不是看到 `HAL_UART_Transmit` 就判定死锁。

## 一句话结论

**在外设 ISR 里调用可能等待硬件标志的 HAL 阻塞函数；该函数的超时依赖 `HAL_GetTick()`；而推进 Tick 的中断无法抢占当前 ISR——只要等待的标志不自变，超时判断永远不会成立，ISR 就不返回。** 但"阻塞调用"本身不等于"死锁"，必须同时证实"标志不变"。

本文的案例就是这种情况，而且它还叠加了第二个独立缺陷：**3 ms 超时本身就短于 27 字节帧的发送时间**。两者都必须修，否则修好优先级还会剩一个偶发丢帧。

## 0. 五分钟自检（先做这张表，再谈优先级）

| 检查项 | 命令或位置 | 期望结果 |
| --- | --- | --- |
| 断点停在哪 | 调试器调用栈、`IPSR`、`PRIMASK`、PC | 停在 `while` 轮询标志处，`IPSR != 0` |
| 调用的超时参数 | 调用点 | 记下 `Size` 和 `Timeout` 两个数字 |
| 超时够不够 | `Size × 10 × 1000 / 波特率` | 小于 `Timeout/2` 才安全 |
| Tick 从哪来 | `HAL_GetTick`、`HAL_IncTick`、`stm32*_hal_timebase_tim.c`、`FreeRTOSConfig.h` | 找到真正递增 Tick 的中断 |
| Tick 是否在动 | 在等待循环里连续读两次 `uwTick` | 两次相同 = Tick 没在动 |
| 中断优先级 | `NVIC_GetPriority`、优先级分组 | 数值越大优先级越低；15 抢不到 5 |
| 返回值 | 调用点 | 丢弃返回值 = 丢帧无人知道 |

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

帧格式：`0xEF | acc[0..2] | gyr[0..2] | 校验和 | 0xFE`，共 27 字节，第 27–29 字节不用。逐行读下来有七个问题：

| 编号 | 问题 | 位置 | 后果 |
| --- | --- | --- | --- |
| D1 | 阻塞发送带有限超时，且被 ISR 调用；HAL 用 `HAL_GetTick()` 判超时，SysTick 优先级 15 抢不到优先级 5 | 第 14 行 | **卡死**：超时永远不成立 |
| D2 | 27 字节 @115200 就要 2.34 ms，3 ms 只剩 0.66 ms 余量；≤57600 时必然超时 | 第 14 行 | 偶发丢帧，与 D1 独立 |
| D3 | 返回值被丢弃 | 第 14 行 | `HAL_BUSY` / `HAL_TIMEOUT` 静默丢帧 |
| D4 | 27 字节 @115200 最多约 427 帧/秒，200 Hz IMU 加其它流量会打满 | 第 14 行 | 手柄忙时 `HAL_BUSY` |
| D5 | 只有 8 位校验和，没有序号 | 第 8–13 行 | 上位机能发现"错"，发现不了"丢" |
| D6 | 直接 memcpy 浮点数，隐含 IEEE-754 小端约定 | 第 6–7 行 | ABI/字节序一变，上位机解析全错 |
| D7 | 若改成 `_IT`/`_DMA` 而缓冲区仍是第 3 行的局部数组 | 第 3 行 | 函数返回后缓冲区失效，DMA 发垃圾 |

### 超时预算表（27 字节，8N1 = 10 bit/字节）

| 波特率 | 整帧时间 | 3 ms 够吗 |
| --- | --- | --- |
| 9600 | 28.1 ms | 不够 |
| 38400 | 7.0 ms | 不够 |
| 57600 | 4.7 ms | 不够 |
| 115200 | 2.34 ms | 只剩 0.66 ms，悬 |
| 460800 | 0.59 ms | 够，但 ISR 里仍不该阻塞 |
| 921600 | 0.29 ms | 够，但 ISR 里仍不该阻塞 |

**这张表本身就是一个结论**：不管优先级怎么配，任何一个 ≤115200 的波特率下这个调用都是欠预算的。所以"把优先级改对"只能修掉 D1，D2 还会继续丢帧。

## 2. 卡死是怎么形成的

1. EXTI（抢占优先级 5）触发，进入 `imu_data_transmit_to_pc`。
2. `HAL_UART_Transmit` 先取 `tickstart = HAL_GetTick()`，然后逐字节等 `TXE`，最后等 `TC`（最后一个停止位发完才置位）。
3. ISR 执行期间 SysTick（优先级 15）一直处于 pending，抢不进来。
4. 如果 `TC` 迟迟不来——波特率配错、时钟没使能、半双工/RS-485 方向脚没切、溢出/帧错误、或者仅仅 2.34 ms 已花掉、0.66 ms 又被本 ISR 的耗时吃掉——`HAL_GetTick() - tickstart > Timeout` 永远为假。
5. ISR 不返回。所有低优先级中断和主循环停摆；跑 FreeRTOS 时连 Tick 也停，表现为"有电但整机死了"。

注意第 4 步的细节：HAL 的 `Timeout` 是**整次调用**的总预算，不是每字节预算，所以 3 ms 对 27 字节来说本就紧。

## 3. 常见误判

- **"用了 `HAL_UART_Transmit` 就会死锁"**：不对。标志自变时调用会正常返回。必须先证实"标志不变"。
- **"`HAL_BUSY` 就是卡死"**：不对。句柄忙时函数立即返回 `HAL_BUSY`，是丢帧，不是挂起。
- **"把 SysTick 优先级调到最高就好了"**：会踩 FreeRTOS 的坑。Tick 优先级高于 `configMAX_SYSCALL_INTERRUPT_PRIORITY` 后，`FromISR` 与临界区语义都被破坏，而且只是把设计缺陷盖住。
- **"用 `__disable_irq()` 包起来就不会被打断"**：那会让 Tick 冻结变成确定行为。
- **"改成 `_IT`/`_DMA` 就完事"**：缓冲区若是栈上的局部数组，会变成新的内存错误（D7）。

## 4. 修复阶梯

### A. 最小改动：去掉阻塞（ISR 内可用的下限）

```c
static uint8_t imu_tx_buf[30];              /* static：必须活到异步发送结束 */

void imu_data_transmit_to_pc(const float acc[3], const float gyr[3])
{
    imu_tx_buf[0] = 0xEF;
    memcpy(&imu_tx_buf[1], acc, 3 * sizeof(float));
    memcpy(&imu_tx_buf[13], gyr, 3 * sizeof(float));
    imu_tx_buf[25] = 0;
    for (int i = 0; i < 25; i++)
        imu_tx_buf[25] += imu_tx_buf[i];
    imu_tx_buf[26] = 0xFE;

    if (HAL_UART_Transmit_IT(&huart10, imu_tx_buf, 27) != HAL_OK)
        imu_tx_drop_count++;                /* 只计数，不要在 ISR 里重试 */
}
```

`_IT` 立即返回，ISR 能退出。但句柄忙时仍返回 `HAL_BUSY`，所以计数器是必需的；发送完成回调运行在 UART 中断里，若在里面调 `...FromISR`，该中断优先级必须满足 `configMAX_SYSCALL_INTERRUPT_PRIORITY`。

### B. 正确做法：ISR 只搬运，发送交给任务

```c
typedef struct { float acc[3]; float gyr[3]; } imu_frame_t;

void imu_exti_handler(void)                 /* 优先级 5，可调用 FromISR（需满足配置） */
{
    imu_frame_t f;
    imu_read_raw(f.acc, f.gyr);             /* 只读寄存器，不做任何等待 */
    if (xQueueSendFromISR(imu_q, &f, NULL) != pdTRUE)
        imu_overflow_count++;
}
```

任务里负责组帧、序号、双缓冲 DMA：

```c
void imu_tx_task(void *arg)
{
    for (;;)
    {
        imu_frame_t f;
        if (xQueueReceive(imu_q, &f, portMAX_DELAY) != pdTRUE)
            continue;
        uint8_t *buf = tx_pool_acquire();    /* 由 TxCpltCallback 释放，不在这里释放 */
        if (buf == NULL)
            continue;
        imu_build_frame(buf, &f);            /* 0xEF、数据、校验、0xFE */
        if (HAL_UART_Transmit_DMA(&huart10, buf, 27) != HAL_OK)
            tx_pool_release(buf);
    }
}
```

如果上位机需要区分"丢失"与"损坏"，加一个序号字节；200 Hz 下 27 字节 @115200 只有 427 帧/秒的余量，建议提到 460800 以上，或改成更紧凑的二进制批量上传。

### C. 万不得已仍用阻塞（只能放在任务里）

`Timeout_ms ≥ 2 × 帧时间 + 2`：115200 时取 7 ms，9600 时取 58 ms，并且每次都要检查返回值。

## 5. 验证清单

1. 人为制造"标志不变"（拔线、错波特率），确认修复后 ISR 能返回而不是挂住。
2. 故障期间看 `uwTick` 是否仍在递增——修好后断点处 Tick 不应冻结。
3. 按生产帧率连续跑几分钟，`imu_tx_drop_count` / `imu_overflow_count` 应为 0 或有解释。
4. 用上位机核对字节序与帧格式（D6），并故意构造错误校验，确认会被拒绝。
5. 用 GPIO 翻转测量 ISR 进出时间：正确实现应是微秒级，不是毫秒级。

## 6. 本案例的资料边界

- 已取得 `refer_code.c` 原文：15 行，`HAL_UART_Transmit` 在第 14 行，27 字节、3 ms 超时，返回值被丢弃。本文对它的描述与行号均来自该文件。
- **未**取得：ISR 入口、调用点、NVIC 实际配置、波特率、HAL 版本。优先级 5 / 15、200 Hz IMU 这些数字来自报告者口述，属于"输入条件"，请在工程里用 `NVIC_GetPriority` 和 `FreeRTOSConfig.h` 复核后再写进结论。
- 因此本文把 D1 标为"需在工程中确认的 blocker"，而 D2/D3/D4 仅凭代码和算术即可成立。

## 7. 怎么让 agent 用

把整个 `.agents/skills/diagnose-isr-hal-timeouts/` 目录放进工程，在支持 skill 的 Codex / Claude Code / DeepSeek Harness 里说：

> 用 `$diagnose-isr-hal-timeouts` 检查这段通信代码为什么会在中断里卡死。先核对超时预算和 Tick 来源，再谈优先级；给出证据链和最小修复。

尽量同时提供：`stm32*_it.c`、外设驱动、`FreeRTOSConfig.h`、`.ioc`（或实际 NVIC 配置）、对应版本的 HAL 源码、能稳定复现的操作步骤。只有业务代码时，agent 应把缺失部分标为假设。

## 8. 贡献下一个案例

新增案例时请附：最小可复现代码（可脱敏）、实际配置数字（波特率、优先级、HAL 版本）、观察到的现象、最终修复方式，以及"仍不确定的部分"。宁可写清边界，也不要补一个看起来完整的假结论——错的行号比没有行号更坑下一届队员。
