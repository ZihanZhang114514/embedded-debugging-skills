# General pattern: a blocking wait reached from an ISR

```c
void EXTI_Callback(void)                       /* executes in a peripheral ISR */
{
    HAL_UART_Transmit(&huart, buf, len, 100);  /* polls flags, consults HAL_GetTick() */
}
```

If the installed HAL implementation snapshots `HAL_GetTick()`, polls a peripheral flag, and gives up only when elapsed ticks exceed the timeout, then this call can hang whenever the flag stays false **and** the tick IRQ cannot preempt the ISR. A flag that changes on its own lets the call return — do not report every blocking transmit as a deadlock.

The mechanism, in the order the evidence must be collected:

1. The wait executes before exception return (`IPSR != 0`).
2. The wait exits only via a flag or via elapsed time.
3. The elapsed-time source is an interrupt-driven clock.
4. That clock's IRQ has lower urgency than the current ISR, so it is pending but never runs.
5. The flag does not change for a reason unrelated to the timeout.

Break any one link and you have a different failure: a busy handle, a hardware fault, a masked interrupt, or a plain logic bug.

## The timebase is not necessarily SysTick

Four common arrangements, all of which have produced the same bug:

| Arrangement | Where it is configured | Failure mode |
| --- | --- | --- |
| CubeMX HAL timebase on TIM6/TIM7 | `stm32xx_hal_timebase_tim.c`, `TICK_INT_PRIORITY` in `stm32xx_hal_conf.h`, `NVIC.TIM6_DAC_IRQn` in the `.ioc` | TIM6 is often left at priority 15; every ISR above it freezes the clock |
| SysTick owned by HAL | `HAL_InitTick`, `TICK_INT_PRIORITY` (default 15 in CubeMX) | same, one layer down |
| SysTick owned by FreeRTOS, HAL overridden | `FreeRTOSConfig.h`, a project `HAL_GetTick` | HAL tick may not exist at all, or lag the scheduler tick |
| Hardware timer chosen by hand | `stm32xx_hal_timebase_tim.c` | priority is whatever the author set, often below the comm IRQs |

Check the value the firmware actually programs (`NVIC_GetPriority`), not what the comment claims. A timebase at 15 plus communication IRQs at 5 is the default shape of a CubeMX H7/F4 project, which is why this bug is so common.

## The watchdog turns a hang into a reboot

If the board restarts instead of freezing, do not discard this diagnosis — look for the executioner:

- `HAL_IWDG_Refresh` call sites: a task that refreshes every 1 ms cannot run while an ISR spins, so the reset arrives after the IWDG period (LSI ≈ 32 kHz / prescaler 4 / reload 4095 ≈ 512 ms is a very common setup).
- Reset cause at boot: `RCC->RSR`, `__HAL_RCC_GET_FLAG(RCC_FLAG_IWDG1RST)` (family-specific). A repeating IWDG flag with no fault is a strong signal of an ISR that never returns.
- The inverse trap: a watchdog refreshed inside the ISR or from an unrelated fast task hides the blocked ISR and converts a hang into scattered data loss.

## The receive re-arm window

`HAL_UARTEx_ReceiveToIdle_DMA` and equivalents stop the DMA when the IDLE event fires and re-arm at the **end** of the callback. The gap between "DMA stopped" and "DMA re-armed" is dead time; blocking inside the callback extends it to the length of the block.

Size it with the frame arithmetic: `gap = 1/rate - frame_time`. An 82-byte frame at 100 Hz on 115200 occupies 7.1 ms of a 10 ms period, leaving 2.9 ms. A 2.6 ms block plus parse time consumes that gap, so the next header arrives while the receiver is deaf and the frame is lost — visible as a rising CRC-error counter, not as a hang.

## Probe table

| Evidence | Where to look | Interpretation |
| --- | --- | --- |
| ISR call chain | IRQ handler, HAL callback, helper wrappers, debugger stack, `__get_IPSR()` | Confirm the wait happens before exception return. |
| Wait loop | installed HAL source for this MCU/series, actual `Timeout` value, return codes | Confirm which event must change and whether time is consulted at all. |
| Tick implementation | `HAL_GetTick`, `HAL_IncTick`, `HAL_InitTick`, `stm32xx_hal_timebase_tim.c`, `FreeRTOSConfig.h` | Identify the interrupt that advances the clock; HAL tick and RTOS tick are often different timers. |
| Tick liveness | `uwTick` or timer counter read twice inside the wait loop | Unchanged across iterations = the clock is not advancing. |
| NVIC configuration | `HAL_NVIC_SetPriority`, `NVIC_GetPriority`, `NVIC_GetPriorityGrouping`, `configMAX_SYSCALL_INTERRUPT_PRIORITY` | Compare *effective* preemption priorities. With `NVIC_PRIORITYGROUP_0` no interrupt can preempt another. |
| Hardware state | peripheral status/error flags, clocks, wiring, DMA state, `gState`/`gState`-equivalent, direction pins | Explain why the flag remains false. |
| Interrupt masking | `PRIMASK`, `BASEPRI`, critical sections, `taskENTER_CRITICAL` | A masked tick freezes the same way for a different reason. |

## Per-peripheral "is it stuck?" cues

| Peripheral | Flag the HAL waits on | Health signals to check |
| --- | --- | --- |
| UART TX | `TXE` per byte, then `TC` after the last stop bit | baud rate and clock source, peripheral clock enable, half-duplex / RS-485 DE pin, `HAL_UART_STATE_BUSY_TX`, overrun and framing errors |
| UART RX | `RXNE`, `ORE` | overrun handling, peer not sending, wrong pin remap |
| I2C | `SB`, `ADDR`, `BTF`, `BUSY` | missing STOP, slave holding SDA low, clock stretching, pull-ups |
| SPI | `TXE`, `BSY` | peripheral disable, missing clock, NSS in hardware mode with no GPIO |
| ADC/DMA | `EOC`, `TC` | DMA stream never enabled, wrong request mapping, transfer length zero |

## One handle, two transmit paths

A polling send and a DMA/IT send on the same handle share `gState`. Each returns `HAL_BUSY` while the other runs — no hang, just a silent drop if the caller writes `(void)f(...)`. Count the drops, and decide the policy explicitly: drop the low-priority frame, queue it, or serialize both paths through one task.

## Fields that are not valid in every mode

Drivers that support several protocols often update different fields per protocol. A Modbus-only mode may never read acceleration registers, so `acc[]` keeps its initial value while `gyr[]` updates; forwarding that frame publishes zeros with no error at all. Before exposing an internal field to another consumer (another MCU, a PC, a log), check the driver's field table for the *active* mode and print one sample.

## FreeRTOS handoff sketch

```c
/* Only if this IRQ's priority is numerically >= configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY. */
void HAL_GPIO_EXTI_Callback(uint16_t pin)
{
    BaseType_t higher_woken = pdFALSE;
    vTaskNotifyGiveFromISR(tx_task_handle, &higher_woken);
    portYIELD_FROM_ISR(higher_woken);
}

void tx_task(void *arg)
{
    for (;;) {
        ulTaskNotifyTake(pdTRUE, portMAX_DELAY);
        /* Own the payload and serialize sends here; handle status and errors. */
        start_uart_tx_it_or_dma();
    }
}
```

Notification counting, payload ownership, and UART/DMA busy state are application decisions. A task may use a bounded blocking API **only if** the HAL tick actually advances there — after the fix, measure it instead of assuming it.

## Pitfalls that waste time

- Assuming `HAL_GetTick()` equals the RTOS tick. Check `FreeRTOSConfig.h` and any `HAL_GetTick` override.
- Comparing raw priority *labels* across different priority group settings.
- Treating a `HAL_BUSY` return (handle already in use) as a hang — it returns immediately.
- Assuming a timeout argument protects a call made from an ISR. With a frozen clock the argument is dead code; the value only matters outside the ISR.
- Forgetting the watchdog when the symptom is a reboot. A hang plus a task-fed IWDG is a reset loop, and the bug hides in the reset, not in the freeze.
- Forwarding a field without checking it is written in the current protocol mode; zeros look like valid data.
- Raising the tick IRQ priority as a fix: above `configMAX_SYSCALL_INTERRUPT_PRIORITY` it breaks critical sections, and above the peripheral IRQ it hides a design defect instead of repairing it.
- Recommending `_IT`/`_DMA` while leaving a stack buffer as the transfer source.
- Reporting line numbers from a file you did not read, or a HAL version you did not check.
