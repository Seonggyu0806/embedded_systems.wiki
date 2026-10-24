# 센서 인터페이스와 온·습도 데이터 측정

## 1. 실습 목표
- 센서와 아날로그·디지털 신호의 차이를 이해한다.
- DHT22 온·습도 센서를 Raspberry Pi 4에 안전하게 연결하고 데이터를 읽는다.
- **측정 실패**(값을 받지 못함)와 **비정상 값**(값은 받았지만 믿을 수 없음)을 구분해 예외 처리한다.

## 2. 실습 환경
| 항목 | 내용 |
|---|---|
| 보드 | Raspberry Pi 4 (접속: SSH `seongq@sq.local`) |
| 센서 | AM2302(DHT22) 온·습도 센서 모듈 (4핀: VCC·DATA·NC·GND) |
| 기타 | 브레드보드, 수-암 점퍼선 3개, 수-수 점퍼선 2개 (외부 풀업 저항 미사용) |
| 언어 | Python 3.13 (가상환경 `.venv`) |
| 라이브러리 | `adafruit-circuitpython-dht` (import 이름: `adafruit_dht`) |

## 3. 이론 정리

### 3.1 센서와 측정 데이터
센서는 온도·습도 같은 물리량을 감지해 프로그램이 처리할 수 있는 전기 신호나 디지털 데이터로 바꾸는 장치다. 측정값은 숫자만으로는 의미가 없고 **단위**(℃, %RH)와 **측정 맥락**(시각, 센서 종류, 성공 여부)이 함께 기록되어야 한다.

- 온도: 섭씨(℃)
- 상대습도(%RH): 현재 수증기량을 같은 온도에서 공기가 담을 수 있는 최대량과 비교한 비율

<img width="600" height="300" alt="온·습도 데이터 측정 pptx" src="https://github.com/user-attachments/assets/1d64c31a-5a3b-4b4c-ab2f-39b2d1df779d" />

>**이론 이미지**

### 3.2 아날로그 센서와 디지털 센서
| 구분 | 아날로그 센서 | 디지털 센서 |
|---|---|---|
| 출력 | 연속적인 전압 | 센서가 만든 데이터 패킷 |
| Raspberry Pi에서 읽기 | ADC(MCP3008, ADS1115 등)가 필요 | GPIO나 통신 버스로 직접 수신 |
| 예 | 가변저항, 조도 센서 | DHT22 |

Raspberry Pi에는 ADC가 없어 아날로그 전압을 직접 숫자로 읽을 수 없다. DHT22는 센서 내부에서 측정값을 디지털 데이터로 만들어 DATA 선 하나로 보내므로 GPIO에 바로 연결할 수 있다.


<img width="600" height="300" alt="온·습도 데이터 측정1  pptx" src="https://github.com/user-attachments/assets/e9ddb8ba-86d4-419d-b0cb-8f62ca51d55f" />

>**이론 이미지**

### 3.3 측정 실패와 비정상 값
| 구분 | 측정 실패 | 비정상 값 |
|---|---|---|
| 상황 | 값을 받지 못함 (통신 오류, 시간 초과, `None`) | 숫자는 받았지만 범위·변화가 비현실적 |
| 처리 | 실패 횟수 기록 후 재시도 | 정상 데이터에서 제외하고 원인 기록 |
| 코드 | `RuntimeError` | `ValueError` (검증 단계에서 직접 발생) |

## 4. 회로 구성

### 4.1 배선표
| 센서 핀 | 연결 | 역할 |
|---|---|---|
| 1번 VCC | `+` 레일 ← Raspberry Pi 1번 (3.3V) | 센서 전원 |
| 2번 DATA | Raspberry Pi 11번 (BCM GPIO17) | 측정 데이터 신호 |
| 3번 NC | 연결 안 함 | 사용하지 않는 핀 |
| 4번 GND | `−` 레일 ← Raspberry Pi 14번 (GND) | 공통 기준 전위 |

- 3.3V와 GND는 브레드보드의 `+`/`−` 레일로 먼저 연결하고, 센서는 레일에서 전원을 받도록 구성했다.
- 4핀 센서는 DATA 선에 풀업 저항(4.7kΩ~10kΩ)을 다는 것이 권장되지만, 적합한 저항이 없어 외부 풀업 저항 없이 연결했다. 보유한 330Ω 저항은 값이 너무 작아 DATA 선을 LOW로 내릴 때 약 10mA(3.3V ÷ 330Ω)가 흘러 센서와 GPIO에 부담이 되므로 사용하지 않았다.
- Raspberry Pi의 GND 핀(6, 9, 14, 20, 25, 30, 34, 39번)은 보드 내부에서 모두 연결되어 있어 어느 핀을 사용해도 전기적으로 같다.
- 코드의 `board.D17`은 물리 핀 17번이 아니라 **BCM GPIO17 = 물리 11번 핀**을 의미한다.

### 4.2 배선 사진
<img width="300" height="500" alt="실제 라즈베리 연결" src="https://github.com/user-attachments/assets/dabaaee2-f31e-4739-bf5f-c815c8a4226f" />

>**라즈베리 실제연결**
<br>

<img width="400" height="400" alt="dht22_4pin_no_resistor_wiring" src="https://github.com/user-attachments/assets/a1212cf7-097b-41f1-8644-bea582dee450" />

>**배선도 이미지 사진**

### 4.3 전원 인가 전 안전 점검
- [ ] 센서 모델(DHT22)과 핀 배열을 모듈 기판 표기로 확인
- [ ] VCC와 GND 방향 확인
- [ ] DATA 선이 11번 핀(GPIO17)에 연결되었는지 확인
- [ ] DATA 선에 5V가 연결되지 않았는지 확인
- [ ] 전원을 끈 상태에서 배선

## 5. 개발 환경 구축

```bash
cd ~/embedded_systems/7week
python3 -m venv .venv            # 실습용 가상환경 생성
source .venv/bin/activate        # 가상환경 활성화 (새 터미널마다 실행)
pip install adafruit-circuitpython-dht
python -c "import board, adafruit_dht; print('OK')"   # 설치 확인
pip freeze > requirements.txt    # 설치 패키지 목록 저장
```

- 가상환경은 시스템 Python과 실습 패키지를 분리하기 위해 사용했다.
- `.venv` 폴더는 이 Raspberry Pi 전용으로 빌드된 파일이고 용량이 커서 `.gitignore`에 추가해 GitHub에 올리지 않았다. 대신 `requirements.txt`로 필요한 패키지 목록을 남겨 `pip install -r requirements.txt`로 같은 환경을 다시 만들 수 있게 했다.
- `import` 성공은 소프트웨어 설치를 확인한 것이며, 센서 배선과 실제 측정 성공까지 보장하지는 않는다.

## 6. 코드 설명 (`dht_test.py`)

### 6.1 전체 코드
```python
import time
from datetime import datetime

import board
import adafruit_dht

COUNT = 10          # 측정 횟수
INTERVAL = 2.0      # 측정 간격(초) - DHT22 최소 간격 2초
T_MIN, T_MAX = -40, 80    # DHT22 데이터시트 온도 범위(℃)
H_MIN, H_MAX = 0, 100     # 상대습도 범위(%RH)

sensor = adafruit_dht.DHT22(board.D17, use_pulseio=False)  # DATA = BCM GPIO17 (물리 11번)

success = failure = 0   # 누적 집계는 반복문 밖에서 초기화

try:
    for count in range(1, COUNT + 1):
        now = datetime.now().strftime("%H:%M:%S")
        try:
            t = sensor.temperature
            h = sensor.humidity
            if t is None or h is None:
                raise ValueError("값 없음")
            if not (T_MIN <= t <= T_MAX and H_MIN <= h <= H_MAX):
                raise ValueError(f"범위 초과 (t={t}, h={h})")
            success += 1
            print(f"{count:02d} {now} | 정상   | {t:.1f} ℃ | {h:.1f} %RH")
        except RuntimeError as error:      # 센서 읽기 실패
            failure += 1
            print(f"{count:02d} {now} | 재시도 | {error}")
        except ValueError as error:        # 비정상 값
            failure += 1
            print(f"{count:02d} {now} | 제외   | {error}")
        time.sleep(INTERVAL)
finally:
    sensor.exit()   # 중간에 Ctrl+C로 끊어도 센서 자원 정리
    print(f"\n결과: 성공 {success}회 / 실패 {failure}회 (총 {success + failure}회)")
```

### 6.2 프로그램 생명주기
| 단계 | 코드 | 설명 |
|---|---|---|
| 초기화 | `adafruit_dht.DHT22(board.D17, use_pulseio=False)` | 센서 모델과 DATA 핀 지정. `use_pulseio=False`는 Linux 환경에서 비트뱅 방식으로 읽도록 선택 |
| 측정 | `sensor.temperature`, `sensor.humidity` | 온도(℃)와 상대습도(%RH)를 속성으로 읽음 |
| 검증 | `is None` 검사 → 범위 검사 | `None`을 먼저 거른 뒤 범위를 비교해야 `None` 비교 오류가 나지 않음 |
| 사용 | `print(...)` | 순번·시각·값·단위를 함께 출력 |
| 오류 처리 | `except RuntimeError` / `except ValueError` | 읽기 실패와 비정상 값을 구분해 집계 |
| 정리 | `finally: sensor.exit()` | 오류나 Ctrl+C로 중단되어도 센서 자원 해제 |

### 6.3 미니 실습 과제 대응
| 과제 | 구현 내용 |
|---|---|
| 과제 1: 2초 간격 10회 측정 | `range(1, COUNT + 1)` 반복, `time.sleep(2.0)`, 순번은 `:02d`로 01~10 표시 |
| 과제 2: try-except, 성공·실패 횟수 | 회차마다 안쪽 `try`로 오류를 처리해 한 번 실패해도 반복이 계속됨. `success`/`failure`는 반복문 밖에서 초기화해 누적 |
| 과제 3: None과 범위 검사 | `None`이면 `ValueError("값 없음")`, 범위를 벗어나면 `ValueError("범위 초과")`로 정상 경로에서 제외 |

### 6.4 설계 시 고려한 점
- **측정 간격**: DHT22는 약 2초보다 빠르게 요청하면 읽기에 실패할 수 있어 2초 간격으로 설정했다.
- **검증 범위**: -40 ~ 80℃, 0 ~ 100%RH는 DHT22 데이터시트의 측정 범위를 기준으로 했다.
- **표시 형식**: `:.1f`는 소수 첫째 자리까지 보여주는 형식일 뿐 센서의 실제 정확도를 높이지는 않는다.
- **한계**: 이 코드는 이전 값과의 급격한 변화나 같은 값이 비정상적으로 반복되는 경우는 검사하지 않는다.

## 7. 실행 결과

### 7.1 측정 결과

<img width="600" height="300" alt="온습도 테스트_image" src="https://github.com/user-attachments/assets/44940897-da48-41e7-8d73-69b856542095" />

> **온습도 측정 실행화면**

```
01 00:13:14 | 정상   | 27.6 ℃ | 56.1 %RH
02 00:13:16 | 재시도 | Checksum did not validate. Try again.
03 00:13:19 | 재시도 | Checksum did not validate. Try again.
04 00:13:21 | 재시도 | A full buffer was not returned. Try again.
05 00:13:23 | 정상   | 27.0 ℃ | 56.5 %RH
06 00:13:26 | 정상   | 27.0 ℃ | 56.6 %RH
07 00:13:28 | 정상   | 27.0 ℃ | 56.6 %RH
08 00:13:30 | 재시도 | Checksum did not validate. Try again.
09 00:13:33 | 재시도 | Checksum did not validate. Try again.
10 00:13:35 | 재시도 | A full buffer was not returned. Try again.

결과: 성공 4회 / 실패 6회 (총 10회)
```

| 항목 | 결과 |
|---|---|
| 측정 횟수 | 10회 (2초 간격) |
| 성공 | 4회 (40%) |
| 실패 | 6회 — 모두 `RuntimeError` (체크섬 오류 4회, 버퍼 미수신 2회) |
| 비정상 값(`ValueError`) | 0회 |
| 온도 범위 | 27.0 ~ 27.6 ℃ |
| 습도 범위 | 56.1 ~ 56.6 %RH |

### 7.2 결과 분석

**측정값의 타당성**
성공한 4회의 값은 온도 27.0 ~ 27.6℃, 습도 56.1 ~ 56.6%RH로 실내 환경에서 가능한 값이며 회차 간 변화도 작다. 단위가 올바르게 표시되었고 범위 검사(-40 ~ 80℃, 0 ~ 100%RH)를 모두 통과해 비정상 값은 발생하지 않았다.

**측정 실패의 종류**
| 메시지 | 의미 |
|---|---|
| `Checksum did not validate` | 데이터 40비트를 받았지만 마지막 체크섬 바이트와 계산값이 일치하지 않음 → 전송 중 비트 오류 |
| `A full buffer was not returned` | 데이터를 끝까지 받지 못함 → 신호 일부 누락 |

두 경우 모두 값을 신뢰할 수 없는 **측정 실패**이며, 코드가 `RuntimeError`로 분류해 정상 데이터에서 제외했다. 실패 후에도 프로그램이 멈추지 않고 다음 회차 측정을 이어가, 회차별 예외 처리가 의도대로 동작함을 확인했다.

**실패율이 높은 원인 추정**
1. **외부 풀업 저항 미사용**: DATA 선이 기본 HIGH 상태를 안정적으로 유지하지 못하면 비트 판별이 흔들려 체크섬 오류가 생길 수 있다.
2. **전원 전압**: 센서 기판에 동작 전압이 최소 3.3V, 권장 5.0V로 표기되어 있다. 이번 실습은 GPIO 보호를 위해 3.3V로 공급해 최소 동작 전압에서 동작했다.
3. **비트뱅 방식의 타이밍**: `use_pulseio=False`는 Linux에서 CPU가 직접 신호 길이를 재는 방식이다. Linux는 실시간 운영체제가 아니어서 다른 작업이 끼어들면 마이크로초 단위의 신호를 놓칠 수 있다.

외부 풀업 저항(4.7kΩ ~ 10kΩ)을 추가하면 실패율이 줄어드는지 추가 실험으로 확인할 수 있다.

### 7.3 과제 3 검증 경로 시험
7.1의 측정에서는 실패가 모두 통신 오류(`RuntimeError`)였고 범위 검사에 걸린 값은 없었다. 비정상 값을 별도로 처리하는 경로가 실제로 동작하는지 확인하기 위해, 원본 코드는 그대로 두고 시험용 파일 `dht_range_test.py`를 만들어 온도 상한만 80℃ → **25℃**로 낮췄다. 실내 온도(약 27℃)는 이 기준에서 범위 초과가 된다. 또한 실패를 하나로 세지 않고 측정 실패와 비정상 값을 나눠 집계했다.

```python
T_MIN, T_MAX = -40, 25    # 시험용 (원래 80)
success = read_fail = invalid = 0   # 정상 / 측정 실패 / 비정상 값
```

<img width="600" height="300" alt="비정상 None값_image" src="https://github.com/user-attachments/assets/65ab1567-d666-4a18-af43-29a6f126afd1" />

> **비정상 None값 실행화면**

```
01 00:18:48 | 제외   | 범위 초과 (t=26.9, h=56.7)
02 00:18:51 | 제외   | 범위 초과 (t=26.6, h=58.2)
03 00:18:53 | 제외   | 범위 초과 (t=26.6, h=58.2)
04 00:18:55 | 제외   | 범위 초과 (t=26.6, h=58.2)
05 00:18:58 | 재시도 | Checksum did not validate. Try again.
06 00:19:00 | 제외   | 범위 초과 (t=26.6, h=58.1)
07 00:19:03 | 제외   | 범위 초과 (t=26.6, h=58.1)
08 00:19:05 | 제외   | 범위 초과 (t=26.6, h=58.2)
09 00:19:07 | 제외   | 범위 초과 (t=26.6, h=58.5)
10 00:19:10 | 제외   | 범위 초과 (t=26.6, h=60.6)

결과: 정상 0회 / 측정 실패 1회 / 비정상 값 9회
```

| 분류 | 횟수 | 처리 |
|---|---|---|
| 정상 | 0회 | — |
| 측정 실패 (`RuntimeError`) | 1회 | `재시도`로 표시 |
| 비정상 값 (`ValueError`) | 9회 | `제외`로 표시, 정상 집계에서 제외 |

**분석**
- 통신에 성공해 숫자를 받은 9회 모두 범위 검사에서 걸려 `제외`로 분류되었다. 숫자가 출력되더라도 검증을 통과하지 못하면 정상 데이터로 사용하지 않는다는 것을 확인했다.
- 같은 실행 안에서 `재시도`(측정 실패)와 `제외`(비정상 값)가 서로 다른 경로로 처리되어, 두 오류를 구분하는 구조가 의도대로 동작함을 확인했다.
- 이번 실행에서는 통신 성공률이 90%(10회 중 9회)로, 7.1의 40%보다 크게 높았다. 같은 배선에서도 실패율이 실행마다 크게 달라졌으므로, 7.1의 높은 실패율은 회로 자체의 고정된 문제라기보다 전원 인가·부팅 직후의 불안정이나 비트뱅 타이밍 같은 일시적 요인의 영향이 컸던 것으로 보인다. 신뢰할 수 있는 실패율을 얻으려면 더 많은 횟수를 반복 측정해야 한다.

시험이 끝난 뒤에도 원본 `dht_test.py`의 범위(-40 ~ 80℃)는 변경하지 않았다.

## 8. 트러블슈팅

### 8.1 `lgpio` 빌드 실패
**증상**: `pip install adafruit-circuitpython-dht` 실행 시 의존 패키지 `lgpio` 빌드 실패
```
error: command 'swig' failed: No such file or directory
ERROR: Failed building wheel for lgpio
```

**원인**: Python 3.13용 `lgpio`는 미리 빌드된 패키지가 없어 Raspberry Pi에서 직접 컴파일해야 하는데, 컴파일에 필요한 `swig`와 C 라이브러리가 설치되어 있지 않았다.

**해결**:
```bash
sudo apt install -y swig liblgpio-dev python3-dev
pip install adafruit-circuitpython-dht
```
설치 후 `python -c "import board, adafruit_dht; print('OK')"`로 정상 import를 확인했다.

## 9. 결론

**1. 아날로그와 디지털 센서의 차이는 무엇인가?**
아날로그 센서는 연속적인 전압을 출력하므로 ADC가 없는 Raspberry Pi에서는 별도의 ADC 칩이 필요하다. DHT22 같은 디지털 센서는 센서 안에서 값을 디지털 데이터로 만들어 보내므로 GPIO 하나로 직접 읽을 수 있다.

**2. 측정 실패와 비정상 값은 어떻게 다른가?**
측정 실패는 값을 받지 못하거나 받은 데이터가 깨진 경우로, 이번 실습의 체크섬 오류·버퍼 미수신이 해당한다(`RuntimeError`). 비정상 값은 숫자는 정상적으로 받았지만 범위나 변화가 현실적이지 않은 경우로, 코드에서 직접 검사해 `ValueError`로 분류했다. 실패는 재시도로, 비정상 값은 데이터에서 제외하는 방식으로 다르게 처리해야 한다.

**3. 숫자가 출력되면 정상 데이터인가?**
그렇지 않다. 숫자가 나와도 `None` 여부, 센서 측정 범위, 이전 값과의 변화 정도를 검증해야 신뢰할 수 있다. 이번 실습에서는 10회 중 6회가 통신 단계에서 실패했고, 성공한 값만 범위 검사를 거쳐 정상 데이터로 인정했다. 센서는 환경을 숫자로 바꾸지만, 프로그램은 그 숫자를 검증한 뒤에 사용해야 한다.
