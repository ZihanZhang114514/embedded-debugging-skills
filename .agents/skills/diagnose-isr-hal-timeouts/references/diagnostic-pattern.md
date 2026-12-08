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
- Raising the tick IRQ priority as a fix: above `configMAX_SYSCALL_INTERRUPT_PRIORITY` it breaks critical sections, and above the peripheral IRQ it hides a design defect instead of repairing it.
- Recommending `_IT`/`_DMA` while leaving a stack buffer as the transfer source.
- Reporting line numbers from a file you did not read, or a HAL version you did not check.
