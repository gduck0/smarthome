# 스마트홈 통합 제어 시스템

![스마트홈 비상 제어 개념도. 재난 감시 프로세스가 부저를 울리고 POSIX 메시지 큐로 비상 신호를 보내면 메인 프로그램이 LED를 깜빡이고 문과 창문을 엽니다.](docs/images/readme-overview.webp)

*비상 제어 과정을 설명하기 위한 개념도입니다. 부품 위치와 배선은 실제 시제품과 다를 수 있습니다.*

불꽃이나 진동을 감지하면 부저가 울리고, 메인 프로그램이 LED 경보와 문·창문 개방을 실행합니다. **4인 팀 프로젝트** (2025년 11–12월)에서 메인 제어 프로그램과 재난 감시를 맡았습니다.

실물 시연: [화재 감지](https://youtu.be/hsq4wnOimoA) / [지진 감지](https://youtu.be/ztc-m-baYxQ) / [빗물 감지로 창문 닫기](https://youtu.be/2Qh40o0klbg)

## 센서 입력이 장치 동작으로 이어지는 과정

| 구간 | 동작 |
| --- | --- |
| 위험 감지 | 재난 감시 프로세스가 불꽃 센서와 가속도 센서를 읽고, 위험을 감지하면 부저를 울립니다. |
| 명령 전달 | POSIX 메시지 큐로 메인 제어 프로그램에 비상 메시지를 전달합니다. 비상 메시지는 일반 명령보다 우선순위가 높습니다. |
| 장치 제어 | 메인 프로그램은 `pthread`로 입력 처리와 장치 제어를 나눕니다. 비상 모드에서는 조명을 깜빡이고 서보로 문과 창문을 엽니다. |

## 1. 메시지 큐가 준비되기 전에 재난 감시가 시작되는 문제

재난 감시 프로그램이 연결할 때 큐가 없으면 메인 프로그램에 비상 신호를 보낼 수 없었습니다. [실행 순서](launcher.c)를 바꿔 [메인 프로그램](main_controller.c)이 큐를 먼저 만들도록 했고, [재난 감시 프로그램](disaster_monitor.c)에는 큐가 준비될 때까지 정해진 횟수만큼 연결을 재시도하는 처리를 추가했습니다.

## 2. 비상 경보가 켜지면 LED 제어를 전환

자동 조명의 PWM과 비상 경보가 같은 LED를 제어했습니다. 비상 모드에 들어가면 **자동 모드와 PWM을 중지하고 GPIO 출력으로 경보를 실행**합니다. 경보가 끝나면 PWM을 다시 초기화해 자동 모드로 돌아갑니다. [메인 제어 코드](main_controller.c) / [조도에 따른 조명 시연](https://youtu.be/e_24HbzEvnk)

## 기술과 시연 범위

- **장치 제어:** Raspberry Pi, Linux, C, WiringPi, POSIX 메시지 큐, `pthread`. 온도, 조도, 수위 센서와 Bluetooth, NFC 입력을 처리하고 서보, LED, 팬을 제어합니다.
- **영상 처리:** 카메라 촬영과 업로드는 별도 프로세스에서 처리합니다. [원본 팀 저장소](https://github.com/hyemniJ/Team1)에 전체 구조도와 하드웨어 연결도가 있습니다.
- **실물 영상:** [Bluetooth 수동 제어](https://youtu.be/4bdONUhknAw) / [CCTV 동작](https://youtube.com/shorts/1my3A3MdJHM?feature=share). 시연은 해당 동작을 보여주는 자료이며 장시간 안정성까지 검증한 것은 아닙니다.

<details>
<summary>빌드와 실행 환경</summary>

Raspberry Pi/Linux 환경과 연결된 하드웨어를 전제로 합니다.

```bash
gcc -o main_controller main_controller.c -lwiringPi -lpthread -lm -lrt
gcc -o disaster_monitor disaster_monitor.c -lwiringPi -lm -lrt
gcc -o launcher launcher.c
./launcher
```

`vision_uploader.py`는 `launcher`에서 `python3 vision_uploader.py`로 실행합니다.

영상 업로드 기능을 사용하려면 환경에 맞게 다음 값을 수정해야 합니다.

- 이미지 저장 경로
- rclone 설정 파일 경로
- Google Drive remote 이름
- Raspberry Pi GPIO 및 연결 장치 구성

### 현재 한계

- NFC는 초기화 순서와 시리얼 버퍼 처리를 보완했지만, 실제 환경에서 장시간 동작하는지는 확인하지 않았습니다.
- `launcher`는 자식 프로세스 종료를 감지하지만 자동 재시작하지 않습니다.
- 센서 임계값과 일부 장치 경로가 코드에 직접 설정되어 있어 다른 환경에서는 수정이 필요합니다.
- 하드웨어 의존성이 높아 일반 PC 환경에서는 전체 기능을 그대로 재현하기 어렵습니다.

</details>
