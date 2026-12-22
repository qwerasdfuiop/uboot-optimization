# Why NAND Initialization Took 400 ms on a Board Without Raw NAND

**English** · [한국어](../nand-analysis.md)

The BeagleBone Black Rev C has no raw NAND device installed, yet the U-Boot 2025.01 boot log printed `NAND: 0 MiB`. This line reports the capacity detected after initialization; it does not reveal whether the bootloader immediately recognized the missing device or waited for a response. I measured the execution time to distinguish between these possibilities.

## 1. Narrowing a Bootstage interval down to individual initialization functions

After correcting the [Bootstage timing anomaly](bootstage-analysis.md), I focused on the interval from `board_init_r` to `eth_common_init`. Multiple initialization functions execute between these marks, making it difficult to tell which function consumed the most time.

I therefore created an [initcall profiling patch](../../patches/0002-initcall-profiling.patch) to time individual functions and event handlers in `initcall_run_list()` in `lib/initcall.c`.

- I enabled measurement after `initr_dm()` completed successfully and disabled it upon entering `initr_net()`. These two functions themselves were excluded from the recorded results.
- I read `get_ticks()` immediately before and after each function call or event handler. I identified functions by their address after removing the relocation offset, and events by their IDs.
- I stored up to 64 measurements in an array and printed them together in `run_main_loop()` rather than printing between the measured calls.

In the instrumented build, **`initr_nand()` took 400.610 ms**. That measurement also includes work such as printing the detected capacity. To isolate the delay, I traced the code that waits for device readiness during NAND discovery.

## 2. What was NAND discovery waiting for?

### Upper call path inferred from source and configuration

I verified `CONFIG_CMD_NAND=y` in the [NAND-enabled build configuration](../../configs/uboot_nand_enabled.config). `CONFIG_SYS_NAND_SELF_INIT=y` was absent, and I found no definition of that macro in the headers I searched. Based on this evidence, I inferred that the main U-Boot image followed this path:

| Source location | Call path |
| --- | --- |
| `common/board_r.c:375` | `initr_nand()` calls `nand_init()`. |
| `drivers/mtd/nand/raw/nand.c:180` | With self-initialization disabled, `nand_init_chip(i)` is called. |
| `drivers/mtd/nand/raw/nand.c:98` | After `board_nand_init(nand)` succeeds, `nand_scan()` is called. |
| `drivers/mtd/nand/raw/omap_gpmc.c:1248` | `board_nand_init(nand)` calls `gpmc_nand_init()`, which registers `nand->dev_ready = omap_dev_ready;` at line 1168. |

### Lower call path observed in GDB

I reconstructed the call sequence from the GDB call stack when execution stopped in `omap_dev_ready()`:

```mermaid
flowchart TD
    A["nand_scan_ident()"] --> B["nand_detect()"]
    B --> C["nand_reset()"]
    C --> D["nand_reset_op()"]
    D --> E["nand_wait_ready()"]
    E -->|"dev_ready callback"| F["omap_dev_ready()"]
```

In `nand_base.c`, `nand_wait_ready()` sets a timeout of `(CONFIG_SYS_HZ * 400) / 1000` and exits its polling loop early if the callback returns a nonzero value. **The configured wait limit was nearly identical to the observed initialization time.** To verify the timeout hypothesis, I needed to check both the callback's readiness condition and the reason the loop actually exited.

## 3. Why was the device not considered ready when the GPIO input was HIGH?

In `omap_gpmc.c:107`, the driver reads the following expression:

```c
return gpmc_cfg->status & (1 << (8 + info->ws));
```

Using GDB through XDS110 and OpenOCD, I confirmed that the mask was `0x100`. Therefore, bit 8 of `GPMC_STATUS`, named `WAIT0STATUS`, determined readiness in this execution.

| Register | Address | Observed value | Interpretation |
| --- | --- | --- | --- |
| `conf_gpmc_wait0` | `0x44E10870` | `0x00000037` | Mode 7, input enabled, internal pull-up enabled |
| `GPIO0_OE` | `0x44E07134` | `0xFFFFFFFF` | Pin 30 configured as an input |
| `GPIO0_DATAIN` | `0x44E07138` | `0xC000C43C` | GPIO0_30 input reads 1 |
| `GPMC_STATUS` | `0x50000054` | `0x00000001` | `WAIT0STATUS` is 0 |

The pin-function table in the TI datasheet identifies mode 7 of this pad as `gpio0_30` and mode 0 as `gpmc_wait0`. The pad was configured for GPIO at the time of observation. A HIGH read on GPIO0_30 therefore cannot be taken as evidence that GPMC received NAND's Ready signal.

The driver's check evaluates to `0x00000001 & 0x00000100 = 0`, so the callback returned *Not Ready* at that moment. I did **not** establish whether the internal pull-up was the only reason for the GPIO HIGH level, nor did I fully verify why the GPMC internal input read zero while the pad was in mode 7.

### TI references used to interpret the registers

- [AM335x datasheet](https://www.ti.com/lit/ds/symlink/am3358.pdf), p. 28: pin functions for GPMC_WAIT0 in each mode.
- AM335x TRM (SPRUH73Q), pp. 1459 and 1515, §9.3.1.50: pad configuration offsets and bit definitions.
- Same TRM, pp. 5006–5007, §25.4.1.16–17: `GPIO_OE` and `GPIO_DATAIN`.
- Same TRM, p. 716, §7.1.5.10: `WAIT0STATUS` in `GPMC_STATUS`.

## 4. Did the polling loop actually time out?

A register read at one breakpoint cannot establish whether a Ready signal was detected at any point during the wait. I added a [NAND readiness profiling patch](../../patches/0003-nand-wait-ready-profiling.patch) to record whether the loop detected readiness, then print the elapsed time, loop exit reason, and an immediate post-loop callback reading.

```text
[PROFILE] nand_wait_ready
elapsed     : 400 ms
exit reason : TIMEOUT
dev_ready   : 0x0
```

This observed call never detected Ready and exited after reaching the 400 ms timeout. The callback still returned zero immediately afterward. The wait explains most of the previously measured 400.610 ms in `initr_nand()`. This log alone does **not** establish the total number of such calls across the entire boot.

## 5. Why disable `CONFIG_CMD_NAND`?

This board boots from an SD card and does not need to wait for a raw NAND device that is not installed. Rather than change the timeout of a shared driver, I looked for a board-specific configuration change that would remove NAND discovery from U-Boot's initialization list.

I confirmed the following conditional registration in `common/board_r.c:691–693`:

```c
#ifdef CONFIG_CMD_NAND
    initr_nand,
#endif
```

Disabling `CONFIG_CMD_NAND` removes the `initr_nand` entry from this list, as well as NAND command support. After the change, the `NAND: 0 MiB` line no longer appeared in the boot log.

## 6. Did the expected interval become faster?

Based on the diagnostic measurements, I predicted a reduction of about 400 ms in the interval containing NAND initialization. For the final comparison, I removed the profiling instrumentation, retained the timer fix in both builds, and measured five boots under each configuration.

| Bootstage interval | NAND enabled (mean) | NAND disabled (mean) | Reduction |
| --- | ---: | ---: | ---: |
| `board_init_r` → `eth_common_init` | 563.0 ms | 162.2 ms | 400.8 ms |
| `eth_common_init` → `main_loop` | 38.0 ms | 38.0 ms | 0.0 ms |

The predicted interval was 400.8 ms shorter, while the following interval had the same mean duration. **400.8 ms is the before/after difference for the entire interval**, not the time of the individual function measured in the diagnostic build.

Mean time to U-Boot's `main_loop` decreased from 753.2 ms to 350.2 ms, a 53.5% reduction. The remaining 2.2 ms of the total 403.0 ms difference was not investigated further. See the [final benchmark](benchmark.md) for scope and per-run measurements.