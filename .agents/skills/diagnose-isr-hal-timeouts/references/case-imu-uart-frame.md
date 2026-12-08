# Worked case: 27-byte IMU frame on a 3 ms blocking UART transmit

## Provenance and evidence boundary

The function below was supplied by the team from `refer_code.c` (15 lines, 2026-12). It is reproduced verbatim except for line numbering added as a comment on the left.

**What this file proves on its own**

- A 27-byte frame is built from `float acc[3]` + `float gyr[3]` and sent with one blocking `HAL_UART_Transmit(&huart10, tx_buf, 27, 3)`.
- The timeout is **3 ms** for the whole call.
- The return value is discarded.

**What it does not prove**

- Where the call is reached from — no IRQ handler, no caller, no `IPSR` evidence.
- The UART baud rate and clock source.
- The HAL version and therefore the exact wait loop.
- Any NVIC configuration.

The reporter's configuration — an EXTI ISR at preemption priority **5**, HAL `SysTick` at **15**, a 200 Hz IMU, and a UART link that saturates — is reporter-supplied input, not something this file shows. Re-verify it in the project before publishing a line-numbered root cause.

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

Frame layout: `0xEF | acc[0..2] | gyr[0..2]` (24 payload bytes, little-endian IEEE-754) `| checksum(0xEF + payload) | 0xFE`. Bytes 27–29 of the 30-byte buffer are never sent.

## Findings

| # | Finding | Evidence | Severity |
| --- | --- | --- | --- |
| D1 | Blocking HAL call with a finite timeout on a path reached from a priority-5 ISR. The HAL wait compares `HAL_GetTick() - tickstart`; `SysTick` at priority 15 cannot preempt the ISR, so the clock freezes and the loop cannot exit. | line 14 plus the reporter's ISR/priority configuration and the installed HAL source | blocker (when confirmed) |
| D2 | 3 ms is not a safe timeout for 27 bytes even outside an ISR: 2.34 ms of pure wire time at 115200 leaves 0.66 ms for ISR latency and in-flight frames, and the call cannot succeed at ≤57600. | arithmetic, table below | high |
| D3 | `HAL_UART_Transmit` returns `HAL_OK` / `HAL_BUSY` / `HAL_TIMEOUT`; the result is discarded, so a busy handle drops a frame silently. | line 14 | high |
| D4 | 27 bytes at 115200 takes 2.34 ms, so the link tops out near 427 frames/s. A 200 Hz IMU plus retries and any other traffic on `huart10` can exceed that and produce `HAL_BUSY` drops. | arithmetic | medium |
| D5 | The checksum detects corruption but not loss; there is no sequence counter, so the PC side cannot tell that a frame is missing. | lines 8–13 | medium |
| D6 | The payload is a raw `float` dump: it assumes IEEE-754 little-endian on both ends and a receiver that knows the 27-byte layout. Any compiler/ABI or endianness change silently breaks the decoder. | lines 6–7 | low |
| D7 | If someone "fixes" it by switching to `_IT`/`_DMA` without changing line 3, the local `tx_buf` becomes a dangling pointer the DMA transmits later. | line 3 + the obvious next patch | warning |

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

Conclusion to report even before touching NVIC: **the timeout is under-budget at any baud ≤ 115200**, and at 115200 it is inside the noise floor of a bus with other traffic. Fixing the priority inversion alone would leave a second, intermittent failure in place.

## How the freeze develops

1. EXTI (priority 5) fires and reaches `imu_data_transmit_to_pc`.
2. `HAL_UART_Transmit` takes `tickstart = HAL_GetTick()`, then waits for `TXE` per byte and finally for `TC`.
3. While the ISR runs, `SysTick` (priority 15) is pending but cannot preempt.
4. If `TC` does not arrive — wrong baud, half-duplex/RS-485 direction, error state, or simply 2.34 ms already spent and 0.66 ms of margin consumed by the ISR's own latency — the elapsed-tick check never becomes true.
5. The ISR never returns. Every lower-priority interrupt and the main loop stop; if FreeRTOS is running, the tick also stops and the whole system looks "dead but powered".

## Fixes, least invasive first

### A. Minimal: keep the frame, remove the block (ISR-safe)

```c
static uint8_t imu_tx_buf[30];              /* static: must outlive an async send */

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
        imu_tx_drop_count++;                /* count drops, never retry in a loop */
}
```

`_IT` returns immediately, so the ISR exits. It still requires the handle to be idle: calling it while `gState == HAL_UART_STATE_BUSY_TX` returns `HAL_BUSY`, which is why the counter matters. The completion callback runs in the UART ISR — if it calls `...FromISR` APIs, that IRQ priority must satisfy `configMAX_SYSCALL_INTERRUPT_PRIORITY`.

### B. Correct: hand the payload to a task

```c
typedef struct { float acc[3]; float gyr[3]; } imu_frame_t;

void imu_exti_handler(void)                 /* priority 5: allowed to use FromISR if configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY <= 5 */
{
    imu_frame_t f;
    imu_read_raw(f.acc, f.gyr);             /* register reads only, no HAL wait */
    if (xQueueSendFromISR(imu_q, &f, NULL) != pdTRUE)
        imu_overflow_count++;
}
```

The task owns framing, sequencing, and a double buffer for DMA:

```c
void imu_tx_task(void *arg)
{
    for (;;)
    {
        imu_frame_t f;
        if (xQueueReceive(imu_q, &f, portMAX_DELAY) != pdTRUE)
            continue;
        uint8_t *buf = tx_pool_acquire();    /* freed in TxCpltCallback, not here */
        if (buf == NULL)
            continue;
        imu_build_frame(buf, &f);            /* 0xEF, acc, gyr, checksum, 0xFE */
        if (HAL_UART_Transmit_DMA(&huart10, buf, 27) != HAL_OK)
            tx_pool_release(buf);
    }
}
```

Add a sequence byte if the PC must detect loss rather than corruption. At 200 Hz the 24-byte payload needs a baud rate with headroom: 27 bytes at 115200 is only 427 frames/s, so prefer 460800+ or drop to a binary bulk transfer.

### C. If a blocking call must stay (outside an ISR only)

`Timeout_ms ≥ 2 × wire_time_ms + 2` — 7 ms for 27 bytes at 115200, 58 ms at 9600 — and check the return value on every call.

### Rejected fixes

- Raising the `SysTick`/HAL tick priority above the ISR: it breaks FreeRTOS tick assumptions and `FromISR` legality, and only masks the real defect.
- Wrapping the call in `__disable_irq()`/critical section: it makes the tick freeze deterministic.
- Retrying on `HAL_BUSY` inside the ISR: converts an intermittent drop into a busy-wait.

## Verification plan

1. Force the stuck condition (wrong baud or no peer) and confirm with the fix that the ISR returns instead of hanging.
2. Confirm `HAL_GetTick()` advances while the fault is active — a breakpoint inside the fix must not show a frozen `uwTick`.
3. Soak at the production frame rate for minutes; `imu_tx_drop_count` / `imu_overflow_count` must stay zero or be explained.
4. Check the PC-side decoder against `D6`: same endianness, same layout, and confirm a deliberately corrupted frame is rejected by the checksum.
5. Measure ISR entry-to-exit time with a GPIO toggle; a correct frame path should be a few microseconds, not milliseconds.

## Transferable lesson

Three independent defects shared one symptom line (D1, D2, D3). Any one of them alone produces intermittent data loss; D1 alone produces a full freeze. Diagnose by arithmetic and measured state, fix all three, and keep the numbers in the commit message so the next team can audit the timeout instead of rediscovering it.
