# U-Boot Boot Time Optimization on BeagleBone Black

**English** · [한국어](README.ko.md)

**I reduced the mean time to U-Boot’s `main_loop` from 753.2 ms to 350.2 ms, a saving of 403.0 ms (53.5%) over five boots per configuration.**

I wanted to understand U-Boot initialization well enough to optimize it on real hardware. First, I traced a Bootstage measurement error to a timer reset after relocation. Once I could trust the timing data, I profiled individual initialization functions and found a 400 ms wait for a raw NAND device that the board does not have.

Detailed technical reports · [Bootstage investigation](docs/en/bootstage-analysis.md) · [NAND timeout analysis](docs/en/nand-analysis.md) · [Benchmark results](docs/en/benchmark.md)

## Where did the time savings come from?

| Measurement | NAND enabled (mean) | NAND disabled (mean) | Time saved |
| --- | ---: | ---: | ---: |
| `board_init_r` → `eth_common_init` | 563.0 ms | 162.2 ms | 400.8 ms |
| `eth_common_init` → `main_loop` | 38.0 ms | 38.0 ms | 0.0 ms |
| **Time to `main_loop` (Bootstage mark)** | **753.2 ms** | **350.2 ms** | **403.0 ms** |

The first interval includes NAND initialization and accounts for approximately 99.5% of the total savings. The remaining 2.2 ms is unexplained.

The endpoint was the `main_loop` mark on U-Boot’s Bootstage timeline. I did not measure total time from power-on. The comparison excludes the autoboot delay and Linux kernel loading. I interpreted the readings as milliseconds based on the timer conversion formula in this build.

## How I verified the root causes

### 1. Why did Bootstage record 1,431,655 for `dm_r`?

In GDB, I inspected the elapsed time in `bootstage_accum()` just before accumulation. The value was already 1,431,655 before U-Boot printed it. At 3 MHz, a 32-bit counter wraps every 1,431,655.765 ms.

Using an XDS110 debug probe, I compared calls to `omap_timer_probe()` before and after relocation. On the second call, the driver wrote zero to the hardware counter (TCRR) while `gd->timebase_l` still held the previous count. As a result, `timer_conv_64()` interpreted the decrease as a rollover.

I changed the driver to preserve the running timer after relocation. The anomaly did not recur in any of the ten benchmark boots. Both configurations used this fix.

### 2. Why did NAND initialization take 400 ms when U-Boot reported 0 MiB?

I instrumented `initcall_run_list()` to measure individual functions between Bootstage marks.

| Question | Evidence |
| --- | --- |
| Which initialization function took the longest? | I recorded ticks before and after each call. `initr_nand()` took 400.610 ms. |
| Which signal did the driver check? | I traced the GDB call stack to `omap_dev_ready()`. GPIO0_30 read HIGH, but the driver checked the WAIT0STATUS bit in GPMC_STATUS, which was 0. |
| Did the wait actually time out? | I logged the elapsed time and exit reason in `nand_wait_ready()`. The loop exited with `TIMEOUT` after 400 ms. A subsequent `dev_ready` check still returned 0. |

This board boots from an SD card and has no raw NAND device. In `common/board_r.c`, I confirmed that `CONFIG_CMD_NAND` controls whether the initialization list includes `initr_nand`. I disabled that option for this board and left the shared driver’s timeout unchanged.

**400.610 ms** is the execution time of one function in the profiling build. **400.8 ms** is the mean reduction across the entire interval after I removed the profiling code.

## Development environment

| Component | Details |
| --- | --- |
| Board and SoC | BeagleBone Black Rev C · TI AM3358 |
| Build and boot | Buildroot 2025.02.19 · U-Boot 2025.01 · SD card |
| Hardware debugging | TI XDS110 · OpenOCD 0.12.0 · GDB |
| Timing | Bootstage and custom instrumentation for initcalls and NAND readiness |

## Patches

| Patch | Purpose | Benchmark builds |
| --- | --- | --- |
| [0001 · OMAP timer fix](patches/0001-fix-omap-timer-relocation.patch) | Keep the timer running across relocation | Applied to both |
| [0002 · Initcall profiling](patches/0002-initcall-profiling.patch) | Measure initialization functions and events | Excluded |
| [0003 · NAND readiness profiling](patches/0003-nand-wait-ready-profiling.patch) | Record wait duration, exit reason and status immediately after exit | Excluded |

I verified that applying 0001 to upstream U-Boot 2025.01 reproduced the modified source used in the experiment. Both profiling patches passed `patch --dry-run --fuzz=0` against the original source. I did not rebuild U-Boot with the packaged versions of 0002 and 0003.

## Reproduce the benchmark

Start with a working Buildroot environment for BeagleBone Black and a bootable SD card. Both configuration files in this repository are U-Boot configurations.

1. In `output/build/uboot-2025.01` under Buildroot, apply only 0001 to the original source. Skip this step if the fix is already present.
2. Back up the existing U-Boot `.config` if needed. Copy the [NAND-enabled configuration](configs/uboot_nand_enabled.config) to `.config` in the U-Boot source directory.
3. From the Buildroot root directory, run the following command. After the build, compare U-Boot’s `.config` with the selected configuration file.

   ```bash
   make uboot-rebuild -j$(nproc)
   ```

4. Install the resulting U-Boot image on the SD card. Boot the same board five times, recording the `board_init_r`, `eth_common_init` and `main_loop` Bootstage marks for each run.
5. Repeat steps 2–4 with the [NAND-disabled configuration](configs/uboot_nand_disabled.config). Verify that `CONFIG_CMD_NAND` is the only difference in enabled options between the builds.
6. For each run, subtract the start mark from the end mark of each interval. Compare the mean interval durations and mean `main_loop` marks across configurations.

The [before CSV](logs/before/bootstage.csv) and [after CSV](logs/after/bootstage.csv) contain marks transcribed from Bootstage output. The [benchmark report](docs/en/benchmark.md) includes individual readings and variability.
