# Worked pattern: blocking transmit in a peripheral ISR

This is a schematic pattern, not a claim about a specific repository or HAL implementation:

```c
void EXTI_Callback(void)                       // executing in peripheral ISR
{
    HAL_UART_Transmit(&huart, buf, len, 100); // may poll a hardware flag
}
```

If this HAL implementation snapshots `HAL_GetTick()` and checks the elapsed tick while polling a flag, and the ISR has preemption priority 5 while the HAL tick IRQ has priority 15, the tick IRQ cannot preempt it. If the flag remains false, the finite timeout may never expire. A working hardware flag may let the call return. Do not claim every blocking transmit hangs.

## Evidence to collect

| Evidence | Where to look | Interpretation |
| --- | --- | --- |
| ISR call chain | IRQ handler, HAL callback, helper wrappers, debugger stack | Confirm the wait occurs before exception return. |
| Wait loop | Installed HAL source, actual return codes and timeout value | Confirm which event must change and whether time is consulted. |
| Tick implementation | `HAL_GetTick`, `HAL_IncTick`, `HAL_InitTick`, `stm32*_hal_timebase_tim.c` | Identify the interrupt that advances the HAL clock. |
| NVIC configuration | `HAL_NVIC_SetPriority`, FreeRTOS config, `NVIC_GetPriority`, priority grouping | Compare effective preemption priorities, not raw labels alone. |
| Hardware state | peripheral status/error flags, clocks, wiring, DMA and IRQ masks | Explain why the wait condition remains false. |

## FreeRTOS handoff sketch

```c
void HAL_GPIO_EXTI_Callback(uint16_t pin)
{
    BaseType_t higher_woken = pdFALSE;
    // Only if this IRQ priority is FreeRTOS API-safe.
    vTaskNotifyGiveFromISR(tx_task_handle, &higher_woken);
    portYIELD_FROM_ISR(higher_woken);
}

void tx_task(void *arg)
{
    for (;;) {
        ulTaskNotifyTake(pdTRUE, portMAX_DELAY);
        // Own the payload and serialize sends here; check status/error handling.
        start_uart_tx_it_or_dma();
    }
}
```

Notification counting, queue payload ownership, and the UART/DMA busy state depend on the application. A task can also call a bounded blocking API when the scheduler tick and HAL tick actually progress. Check the exact configured RTOS interrupt priority limit before using any FromISR API.
