# 스마트홈 통합 제어 시스템

Raspberry Pi에서 센서가 화재나 지진을 감지하면 메인 프로그램에 메시지를 보내 비상 동작을 실행합니다. 영상 촬영과 업로드는 별도 프로세스가 맡습니다.

**4인 팀 프로젝트 (2025.11~12)** / 저는 메인 제어 프로그램과 재난 감시를 맡았습니다. [원본 팀 저장소](https://github.com/hyemniJ/Team1)

## 담당한 흐름

| 구간 | 구현한 동작 |
| --- | --- |
| 입력 | 온도, 조도, 수위 센서와 Bluetooth, NFC 입력을 처리 |
| 재난 감시 | 불꽃 센서와 가속도 센서에서 위험을 감지하면 부저를 울리고 POSIX 메시지 큐로 알림 |
| 장치 제어 | `pthread`로 역할을 분리하고 메시지를 받아 서보, LED, 팬을 제어. 비상 신호는 우선 처리 |

## 장치와 연결하면서 고친 문제

- **재난 감시 프로그램이 메시지 큐를 찾지 못했습니다.** 메인 제어가 먼저 큐를 만들도록 실행 순서를 조정하고, 재난 감시 프로그램에도 연결 재시도를 추가했습니다.
- **하나의 LED에 자동 조명과 경보가 동시에 명령을 보냈습니다.** 비상 모드가 시작되면 PWM을 중지하고 GPIO 출력으로 전환했습니다. 비상이 끝나면 PWM을 다시 초기화했습니다.
- **NFC 모듈이 응답하지 않을 때가 있었습니다.** 초기화 순서와 시리얼 버퍼 처리를 보완했습니다. 장시간 안정성은 확인하지 못했습니다.

## 데모

| 기능 | 영상 |
| --- | --- |
| 수동 제어 모드 | https://youtu.be/4bdONUhknAw |
| 화재 감지 | https://youtu.be/hsq4wnOimoA |
| 지진 감지 | https://youtu.be/ztc-m-baYxQ |
| 우천 시 창문 자동 제어 | https://youtu.be/2Qh40o0klbg |
| 조도 기반 스마트 조명 | https://youtu.be/e_24HbzEvnk |
| CCTV 보안 기능 | https://youtube.com/shorts/1my3A3MdJHM?feature=share |

원본 팀 저장소에는 전체 시스템 구조도, 하드웨어 연결도, 소프트웨어 구조도와 데모 영상 파일이 함께 포함되어 있습니다.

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

## 현재 한계

- NFC 기능은 실제 환경에서의 장시간 안정성 검증이 부족합니다.
- `launcher`는 자식 프로세스 종료를 감지하지만 자동 재시작하지 않습니다.
- 센서 임계값과 일부 장치 경로가 코드에 직접 설정되어 있어 다른 환경에서는 수정이 필요합니다.
- 하드웨어 의존성이 높아 일반 PC 환경에서는 전체 기능을 그대로 재현하기 어렵습니다.

</details>
