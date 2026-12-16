# Bootstage의 dm_r에 1,431,655가 기록된 원인

BeagleBone Black Rev C(AM3358)에서 U-Boot 2025.01의 초기화 시간을 측정하던 중, 리로케이션 이후 Driver Model을 다시 구성하는 구간인 `dm_r`에 1,431,655 수준의 값이 기록됐다. 이 값을 그대로 사용하면 병목 구간을 잘못 선정할 수 있어, 최적화에 앞서 **어느 단계에서 이 값이 만들어졌는지** 추적했다.

## 1. 출력 이전에 이미 값이 컸을까?

`common/board_r.c`의 `initr_dm()`에서 측정 경계를 확인했다. 아래는 관련 부분만 발췌한 코드다.

```c
gd->dm_root = NULL;
#ifdef CONFIG_TIMER
gd->timer = NULL;
#endif
bootstage_start(BOOTSTAGE_ID_ACCUM_DM_R, "dm_r");
ret = dm_init_and_scan(false);
bootstage_accum(BOOTSTAGE_ID_ACCUM_DM_R);
```

`common/bootstage.c`에서 시작 시각을 기록하는 `bootstage_start()`, 경과 시간을 누적하는 `bootstage_accum()`, 결과를 출력하는 `bootstage_report()`를 구분해 살펴봤다.

GDB로 `bootstage_accum()`의 `rec->time_us += duration;` 지점에서 멈췄다. 대상 ID는 `BOOTSTAGE_ID_ACCUM_DM_R`였고, 누적할 `duration`은 이미 **1,431,655**였다. 따라서 출력 형식만으로는 이상값을 설명할 수 없었다. 다음으로 시작과 종료 시각을 얻는 동안 타이머 상태가 어떻게 달라지는지 확인했다.

## 2. 타이머를 다시 초기화하면 어떤 상태가 남을까?

단서는 측정 직전의 `gd->timer = NULL`이었다. 타이머 장치 포인터를 비우는 코드와 카운터 값을 관리하는 코드를 함께 살펴봤다.

| 소스 | 확인한 동작 |
| --- | --- |
| `common/board_r.c` · `initr_dm()` | 기존 Driver Model과 타이머 장치에 대한 참조를 해제한다. |
| `drivers/timer/omap-timer.c` · `omap_timer_probe()` | 타이머 초기화 과정에서 하드웨어 카운터 TCRR에 0을 쓴다. |
| `drivers/timer/timer-uclass.c` · `timer_conv_64()` | 현재 카운트가 이전 값인 `gd->timebase_l`보다 작으면 `gd->timebase_h`를 1 증가시킨다. |

32비트 카운터가 최댓값을 지나 0으로 돌아오면 상위 32비트를 1 증가시켜 경과 시간을 이어 갈 수 있다. 그런데 소프트웨어가 카운터에 0을 써도 현재 값이 이전 값보다 작아질 수 있다.

**가설** — 리로케이션 이후 타이머가 다시 초기화될 때 이전 카운트가 전역 데이터(`gd`)에 남아 있다면, `timer_conv_64()`는 카운터 초기화를 롤오버로 판단할 수 있다.

이 가설이 맞는지 두 가지를 확인했다.

1. 두 번째 `omap_timer_probe()`에서 TCRR에 0을 쓰기 직전에도 이전 카운트가 남아 있는가?
2. 상위 32비트가 1 증가할 때 추가되는 시간이 실제 이상값의 크기와 일치하는가?

## 3. 실제 보드에서 가설 검증

Buildroot 2025.02.19로 빌드한 U-Boot를 SD 카드에서 부팅하고, TI XDS110과 OpenOCD 0.12.0을 통해 GDB로 확인했다.

### 3.1. 관측할 레지스터 선정

TI *AM335x and AMIC110 Sitara Processors Technical Reference Manual* (SPRUH73Q, 2019년 12월 개정판)에서 메모리 맵과 타이머 레지스터 설명을 대조했다.

| 원문 위치 | 확인한 내용 |
| --- | --- |
| 181쪽, Memory Map | DMTIMER2 기준 주소는 `0x48040000`이다. |
| 4462쪽, §20.1.5.10, 표 20-20 | TCRR은 32비트 카운터이며 오프셋은 `0x3C`다. |

따라서 DMTIMER2의 TCRR 주소는 `0x48040000 + 0x3C = 0x4804003C`다.

### 3.2. 리로케이션 전후의 상태 비교

GDB에서 ARM의 `r9` 레지스터로 `gd` 포인터를 확인했다. 리로케이션 이후에는 `gd->flags`에 `GD_FLG_RELOC`가 설정된 것도 확인했다.

| 원본 코드의 관측 시점 | `gd->timebase_l` | `gd->timebase_h` | 이어지는 TCRR 쓰기 |
| --- | ---: | ---: | --- |
| 리로케이션 전 `omap_timer_probe()` | `0x0` | `0x0` | 0 기록 |
| 리로케이션 후 `omap_timer_probe()` | `0x000ad51d` | `0x0` | 0 기록 |

**관측 결과** — 두 번째 초기화에서는 이전 카운트가 남아 있는 상태에서 TCRR에 0을 쓰는 코드가 실행됐다.

**해석** — 초기화 직후 읽은 카운트가 `0x000ad51d`보다 작으면 `count < gd->timebase_l` 조건이 성립한다. 이때 상위 값이 1 증가하면 확장된 카운트에 2³² tick이 더해진다.

### 3.3. 롤오버 1회분과 이상값 대조

TCRR은 약 5.033초 동안 15,050,372 tick 증가했다. 실측 주파수는 약 2.99 MHz였으며, Initcall Profiling에서 확인한 설정값은 3,000,000 Hz였다.

이 빌드의 `timer_get_boot_us()`는 `us = (ticks * 1000) / rate;`로 계산한다. `include/timer.h`에 정의된 `rate` 단위가 Hz이므로 Bootstage의 출력 헤더에는 microseconds로 표시되지만 이 문서에서는 해당 값을 ms로 해석했다. 변환 계수는 유지했다.

```text
상위 값 1 증가분 = 2³² × 1,000 / 3,000,000
                  ≈ 1,431,655.765 ms
GDB에서 확인한 duration = 1,431,655
```

롤오버 1회분의 정수부가 관측값과 일치했다. 이 결과와 두 번째 초기화 시점의 상태를 종합해, **하드웨어 카운터만 초기화되면서 소프트웨어가 롤오버를 한 번 더 계산한 것**으로 판단했다.

## 4. 수정 근거와 적용 코드

리로케이션 전부터 동작하던 카운터를 그대로 유지하면 이전 카운트와 다음 카운트를 같은 시간 기준에서 비교할 수 있다. 또한 GDB에서 확인한 `GD_FLG_RELOC`로 최초 초기화와 리로케이션 이후의 재진입을 구분할 수 있었다.

`drivers/timer/omap-timer.c`의 `omap_timer_probe()`에서 `clock_rate` 계산을 마친 뒤, 타이머 레지스터를 초기화하기 전에 다음 조건을 추가했다.

```c
/* Preserve the running timer across relocation */
if (gd->flags & GD_FLG_RELOC)
    return 0;
```

최초 초기화는 기존 경로를 따른다. 리로케이션 이후에는 주파수 정보를 설정한 상태로 반환하므로 동작 중인 TCRR에 다시 0을 쓰지 않는다. 이 변경은 해당 보드에서 리로케이션 전부터 타이머가 동작한다는 관측에 근거했다.

[타이머 수정 패치 보기](../patches/0001-fix-omap-timer-relocation.patch)

## 5. 수정 후 검증

최종 성능 비교에서는 양쪽 빌드에 동일한 타이머 수정을 적용하고 분석용 계측 코드를 제거했다. `CONFIG_CMD_NAND` 활성화 5회와 비활성화 5회, **총 10회 모두 기존 dm_r 이상값이 재발하지 않았다.**

타이머 수정은 이후 성능 비교의 측정 기준을 맞추기 위한 작업이었다. [최종 성능 검증](benchmark.md)에 기록한 평균 403.0 ms 단축은 타이머 수정이 양쪽에 적용된 상태에서 NAND 설정을 변경해 얻은 결과다.
