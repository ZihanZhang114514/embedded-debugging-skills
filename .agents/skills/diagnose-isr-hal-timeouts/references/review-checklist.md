# Review checklist: find the next ISR stall before it ships

Use this when reviewing firmware rather than reproducing a hang. Triage, do not theorise: every hit is a question, and only the ones you can answer from the code or a measurement become findings.

## 1. Grep the suspicious surface

```bash
rg -n "HAL_UART_(Transmit|Receive)\b|HAL_I2C_Master_(Transmit|Receive)\b|HAL_SPI_(Transmit|Receive)\b|HAL_Delay|HAL_GetTick\(" --glob '!**/Drivers/**'
rg -n "while\s*\(\s*!?\s*__HAL_.*GET_FLAG|LL_[A-Z0-9_]*IsActiveFlag" --glob '!**/Drivers/**'
rg -n "_Callback\s*\(|_IRQHandler\s*\(" --glob '!**/Drivers/**'
rg -n "configMAX_SYSCALL_INTERRUPT_PRIORITY|configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY|TICK_INT_PRIORITY|NVIC_PRIORITYGROUP"
rg -n "TICK_INT_PRIORITY|HAL_InitTick|hal_timebase_tim" 
rg -n "HAL_IWDG_Refresh|HAL_IWDG_Init|IWDG_PRESCALER|IWDG_RELOAD|RCC_FLAG_IWDG"
rg -n "ReceiveToIdle|RxEventCallback|HAL_UART_Transmit_DMA|gState"
```

`Drivers/` hits are the HAL itself — exclude them from the "call sites" list but keep the version in mind for the wait-loop check.

## 2. For each blocking call, answer four questions

| Question | Why it matters | How to answer |
| --- | --- | --- |
| Can this function be reached from an ISR? | The only fact that turns a slow call into a freeze | Trace callers from every `*_IRQHandler`, `*_Callback`, EXTI, and DMA completion |
| What `Size` and `Timeout` are passed? | Numbers can fail arithmetic on their own | Read the call site; compute `Size × 10 × 1000 / baud` |
| Is the return value checked? | Silent `HAL_BUSY`/`HAL_TIMEOUT` = invisible data loss | Every call site must handle the status or increment a counter |
| What clock does the timeout use? | Determines whether a handler can even observe time | Installed HAL source + HAL tick source |

## 3. Priority and tick sanity

- Which timer advances the HAL clock: SysTick, TIM6/TIM7 (`stm32xx_hal_timebase_tim.c`), or an RTOS tick with a `HAL_GetTick` override? What `TICK_INT_PRIORITY` is programmed?
- A timebase at 15 with communication IRQs at 5 (the CubeMX default shape) means every blocking HAL call in those IRQs runs with a frozen clock. Flag each such call site, not just the one that is currently stuck.
- FreeRTOS: any `...FromISR` call site must run at a priority numerically ≥ `configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY`.
- Priority grouping: `NVIC_PRIORITYGROUP_0` means no preemption at all; a stale `.ioc` can change this silently.
- `__disable_irq()` / `taskENTER_CRITICAL()` regions that wrap a wait or a long loop.
- Watchdog: where is `HAL_IWDG_Refresh` called, how long is the period, and is the reset cause logged at boot? A task-fed watchdog turns "hangs" into "reboots".
- IDLE-based receive: confirm the driver re-arms DMA at the end of `RxEventCallback`, and compare the callback's worst-case duration with `1/rate - frame_time`.

## 4. Buffer and lifetime checks for the "obvious" fix

- `_IT`/`_DMA` from a function that returns before completion: is the buffer `static`/global/pool-owned, and is it untouched until `TxCpltCallback`?
- Is there exactly one owner of the handle's busy state, with a policy for queue-full and re-entry?
- Are error callbacks (`HAL_*_ErrorCallback`, overrun, NACK) implemented, or only the happy path?
- Is there a timeout at the protocol level (sequence number, heartbeat), or only the 8-bit checksum that detects corruption but not loss?

## 4.5. Generated-config consistency (CubeMX / RTOS)

- If the patch changes an NVIC priority, enables a peripheral, moves the HAL timebase, or edits a generated `FreeRTOSConfig.h` value, is the corresponding `.ioc` key updated too? An unsynced `.ioc` is a scheduled regression on the next Generate Code.
- Find the `.ioc` in the source's directory **or any ancestor**; CubeMX keeps it above `MDK-ARM/`, `Core/`, or `CubeIDE/`.
- Never edit it silently: ask the user first, back it up, then keep the count/IP-list/init-function/NVIC lines mutually consistent.
- Verify by regeneration, not by reading the diff alone.

## 5. Severity guide

| Severity | Condition |
| --- | --- |
| blocker | Blocking HAL wait reachable from an ISR whose tick IRQ cannot preempt it; freeze is plausible from code alone |
| high | Timeout arithmetic under-budget at the configured baud; unchecked return value on a data path |
| medium | Frame-loss undetectable (no sequence number), no error callback, single-buffer async transfer |
| low | Layout/endianness assumptions undocumented, unused bytes, naming |

## 6. Report shape

For each finding: `file:line`, the call chain that makes it reachable, the measured or configured value that makes it fail, the severity, and the smallest correct fix. Close with what you could **not** verify (baud rate, `.ioc` priorities, HAL version) so the next reviewer does not mistake silence for safety.
