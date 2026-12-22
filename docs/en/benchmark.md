# U-Boot Boot Time Optimization: Benchmark and Validation

**English** · [한국어](../benchmark.md)

## 1. Objective

This experiment evaluates how much U-Boot initialization time can be reduced by removing the initialization of a raw NAND device that is not installed on the BeagleBone Black.

Based on earlier profiling of initialization functions and the NAND driver, I predicted a reduction of approximately **400 ms**.

## 2. Experimental environment

| Item | Configuration |
| --- | --- |
| Board | BeagleBone Black Rev C |
| SoC | TI AM3358 |
| Build system | Buildroot 2025.02.19 |
| Bootloader | U-Boot 2025.01 |
| Boot device | SD card |
| Measurement | U-Boot Bootstage |
| Timer frequency | 3 MHz |
| Number of runs | Five per configuration, ten total |

## 3. Experimental conditions

I selected `CONFIG_CMD_NAND` as the experimental variable to compare performance with and without NAND initialization.

| Item | Before | After |
| --- | --- | --- |
| `CONFIG_CMD_NAND` | Enabled | Disabled |
| Timer relocation fix | Applied | Applied |
| Initcall profiling | Removed | Removed |
| NAND profiling | Removed | Removed |

I compared the U-Boot configuration files before and after the change and confirmed that no additional options were enabled beyond the `CONFIG_CMD_NAND` difference.

### Configuration files

- [Before: NAND enabled](../../configs/uboot_nand_enabled.config)
- [After: NAND disabled](../../configs/uboot_nand_disabled.config)

## 4. Measurement method

### 4.1. Metrics and scope

I used the marks printed by Bootstage to define two performance metrics.

| Metric | Meaning |
| --- | --- |
| `main_loop` | Timestamp at which U-Boot reaches `main_loop`, according to Bootstage |
| `eth_common_init - board_init_r` | Duration of an initialization interval that includes NAND initialization |

The comparison excludes the autoboot delay and Linux kernel loading after the `main_loop` mark. **These measurements do not represent the total time from power-on to a fully booted Linux system.**

### 4.2. Time units

I inspected the conversion formula in `timer_get_boot_us()` in the OMAP Timer driver of the U-Boot 2025.01 build used here:

```c
us = (ticks * 1000) / rate;
```

Because `rate` is expressed in Hz, this formula produces **milliseconds**. For this experiment, I therefore interpreted the Bootstage numbers as milliseconds despite the *microseconds* label in its output header.

I did not change the conversion factor. Both configurations used identical timing conditions.

## 5. Results

### 5.1. Before — `CONFIG_CMD_NAND` enabled

All values in milliseconds.

| Run | `board_init_r` | `eth_common_init` | Interval | `main_loop` |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 153 | 716 | 563 | 754 |
| 2 | 152 | 715 | 563 | 753 |
| 3 | 152 | 715 | 563 | 753 |
| 4 | 152 | 715 | 563 | 753 |
| 5 | 152 | 715 | 563 | 753 |
| **Mean** | **152.2** | **715.2** | **563.0** | **753.2** |

[Raw measurement CSV](../../logs/before/bootstage.csv)

### 5.2. After — `CONFIG_CMD_NAND` disabled

All values in milliseconds.

| Run | `board_init_r` | `eth_common_init` | Interval | `main_loop` |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 150 | 312 | 162 | 350 |
| 2 | 150 | 313 | 163 | 351 |
| 3 | 150 | 312 | 162 | 350 |
| 4 | 150 | 312 | 162 | 350 |
| 5 | 150 | 312 | 162 | 350 |
| **Mean** | **150.0** | **312.2** | **162.2** | **350.2** |

[Raw measurement CSV](../../logs/after/bootstage.csv)

## 6. Performance comparison

All times in milliseconds.

| Metric | Before | After | Reduction | Reduction rate |
| --- | ---: | ---: | ---: | ---: |
| `board_init_r` | 152.2 | 150.0 | 2.2 | 1.4% |
| `eth_common_init` | 715.2 | 312.2 | 403.0 | 56.3% |
| `board_init_r` → `eth_common_init` | 563.0 | 162.2 | 400.8 | 71.2% |
| **`main_loop`** | **753.2** | **350.2** | **403.0** | **53.5%** |

### Reduction in time to `main_loop`

```text
Reduction = 753.2 - 350.2
          = 403.0 ms

Reduction rate = (403.0 / 753.2) × 100
               = 53.5%
```

### Run-to-run variation

| Metric | Before | After |
| --- | ---: | ---: |
| Samples | 5 | 5 |
| Mean | 753.2 ms | 350.2 ms |
| Minimum | 753 ms | 350 ms |
| Maximum | 754 ms | 351 ms |
| Range | 1 ms | 1 ms |
| Sample standard deviation | 0.45 ms | 0.45 ms |

For both configurations, the difference between the maximum and minimum values across five runs was **1 ms**.

## 7. Analysis by initialization interval

To identify where the optimization saved time, I compared the mean durations of the successive initialization intervals.

All times in milliseconds.

| Interval | Before | After | Reduction |
| --- | ---: | ---: | ---: |
| Measurement origin → `board_init_r` | 152.2 | 150.0 | 2.2 |
| `board_init_r` → `eth_common_init` | 563.0 | 162.2 | 400.8 |
| `eth_common_init` → `main_loop` | 38.0 | 38.0 | 0.0 |
| **Total** | **753.2** | **350.2** | **403.0** |

Of the total 403.0 ms improvement, 400.8 ms occurred in the interval containing NAND initialization:

```text
400.8 / 403.0 × 100 ≈ 99.5%
```

This interval also includes other initialization functions, so its before/after difference must **not** be confused with the execution time of the NAND initialization function alone.

The earlier NAND-driver profiling and this interval-level comparison support the conclusion that unnecessary NAND initialization caused approximately 400 ms of boot delay. I did not investigate the remaining 2.2 ms difference separately.

## 8. Conclusion

I disabled `CONFIG_CMD_NAND` to remove unnecessary NAND initialization in a configuration suited to the actual hardware of the BeagleBone Black.

Across five runs before and five runs after the change, mean time to U-Boot's `main_loop` fell from **753.2 ms** to **350.2 ms**.

- Mean time saved: **403.0 ms**
- Mean reduction: **53.5%**
- Time saved in the interval containing NAND initialization: **400.8 ms**
- The original Bootstage rollover anomaly did not recur in any of the **10** benchmark runs.

These results apply to the specific hardware and software configuration tested.