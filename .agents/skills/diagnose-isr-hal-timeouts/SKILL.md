---
name: diagnose-isr-hal-timeouts
description: Diagnose STM32/FreeRTOS firmware that freezes, reboots, or drops frames because a blocking HAL or driver call reached from an interrupt waits on a timeout clock that cannot advance, or because a FreeRTOS FromISR API runs at the wrong priority. Use for a hung ISR, a repeating IWDG reset, a timeout that never expires, a debugger halt inside a HAL wait loop, a DMA receive that stops re-arming, or a suspected interrupt-priority inversion.
---

# Diagnose ISR blocking and HAL timeout stalls

Objective: establish with evidence whether a blocking call reached from an ISR can ever time out, then repair the design instead of tuning numbers.

Follow the order **stall location → timeout arithmetic → timeout clock → dead timeout → reboot or hang → stuck flag → cheapest experiment → fix**. Skipping ahead to NVIC priorities is the main source of wasted tokens.

## 0. Pin the stall (5 minutes, no speculation)

- Halt and read the call stack, `IPSR` (`__get_IPSR()`), `PRIMASK`/`BASEPRI`, and the PC. A hang is usually a `while` polling a peripheral flag. The file name (`stm32xx_hal_uart.c`) is the same fact, not extra proof.
- Record the exact API and every argument. `Size` and `Timeout` are numbers; write them down because the arithmetic below can settle the case on its own.
- Find the watchdog refresh site before concluding "it hangs": a blocked ISR plus a task-fed IWDG produces resets, not freezes.
- Grep the firmware for blocking calls reachable from an ISR: `HAL_UART_Transmit|HAL_UART_Receive|HAL_I2C_|HAL_SPI_|HAL_Delay|osDelay|vTaskDelay|while (!(__HAL_`. Note calls whose return value is discarded: silent frame loss is the same defect with a quieter symptom.
- If the hang is not reproducible under the debugger, toggle a GPIO or bump a counter on ISR entry and exit to learn whether the ISR ever returns.

## 1. Do the arithmetic before the theory

`wire_time_ms ≈ Size × bits_per_byte × 1000 / baud`, with `bits_per_byte = 1 start + 8 data + parity(0|1) + stop(1|2)`, typically 10.

- A blocking transmit waits for `TXE` per byte **and** for `TC` after the last byte, and that single timeout covers the whole call. The budget must exceed full frame time plus ISR latency, bus arbitration, and any frame already shifting.
- Rule of thumb: a blocking call needs `Timeout ≳ 1.5–2 × wire_time`. A **3 ms** timeout on a **27-byte** frame has only ~0.66 ms of margin at 115200 and **cannot succeed at ≤57600** (`27 × 10 / 57600 = 4.7 ms`). That conclusion holds even with no interrupt involved.
- No timeout value makes a blocking call correct inside an ISR. The arithmetic only explains why it also fails outside one; both facts usually apply to the same case.
- The same two numbers size the receive window in §4: `frame_time` against `1/rate`.

## 2. Find the real timeout clock and prove it stops

Open the **installed** HAL version for this MCU/series: locate the polling `while` and the elapsed-time check inside it. Record whether it uses `HAL_GetTick()` directly, `HAL_GetTick() - tickstart`, a hardware timer, or `HAL_MAX_DELAY` / `0` special cases. Never infer the implementation from a function name.

Then name the interrupt that increments that clock: `SysTick_Handler → HAL_IncTick`, or **`stm32xx_hal_timebase_tim.c` (TIM6/TIM7)**, or an RTOS-owned tick with `HAL_GetTick` redefined. Do not assume the HAL tick and the RTOS tick are the same timer. CubeMX commonly routes the HAL timebase to TIM6/TIM7 and sets `TICK_INT_PRIORITY` to **15**, the least urgent value — grep `TICK_INT_PRIORITY` in `stm32xx_hal_conf.h` and the `NVIC.TIM6_DAC_IRQn` line in the `.ioc` before assuming SysTick.

> With a frozen clock, `HAL_GetTick() - tickstart` is 0 for ever. Inside that ISR any finite `Timeout` is **dead code**: it documents intent, it does not protect. If the flag never changes, the loop never exits at *any* timeout value, including `HAL_MAX_DELAY`.

Liveness probes, cheapest first:

1. Halt inside the wait loop and read the clock (`uwTick` or the timer counter) twice across several loop iterations. Unchanged = the clock is not advancing.
2. Read the effective NVIC priorities with `NVIC_GetPriority` for the timebase IRQ and the ISR, and the configured priority grouping. With `NVIC_PRIORITYGROUP_0` every bit is subpriority and **no** interrupt can preempt another, which produces the same freeze for a different reason.
3. Temporarily increment a counter in `HAL_IncTick()` and watch it while the fault is active.

On Cortex-M a smaller preemption number is more urgent, so a timebase IRQ at 15 cannot preempt an ISR at 5. Also check `PRIMASK`/`BASEPRI` and any long critical section that masks the tick.

## 3. If the board reboots, the executioner is the watchdog

- Locate every `HAL_IWDG_Refresh`/`HAL_WWDG_Refresh` call. If it lives in a task, an ISR that never returns also never refreshes, and the reset arrives after the IWDG period — commonly a few hundred milliseconds (LSI ≈ 32 kHz, prescaler 4, reload 4095 → ≈ 512 ms).
- Read the reset cause early in `main`: `RCC->RSR` / `__HAL_RCC_GET_FLAG(RCC_FLAG_IWDG1RST)` (name varies by family) and log it. A repeating IWDG reset with no fault is a strong signal of an ISR that never returns.
- The inverse trap matters too: refreshing the watchdog from an unrelated fast task hides a blocked ISR and turns a hang into scattered data loss. Refresh only where real progress is observable.

## 4. Confirm the flag is stuck, and check what else the block breaks

Both conditions are required — the clock cannot advance **and** the flag never changes. Per peripheral:

- **UART**: `TXE` sets almost immediately; `TC` needs the last stop bit shifted out. Wrong baud or clock source, a disabled peripheral clock, half-duplex/RS-485 direction handling, an overrun or framing error, or a handle still in `HAL_UART_STATE_BUSY_TX` can hold it. A `HAL_BUSY` return from a busy handle is a different failure that returns immediately — never report it as a deadlock.
- **I2C**: `BUSY` sticks after a missing STOP, a slave holding SDA low, or a clock-stretching device on a misconfigured setup.
- **SPI**: `BSY` with the peripheral disabled, the clock missing, or the NSS pin wrong.
- **Anything else**: `HAL_Delay`/`osDelay` in an ISR, mutexes, spinlocks, or a state machine that never exits its wait state.

Three block-related effects are easy to miss and usually matter more than the hang:

- **Receive re-arm window.** Drivers built on `HAL_UARTEx_ReceiveToIdle_DMA` (and equivalents) get their IDLE callback only after HAL has stopped the DMA, and re-arm at the **end** of the callback. Blocking anywhere in that callback makes the receiver deaf for the whole block. Compare the block time with the inter-frame gap: 82 B at 100 Hz on 115200 is 7.1 ms of a 10 ms period, leaving 2.9 ms.
- **Field validity.** Before forwarding internal values, confirm the field is written in the *active* mode. A driver supporting several protocols may never fill one of its fields in one protocol (e.g. a Modbus-only mode with no acceleration values), and you would publish zeros with no error.
- **One handle, two transmit paths.** A polling send and a DMA/IT send on the same handle share `gState`; each returns `HAL_BUSY` while the other runs. Count the drops instead of trusting `(void)f(...)`.

## 5. Discriminate with the cheapest experiment

| Hypothesis | Minimal experiment | Expected if true |
| --- | --- | --- |
| Timebase IRQ cannot preempt the ISR | Throwaway build: give the timebase IRQ a more urgent preemption number (smaller value) than the ISR | The timeout starts firing, or the hang disappears |
| Awaited flag genuinely stuck | Call the same API from `main` with the clock alive | Returns `HAL_TIMEOUT`; the flag never sets |
| Handle busy / reentrancy | Log the return value and the handle state | `HAL_BUSY` immediately, no hang |
| Tick masked by critical section | Read `PRIMASK`/`BASEPRI` inside the wait loop | Non-zero, or the tick IRQ pending and never taken |
| Watchdog reset loop | Log the reset cause at boot | IWDG flag set on the resets that follow the fault |

Report which experiment you ran and its result. A hypothesis is not a cause until one experiment has separated it from its neighbours.

## 6. Repair ladder

1. **Move the work out of the ISR** (default). The ISR captures a small payload into a snapshot, queue, or stream buffer and signals; a task builds the frame and sends. For FreeRTOS `...FromISR` APIs the calling IRQ priority must be numerically **≥** `configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY` (lower urgency), commonly 5 — read `FreeRTOSConfig.h`, and pair each call with `portYIELD_FROM_ISR`. Ordinary task APIs are never legal in an ISR.
2. **Moving to a task is necessary but not sufficient.** The block still consumes the task's period: a 2.6 ms send in a 2 ms task turns it into 4.6 ms and skews every poll interval and timeout that task owns. Decimate the rate, raise the period, or use a dedicated sender task.
3. **Use the non-blocking driver path** when there is no RTOS: `HAL_*_Transmit_IT/_DMA` returns quickly and can be issued from an ISR if the handle is idle. Give the buffer a lifetime that survives the function (static/global or pool-owned), and handle `*_TxCpltCallback`, `HAL_*_ErrorCallback`, overrun recovery, and queue pressure.
4. **Only outside an ISR**, a bounded blocking call is acceptable with a computed timeout: `Timeout_ms ≥ 2 × wire_time_ms + 2`, never a hardcoded 3.
5. Do not "fix" it by raising the timebase priority, wrapping the call in `__disable_irq()`, or retrying in a tight loop. Those hide the defect and can break the RTOS tick, `FromISR` legality, or interrupt latency.
6. The next bug you will introduce: handing a **local** buffer to `_IT`/`_DMA` — it dies at function return and garbage is transmitted later. Verify before recommending the switch.

### Keep the CubeMX source of truth in sync

Any repair that touches what CubeMX generates — NVIC priorities, peripheral enable/clock/pins, the HAL timebase, task creation, or a `FreeRTOSConfig.h` value such as `configMAX_SYSCALL_INTERRUPT_PRIORITY`, heap size, or tick rate — must be mirrored into the project's `.ioc`. Otherwise the next "Generate Code" quietly reverts the fix, the bug returns weeks later, and no diff explains why.

- Locate it by searching the edited file's directory and every ancestor for `*.ioc`; CubeMX projects often keep it beside `MDK-ARM/`, `Core/`, or `CubeIDE/`, not next to the source you touched.
- **Ask the user before editing the `.ioc`.** CubeMX may be open with in-memory state that will overwrite a hand edit, the file may be owned by someone else, and the owner may prefer to change it in the GUI. State which keys you intend to change and wait for approval.
- If approved: back it up first, edit only the required keys, and leave the file internally consistent (flat `key=value`; the peripheral count, the IP list, and the init-function list must agree; never duplicate a key). Verify by reopening the project in CubeMX or by diffing a regeneration, not by eyeballing.

See [references/cubemx-ioc-sync.md](references/cubemx-ioc-sync.md) for the code-change → `.ioc` key mapping and the consistency checks.

## 7. Report

Five evidence lines, each a file:line or a measured value:

`ISR entry → blocking call (API, Size, Timeout) → wait condition → timeout clock and its IRQ priority → observed flag/clock state`, plus the reset cause if the board reboots.

Then: verdict (confirmed / plausible / not reproducible), the alternatives you ruled out, the minimal patch, and a verification plan — force the flag stuck and confirm the ISR returns, soak at production frame rate, check dropped-frame counters, confirm `HAL_GetTick()` advances while the fix runs, and read the reset flag after a long soak.

## Stop rules

- Do not conclude from a function name; `HAL_UART_Transmit` is not inherently deadlocking.
- Do not claim a deadlock without both facts: the clock not advancing **inside this ISR**, and the flag not changing.
- Do not stop at "the timeout still exists, so it is safe". Show that the clock advances inside the context that executes the wait.
- Quote line numbers, priorities, and baud rates only from files actually read. Everything else is a hypothesis and must be labelled as one.

References, load only what the current step needs:

- [references/diagnostic-pattern.md](references/diagnostic-pattern.md) — timebase maps, watchdog probes, receive re-arm window, per-peripheral cues.
- [references/case-imu-uart-frame.md](references/case-imu-uart-frame.md) — worked 27-byte IMU frame on a TIM6 timebase, with the fix that was adopted.
- [references/review-checklist.md](references/review-checklist.md) — repo-wide review mode: grep, triage, severity.
- [references/cubemx-ioc-sync.md](references/cubemx-ioc-sync.md) — mirror a fix into the `.ioc` (ask the user first) and verify it survives regeneration.
