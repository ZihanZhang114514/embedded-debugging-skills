# Keeping the CubeMX `.ioc` in sync with the code

A CubeMX project has one source of truth (`.ioc`) and one output (the generated `Core/`, `Drivers/`, RTOS glue, and in some setups the MDK/EIDE project). Editing the output without the source works until the next **Generate Code**, which restores the `.ioc` state and silently discards the fix. That is how a repaired interrupt priority, an enabled UART, or a changed RTOS syscall priority disappears months later.

## When this applies

| Code change | `.ioc` counterpart (names vary by CubeMX version) |
| --- | --- |
| Enable/disable a peripheral (UART, TIM, I2C…) | `Mcu.IPNb` count, the `Mcu.IPx` list, and the `ProjectManager.functionlistsort` entry for `MX_<IP>_Init` |
| Change an IRQ's preemption priority or subpriority | `NVIC.<IRQn>=true:<prio>:<subprio>:…` (colons may be escaped as `\:`) |
| Change the HAL timebase (SysTick ↔ TIM6/TIM7) | the `TIM6`/`TIM7` sections plus `NVIC.TIM6_DAC_IRQn`; `TICK_INT_PRIORITY` is written into `stm32xx_hal_conf.h` |
| Move a pin / alternate function / GPIO label | `Pin.<port><pin>.Signal`, `Pin.<port><pin>.GPIO_Label`, and the `GPIO`/`RCC` sections |
| Create/delete an RTOS task, change heap, tick rate, `configMAX_SYSCALL_INTERRUPT_PRIORITY` | `FREERTOS.*` keys; the generated `freertos.c` and `FreeRTOSConfig.h` follow from them |
| Edit a file that carries `USER CODE BEGIN/END` blocks | only inside the blocks, otherwise the edit is regenerated away |

If the code you touched is generated and the value you changed also exists in the `.ioc`, the answer is "sync it" — unless the value is genuinely hand-maintained, which is worth confirming rather than assuming.

## Ask first, then edit

1. **Locate the file.** Search upward from the source you edited; the `.ioc` is often a level or two above the build folder:

   ```powershell
   $dir = "D:\path\to\edited\file\dir"
   while ($dir) { Get-ChildItem $dir -Filter *.ioc -File -ErrorAction SilentlyContinue; $dir = Split-Path $dir -Parent }
   ```

2. **Ask the user before touching it.** Say which keys you plan to change and why. Reasons the answer may be "I'll do it in the GUI":
   - CubeMX is open and holds project state in memory; saving there overwrites a hand edit.
   - The regeneration may also rewrite files the user has uncommitted work in.
   - The `.ioc` format is flat `key=value` with escaped colons — a malformed line can make the project unopenable.
3. **Back it up** before the first edit (`Copy-Item R1.ioc R1.ioc.bak-2026xxxx`) and keep the backup out of the commit unless the team wants it.

## Consistency checks after editing

- Every line is `key=value`; no duplicated key.
- `Mcu.IPNb` equals the number of `Mcu.IP<n>` entries; every newly enabled peripheral appears in both the IP list and `functionlistsort`.
- The `NVIC.<IRQn>` line exists for every IRQ whose priority you changed, with the same priority the C code now programs.
- Any newline/encoding is unchanged (the file is ASCII; edit it with a UTF-8-safe tool and keep the line endings).
- Diff the regeneration: copy the project, run CubeMX generation (or the user does), and confirm the only changes are the intended ones. "It looked right" is not verification.

## Reporting

When the `.ioc` is part of the fix, say so explicitly in the summary: which keys changed, that a backup exists, and that the user should regenerate once and confirm no unexpected diff. If the user postponed the `.ioc` change, record it as an open item — an unsynced `.ioc` is a scheduled regression.
