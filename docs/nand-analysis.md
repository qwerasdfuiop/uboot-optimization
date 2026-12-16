# Raw NAND가 없는 보드에서 초기화에 400 ms가 걸린 이유

BeagleBone Black Rev C에는 Raw NAND가 실장되어 있지 않지만 U-Boot 2025.01의 부팅 로그에는 `NAND: 0 MiB`가 출력됐다. 이 메시지로 알 수 있는 것은 초기화 후 보고된 용량뿐이다. 장치가 없다는 사실을 즉시 판단했는지, 장치 응답을 기다렸는지는 실행시간을 측정해 구분했다.

## 1. Bootstage 구간에서 개별 초기화 함수까지

[Bootstage 계측 오류](bootstage-analysis.md)를 수정한 뒤 `board_init_r`에서 `eth_common_init`까지의 구간에 주목했다. 두 시점의 차이에는 여러 초기화 함수의 실행시간이 합쳐져 있어 어느 함수가 가장 오래 걸렸는지 알기 어려웠다.

그래서 [Initcall Profiling 패치](../patches/0002-initcall-profiling.patch)를 작성해 `lib/initcall.c`의 `initcall_run_list()`에서 각 함수와 이벤트 처리 시간을 측정했다.

- `initr_dm()`이 성공적으로 끝날 때 계측을 켜고 `initr_net()` 진입 시 껐다. 두 함수 자체는 기록에서 제외했다.
- 함수 호출 또는 이벤트 처리 전후에 `get_ticks()`를 읽었다. 함수는 리로케이션 오프셋을 뺀 주소로, 이벤트는 ID로 구분했다.
- 측정값을 최대 64개까지 배열에 저장했다. 매 호출 사이에 계측 결과를 출력하지 않도록 `run_main_loop()`에서 일괄 출력했다.

분석 빌드에서 **`initr_nand()` 실행시간은 400.610 ms**였다. 이 값에는 용량 출력 등도 포함된다. 지연이 발생한 위치를 더 좁히기 위해 NAND 탐색 중 응답을 기다리는 코드를 추적했다.

## 2. NAND 탐색 중 무엇을 기다렸는가?

### 소스와 설정으로 판단한 상위 호출 경로

최적화 전 [빌드 설정](../configs/uboot_nand_enabled.config)에서 `CONFIG_CMD_NAND=y`를 확인했다. `CONFIG_SYS_NAND_SELF_INIT=y`는 없었고 검색한 헤더에서도 해당 매크로 정의를 찾지 못했다. 이를 근거로 U-Boot 본체에서 다음 경로를 사용한 것으로 판단했다.

| 소스 위치 | 호출 흐름 |
| --- | --- |
| `common/board_r.c:375` | `initr_nand()`가 `nand_init()`을 호출한다. |
| `drivers/mtd/nand/raw/nand.c:180` | 자체 초기화 옵션이 꺼져 있으면 `nand_init_chip(i)`를 호출한다. |
| `drivers/mtd/nand/raw/nand.c:98` | `board_nand_init(nand)`가 성공하면 이어서 `nand_scan()`을 호출한다. |
| `drivers/mtd/nand/raw/omap_gpmc.c:1248` | `board_nand_init(nand)`가 `gpmc_nand_init()`을 호출한다. 이 함수는 1168행에서 `nand->dev_ready = omap_dev_ready;`로 콜백을 등록한다. |

### GDB 호출 스택에서 확인한 하위 경로

`omap_dev_ready()`에서 멈춘 시점의 호출 스택을 호출 순서로 정리했다.

```mermaid
flowchart TD
    A["nand_scan_ident()"] --> B["nand_detect()"]
    B --> C["nand_reset()"]
    C --> D["nand_reset_op()"]
    D --> E["nand_wait_ready()"]
    E -->|"dev_ready 콜백"| F["omap_dev_ready()"]
```

`nand_base.c`의 `nand_wait_ready()`는 대기 한도를 `(CONFIG_SYS_HZ * 400) / 1000`으로 설정하고, 그 전에 콜백이 0이 아닌 값을 반환하면 반복문을 빠져나간다. **설정된 대기 한도와 초기화에 걸린 시간이 거의 같았다.** 타임아웃 가설을 검증하려면 콜백의 판정 기준과 실제 반복문 종료 사유를 확인해야 했다.

## 3. GPIO 입력이 HIGH인데 왜 Ready로 판정되지 않았는가?

`omap_gpmc.c:107`에서 드라이버가 읽는 값은 다음과 같다.

```c
return gpmc_cfg->status & (1 << (8 + info->ws));
```

XDS110과 OpenOCD를 통해 GDB에서 확인한 마스크는 `0x100`이었다. 따라서 이 실행에서 Ready 판정을 결정한 값은 GPMC_STATUS의 8번 비트인 WAIT0STATUS였다.

| 레지스터 | 주소 | 관측값 | 해석 |
| --- | --- | --- | --- |
| conf_gpmc_wait0 | `0x44E10870` | `0x00000037` | 모드 7, 입력 활성화, 내부 풀업 활성화 |
| GPIO0_OE | `0x44E07134` | `0xFFFFFFFF` | 30번 핀이 입력으로 설정됨 |
| GPIO0_DATAIN | `0x44E07138` | `0xC000C43C` | 30번 입력값은 1 |
| GPMC_STATUS | `0x50000054` | `0x00000001` | WAIT0STATUS는 0 |

TI 데이터시트의 핀 기능표에서 같은 패드의 모드 7은 `gpio0_30`, 모드 0은 `gpmc_wait0`이다. 관측 당시 패드는 GPIO 기능으로 설정돼 있었다. 따라서 GPIO0_30에서 읽은 HIGH를 GPMC가 NAND Ready 신호를 수신했다는 근거로 사용할 수 없다.

드라이버가 수행한 연산은 `0x00000001 & 0x00000100 = 0`이다. 이 시점의 콜백은 Not Ready를 반환했다. 내부 풀업이 실제 HIGH를 만든 유일한 원인인지, 모드 7에서 GPMC 내부 입력이 어떤 경로로 0이 되었는지까지는 검증하지 않았다.

### 레지스터 해석에 사용한 TI 문서

- [AM335x 데이터시트](https://www.ti.com/lit/ds/symlink/am3358.pdf) 28쪽, GPMC_WAIT0 핀의 모드별 기능
- AM335x TRM (SPRUH73Q) 1459쪽 및 1515쪽 §9.3.1.50, 패드 설정 오프셋과 비트 정의
- 같은 TRM 5006~5007쪽 §25.4.1.16~17, GPIO_OE 및 GPIO_DATAIN
- 같은 TRM 716쪽 §7.1.5.10, GPMC_STATUS의 WAIT0STATUS

## 4. 반복문이 실제로 타임아웃됐는가?

GDB에서 한 번 읽은 값만으로는 대기 도중 Ready가 감지됐는지 알 수 없다. [nand_wait_ready 계측 패치](../patches/0003-nand-wait-ready-profiling.patch)에서 반복문 안의 Ready 감지 여부를 별도로 기록하고, 반복문 종료 후 경과 시간과 콜백 재확인 결과를 출력했다.

```text
[PROFILE] nand_wait_ready
elapsed     : 400 ms
exit reason : TIMEOUT
dev_ready   : 0x0
```

기록된 호출은 Ready를 감지하지 못해 400 ms 대기 한도에 도달했다. 종료 직후 다시 읽은 콜백 값도 0이었다. 이 대기 시간은 앞서 측정한 `initr_nand()`의 400.610 ms 대부분을 설명한다. 이 출력만으로 전체 부팅 중 호출 횟수를 단정하지 않았다.

## 5. 왜 CONFIG_CMD_NAND를 변경했는가?

이 보드는 SD 카드에서 부팅하며 실장되지 않은 Raw NAND의 응답을 기다릴 필요가 없었다. 따라서 공통 드라이버의 대기 한도는 유지하고 이 보드의 초기화 목록에서 NAND 탐색을 제외할 방법을 찾았다.

`common/board_r.c:691–693`에서 초기화 함수 등록 조건을 확인했다.

```c
#ifdef CONFIG_CMD_NAND
    initr_nand,
#endif
```

`CONFIG_CMD_NAND`를 비활성화하면 NAND 명령어 지원과 함께 이 목록의 `initr_nand` 항목이 빠진다. 변경 후 부팅 로그에서 `NAND: 0 MiB` 출력이 사라졌다.

## 6. 예상한 구간에서 시간이 줄었는가?

분석 결과를 바탕으로 NAND 초기화를 포함하는 구간에서 약 400 ms 단축을 예상했다. 양쪽 빌드에 타이머 수정만 남기고 분석용 계측 코드를 제거한 뒤 설정별로 5회씩 측정했다.

| Bootstage 측정 구간 | 활성화 평균 | 비활성화 평균 | 단축 시간 |
| --- | ---: | ---: | ---: |
| board_init_r → eth_common_init | 563.0 ms | 162.2 ms | 400.8 ms |
| eth_common_init → main_loop | 38.0 ms | 38.0 ms | 0.0 ms |

예상한 구간에서 400.8 ms가 줄었고 이후 구간의 평균은 같았다. 400.8 ms는 구간 전체의 전후 차이다. 분석 빌드에서 측정한 개별 함수 실행시간과 구분했다.

U-Boot의 `main_loop` 도달 시간은 평균 753.2 ms에서 350.2 ms로 53.5% 단축됐다. 전체 단축분 403.0 ms 가운데 나머지 2.2 ms의 원인은 규명하지 않았다. 측정 범위와 회차별 결과는 [최종 성능 검증](benchmark.md)에 정리했다.
