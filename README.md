# 소프트 스타트 & 과전류 차단(OCP) 전력 구동 제어기

STM32F103RB(Nucleo-F103RB, 72 MHz) 기반으로 1 kHz 주기 ADC 센싱과 20 kHz PWM 출력을 연계해 소프트 스타트 램프 제어, 과전류 차단(OCP), 워치독(IWDG) 자동 복구, UART 상태 모니터링을 수행하는 전력 구동 제어기 펌웨어입니다.

## 시스템 스펙 및 주변장치 구성
- **MCU 및 클럭**: STM32F103RBT6 (Nucleo-F103RB), HSE 8 MHz BYPASS → PLL ×9 → SYSCLK/HCLK 72 MHz, APB1 36 MHz, APB2 72 MHz, ADCCLK 12 MHz
- **ADC + DMA1 (필수 + 후보)**: `PA0`(부하 전류 모사), `PA1`(목표 지령) 2채널 Scan, TIM3 TRGO(PSC=71, ARR=999 → 1 kHz Update Event) 트리거, DMA1 Circular Half-Word 자동 전송
- **PWM — TIM1 (필수)**: `PA8`(TIM1_CH1), PSC=0, ARR=3599, 초기 Pulse=0 → 20 kHz PWM 출력
- **UART — USART2 (필수)**: `PA2`(TX), `PA3`(RX), Asynchronous 115200 bps (8N1)
- **GPIO (후보)**: `PA5`(부팅 펄스 및 OCP 경고 LED 출력), `PA6`(1 kHz ADC 샘플링 주기 확인용 토글 출력), `PB0`(Input Pull-up, 짧게 누르면 OCP 해제 / 1초 이상 누르면 고의 정지)
- **IWDG (후보)**: LSI 40 kHz 기준 Prescaler=32, Reload=2499(약 2 s 타임아웃)

## 동작 요약
1. **초기화 및 부팅 판별**: 부팅 시 `RCC_FLAG_IWDGRST` 플래그로 워치독 리셋 여부를 판별해 USART2로 부팅 로그를 송신하고, `PA5`에 200 ms 부팅 펄스를 출력한 뒤 ADC 보정·DMA·TIM3·TIM1 PWM을 시작합니다.
2. **1 kHz 센싱 및 제어 루프**: TIM3가 1 kHz마다 ADC1 변환을 트리거하고 DMA1이 `adc_buf[0..1]`로 값을 갱신합니다. `HAL_ADC_ConvCpltCallback`에서 `PA6`를 토글하며, `PA0` 입력이 OCP 임계값(`3102`, 약 2.50 V) 이상이면 즉시 `PA8` PWM 듀티를 0으로 차단하고 `PA5` 경고 LED를 점등합니다(`STATE_OCP_FAULT`). 정상 상태에서는 `PA1` 지령에 맞춰 `SOFT_START_STEP` 단위로 듀티를 점진 증감합니다.
3. **복구 및 워치독 보호**: 메인 루프에서 `HAL_IWDG_Refresh()`를 주기적으로 호출하며, 200 ms마다 상태(`SOFT`/`RUN`/`OCP`)·전압·듀티를 UART로 출력합니다. OCP 상태에서 전류가 복구 기준(`2482`, 약 2.00 V) 미만일 때 `PB0`를 짧게 누르면 소프트 스타트로 복귀하고, `PB0`를 1초 이상 길게 누르면 고의 정지 후 약 2초 뒤 IWDG에 의해 자동 리셋됩니다.

## 시연 동영상 링크
- YouTube URL: `(시연 영상 업로드 후 링크 입력)`
- 공개 설정: `(전체 공개 또는 비공개 + 링크 공유)`