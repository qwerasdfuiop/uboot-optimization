# Root Cause of the 1,431,655 Reading in Bootstage's `dm_r`

**English** · [한국어](../bootstage-analysis.md)

While measuring U-Boot 2025.01 initialization time on a BeagleBone Black Rev C (AM3358), I found a value around 1,431,655 in `dm_r`, the interval in which the Driver Model is rebuilt after relocation. Using this value without investigating it could lead to selecting the wrong bottleneck. Before optimizing boot time, I traced **where the anomalous value originated**.

## 1. Was the value already large before it was printed?

I first checked the measurement boundaries in `initr_dm()` in `common/board_r.c`. The following excerpt shows the relevant statements only.

```c
gd->dm_root = NULL;
#ifdef CONFIG_TIMER
gd->timer = NULL;
#endif
bootstage_start(BOOTSTAGE_ID_ACCUM_DM_R, "dm_r");
ret = dm_init_and_scan(false);
bootstage_accum(BOOTSTAGE_ID_ACCUM_DM_R);
```

In `common/bootstage.c`, I distinguished `bootstage_start()`, which records the start timestamp; `bootstage_accum()`, which accumulates elapsed time; and `bootstage_report()`, which prints the results.

I used GDB to stop at `rec->time_us += duration;` inside `bootstage_accum()`. The record ID was `BOOTSTAGE_ID_ACCUM_DM_R`, and the `duration` to be accumulated was already **1,431,655**. The output formatting alone therefore could not explain the anomaly. I next examined how the timer state changed between the start and end timestamps.

## 2. What state survives when the timer is reinitialized?

The clue was `gd->timer = NULL` immediately before the measurement. I examined the code that clears the timer device reference alongside the code that maintains the timer count.

| Source | Observed behavior in the code |
| --- | --- |
| `common/board_r.c` · `initr_dm()` | Clears references to the previous Driver Model and timer device. |
| `drivers/timer/omap-timer.c` · `omap_timer_probe()` | Writes zero to the hardware timer counter, TCRR, during initialization. |
| `drivers/timer/timer-uclass.c` · `timer_conv_64()` | Increments `gd->timebase_h` when the current count is lower than the previous count in `gd->timebase_l`. |

When a 32-bit counter wraps from its maximum value to zero, incrementing the upper 32 bits allows elapsed time to be tracked continuously. But writing zero to the counter in software can also make the current count lower than the previous count.

**Hypothesis** — If the previous count remains in global data (`gd`) when the timer is reinitialized after relocation, `timer_conv_64()` may mistake this reset for a counter rollover.

I formulated two checks:

1. Does the previous count remain in `gd` immediately before the second `omap_timer_probe()` writes zero to TCRR?
2. Does the time represented by one increment of the upper 32 bits match the magnitude of the anomalous reading?

## 3. Verifying the hypothesis on hardware

I booted U-Boot built with Buildroot 2025.02.19 from an SD card and examined it using GDB, a TI XDS110 probe, and OpenOCD 0.12.0.

### 3.1. Identifying the register to observe

I cross-checked the memory map and timer register definitions in TI's *AM335x and AMIC110 Sitara Processors Technical Reference Manual* (SPRUH73Q, revised December 2019).

| Reference | Information checked |
| --- | --- |
| p. 181, Memory Map | DMTIMER2 base address: `0x48040000`. |
| p. 4462, §20.1.5.10, Table 20-20 | TCRR is a 32-bit counter register at offset `0x3C`. |

Therefore, DMTIMER2 TCRR is located at `0x48040000 + 0x3C = 0x4804003C`.

### 3.2. Comparing the state before and after relocation

In GDB, I used the ARM `r9` register to locate the `gd` pointer. I also confirmed that `GD_FLG_RELOC` was set in `gd->flags` after relocation.

| Observation point in the original code | `gd->timebase_l` | `gd->timebase_h` | Subsequent TCRR write |
| --- | ---: | ---: | --- |
| `omap_timer_probe()` before relocation | `0x0` | `0x0` | Write 0 |
| `omap_timer_probe()` after relocation | `0x000ad51d` | `0x0` | Write 0 |

**Observation** — During the second initialization, the code wrote zero to TCRR while the previous count was still stored in `gd`.

**Interpretation** — If the count read immediately after initialization is smaller than `0x000ad51d`, the condition `count < gd->timebase_l` is true. Incrementing the high word then adds 2³² ticks to the extended counter.

### 3.3. Comparing one rollover with the anomalous reading

TCRR increased by 15,050,372 ticks over approximately 5.033 seconds, corresponding to a measured frequency of about 2.99 MHz. The timer rate observed during initcall profiling was configured as 3,000,000 Hz.

In this build, `timer_get_boot_us()` uses `us = (ticks * 1000) / rate;`. Because `rate` is specified in Hz in `include/timer.h`, the calculated values correspond to **milliseconds**, although the Bootstage output header says *microseconds*. I therefore interpret the reported values as milliseconds in this report. I did not change the conversion factor.

```text
Time added by one high-word increment = 2³² × 1,000 / 3,000,000
                                     ≈ 1,431,655.765 ms
Duration observed in GDB             = 1,431,655
```

The integer part of the time corresponding to one rollover matched the observed value. Combined with the state observed during the second initialization, this supported the conclusion that **resetting only the hardware counter caused software to account for a rollover that had not occurred**.

## 4. Rationale and implementation of the fix

Preserving the already-running counter across relocation keeps the previous and next counts on the same timebase. The `GD_FLG_RELOC` flag, confirmed in GDB, also allowed me to distinguish the first initialization from a subsequent probe after relocation.

In `omap_timer_probe()` in `drivers/timer/omap-timer.c`, I added the following condition after the `clock_rate` calculation but before the timer registers are initialized:

```c
/* Preserve the running timer across relocation */
if (gd->flags & GD_FLG_RELOC)
    return 0;
```

The initial probe follows the original initialization path. After relocation, the function returns with the clock-rate information set, without writing zero to the running TCRR counter again. This change is based on the observed behavior of this board, where the timer is already running before relocation.

[View the timer fix patch](../../patches/0001-fix-omap-timer-relocation.patch)

## 5. Verification after the fix

For the final performance comparison, I applied the same timer fix to both configurations and removed the diagnostic instrumentation. The original `dm_r` anomaly **did not recur in any of the 10 benchmark boots**: five with `CONFIG_CMD_NAND` enabled and five with it disabled.

This timer correction made the subsequent comparison use a consistent timebase. The mean 403.0 ms reduction in the [final benchmark](benchmark.md) was obtained by changing the NAND configuration **with the timer fix applied to both builds**.