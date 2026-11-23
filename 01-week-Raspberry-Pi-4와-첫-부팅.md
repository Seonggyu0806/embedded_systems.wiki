## 1. 임베디드 시스템이란

**Embedded = "제품 내부에 포함된"** 이라는 뜻입니다. 임베디드 컴퓨터는 스스로가 최종 제품이 아니라, **더 큰 제품 안에서 특정 기능**을 담당합니다.

- 내부의 프로세서와 소프트웨어가 **센서를 읽고 장치를 제어**하고 있습니다.
- 목적 · 입력 · 출력 · 동작 조건이 **제품 설계와 함께** 정해집니다.


### 기본 동작 구조: 입력 → 처리 → 출력

```
[ 센서 ]  →  [ 프로세서 + 소프트웨어 ]  →  [ 액추에이터 ]
 온도/빛        판단 · 제어 로직            모터/LED/릴레이
 버튼/거리                                  화면/통신
```

| 단계 | 하는 일 | 예 (에어컨) |
|---|---|---|
| 입력 | 물리량을 전기 신호로 읽음 | 실내 온도 센서 |
| 처리 | 규칙 또는 모델로 판단 | 설정 온도와 비교 |
| 출력 | 물리 세계를 변화시킴 | 압축기 ON/OFF, 팬 속도 |

> 이 "입력–처리–출력" 루프는 이번 학기 모든 실습의 뼈대입니다.

---

## 2. 범용 컴퓨터 vs 전용 컴퓨터

<img width="732" height="402" alt="image" src="https://github.com/user-attachments/assets/b317eb30-69e0-4117-b431-74ec8cec87a5" />

| 구분 | 범용 (General Purpose) | 전용 (Special Purpose) |
|---|---|---|
| 목적 | 다양한 작업 수행 | 정해진 기능 수행 |
| 프로그램 | 사용자가 자유롭게 설치·교체 | 제품 출하 시 고정(펌웨어) |
| 자원 | 넉넉한 CPU · 메모리 · 저장장치 | 목적에 맞게 최소화 |
| 신뢰성 | 재부팅 가능, 오류 허용 | 장시간 무중단, 오류가 곧 사고 |
| 예 | PC, 노트북, 스마트폰 | 세탁기 제어부, 에어백 ECU, 스마트워치 |

### Raspberry Pi는 그 사이를 연결합니다


Raspberry Pi가 교육에 적합한 이유는 **두 성격을 모두 가지기 때문**입니다.

- Linux · Python · 파일 시스템 · 네트워크를 갖춘 **작은 범용 컴퓨터**입니다.
- 동시에 **GPIO · I2C · SPI · UART**로 센서와 액추에이터를 직접 연결할 수 있습니다.
- 개발 중에는 PC처럼 쓰고, 완성 후에는 특정 기능에 **전용**시킬 수 있습니다.

---

## 3. Arduino(MCU) vs Raspberry Pi(SBC)

둘은 우열 관계가 아니라 **역할이 다른 장비**입니다.

<img width="896" height="468" alt="image" src="https://github.com/user-attachments/assets/ea75a5c3-8e18-45c8-9184-705ff8835bed" />


| 항목 | Arduino — MCU | Raspberry Pi 4 — SBC |
|---|---|---|
| 정체 | Microcontroller Unit | Single Board Computer |
| 프로세서 | 8/32-bit 마이크로컨트롤러 | 쿼드코어 ARM Cortex-A72 (BCM2711) |
| 메모리 | KB 단위 SRAM | GB 단위 LPDDR4 |
| 저장 | 내장 플래시 | microSD 카드 |
| 운영체제 | 없음 (베어메탈) | Linux |
| 실행 방식 | 단일 프로그램 루프 | 멀티태스킹 · 다중 프로세스 |
| 타이밍 | 사이클 단위로 **결정적** | OS 스케줄러 영향, 비결정적 |
| 부팅 시간 | 수 밀리초 | 수십 초 |
| 전원 차단 | 즉시 뽑아도 무방 | **반드시 shutdown 필요** |
| GPIO 전압 | 보드에 따라 5V 또는 3.3V | **3.3V 고정** |
| 아날로그 입력 | ADC 내장 | 없음 (외부 ADC 필요) |
| 네트워크 · 영상 | 별도 모듈 필요 | Wi-Fi · Ethernet · HDMI · 카메라 내장 |
| 잘하는 일 | 정밀 타이밍 센서·모터 제어 | 영상 · AI · 네트워크 · 데이터 처리 |



> 실제 제품에서는 둘을 **함께** 쓰는 경우도 많습니다. MCU가 실시간 제어를 맡고, SBC가 판단 · 통신 · 저장을 맡는 구조입니다.


---

## 4. Raspberry Pi 개요

Raspberry Pi는 **교육용 저가 컴퓨터**로 출발해, 지금은 프로토타이핑 · 홈서버 · 산업 응용까지 쓰이는 SBC입니다.

### 실습 목표

- [ ] Raspberry Pi 4의 하드웨어 구성과 운영체제 설치 흐름을 이해한다.
- [ ] 시스템 정보를 확인하고 Python을 실행한 뒤 **안전하게 종료**할 수 있다.

Raspberry Pi는 **교육용 저가 컴퓨터**로 출발해, 지금은 프로토타이핑 · 홈서버 · 산업 응용까지 쓰이는 SBC입니다.

### 임베디드 교육에 적합한 이유는 "연결성"입니다

- PC와 비슷한 **Linux · Python 개발 환경**을 제공합니다.
- **40핀 GPIO**로 센서 · LED · 모터 · 통신 모듈을 연결할 수 있습니다.
- 웹 서버 · DB · Git · AI까지 **하나의 보드에서 확장**할 수 있습니다.
- 문서와 커뮤니티가 풍부해 **스스로 문제를 해결**하기 좋습니다.

---

## 5. Raspberry Pi 4의 하드웨어 구성

<img width="700" height="378" alt="image" src="https://github.com/user-attachments/assets/7480de52-0d5c-4eaf-b805-befd4e299da6" />

| 부품 · 포트 | 설명 |
|---|---|
| **SoC** | Broadcom BCM2711, 쿼드코어 Cortex-A72. CPU · GPU · 메모리 제어기 통합 |
| **RAM** | LPDDR4 (모델별 1/2/4/8GB). 실행 중인 프로그램과 데이터 보관 |
| **microSD 슬롯** | 운영체제 · 프로그램 · 로그 · 측정 데이터 저장 |
| **USB** | USB 3.0 ×2 (파란색), USB 2.0 ×2 |
| **Ethernet** | Gigabit 유선 랜 |
| **무선** | Wi-Fi 802.11ac, Bluetooth 5.0 |
| **micro-HDMI ×2** | 듀얼 디스플레이 지원 (**일반 HDMI 아님 — 케이블 주의**) |
| **전원** | USB-C, 5V / 3A 권장 |
| **GPIO** | 40핀 헤더 — 디지털 입출력, I2C, SPI, UART, 전원, GND |
| **CSI / DSI** | 카메라 모듈 / 디스플레이 전용 커넥터 |

### SoC · RAM · microSD의 관계

- **SoC**는 주요 기능을 한 칩에 통합해 작은 보드를 가능하게 합니다.
- **RAM**은 전원이 꺼지면 사라지는, 실행 중인 작업 공간입니다.
- **microSD**는 OS와 데이터가 실제로 남는 곳입니다.


> **기록 중 전원을 끄면 파일 시스템과 데이터가 손상될 수 있습니다.** microSD 손상은 1주차에서 가장 흔한 사고입니다.

### 연결 방식에 따라 역할이 달라집니다

| 연결 방식 | 역할 | 사용 시점 |
|---|---|---|
| 모니터 + 키보드/마우스 | 데스크톱 PC처럼 사용 | 1주차 (오늘) |
| 네트워크 (SSH / VNC) | 헤드리스 서버 | 2주차 이후 |
| GPIO + 센서/액추에이터 | 제어 컨트롤러 | 중반부 |
| 카메라 + AI 모델 | 엣지 AI 노드 | 후반부 |
| 웹 서버 + DB | 데이터 수집 서버 | 팀 프로젝트 |

---

## 6. 운영체제 선택과 설치

### OS 종류 비교

| OS | 특징 | 적합한 경우 |
|---|---|---|
| **Raspberry Pi OS Desktop** | GUI 포함, 초보자 친화 | 모니터 연결, 초기 학습 |
| **Raspberry Pi OS Lite** | CLI 전용, 자원 사용 적음 | 헤드리스 원격 서버 |
| Ubuntu Server | 서버 생태계, LTS | 서버 · 컨테이너 활용 |
| LibreELEC | 미디어 센터 전용 | 홈시어터 |

### Imager 고급 설정 — 수업 규칙

| 항목 | 값 |
|---|---|
| 호스트 이름 | **`rpi-team01`** 형식 (팀 번호에 맞게) |
| 사용자 이름 | 팀에서 정한 계정명 |
| 비밀번호 | **팀별로 개별 설정** (기본값 사용 금지) |
| Wi-Fi | SSID / 비밀번호, 국가 **KR** |
| 지역 설정 | 시간대 **Asia/Seoul** |
| SSH | **활성화** — 다음 주 원격 접속에 필요 |

---

## 7. 부팅 순서 — 여섯 단계

| 단계 | 일어나는 일 |
|---|---|
| 1 | 전원 인가 → SoC 내부 **ROM 코드** 실행 |
| 2 | 보드의 **SPI EEPROM 부트로더** 로드 (Raspberry Pi 4부터) |
| 3 | microSD **boot 파티션**에서 GPU 펌웨어(`start4.elf`)와 `config.txt` 읽기 |
| 4 | **커널 이미지**와 device tree를 RAM에 로드하고 ARM CPU 기동 |
| 5 | **Linux 커널** 초기화 → `cmdline.txt` 지정에 따라 루트 파일 시스템 마운트 |
| 6 | **systemd**가 서비스 시작 → 로그인 프롬프트 또는 데스크톱 표시 |

### microSD의 구조

microSD 한 장에 **부팅 영역과 파일 시스템이 함께** 들어 있습니다.

| 파티션 | 형식 | 내용 |
|---|---|---|
| **boot** | FAT32 | 펌웨어, 커널, `config.txt`, `cmdline.txt` — PC에서도 읽힘 |
| **rootfs** | ext4 | Linux 전체 파일 시스템, 사용자 홈, 설치한 패키지, 측정 데이터 |

> `config.txt`에서 I2C · SPI · 카메라 등을 켜고, `cmdline.txt`에서 부팅 옵션을 지정합니다. 뒤 주차에서 다시 다룹니다.

---

## 8. GPIO 안전 원칙 여섯 가지

회로를 연결하기 전에 반드시 확인합니다.

<img width="688" height="383" alt="image" src="https://github.com/user-attachments/assets/36141e49-07b8-4353-abc5-502fbf6cda48" />

1. **GPIO 신호 전압은 3.3V입니다. 5V를 직접 입력하지 않습니다.**
2. LED에는 **220~330Ω** 정도의 전류 제한 저항을 사용합니다.
3. 모터 · 릴레이처럼 **큰 전류가 필요한 장치는 드라이버**를 사용합니다. GPIO 직결 금지.
4. 배선을 바꾸기 전 **전원을 끄고**, 핀 번호와 **공유 GND**를 확인합니다.
5. 보드는 **가장자리를 잡고**, GPIO 핀과 커넥터에 힘을 가하지 않습니다.
6. **microSD 기록 중 전원을 제거하지 않고**, 종료 명령 후 전원을 분리합니다.

### 금지 연결 (대표 사례)

- 3.3V 핀과 5V 핀을 서로 연결
- GPIO 출력 핀끼리 직접 연결
- 5V 센서 출력을 GPIO 입력에 직결 (레벨 시프터 필요)
- GND 없이 신호선만 연결



---


# 실습

## 🧪 실습 1 — 기본 시스템 정보 확인 (10분)

<img width="879" height="339" alt="image" src="https://github.com/user-attachments/assets/5a48fad7-3659-4b50-b67c-0a61e7799c16" />


```bash
# 장치 이름과 IP 주소
hostname
hostname -I

# 운영체제와 커널
cat /etc/os-release
uname -a

# CPU, 메모리, 저장공간
lscpu
free -h
df -h

# 날짜와 시간
timedatectl status

# Python
python3 --version
```

**확인 포인트**

- IP 주소가 표시되면 네트워크 연결을 확인할 수 있습니다.
- 메모리와 저장공간은 **프로젝트 기준선**이 됩니다.
- 운영체제 · 커널 · Python 버전을 **실습 기록에 남깁니다.**

### 📋 실습 기록표

| 항목 | 확인 명령 | 내 결과 |
|---|---|---|
| 호스트 이름 | `hostname` |'localhost' |
| IP 주소 | `hostname -I` |192.xxx.xxx.xxx |
| OS 버전 | `cat /etc/os-release` |Ubuntu 26.04 LTS|
| 커널 | `uname -a` |x86_64 GNU/Linux|
| 시간대 | `timedatectl status` |현재시각 출력|
| Python 버전 | `python3 --version` |Python 3.14.4|

---

## 🧪 실습 2 — 첫 Python 프로그램 (7분)

```python
# hello.py
from datetime import datetime
import platform
import socket

print("Hello, Raspberry Pi!")
print("Host:", socket.gethostname())
print("Python:", platform.python_version())
print("Time:", datetime.now())
```

```bash
python3 hello.py
```

**결과**

```
Hello, Raspberry Pi!
Host: localhost
Python: 3.14.4
Time: 2026-09-08 17:06:20,379846
```

**확인 포인트**

- 파일 **저장 위치와 실행 위치가 같은지** 확인합니다. (`pwd`, `ls`)
- 호스트 이름 · Python 버전 · 시간이 올바른지 봅니다.
- **오류 메시지는 지우지 말고** 원인 확인에 사용합니다.

---

## 9. 업데이트 · 설정 · 안전한 종료

```bash
# 패키지 목록 갱신과 업그레이드
sudo apt update
sudo apt upgrade

# Raspberry Pi 설정 (I2C, SPI, SSH, 카메라 등)
sudo raspi-config

# 재부팅
sudo reboot

# 안전한 종료
sudo shutdown -h now
# 또는
sudo poweroff
```

**확인 포인트**

- 업데이트 중에는 **전원과 네트워크를 유지**합니다.
- I2C · SPI · SSH 등 **필요한 인터페이스만** 활성화합니다.
- 전원 케이블을 뽑기 전에 **반드시 종료 명령을 실행**합니다.
- 종료 후 **활동 LED가 멈춘 뒤** 전원을 분리합니다.

### 상태 LED 읽기

| LED | 색 | 의미 |
|---|---|---|
| PWR | 빨강 | 전원 인가됨 (계속 켜짐이 정상) |
| ACT | 초록 | microSD 접근 중 — **깜빡이는 동안 전원 차단 금지** |
