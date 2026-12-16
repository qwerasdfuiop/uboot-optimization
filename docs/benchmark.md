# U-Boot 부팅시간 최적화 성능 검증

## 1. 실험 목적

BeagleBone Black에 실장되지 않은 Raw NAND의 초기화 과정을
제거했을 때 U-Boot 초기화 시간이 얼마나 단축되는지 검증한다.

기존 초기화 함수 및 NAND 드라이버 계측 결과를 바탕으로
약 400ms의 초기화 시간 단축을 예상하였다.

## 2. 실험 환경

| 항목 | 내용 |
|---|---|
| Board | BeagleBone Black Rev C |
| SoC | TI AM3358 |
| Build System | Buildroot 2025.02.19 |
| Bootloader | U-Boot 2025.01 |
| Boot Device | SD Card |
| Measurement | U-Boot Bootstage |
| Timer Frequency | 3 MHz |
| 측정 횟수 | 조건별 5회, 총 10회 |

## 3. 실험 조건

NAND 초기화 제거에 따른 성능 차이를 비교하기 위해
CONFIG_CMD_NAND 설정을 실험 변수로 선정하였다.

| 항목 | Before | After |
|---|---|---|
| CONFIG_CMD_NAND | Enabled | Disabled |
| Timer relocation fix | Applied | Applied |
| Initcall Profiling | Removed | Removed |
| NAND Profiling | Removed | Removed |

최적화 전후 U-Boot 설정 파일을 비교하여
CONFIG_CMD_NAND 외에 추가로 활성화된 설정이 없음을 확인하였다.

### 설정 파일

- [Before](../configs/uboot_nand_enabled.config)
- [After](../configs/uboot_nand_disabled.config)

## 4. 측정 방법

### 4.1 측정 기준

Bootstage에서 출력하는 Mark 값을 기준으로 다음 두 가지
성능 지표를 선정하였다.

| 측정 지표 | 의미 |
|---|---|
| main_loop | U-Boot 계측 기준 main_loop 도달 시간 |
| eth_common_init - board_init_r | NAND 초기화를 포함하는 초기화 구간의 소요시간 |

main_loop 도달 이후의 자동 부팅 대기시간과
Linux 커널 로딩 시간은 성능 비교에서 제외하였다.

측정 결과는 전원 인가부터 Linux 부팅 완료까지의
전체 시스템 부팅시간을 의미하지 않는다.

### 4.2 시간 단위

사용한 U-Boot 2025.01의 OMAP Timer 드라이버에서
timer_get_boot_us()의 시간 변환식을 확인하였다.

```c
us = (ticks * 1000) / rate;
```

rate의 단위가 Hz이므로 해당 계산식의 반환 단위는 ms이다.

따라서 이 실험에서는 Bootstage의 출력 헤더와 관계없이
측정값을 ms 단위로 해석하였다.

시간 변환 계수는 변경하지 않았으며,
최적화 전후 동일한 계측 조건을 적용하였다.

## 5. 측정 결과

### 5.1 Before — CONFIG_CMD_NAND Enabled

단위: ms

| Run | board_init_r | eth_common_init | Interval | main_loop |
|---:|---:|---:|---:|---:|
| 1 | 153 | 716 | 563 | 754 |
| 2 | 152 | 715 | 563 | 753 |
| 3 | 152 | 715 | 563 | 753 |
| 4 | 152 | 715 | 563 | 753 |
| 5 | 152 | 715 | 563 | 753 |
| Average | 152.2 | 715.2 | 563.0 | 753.2 |

[측정 데이터 CSV](../logs/before/bootstage.csv)

### 5.2 After — CONFIG_CMD_NAND Disabled

단위: ms

| Run | board_init_r | eth_common_init | Interval | main_loop |
|---:|---:|---:|---:|---:|
| 1 | 150 | 312 | 162 | 350 |
| 2 | 150 | 313 | 163 | 351 |
| 3 | 150 | 312 | 162 | 350 |
| 4 | 150 | 312 | 162 | 350 |
| 5 | 150 | 312 | 162 | 350 |
| Average | 150.0 | 312.2 | 162.2 | 350.2 |

[측정 데이터 CSV](../logs/after/bootstage.csv)

## 6. 성능 비교

단위: ms

| Metric | Before | After | Reduction | Reduction Rate |
|---|---:|---:|---:|---:|
| board_init_r | 152.2 | 150.0 | 2.2 | 1.4% |
| eth_common_init | 715.2 | 312.2 | 403.0 | 56.3% |
| board_init_r → eth_common_init | 563.0 | 162.2 | 400.8 | 71.2% |
| **main_loop** | **753.2** | **350.2** | **403.0** | **53.5%** |

### main_loop 도달 시간 단축률

```text
Reduction = 753.2 - 350.2
          = 403.0 ms

Reduction Rate = (403.0 / 753.2) × 100
               = 53.5%
```

### 측정 편차

| Metric | Before | After |
|---|---:|---:|
| Samples | 5 | 5 |
| Average | 753.2 ms | 350.2 ms |
| Minimum | 753 ms | 350 ms |
| Maximum | 754 ms | 351 ms |
| Range | 1 ms | 1 ms |
| Sample Standard Deviation | 0.45 ms | 0.45 ms |

두 조건 모두 5회 반복 측정에서 최댓값과 최솟값의
차이가 1ms로 나타났다.

## 7. 구간별 성능 분석

최적화에 따른 시간 단축이 어느 초기화 구간에서
발생했는지 확인하기 위해 구간별 평균 소요시간을 비교하였다.

단위: ms

| Interval | Before | After | Reduction |
|---|---:|---:|---:|
| 계측 시작 → board_init_r | 152.2 | 150.0 | 2.2 |
| board_init_r → eth_common_init | 563.0 | 162.2 | 400.8 |
| eth_common_init → main_loop | 38.0 | 38.0 | 0.0 |
| Total | 753.2 | 350.2 | 403.0 |

전체 단축 시간 403.0ms 중 400.8ms가 NAND 초기화를
포함하는 구간에서 발생하였다.

```text
400.8 / 403.0 × 100 ≈ 99.5%
```

해당 구간은 NAND 초기화 외에 다른 초기화 함수의
실행시간도 포함하므로 NAND 초기화 함수 자체의
실행시간과 구분해야 한다.

기존 NAND 드라이버 계측 결과와 구간별 성능 비교 결과는
불필요한 NAND 초기화가 약 400ms의 부팅 지연을
유발했다는 분석을 뒷받침한다.

나머지 2.2ms 차이의 원인은 별도로 규명하지 않았다.

## 8. 결론

BeagleBone Black의 실제 하드웨어 구성에 맞게
CONFIG_CMD_NAND를 비활성화하여 불필요한 NAND 초기화
과정을 제거하였다.

최적화 전후 각 5회 반복 측정 결과,
U-Boot main_loop 도달 시간이 평균 753.2ms에서
350.2ms로 감소하였다.

- 평균 단축 시간: 403.0 ms
- 평균 단축률: 53.5%
- NAND 초기화 포함 구간 단축 시간: 400.8 ms
- 총 10회 측정에서 기존 Bootstage 롤오버 이상값 미발생

본 결과는 해당 하드웨어 및 소프트웨어 구성에서
측정한 결과이다.
