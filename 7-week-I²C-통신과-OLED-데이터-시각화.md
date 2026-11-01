# I²C 통신과 OLED 데이터 시각화

## 1. 실습 목표
- GPIO 직접 연결과 I²C 통신의 차이를 이해한다.
- SDA·SCL·주소를 이용해 I²C 장치를 탐색한다.
- Python으로 SSD1306 OLED에 문자와 측정값을 표시한다.

## 2. 실습 환경
| 항목 | 내용 |
|---|---|
| 보드 | Raspberry Pi 4 (접속: SSH `seongq@sq.local`) |
| 출력 장치 | SSD1306 I²C OLED (128×64, 핀 순서: GND·VCC·SDA·SCL) |
| 기타 | 브레드보드, 수-암 점퍼선 4개, 수-수 점퍼선 |
| 언어 | Python 3.13 (가상환경 `.venv`) |
| 라이브러리 | `adafruit-blinka`, `adafruit-circuitpython-ssd1306`, `pillow` |
| 도구 | `i2c-tools` (`i2cdetect`) |

## 3. 이론 정리

### 3.1 GPIO 직접 연결의 한계
장치마다 별도의 GPIO를 쓰면 장치가 늘어날수록 핀과 배선이 빠르게 늘어나 관리가 어렵다. 통신 버스를 쓰면 여러 장치가 같은 신호선을 공유할 수 있어 연결이 단순해진다.

<img width="800" height="400" alt="I2C_OLED pptx" src="https://github.com/user-attachments/assets/3201d4bb-d695-44ae-bcc4-90bc686a1139" />

> **GPIO 직접 연결 vs I²C 공유 버스**

왼쪽처럼 LED·버튼마다 GPIO를 하나씩 쓰면 장치 수만큼 핀과 선이 필요하다. 오른쪽 I²C 방식은 여러 장치가 전원(VCC·GND)과 신호선 두 개(SDA·SCL)를 함께 쓰고, 각 장치를 주소로 구분한다.

### 3.2 통신 방식 비교
| 구분 | UART | I²C | SPI |
|---|---|---|---|
| 신호선 | TX·RX | SDA·SCL | MOSI·MISO·SCLK·CS |
| 특징 | 두 장치 간 비동기 통신 | 주소로 여러 장치 구분 | 빠르지만 신호선이 많음 |
| 예 | GPS, 시리얼 콘솔 | 센서, RTC, OLED | 고속 ADC, LCD |

### 3.3 I²C 구조
| 요소 | 역할 |
|---|---|
| SDA (데이터선) | 주소·명령·데이터·응답 비트가 이동하는 선 |
| SCL (클록선) | 각 비트를 읽는 시점을 알려 주는 클록 신호. SCL이 HIGH일 때 SDA 값은 안정되어 있어야 함 |
| Controller / Target | Raspberry Pi(Controller)가 통신을 시작하고, 주소로 선택된 장치(Target)가 응답 |

<img width="600" height="300" alt="I2C_OLED1 pptx" src="https://github.com/user-attachments/assets/d703c2a3-9a40-421f-a4a7-5496f353fbaf" />

>**컨트롤러와 공유 버스, 장치 주소**

Raspberry Pi가 공유 버스의 SDA·SCL로 통신을 시작하면, 버스에 연결된 OLED(0x3C), 온도 센서(0x48), RTC(0x68), ADC(0x49) 중 호출된 주소의 장치만 응답한다.

**신호 타이밍과 통신 순서**

<img width="600" height="300" alt="I2C_OLED2 pptx" src="https://github.com/user-attachments/assets/2f04b802-d3ad-4fd0-9bc8-d3fb48edae3b" />

> **I²C 타이밍도**

| 순서 | 구간 | 내용 |
|---|---|---|
| 1 | START | SCL이 HIGH인 상태에서 SDA가 HIGH → LOW로 바뀌면 통신 시작 |
| 2 | 주소 (7비트) | 통신할 장치의 주소 A6~A0을 보냄 |
| 3 | R/W (1비트) | 읽기(1)인지 쓰기(0)인지 지정 |
| 4 | ACK | 해당 주소의 장치가 SDA를 LOW로 당겨 응답 |
| 5 | 데이터 (8비트) | D7~D0 전송, 바이트마다 ACK로 수신 확인 |
| 6 | STOP | SCL이 HIGH인 상태에서 SDA가 LOW → HIGH로 바뀌면 통신 종료 |

- **SCL이 HIGH인 동안 SDA는 안정**되어 있어야 하며, 수신 장치는 이 구간에서 데이터를 읽는다.
- **SCL이 LOW인 동안에만 SDA를 바꿀 수 있고**, 다음에 SCL이 HIGH가 되면 바뀐 값이 유효해진다.
- 따라서 SCL이 HIGH일 때 SDA가 바뀌는 경우는 일반 데이터가 아니라 START·STOP 신호로 구분된다.
- `i2cdetect`에서 `3c`가 보인 것은 주소 0x3C를 보냈을 때 OLED가 4번 ACK로 응답했다는 뜻이다.

### 3.4 주소
- 같은 버스의 장치는 **7비트 주소**로 구분하며 보통 `0x3C`처럼 16진수로 표기한다.
- 같은 주소의 장치 두 개는 한 버스에서 구분할 수 없다(주소 충돌).
- 주소는 데이터시트와 `i2cdetect` 결과로 확인한 뒤 코드에 반영한다.

### 3.5 풀업 저항
I²C 장치는 선을 LOW로 당기는 방식(open-drain)으로 통신한다. 아무 장치도 선을 당기지 않을 때는 풀업 저항이 SDA·SCL을 HIGH로 유지한다. Raspberry Pi 4의 GPIO2·GPIO3에는 풀업 저항이 내장되어 있고, OLED 모듈에도 풀업 저항이 포함된 경우가 많다.


## 4. 회로 구성

### 4.1 배선표
| OLED 핀 | 연결 | 선 |
|---|---|---|
| GND | `−` 레일 ← Raspberry Pi 14번 (GND) | 수-수 |
| VCC | `+` 레일 ← Raspberry Pi 1번 (3.3V) | 수-수 |
| SDA | Raspberry Pi 3번 (BCM GPIO2) | 수-암 |
| SCL | Raspberry Pi 5번 (BCM GPIO3) | 수-암 |

- OLED 모듈마다 핀 순서가 다르므로 그림의 위치가 아니라 **기판에 인쇄된 이름**을 기준으로 연결했다. 사용한 모듈은 `GND·VCC·SDA·SCL` 순서였다.
- VCC와 GND를 바꾸면 모듈이 손상될 수 있어 전원 인가 전에 두 핀을 다시 확인했다. SDA와 SCL은 바꿔 꽂아도 손상되지는 않지만 통신이 되지 않아 `i2cdetect`에서 주소가 보이지 않는다.

### 4.2 배선 사진

<img width="600" height="300" alt="배선사진" src="https://github.com/user-attachments/assets/350ba86a-b774-4431-971a-4f8e596f6a91" />
 
<img width="300" height="600" alt="KakaoTalk_20261101_220135786" src="https://github.com/user-attachments/assets/e92e5fbf-2983-417a-8a60-095c477b2cf6" />

> **실제 배선도 사진**

<img width="600" height="400" alt="배선도" src="https://github.com/user-attachments/assets/b09bd3a8-5063-42b3-818b-1d9b26c575b5" />

<img width="600" height="400" alt="oled_breadboard_dht22_direct_wiring" src="https://github.com/user-attachments/assets/300d9aab-c11c-4533-9307-09f53c199491" />


>**배선도 이미지**

### 4.3 전원 인가 전 안전 점검
- [ ] SDA → GPIO2(물리 3번), SCL → GPIO3(물리 5번)
- [ ] OLED VCC → `+` 레일(3.3V), GND → `−` 레일
- [ ] Raspberry Pi와 OLED의 GND 공유
- [ ] 전원을 끈 상태에서 배선

## 5. 개발 환경 구축

### 5.1 I²C 활성화
```bash
sudo raspi-config        # Interface Options → I2C → Yes
sudo apt install -y i2c-tools
ls /dev/i2c-*
```
```
/dev/i2c-1  /dev/i2c-20  /dev/i2c-21
```
- `/dev/i2c-1`은 GPIO2·GPIO3에 연결된 **I²C 버스 1번**으로, 이번 실습에서 사용하는 버스다.
- `/dev/i2c-20`, `/dev/i2c-21`은 Raspberry Pi 4가 HDMI 화면 통신용으로 내부에서 사용하는 버스로 실습과 관계없다.
- 장치 파일이 보인다는 것은 운영체제에 버스가 준비되었다는 뜻이며, OLED가 연결되어 있다는 뜻은 아니다.

<img width="1142" height="338" alt="연결 확인" src="https://github.com/user-attachments/assets/20ab24f6-7441-4d35-a16e-48e22146bb08" />


> **`ls /dev/i2c-*` 캡처**

### 5.2 OLED 주소 탐색
```bash
i2cdetect -y 1
```
```
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:                         -- -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- 3c -- -- --
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- --
```
- `1`은 GPIO 핀 번호가 아니라 버스 번호, `-y`는 확인 질문을 생략하는 옵션이다.
- `30:` 줄의 `c` 칸에 `3c`가 표시되어 **주소 0x3C에서 OLED가 응답**함을 확인했다. 나머지 `--`는 응답한 장치가 없는 주소다.
- `3c`는 해당 주소에 장치가 있다는 뜻일 뿐, OLED의 모델이나 해상도까지 알려 주지는 않는다.

<img width="600" height="300" alt="배선 위치 확인" src="https://github.com/user-attachments/assets/fcac36a4-e77e-4ebe-a4d1-3647c7e96528" />

> **OLED 주소 탐색 이미지**

### 5.3 라이브러리와 글꼴 설치
```bash
cd ~/embedded_systems/7week
source .venv/bin/activate
pip install adafruit-blinka adafruit-circuitpython-ssd1306 pillow
wget https://github.com/adafruit/Adafruit_CircuitPython_framebuf/raw/main/examples/font5x8.bin
pip freeze > requirements.txt
```
| 패키지 | 역할 |
|---|---|
| `adafruit-blinka` | Raspberry Pi에서 `board`, `busio` 등 CircuitPython 방식의 핀·버스 API 제공 |
| `adafruit-circuitpython-ssd1306` | OLED 초기화와 화면 전송 드라이버 |
| `pillow` | 이미지·글꼴 처리 확장 도구 (이번 `text()` 예제에서는 직접 사용하지 않음) |
| `font5x8.bin` | `display.text()`가 사용하는 기본 글꼴. 실행 폴더에 있어야 함 |

## 6. 코드 설명

### 6.1 OLED 화면 구조
- 화면은 128×64 픽셀이며 원점 (0, 0)은 **왼쪽 위**다. x는 오른쪽, y는 아래로 증가한다.
- `fill()`, `text()`는 Raspberry Pi 메모리의 **프레임버퍼**에 그리기만 하고, `show()`를 호출해야 I²C로 전송되어 실제 화면에 반영된다.
- 색상 값 `1`은 픽셀 켜기, `0`은 끄기다(단색 화면).

### 6.2 미션 A — 이름과 Embedded System 표시 (`oled_hello.py`)
```python
import board
import busio
import adafruit_ssd1306

OLED_ADDR = 0x3C   # i2cdetect 결과

i2c = busio.I2C(board.SCL, board.SDA)   # SCL=GPIO3(핀5), SDA=GPIO2(핀3)
display = adafruit_ssd1306.SSD1306_I2C(128, 64, i2c, addr=OLED_ADDR)

display.fill(0)                              # 버퍼 지우기
display.text("Seonggyu", 0, 0, 1)            # 1줄: (0, 0)
display.text("Embedded System", 0, 16, 1)    # 2줄: (0, 16)
display.text("I2C OLED", 0, 32, 1)           # 3줄: (0, 32)
display.text(f"addr: {hex(OLED_ADDR)}", 0, 48, 1)  # 4줄: 탐색한 주소
display.show()                               # 한 번에 화면으로 전송

print("OLED 표시 완료")
```
| 코드 | 설명 |
|---|---|
| `busio.I2C(board.SCL, board.SDA)` | I²C 버스 객체 생성. 인수 순서는 SCL, SDA |
| `SSD1306_I2C(128, 64, i2c, addr=0x3C)` | 해상도(가로·세로 픽셀)와 탐색한 주소로 OLED 객체 생성 |
| `fill(0)` → `text()` × 4 → `show()` | 버퍼를 지우고 네 줄을 그린 뒤 한 번에 전송 |
| `addr: 0x3c` 줄 | `i2cdetect`로 찾은 주소가 코드에 반영되었음을 화면에서 확인 |

- 기본 글꼴은 영문·숫자만 지원하므로 이름은 영문으로 표시했다.
- 글자 하나가 약 6픽셀 폭이라 128픽셀 화면에는 한 줄에 약 21자까지 들어간다. `Embedded System`(15자)은 한 줄에 들어간다. 긴 문자열은 자동 줄바꿈되지 않는다.


<img width="600" height="300" alt="내이름 자세하게" src="https://github.com/user-attachments/assets/c279b46c-e186-4d20-87df-774647a173bd" />


> **OLED 화면 사진**

### 6.3 고정값 화면 배치 시험 (`oled_fixed.py`)
실제 센서를 연결하기 전에 고정값으로 화면 배치와 글꼴, 좌표가 올바른지 먼저 확인했다.

```python
import board
import busio
import adafruit_ssd1306

i2c = busio.I2C(board.SCL, board.SDA)
display = adafruit_ssd1306.SSD1306_I2C(128, 64, i2c, addr=0x3C)

temperature = 25.4   # 화면 배치 시험용 고정값 (센서 측정값 아님)
humidity = 61.2

display.fill(0)
display.text("Temperature", 0, 0, 1)
display.text(f"{temperature:.1f} C", 0, 16, 1)
display.text("Humidity", 0, 34, 1)
display.text(f"{humidity:.1f} %RH", 0, 50, 1)
display.show()
```
- 항목명과 값을 다른 y좌표(0·16·34·50)에 나눠 작은 화면에서도 의미를 구분할 수 있게 했다.
- 값에는 단위(`C`, `%RH`)를 함께 붙였다. 기본 글꼴에 `℃` 기호가 없어 `C`로 표기했다.
- 마지막 줄의 y=50은 글자 높이 8픽셀을 더해도 58로 화면 높이 64 안에 들어간다.
- 이 값은 실제 측정값이 아니며, 센서 연동 시 검증을 통과한 측정값으로 바꾼다.

<img width="600" height="300" alt="온습도 자세하게" src="https://github.com/user-attachments/assets/57a3b2d3-5fb3-4bfa-a793-365ef21a2272" />


> **고정값 화면 사진**

## 7. 미션 B·C — 센서값 표시와 경고

처음에는 수-암 점퍼선이 부족해 미션 A까지만 진행했고, 이후 암-암 점퍼선으로 DHT22를 Raspberry Pi에 직접 연결해(4.1 참조) 미션 B·C를 완료했다.

### 7.1 코드 구조 (`oled_dht.py`)
| 단계 | 내용 |
|---|---|
| 초기화 (1회) | DHT22(GPIO17), I²C 버스, OLED 객체를 반복문 전에 한 번만 생성 |
| 반복 (2초) | 측정 → `None`·범위 검증 → 정상이면 값 표시, 예외면 `Sensor Error` 표시 → `show()` |
| 미션 C 경고 | 온도 30℃ 이상 또는 습도 70% 이상이면 `!! WARNING !!`과 원인 표시 |
| 상태 집계 | 화면 맨 아래에 정상(`OK`)·오류(`ERR`) 누적 횟수 표시 |
| 종료 | Ctrl+C 시 화면 지우기와 센서 정리를 분리해 한쪽이 실패해도 다른 쪽은 정리되게 함 |

```python
TEMP_WARN = 30.0          # 미션 C: 온도 30℃ 이상 경고
HUMI_WARN = 70.0          # 미션 C: 습도 70% 이상 경고

warn_t = t >= TEMP_WARN
warn_h = h >= HUMI_WARN
if warn_t or warn_h:
    display.text("!! WARNING !!", 0, 28, 1)
    ...
    display.text(reason, 0, 40, 1)       # 경고 원인
else:
    display.text("Status: OK", 0, 28, 1)
display.text(f"OK:{ok_count} ERR:{err_count}", 0, 54, 1)
```

### 7.2 미션 B — 센서값 2초 갱신

<img width="600" height="300" alt="KakaoTalk_20261101_220135786_01" src="https://github.com/user-attachments/assets/3ad89fb2-2244-42ae-b54c-5f62a4ab87aa" />

> (정상 화면 사진 — `T: 25.6 C`, `H: 60.7 %RH`, `Status: OK`, `OK:30 ERR:5`)

| 항목 | 화면 표시 |
|---|---|
| 온도 | 25.6 ℃ |
| 습도 | 60.7 %RH |
| 상태 | `Status: OK` (경고 기준 미만) |
| 누적 | 정상 30회 / 오류 5회 |

- DHT22에서 읽은 값이 검증을 통과한 뒤 2초마다 OLED에 갱신되었다. 이전 실습의 고정값(25.4℃, 61.2%RH) 대신 **실제 측정값**이 표시된다.
- 35회 중 5회(약 14%)가 오류로 집계되었지만 프로그램은 멈추지 않고 다음 측정을 이어갔다. 오류가 난 회차에는 이전 정상값을 지우고 `Sensor Error` 화면을 표시하도록 구현해, 오래된 값이 새 측정값처럼 남지 않게 했다.
- `ERR` 카운트가 화면에 함께 표시되어, 센서 통신 상태를 터미널 없이 OLED만으로 확인할 수 있다.

### 7.3 미션 C — 습도 경고

센서에 입김을 불어 습도를 높여 경고 경로를 확인했다.

<img width="600" height="300" alt="KakaoTalk_20261101_220135786_02" src="https://github.com/user-attachments/assets/39fbd522-3f52-4597-a0ce-c13e0fd3a3d3" />

> (경고 화면 사진 — `H: 76.6 %RH`, `!! WARNING !!`, `HUMI >= 70%`, `OK:41 ERR:6`)

| 항목 | 화면 표시 |
|---|---|
| 온도 | 26.0 ℃ (기준 30℃ 미만) |
| 습도 | **76.6 %RH** (기준 70% 이상) |
| 경고 | `!! WARNING !!` / `HUMI >= 70%` |
| 누적 | 정상 41회 / 오류 6회 |

- 습도가 60.7% → 76.6%로 오르자 `Status: OK` 대신 경고 문구와 **원인(`HUMI >= 70%`)**이 표시되었다. 온도는 기준 미만이어서 습도 경고만 표시되었다.
- 경고 판단은 None·범위 검증을 통과한 값에만 적용된다. 즉 "믿을 수 있는 값"으로 확인된 뒤에 경고 여부를 판단한다.
- 입김을 멈추면 습도가 내려가 다시 `Status: OK`로 돌아간다.

### 7.4 결과 정리
| 미션 | 요구 사항 | 결과 |
|---|---|---|
| A | OLED 주소 탐색, 이름과 Embedded System 표시 | ✅ `0x3C` 확인, 문자 출력 |
| B | 온도·습도 2초 갱신, 값·단위·오류 표시 | ✅ 실측값 갱신, 오류 시 프로그램 유지 |
| C | 온도 30℃ 또는 습도 70% 이상이면 경고 | ✅ 습도 76.6%에서 경고와 원인 표시 |

## 8. 트러블슈팅

### 8.1 OLED 핀 순서가 배선도와 다름
**상황**: 참고한 배선도는 `SDA·SCL·VCC·GND` 순서였지만 실제 모듈은 `GND·VCC·SDA·SCL` 순서였다.

**판단**: 배선도의 핀 위치를 그대로 따르면 VCC와 GND가 뒤바뀌어 모듈이 손상될 수 있다. 핀 위치가 아니라 기판에 인쇄된 이름을 기준으로 연결해야 한다.

**조치**: GND → `−` 레일, VCC → `+` 레일, SDA → 물리 3번, SCL → 물리 5번으로 이름 기준 연결 후 `i2cdetect`에서 `0x3C` 응답을 확인했다.

## 9. 결론

**1. SDA와 SCL은 각각 어떤 역할을 하는가?**
SDA는 주소·명령·데이터·응답이 오가는 데이터선이고, SCL은 각 비트를 읽는 시점을 알려 주는 클록선이다. 두 선만으로 Controller와 여러 Target이 통신한다.

**2. 같은 선의 여러 장치를 어떻게 구분하는가?**
각 장치의 7비트 주소로 구분한다. Raspberry Pi가 주소를 보내면 그 주소의 장치만 응답한다. 이번 실습의 OLED는 `0x3C`로 응답했고, 이 값을 코드의 `addr`에 반영했다.

**3. `0x3C`가 보이지 않을 때 무엇부터 확인하는가?**
하드웨어부터 좁혀 간다. 전원·GND → SDA·SCL 위치와 접촉 → I²C 활성화와 `/dev/i2c-1` 존재 → `i2cdetect` 결과 → 코드의 주소·해상도 순으로 확인한다. 이번 실습에서도 `ls /dev/i2c-*`로 버스를 확인한 뒤 `i2cdetect`로 장치를 확인하는 순서로 진행했다.
