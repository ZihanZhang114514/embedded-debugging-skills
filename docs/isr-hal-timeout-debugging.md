# STM32 中断内阻塞发送与 HAL 超时卡死：排查与使用指南

本文供机器人战队排查固件卡死时使用。配套 agent skill 位于 `.agents/skills/diagnose-isr-hal-timeouts/`，可以让支持仓库 skill 的 agent 沿着调用链检查，而不是看到 `HAL_UART_Transmit` 就直接判定死锁。

## 一句话复现故障链

在**外设 ISR 内**调用可能等待硬件标志的 HAL 阻塞发送；该 HAL 版本的超时依赖 `HAL_GetTick()`；若推进 HAL Tick 的中断无法抢占当前 ISR，而且等待的硬件标志一直不变，那么超时计数不会前进，ISR 可能一直不返回。

先前案例里，外设 ISR 的抢占优先级数值为 **5**，Tick 中断为 **15**。在常见 Cortex-M NVIC 配置下，数值越小抢占级别越高；优先级 15 的 Tick 无法抢占优先级 5 的 ISR。请在自己的工程里核对优先级分组和真实时间基，不能照搬这两个数字。

> 阻塞 API 本身不保证卡死。如果硬件等待条件自己变为真，调用仍可能结束。发生卡死还需要检查外设状态和相关标志。

## 如何让 agent 使用

将整个 `.agents/skills/diagnose-isr-hal-timeouts/` 目录保留在仓库中，在支持仓库 skill 的 Codex/agent 环境中请求：

> 使用 `$diagnose-isr-hal-timeouts` 检查工程里的通信卡死。请从 IRQ 入口追到实际 HAL 等待循环，核对 HAL Tick 来源、NVIC 抢占优先级与 RTOS FromISR 限制，给出证据链和最小修复。

给 agent 提供工程源码，尤其是 `stm32*_it.c`、对应外设模块、`stm32*_hal_timebase_tim.c`（若有）、`FreeRTOSConfig.h`、本工程使用的 HAL 源码和能稳定触发卡死的步骤。只有业务代码时，agent 应把未见到的 HAL 实现和硬件标志状态标作待验证。

## 人工排查顺序

| 步骤 | 要确认的事实 | 常见证据 |
| --- | --- | --- |
| 1 | 发送调用真的处于 ISR 及其被调函数里 | 调用栈、IRQ handler、HAL 回调、`IPSR` |
| 2 | 实际 HAL 实现等待什么，超时是否读取 Tick | 工程对应版本的 HAL 源码、timeout 实参、状态寄存器 |
| 3 | `HAL_GetTick()` 如何递增 | SysTick 或 TIM 中断、`HAL_IncTick`、重写的时间基 |
| 4 | Tick 能否抢占这个外设 ISR | `HAL_NVIC_SetPriority`、优先级分组、运行时 NVIC 值 |
| 5 | 等待的硬件标志为何不变 | 外设状态、时钟、错误标志、锁、线路与 DMA/IT 状态 |

如果 HAL Tick 使用独立定时器，则看那个定时器 IRQ 的优先级；不要把 RTOS 的 SysTick 与 HAL Tick 自动视为同一个。还要检查 `PRIMASK`、`BASEPRI` 或关中断代码是否屏蔽了 Tick。

## 推荐修复

ISR 只做限时的采样、状态记录和事件通知；发送由通信任务执行。根据外设与吞吐需求在任务里选择有界阻塞、IT 或 DMA；IT/DMA 完成后检查回调和错误恢复。若在 ISR 使用 FreeRTOS 的 `Queue...FromISR` / `...Notify...FromISR`，先确认该 IRQ 的优先级满足 `configMAX_SYSCALL_INTERRUPT_PRIORITY` 约束；同时处理数据缓冲区生命周期、队列满和连续发送时的忙状态。

验证时让等待条件持续不满足，确认 ISR 仍能返回或故障能按预期超时；再在正常数据流和连续突发下检查发送完整性。对每个修复记录具体文件与行号、运行时优先级和 HAL 版本，方便下一届队员复现。

## 本案例的资料边界

`D:\study_and_working\RC\dm_demo\refer_code.c` 是提供者本机路径；编写本文时未取得该文件。因此这里记录的是此前已确认的故障机制和排查办法，未声称核对该文件中的函数、外设类型或具体代码行。
