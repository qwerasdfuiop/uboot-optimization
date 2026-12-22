# BeagleBone Black에서 U-Boot 부팅시간 최적화

[English](README.md) · **한국어**

**U-Boot `main_loop` 도달 시간을 평균 753.2 ms에서 350.2 ms로 단축했다.** 설정별 5회 측정 기준으로 403.0 ms(53.5%) 줄었다.

부팅시간을 직접 최적화할 수 있을 만큼 U-Boot의 초기화 과정을 깊이 이해하고 싶어 이 프로젝트를 시작했다. 먼저 하드웨어 타이머와 U-Boot의 시간 기록을 대조해 계측 오류를 수정했다. 이후 초기화 함수별로 실행시간을 측정해, Raw NAND가 없는 보드에서 NAND 응답을 400 ms 동안 기다리는 경로를 찾아 제거했다.

[Bootstage 오류 분석](docs/bootstage-analysis.md) · [NAND 지연 분석](docs/nand-analysis.md) · [성능 검증](docs/benchmark.md)

## 어느 구간에서 시간이 줄었나?

| 측정 항목 | 최적화 전 평균 | 최적화 후 평균 | 단축 시간 |
| --- | ---: | ---: | ---: |
| `board_init_r` → `eth_common_init` | 563.0 ms | 162.2 ms | 400.8 ms |
| `eth_common_init` → `main_loop` | 38.0 ms | 38.0 ms | 0.0 ms |
| **`main_loop` 도달 시각 (Bootstage Mark)** | **753.2 ms** | **350.2 ms** | **403.0 ms** |

전체 단축분의 약 99.5%가 NAND 초기화를 포함하는 첫 번째 구간에서 발생했다. 나머지 2.2 ms의 원인은 규명하지 않았다.

측정 기준은 U-Boot Bootstage의 `main_loop` Mark다. 전원 인가부터의 전체 부팅시간은 측정하지 않았으며 자동 부팅 대기와 Linux 커널 로딩은 비교에서 제외했다. 이 빌드에서는 타이머 변환식에 따라 출력값을 ms로 해석했다.

## 원인을 어떻게 확인했나?

### 1. 왜 dm_r에 1,431,655가 기록됐을까?

GDB로 `bootstage_accum()`에서 누적 직전의 경과 시간을 확인했다. 출력하기 전부터 값이 1,431,655였다. 3 MHz 타이머에서 32비트 카운터가 한 바퀴 도는 시간은 약 1,431,655.765 ms다.

XDS110으로 리로케이션 전후의 `omap_timer_probe()`를 비교했다. 두 번째 호출에서는 이전 카운트가 `gd->timebase_l`에 남아 있는데도 하드웨어 카운터 TCRR에 0을 썼다. 그 결과 `timer_conv_64()`가 카운터 감소를 롤오버로 처리했다.

리로케이션 이후에는 이미 동작 중인 타이머를 유지하도록 수정했다. 최종 측정 10회에서 기존 이상값은 재발하지 않았다.

### 2. NAND 용량이 0 MiB인데 왜 400 ms가 걸렸을까?

Bootstage의 두 측정 지점 사이에서 어떤 함수가 시간을 쓰는지 확인하기 위해 `initcall_run_list()`에 계측 코드를 추가했다.

| 확인하려던 질문 | 확인 방법과 결과 |
| --- | --- |
| 어떤 초기화 함수가 오래 걸렸나? | 호출 전후의 tick 차이를 기록했다. `initr_nand()`에서 400.610 ms가 걸렸다. |
| 드라이버는 어떤 신호를 읽었나? | GDB 호출 스택에서 `omap_dev_ready()`까지 추적했다. GPIO0_30 입력은 HIGH였지만 드라이버가 읽은 GPMC_STATUS의 WAIT0STATUS는 0이었다. |
| 실제로 타임아웃까지 기다렸나? | `nand_wait_ready()`에 종료 사유와 경과 시간 기록을 추가했다. 400 ms 후 TIMEOUT으로 종료됐고 직후에도 `dev_ready`는 0이었다. |

이 보드는 SD 카드로 부팅하며 Raw NAND가 실장되어 있지 않다. `common/board_r.c`에서 `CONFIG_CMD_NAND`가 `initr_nand`의 초기화 목록 등록을 제어하는 것을 확인했다. 공통 드라이버의 대기 한도는 유지하고 이 보드에서 해당 설정을 비활성화했다.

분석 빌드의 **400.610 ms**는 개별 함수 실행시간이다. 최종 비교의 **400.8 ms**는 계측 코드를 제거한 뒤 측정한 구간 전체의 단축분이다.

## 개발 환경

| 항목 | 구성 |
| --- | --- |
| 보드 및 SoC | BeagleBone Black Rev C · TI AM3358 |
| 빌드 및 부팅 | Buildroot 2025.02.19 · U-Boot 2025.01 · SD 카드 |
| 하드웨어 디버깅 | TI XDS110 · OpenOCD 0.12.0 · GDB |
| 측정 | Bootstage · 직접 구현한 Initcall 및 NAND 대기 시간 계측 코드 |

## 패치 구성

| 패치 | 용도 | 최종 비교 빌드 |
| --- | --- | --- |
| [0001 · OMAP 타이머 수정](patches/0001-fix-omap-timer-relocation.patch) | 리로케이션 이후 타이머 동작 유지 | 양쪽 모두 적용 |
| [0002 · Initcall Profiling](patches/0002-initcall-profiling.patch) | 초기화 함수와 이벤트별 소요 시간 측정 | 제외 |
| [0003 · NAND Ready 계측](patches/0003-nand-wait-ready-profiling.patch) | 대기 시간, 종료 사유, 종료 직후 상태 확인 | 제외 |

공식 U-Boot 2025.01 원본에 0001을 적용한 결과가 실험에 사용한 수정본과 일치함을 확인했다. 0002와 0003은 원본에 대해 `patch --dry-run --fuzz=0`으로 적용 가능성을 확인했다. 배포용으로 정리한 두 분석 패치를 다시 적용해 재빌드하는 검증은 수행하지 않았다.

## 성능 비교 재현 방법

BeagleBone Black용 Buildroot 빌드 환경과 부팅 가능한 SD 카드가 준비된 상태를 전제로 한다. 저장소의 두 설정 파일은 U-Boot용이다.

1. Buildroot의 `output/build/uboot-2025.01`에서 수정 전 소스에 0001만 한 번 적용한다. 이미 적용된 경우 건너뛴다.
2. [NAND 활성화 설정](configs/uboot_nand_enabled.config)을 해당 U-Boot 소스 디렉터리의 `.config`로 복사한다. 기존 설정이 필요하면 먼저 백업한다.
3. Buildroot 최상위 디렉터리에서 아래 명령으로 빌드한다. 빌드 후 U-Boot의 `.config`와 선택한 설정 파일을 비교한다.

   ```bash
   make uboot-rebuild -j$(nproc)
   ```

4. 생성한 U-Boot 이미지를 SD 카드에 반영한다. 동일한 보드에서 5회 부팅하며 Bootstage의 `board_init_r`, `eth_common_init`, `main_loop` Mark를 기록한다.
5. [NAND 비활성화 설정](configs/uboot_nand_disabled.config)으로 2~4단계를 반복한다. 두 빌드에서 활성화된 설정의 차이가 `CONFIG_CMD_NAND` 하나인지 확인한다.
6. 각 회차에서 구간 끝 Mark와 시작 Mark의 차이를 구한다. 설정별로 각 구간과 `main_loop` Mark의 평균을 계산해 비교한다.

[최적화 전 CSV](logs/before/bootstage.csv)와 [최적화 후 CSV](logs/after/bootstage.csv)는 Bootstage 출력의 Mark 값을 옮겨 정리한 자료다. 회차별 측정값과 편차는 [성능 검증 문서](docs/benchmark.md)에 수록했다.
