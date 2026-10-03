<html>
<body>
<!--StartFragment--><html><head></head><body><h1>4주차 · GPIO 출력과 LED 제어</h1>
<blockquote>
<p>Raspberry Pi 4 · GPIO17 · gpiozero · LED · 330Ω
코드의 논리(HIGH/LOW)를 3.3V 전압과 실제 빛으로 바꾸는 첫 번째 하드웨어 실습</p>
</blockquote>
<hr>
<h2> 왜 LED 앞에 저항을 다는가?</h2>

문제 | 핵심
-- | --
LED를 5V에 바로 꽂으면 일어나는 일 | LED가 타는 원인은 전압 자체가 아니라 제한 없이 흐른 과전류다. LED가 쓰고 남는 전압을 저항이 대신 떠안아야 하고, 그 저항값은 옴의 법칙(R = V / I) 으로 계산한다.
저항을 달았는데도 타버리는 진짜 이유 | 저항에도 버틸 수 있는 전력의 한계, 즉 정격 전력(W) 이 있다. 저항값만 맞추는 게 아니라 P = V × I가 정격을 넘지 않는지도 확인해야 한다. 색띠는 금색·은색 오차 띠를 오른쪽에 두고 읽는다.
12V를 꽂았는데 부품마다 전압이 다른 이유 | KVL(키르히호프 전압 법칙): 닫힌 회로를 한 바퀴 돌면 전압의 합은 0이다. 그래서 전원 전압은 회로 안의 부품들에 나뉘어 걸린다.

**→ 이번 실습에 적용하면**

| 항목 | 계산 |
|---|---|
| KVL | 3.3V = V_R + V_LED(≈ 2.0V) → **V_R ≈ 1.3V** |
| 옴의 법칙 | I = 1.3V / 330Ω ≈ **3.9mA** (GPIO가 안전하게 낼 수 있는 수준) |
| 정격 전력 | P = 1.3V × 3.9mA ≈ **5mW** → 1/4W(250mW) 저항으로 충분 |


<blockquote>
<p>LED가 켜지지 않을 때 진단 순서: <strong>환경 → 핀 → 코드 → 배선 → 부품</strong></p>
</blockquote>
<hr>
<h2>정리</h2>
<ul>
<li><strong>회로</strong>: GPIO17 → 저항 → LED → GND. 저항은 KVL로 남는 전압을 계산하고, 옴의 법칙으로 전류를, P = V × I로 정격 전력을 확인해서 고른다.</li>
<li><strong>코드</strong>: <code>on/off</code> → 반복 점멸 → 상태 패턴 → PWM 순서로 확장했고, 모든 코드에 <code>try / finally</code>로 안전 종료를 넣었다.</li>
<li><strong>배운 점</strong>: GPIO 출력은 코드의 논리를 <strong>전압 → 전류 → 빛</strong>으로 바꾼다. PWM은 전압을 바꾸는 게 아니라 켜진 시간 비율을 바꿔 평균 밝기를 만든다.</li>
</ul>
<hr>
<h3>📁 파일 구성</h3>
<pre><code>~/embedded/week03/
├── led_on.py
├── blink.py
├── status_led.py
└── pwm_led.py
</code></pre></body></html><!--EndFragment-->
</body>
</html># 4주차 · GPIO 출력과 LED 제어

> Raspberry Pi 4 · GPIO17 · gpiozero · LED · 330Ω
> 코드의 논리(HIGH/LOW)를 3.3V 전압과 실제 빛으로 바꾸는 첫 번째 하드웨어 실습

---

## 🎯 학습 목표

1. GPIO 출력의 HIGH·LOW를 실제 전압(3.3V / 0V)과 연결해 설명한다.
2. LED 극성·저항·GPIO17을 안전하게 배선한다.
3. Python(gpiozero)으로 점등·점멸·PWM 밝기를 제어한다.

> 핵심 원칙: **배선 변경은 전원을 끈 뒤**, 코드 실행은 **최소 동작부터** 시작한다.

---

## 1. 회로 구성

### 1-1. 회로도

<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/0ecbf577-9acc-4677-b996-29d52ef17856" />


- **전류 경로**: GPIO17(물리 11번 핀) → 330Ω 저항 → LED 애노드(+, 긴 다리) → 캐소드(−, 짧은 다리) → GND(물리 6번 핀)
- GPIO17은 **BCM 번호 17**, 물리 핀 번호로는 **11번**이다.
- GPIO는 **3.3V 논리**이므로 5V를 GPIO 핀에 직접 연결하지 않는다.

| 논리 상태 | GPIO 출력 | LED |
|---|---|---|
| LOW (0) | ≈ 0V | 꺼짐 |
| HIGH (1) | ≈ 3.3V | 켜짐 |

### 1-2. 전원 인가 전 점검

- [x] 전원이 분리되어 있는가?
- [x] BCM GPIO17(물리 11번) 위치가 맞는가?
- [x] 저항이 LED와 직렬인가?
- [x] LED 애노드(긴 다리)가 GPIO 쪽인가?
- [x] 캐소드(짧은 다리)가 GND로 연결됐는가?
- [x] 전원·GND 레일이 섞이지 않았는가?

### 1-3. 실제 배선

<img width="400" height="400" alt="KakaoTalk_20261003_160243586" src="https://github.com/user-attachments/assets/6d59d154-1f32-458e-8ef2-e8466194ab97" />
<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/87b424f7-b19a-45c2-a776-4eeea7d33a5d" />


---

## 2. 실습 환경

```bash
mkdir -p ~/embedded/week03 && cd ~/embedded/week03
python3 --version
python3 -c "from importlib.metadata import version; print(version('gpiozero'))"
```

<img width="1022" height="142" alt="python version check" src="https://github.com/user-attachments/assets/a70dae14-1d9b-4ec4-ab6c-340b7e13cb9f" />


| 항목 | 값 |
|---|---|
| 보드 | Raspberry Pi 4 |
| Python | 3.13.5 |
| gpiozero | 2.0.1 |
| 개발 환경 | VS Code Remote-SSH (Windows → Raspberry Pi) |

---

## 3. 실습

### 3-1. 단일 점등 · `led_on.py`

```python
from gpiozero import LED
from time import sleep

led = LED(17)          # BCM GPIO17을 출력으로 사용
try:
    led.on()           # HIGH (3.3V)
    sleep(2)
finally:
    led.off()          # LOW (0V)
    led.close()        # GPIO 자원 반환
```

- `LED(17)`: BCM GPIO17을 출력 핀으로 설정
- `on()` / `off()`: HIGH / LOW 출력
- `try / finally`: 실행 중 오류나 Ctrl+C로 중단돼도 LED를 끄고 자원을 정리한다.



https://github.com/user-attachments/assets/600f5e0e-aa75-4c62-a948-a4bf09f5eda7

> 단일 점등: 점멸하는 LED




### 3-2. 반복 점멸 · `blink.py`

```python
from gpiozero import LED
from time import sleep

ON_TIME = 1.0   # 켜진 시간(초)
OFF_TIME = 1.0  # 꺼진 시간(초)
REPEAT = 5      # 반복 횟수

led = LED(17)
try:
    for count in range(REPEAT):
        led.on()
        sleep(ON_TIME)
        led.off()
        sleep(OFF_TIME)
        print(f"{count + 1}회 (ON {ON_TIME}s / OFF {OFF_TIME}s)")
finally:
    led.close()
```

점멸 패턴은 **ON 시간 · OFF 시간 · 반복 횟수** 세 값으로 설계한다.

| 과제 | 설정 | 주기 | 켜진 비율(듀티비) |
|---|---|---|---|
| 기본 점멸 | 1.0s / 1.0s · 5회 | 2.0초 | 50% |
| 비대칭 점멸 | 0.2s / 0.8s · 10회 | 1.0초 | 20% |




https://github.com/user-attachments/assets/2e8bda35-2954-4a40-9517-b7560ce1e28b
> 기본 점멸: 1초동안 일정한 느린 점멸



https://github.com/user-attachments/assets/aceffa04-25db-4d57-9df4-9acbe8c7c005

> 비대칭 점멸: 0.2초 짧게 켜지고 길게 꺼짐


**관찰**
<!-- ✏️ [직접 입력] 두 패턴을 실제로 봤을 때의 체감 차이 한두 줄 -->
- 비대칭 점멸은 주기가 절반으로 짧아지고 켜진 시간 비율도 50% → 20%로 줄어, 일정하게 깜빡이기보다 짧게 "깜빡" 신호를 주는 느낌이다.

### 3-3. 경고 패턴 · `status_led.py`

```python
from gpiozero import LED
from time import sleep

BLINK_ON = 0.1    # 짧게 켜진 시간
BLINK_OFF = 0.1   # 짧게 꺼진 시간
BLINK_COUNT = 3   # 빠르게 깜빡이는 횟수
REST = 1.5        # 묶음 사이 휴지 시간

led = LED(17)
try:
    cycle = 0
    while True:
        for _ in range(BLINK_COUNT):
            led.on()
            sleep(BLINK_ON)
            led.off()
            sleep(BLINK_OFF)
        sleep(REST)
        cycle += 1
        print(f"경고 패턴 {cycle}회")
except KeyboardInterrupt:
    print("\nCtrl+C 입력 → 종료합니다")
finally:
    led.off()
    led.close()
    print("LED OFF, GPIO 정리 완료")
```

**예상 파형** (실행 전에 먼저 그려 보고 실제 동작과 비교)

```
ON   ▇ ▇ ▇                   ▇ ▇ ▇
OFF   ▁ ▁ ▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁   ▁ ▁ ▁▁▁▁ ...
     └ 0.6초 ┘└──── 1.5초 ────┘
     └──────── 한 주기 2.1초 ────────┘
```

- `while True` 안에 `for range(3)`를 두어 "빠르게 3번 → 휴지" 묶음을 무한 반복한다.
- LED 점멸 패턴은 **시스템 상태를 사람에게 알리는 인터페이스**가 된다. (정상 = 느린 점멸, 경고 = 빠른 점멸, 오류 = 세 번 점멸 후 긴 휴지)


https://github.com/user-attachments/assets/03ee22c8-c447-433e-ad06-9bf895e43f6d


> 경고 패턴 :  0.1s × 3 + 1.5s 휴지 세 번 빠르게 반복

**안전 종료 확인** : 실행 중 `Ctrl+C` → `finally`가 실행되어 LED가 꺼진 상태로 종료된다.

<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/f50ca6f8-6136-4d71-b0dd-b17d7924daa7" />

>안전한 종료

### 3-4. PWM 밝기 제어 · `pwm_led.py`

```python
from gpiozero import PWMLED
from time import sleep

led = PWMLED(17)
try:
    # 1) 듀티비 단계별 밝기
    for value in [0.0, 0.25, 0.5, 0.75, 1.0]:
        led.value = value
        print(f"duty = {value:.2f} ({int(value * 100)}%)")
        sleep(2)

    # 2) 호흡 효과 (1초 밝아짐 + 1초 어두워짐)
    print("pulse 시작 (6초)")
    led.pulse(fade_in_time=1, fade_out_time=1)
    sleep(6)
except KeyboardInterrupt:
    print("\nCtrl+C 입력 → 종료합니다")
finally:
    led.off()
    led.close()
    print("LED OFF, GPIO 정리 완료")
```

**PWM(Pulse Width Modulation)이란?**
- 3.3V와 0V를 매우 빠르게 반복하면서, **한 주기 중 HIGH인 시간의 비율(듀티비)** 로 평균 밝기를 조절한다.
- `value = 0.0` → 항상 LOW, `1.0` → 항상 HIGH, `0.5` → 50% 시간만 HIGH
- `value = 0.5`라고 실제로 1.65V가 나오는 것은 **아니다**. PWM은 아날로그 전압 출력이 아니라, 너무 빨라서 눈에 평균 밝기로 보이는 것이다.
- `pulse()`: 밝아짐과 어두워짐을 반복하는 호흡 효과


https://github.com/user-attachments/assets/15f48165-b219-4bb0-8293-1caaca65ddbe

>pwm 밝기제어: 0% -> 25% -> 50% -> 75% -> 100% 밝기 
**관찰**
<!-- ✏️ [직접 입력] 단계별 밝기를 보고 느낀 점 -->
- 0% → 25% → 50%에서는 밝기 차이가 크게 느껴졌지만, 50% → 100%에서는 차이가 상대적으로 작게 느껴졌다. 사람의 눈은 밝기를 선형이 아니라 로그에 가깝게 인식하기 때문이다.

---

## 4. 정리

- **회로**: GPIO17 → 저항 → LED → GND. 저항은 KVL로 남는 전압을 계산하고, 옴의 법칙으로 전류를, P = V × I로 정격 전력을 확인해서 고른다.
- **코드**: `on/off` → 반복 점멸 → 상태 패턴 → PWM 순서로 확장했고, 모든 코드에 `try / finally`로 안전 종료를 넣었다.
- **배운 점**: GPIO 출력은 코드의 논리를 **전압 → 전류 → 빛**으로 바꾼다. PWM은 전압을 바꾸는 게 아니라 켜진 시간 비율을 바꿔 평균 밝기를 만든다.

**다음 주**: GPIO 입력 · 스위치 · 풀업/풀다운 · 디바운싱
