---
name: diagnose-isr-hal-timeouts
description: Diagnose STM32/FreeRTOS firmware that freezes inside an interrupt because a blocking HAL or driver call waits on a timeout clock that cannot advance, or because a FreeRTOS FromISR API is called from the wrong priority. Use for a frozen ISR, a timeout that never expires, firmware hanging after an EXTI/DMA/UART callback, a debugger halt inside a HAL wait loop, or a suspected interrupt-priority inversion.
---

# Diagnose ISR blocking and HAL timeout stalls

Objective: establish with evidence whether a blocking call reached from an ISR can ever time out, then repair the design instead of tuning numbers.

Follow the order **stall location → timeout arithmetic → timeout clock → stuck flag → cheapest experiment → fix**. Skipping ahead to NVIC priorities is the main source of wasted tokens in this diagnosis.

## 0. Pin the stall (5 minutes, no speculation)

- Halt and read the call stack, `IPSR` (`__get_IPSR()`), `PRIMASK`/`BASEPRI`, and the PC. A hang is usually a `while` polling a peripheral flag. The file name (`stm32xx_hal_uart.c`) is the same fact, not extra proof.
- Record the exact API and every argument. `Size` and `Timeout` are numbers; write them down because the arithmetic below can settle the case on its own.
- Grep the firmware for blocking calls reachable from an ISR: `HAL_UART_Transmit|HAL_UART_Receive|HAL_I2C_|HAL_SPI_|HAL_Delay|osDelay|vTaskDelay|while (!(__HAL_`. Note calls whose return value is discarded: silent frame loss is the same defect with a quieter symptom.
- If the hang is not reproducible under the debugger, toggle a GPIO or bump a counter on ISR entry and exit to learn whether the ISR ever returns.

## 1. Do the arithmetic before the theory

`wire_time_ms ≈ Size × bits_per_byte × 1000 / baud`, with `bits_per_byte = 1 start + 8 data + parity(0|1) + stop(1|2)`, typically 10.

- A blocking transmit waits for `TXE` per byte **and** for `TC` after the last byte, and that single timeout covers the whole call. The budget must exceed full frame time plus ISR latency, bus arbitration, and any frame already shifting.
- Rule of thumb: a blocking call needs `Timeout ≳ 1.5–2 × wire_time`. A **3 ms** timeout on a **27-byte** frame has only ~0.66 ms of margin at 115200 and **cannot succeed at ≤57600** (`27 × 10 / 57600 = 4.7 ms`). That conclusion holds even with no interrupt involved.
- No timeout value makes a blocking call correct inside an ISR. The arithmetic only explains why it also fails outside one; both facts usually apply to the same case.

## 2. Find the real timeout clock and prove it stops

Open the **installed** HAL version for this MCU/series: locate the polling `while` and the elapsed-time check inside it. Record whether it uses `HAL_GetTick()` directly, `HAL_GetTick() - tickstart`, a hardware timer, or `HAL_MAX_DELAY` / `0` special cases. Never infer the implementation from a function name.

Then name the interrupt that increments that clock: `SysTick_Handler → HAL_IncTick`, or `stm32xx_hal_timebase_tim.c`, or an RTOS-owned tick with `HAL_GetTick` redefined. Do not assume the HAL tick and the RTOS tick are the same timer.

Liveness probes, cheapest first:

1. Halt inside the wait loop and read the clock (`uwTick` or the timer counter) twice across several loop iterations. Unchanged = the clock is not advancing.
2. Read the effective NVIC priorities with `NVIC_GetPriority` for the tick IRQ and the ISR, and the configured priority grouping. With `NVIC_PRIORITYGROUP_0` every bit is subpriority and **no** interrupt can preempt another, which produces the same freeze for a different reason.
3. Temporarily increment a counter in `HAL_IncTick()` and watch it while the fault is active.

On Cortex-M a smaller preemption number is more urgent, so a tick IRQ at 15 cannot preempt an ISR at 5. Also check `PRIMASK`/`BASEPRI` and any long critical section that masks the tick.

## 3. Confirm the second half: is the awaited flag stuck?

Both conditions are required — the clock cannot advance **and** the flag never changes. Per peripheral:

- **UART**: `TXE` sets almost immediately; `TC` needs the last stop bit shifted out. Wrong baud or clock source, a disabled peripheral clock, half-duplex/RS-485 direction handling, an overrun or framing error, or a handle still in `HAL_UART_STATE_BUSY_TX` can hold it. A `HAL_BUSY` return from a busy handle is a different failure that returns immediately — never report it as a deadlock.
- **I2C**: `BUSY` sticks after a missing STOP, a slave holding SDA low, or a clock-stretching device on a misconfigured setup.
- **SPI**: `BSY` with the peripheral disabled, the clock missing, or the NSS pin wrong.
- **Anything else**: `HAL_Delay`/`osDelay` in an ISR, mutexes, spinlocks, or a state machine that never exits its wait state.

## 4. Discriminate with the cheapest experiment

| Hypothesis | Minimal experiment | Expected if true |
| --- | --- | --- |
| Tick IRQ cannot preempt the ISR | Throwaway build: give the tick IRQ a more urgent preemption number (smaller value) than the ISR | The timeout starts firing, or the hang disappears |
| Awaited flag genuinely stuck | Call the same API from `main` with the tick alive | Returns `HAL_TIMEOUT`; the flag never sets |
| Handle busy / reentrancy | Log the return value and the handle state | `HAL_BUSY` immediately, no hang |
| Tick masked by critical section | Read `PRIMASK`/`BASEPRI` inside the wait loop | Non-zero, or the tick IRQ pending and never taken |

Report which experiment you ran and its result. A hypothesis is not a cause until one experiment has separated it from its neighbours.

## 5. Repair ladder

1. **Move the work out of the ISR** (default). The ISR captures a small payload into a queue or ring buffer and signals; a task builds the frame and sends. For FreeRTOS `...FromISR` APIs the calling IRQ priority must be numerically **≥** `configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY` (lower urgency), which is commonly 5 — read `FreeRTOSConfig.h` for this project, and pair each call with `portYIELD_FROM_ISR`. Ordinary task APIs are never legal in an ISR.
2. **Use the non-blocking driver path** when there is no RTOS: `HAL_*_Transmit_IT/_DMA` returns quickly and can be issued from an ISR if the handle is idle. Give the buffer a lifetime that survives the function (static/global or pool-owned), and handle `*_TxCpltCallback`, `HAL_*_ErrorCallback`, overrun recovery, and queue pressure.
3. **Only outside an ISR**, a bounded blocking call is acceptable with a computed timeout: `Timeout_ms ≥ 2 × wire_time_ms + 2`, never a hardcoded 3.
4. Do not "fix" it by raising the HAL tick priority, wrapping the call in `__disable_irq()`, or retrying in a tight loop. Those hide the defect and can break the RTOS tick, `FromISR` legality, or interrupt latency.
5. The next bug you will introduce: handing a **local** buffer to `_IT`/`_DMA` — it dies at function return and garbage is transmitted later. Verify before recommending the switch.

## 6. Report

Five evidence lines, each a file:line or a measured value:

`ISR entry → blocking call (API, Size, Timeout) → wait condition → timeout clock and its IRQ priority → observed flag/clock state`

Then: verdict (confirmed / plausible / not reproducible), the alternatives you ruled out, the minimal patch, and a verification plan — force the flag stuck and confirm the ISR returns, soak at production frame rate, check dropped-frame counters, and confirm `HAL_GetTick()` advances while the fix runs.

## Stop rules

- Do not conclude from a function name; `HAL_UART_Transmit` is not inherently deadlocking.
- Do not claim a deadlock without both facts: the clock not advancing **inside this ISR**, and the flag not changing.
- Quote line numbers, priorities, and baud rates only from files actually read. Everything else is a hypothesis and must be labelled as one.

References, load only what the current step needs:

- [references/diagnostic-pattern.md](references/diagnostic-pattern.md) — per-peripheral probe table and the general pattern.
- [references/case-imu-uart-frame.md](references/case-imu-uart-frame.md) — worked 27-byte IMU frame with a 3 ms timeout.
- [references/review-checklist.md](references/review-checklist.md) — repo-wide review mode: grep, triage, severity.
