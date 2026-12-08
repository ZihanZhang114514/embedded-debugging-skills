# Worked case: a 27-byte IMU frame, a 3 ms timeout, and a TIM6 HAL timebase

## Provenance and evidence levels

Two independent sources; keep them separate when you quote this case.

| Level | Source | What it establishes |
| --- | --- | --- |
| A — file | `refer_code.c`, 15 lines, supplied by the team | the transmit function, its frame layout, `Size = 27`, `Timeout = 3`, discarded return value |
| B — audited configuration | a STM32H7 CubeMX + FreeRTOS project in which this function was about to be called from a UART IDLE callback; configuration read from `stm32h7xx_hal_conf.h`, the `.ioc`, the driver and the RTOS config | the timebase, the IRQ priorities, the watchdog, the receive window, the companion link |

Level A alone cannot prove a hang: it contains no caller, no IRQ and no priorities. Level B is what turns "this might hang" into "in *this* configuration the timeout is dead code". Neither level says the call ever shipped inside the ISR — it did not; the design was changed before merge. Do not report this as a production failure.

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

Frame layout: `0xEF | acc[0..2] | gyr[0..2]` (24 payload bytes, little-endian IEEE-754) `| checksum(0xEF + payload, low 8 bits) | 0xFE`. Bytes 27–29 of the 30-byte buffer are never sent.

## Configuration that decided the case (level B)

| Item | Value | Why it matters |
| --- | --- | --- |
| HAL timebase | TIM6 (`stm32h7xx_hal_timebase_tim.c`), `TICK_INT_PRIORITY = 15` | the clock that must advance for any timeout |
| TIM6 IRQ priority | 15 | least urgent in a 4-bit scheme |
| UART / DMA / FDCAN IRQ priority | 5 | the IMU receive callback runs here |
| `configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY` | 5 | `...FromISR` is legal at priority 5, not at 4 or less |
| IWDG | LSI ≈ 32 kHz, prescaler 4, reload 4095 → ≈ 512 ms; refreshed from a 1 ms task | a blocked ISR becomes a reset, not a freeze |
| IMU link | 115200 8N1, `HAL_UARTEx_ReceiveToIdle_DMA`, binary frames 82 B at 100 Hz | 7.1 ms of every 10 ms is on the wire |
| Companion-PC link | another 115200 UART, shared handle with a DMA reply path | polling and DMA sends contend on `gState` |

## Findings

| # | Finding | Evidence | Severity |
| --- | --- | --- | --- |
| D1 | A blocking send inside the IMU IDLE callback (priority 5) can never time out: `HAL_GetTick()` is frozen because TIM6 (priority 15) cannot preempt. A stalled `TC` flag becomes an infinite loop, and IWDG resets the board after ≈ 512 ms. | level B priorities + HAL wait loop | blocker |
| D2 | 3 ms is not a safe timeout for 27 bytes even outside an ISR: 2.34 ms of wire time at 115200 leaves 0.66 ms, and the call cannot succeed at ≤57600. | arithmetic | high |
| D3 | `HAL_UART_Transmit` returns `HAL_OK` / `HAL_BUSY` / `HAL_TIMEOUT`; the result is discarded, so a busy or slow link drops a frame silently. | line 14 | high |
| D4 | The frame rate saturates the receive window. Binary mode keeps 7.1 ms of each 10 ms period busy, so the driver's DMA re-arm gap is only 2.9 ms; a blocking send inside the callback eats the entire gap and the next frame loses its header. | link arithmetic + driver re-arms at the end of the callback | medium |
| D5 | The checksum detects corruption but not loss; there is no sequence counter, so the PC side cannot tell a frame is missing. | lines 8–13 | medium |
| D6 | The payload is a raw `float` dump: it assumes IEEE-754 little-endian on both ends and a receiver that knows the 27-byte layout. | lines 6–7 | low |
| D7 | Handing `tx_buf` to an `_IT`/`_DMA` send without making it `static` dangles the buffer at function return. | line 3 plus the obvious next patch | warning |
| D8 | Field validity is mode-dependent. In this driver's Modbus mode the acceleration registers are never polled, so `acc[]` keeps its initial value while `gyr[]` updates. Forwarding the frame blindly publishes zeros with no error. | driver field table, 485/Modbus mode | medium |
| D9 | The frame's own `0xEF`/`0xFE` bytes occur inside the 24-byte payload with ≈ 17% probability (`1 - (254/256)^24`). A receiver that scans for `0xFE` instead of reading 27 fixed bytes will desynchronise. | frame arithmetic | low (PC side) |

## Timeout budget (27 bytes, 8N1 = 10 bits/byte)

| Baud | Frame time | 3 ms sufficient? |
| --- | --- | --- |
| 9600 | 28.1 ms | no |
| 38400 | 7.0 ms | no |
| 57600 | 4.7 ms | no |
| 115200 | 2.34 ms | only 0.66 ms margin — fragile |
| 230400 | 1.17 ms | yes, but still wrong inside an ISR |
| 460800 | 0.59 ms | yes, but still wrong inside an ISR |
| 921600 | 0.29 ms | yes, but still wrong inside an ISR |

Report this table even when the priority inversion is already confirmed: **the timeout is under-budget at any baud ≤ 115200**, so fixing the interrupt placement alone would leave a second, intermittent failure in place.

## Why the timeout is dead code here

1. The IMU IDLE event fires; HAL has already stopped the receive DMA and calls `HAL_UARTEx_RxEventCallback` → driver parse, in the USART2 ISR at priority 5.
2. A proposed blocking send calls `HAL_UART_Transmit`, which writes `tickstart = HAL_GetTick()` and polls `TXE`/`TC`.
3. `HAL_GetTick()` only advances in `TIM6_DAC_IRQHandler` at priority 15, which cannot preempt priority 5.
4. `HAL_GetTick() - tickstart` is therefore 0 for the entire ISR, and the `Timeout = 3` never fires — the argument is decorative.
5. If `TC` stalls (clock, baud, RS-485 direction, error state), the ISR never returns. Task-fed IWDG → reset after ≈ 512 ms. Symptom: "it randomly reboots", not "it hangs".

## The fix that was adopted

Three parts, all in the style a CubeMX project can hold without rewriting the driver.

**1. ISR side — publish a snapshot, never transmit.** At the end of the parse function, about 1 µs:

```c
volatile uint8_t g_imu_tx_req = 0u;      /* 1 = new snapshot waiting */
static float     s_imu_snap[6];          /* acc x/y/z, gyr x/y/z */

static void imu_publish_snapshot(void)   /* called from the IDLE callback */
{
    s_imu_snap[0] = hi14.acc[0];  s_imu_snap[1] = hi14.acc[1];  s_imu_snap[2] = hi14.acc[2];
    s_imu_snap[3] = hi14.gyro[0]; s_imu_snap[4] = hi14.gyro[1]; s_imu_snap[5] = hi14.gyro[2];
    g_imu_tx_req  = 1u;                  /* no UART call here, ever */
}

void imu_take_snapshot(float acc[3], float gyr[3])   /* caller owns the critical section */
{
    acc[0] = s_imu_snap[0]; acc[1] = s_imu_snap[1]; acc[2] = s_imu_snap[2];
    gyr[0] = s_imu_snap[3]; gyr[1] = s_imu_snap[4]; gyr[2] = s_imu_snap[5];
}
```

**2. Task side — send, with a decimation and a busy guard.** The existing 2 ms task can carry it:

```c
#define IMU_TX_DECIM 5u                  /* 100 Hz sample → 20 Hz frame */

void app_gyro(void *argument)
{
    static uint32_t decim = 0u;

    for (;;)
    {
        gyro_step();                     /* protocol state machine, unchanged */

        if (g_imu_tx_req != 0u)
        {
            g_imu_tx_req = 0u;
            if (++decim >= IMU_TX_DECIM)
            {
                float acc[3], gyr[3];
                decim = 0u;

                taskENTER_CRITICAL();    /* 6 floats, a few µs */
                imu_take_snapshot(acc, gyr);
                taskEXIT_CRITICAL();

                /* shared with the DMA reply path: drop, do not wait */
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

**3. Counters and a comment that survives the next maintainer.** `imu_tx_ok_cnt` / `imu_tx_drop_cnt` in live watch, plus a note at the function saying it is blocking and task-only, with the TIM6/priority reason. A comment is the cheapest regression test this project can afford.

### Residual risks in the adopted fix (state them, do not hide them)

- **3 ms is still under budget.** Preemption by priority-5 IRQs can push the elapsed time past 3 ms mid-frame, returning `HAL_TIMEOUT` with a partial frame on the wire. Prefer `Timeout ≥ 2 × wire_time + 2` (7 ms), or `_IT`/`DMA`.
- **The flag is cleared before the copy.** An ISR that publishes between the clear and the `taskENTER_CRITICAL()` copy is silently dropped. Benign at 20 Hz, not at 100 Hz; a sequence counter removes it.
- **`gState == READY` is a snapshot, not a reservation.** The DMA reply path can start between the test and the call; the `HAL_BUSY` branch and the drop counter cover it.
- **One snapshot slot, 20 Hz output.** The PC side receives a decimated stream; document the rate, or the algorithm team will integrate it as if it were 100 Hz.
- **D8 is untouched by this transport fix.** If the module runs in Modbus mode, the frame still carries zero acceleration.

## Verification plan

1. Force the stuck condition (wrong baud or no peer) and confirm the ISR returns instead of hanging; with the fix, the board must not reset.
2. Confirm `HAL_GetTick()` advances while the fault is active — a breakpoint inside the fix must not show a frozen `uwTick`.
3. Read the reset cause (`RCC->RSR`, `RCC_FLAG_IWDG1RST`) after a soak; an IWDG flag means an ISR still spins somewhere.
4. Soak at production rate for minutes with a peer on the link; `imu_tx_drop_cnt` must stay 0 or be explained. Verify the checksum of every received frame and count sequence gaps.
5. Measure ISR entry-to-exit with a GPIO toggle; the correct path is microseconds, not milliseconds.
6. Check D8 in the deployed mode: print `acc[]` once and confirm it is not all zeros before telling the PC team the field is live.

## Transferable lesson

One visible symptom (data loss to the companion PC) had four independent causes: a dead timeout, an under-budget timeout, a receive window closed by the block, and a stale field. The deadlock was never shipped — it was prevented by reading the configuration and doing the arithmetic, which is far cheaper than debugging a 512 ms reset loop. Record the numbers, not just the conclusion: the next team's TIM6 priority will differ, and the reasoning must survive without you.
