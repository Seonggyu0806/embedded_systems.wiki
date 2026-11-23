<html>
<body>
<!--StartFragment--><html><head></head><body><h1>GPIO 입력과 스위치 이벤트</h1>
<blockquote>
<p>버튼을 누르는 <strong>손가락의 물리적 동작</strong>을 <strong>안정적인 Python 이벤트</strong>로 바꿔 보는 실습입니다.</p>
</blockquote>
<ul>
<li><strong>환경:</strong> Raspberry Pi 4 · Python 3 · <code>gpiozero</code></li>
<li><strong>사용 핀:</strong> GPIO17 = 버튼 입력 / GPIO18 = LED 출력</li>
</ul>
<hr>
<h2>목차</h2>
<ol>
<li>학습 목표</li>
<li>준비물과 회로</li>
<li>핵심 개념</li>
<li>실습</li>
<li>정리</li>
</ol>
<hr>
<h2>학습 목표</h2>
<ol>
<li>GPIO 입력의 <strong>HIGH·LOW</strong>와 <strong>풀업</strong> 원리를 이해한다.</li>
<li><strong>폴링</strong>과 <strong>이벤트</strong> 두 가지 방식으로 버튼을 처리한다.</li>
<li>버튼의 <strong>바운스</strong>를 관찰하고 <strong>디바운싱</strong>으로 해결한다.</li>
</ol>
<hr>
<h2> 준비물과 회로</h2>

준비물 | 개수
-- | --
푸시버튼 | 1
LED | 1
330Ω 저항 | 1
브레드보드 · 점퍼선 | -

</body></html><!--EndFragment-->
</body>
</html># GPIO 입력과 스위치 이벤트

> 버튼을 누르는 **손가락의 물리적 동작**을 **안정적인 Python 이벤트**로 바꿔 보는 실습입니다.

- **환경:** Raspberry Pi 4 · Python 3 
- **사용 핀:** GPIO17 = 버튼 입력 / GPIO18 = LED 출력

---

### 배선표

| 부품 | 연결 | Raspberry Pi 물리 핀 |
|---|---|---|
| 버튼 한쪽 | GPIO17 | 11번 |
| 버튼 대각선 반대쪽 | GND | 9번 |
| LED 긴 다리(+) | 330Ω 저항 → GPIO18 | 12번 |
| LED 짧은 다리(−) | GND | 14번 |

> 버튼은 브레드보드 **중앙 홈을 가로지르게** 꽂고, **대각선 핀**을 쓰면 방향 실수 없이 연결됩니다.
> 풀업 저항은 따로 달지 않습니다. `Button(17)`이 **내부 풀업**을 켜 줍니다.

### 이미지 배선 사진

<img width="800" height="600" alt="4주차_배선도" src="https://github.com/user-attachments/assets/99416d68-7156-4a64-a7fd-eaa39011d3a7" />

### 실제 배선 사진

<img width="600" height="1000" alt="LED_way" src="https://github.com/user-attachments/assets/4df60ef5-da0c-423b-b086-9503e685c06b" />

---



## 핵심 개념

### 1. 입력과 출력의 차이

| | 방향 | 예시 |
|---|---|---|
| **출력** | Python → 장치 | LED, 부저 |
| **입력** | 장치 → Python | 버튼, 센서 |

### 2. 풀업과 Active-Low

아무 데도 연결되지 않은 입력 핀은 값이 들쭉날쭉합니다. 이 상태를 **플로팅**이라고 해요.
그래서 **풀업**으로 기본값을 HIGH로 고정합니다.

| 버튼 상태 | 전압 | `button.is_pressed` |
|---|---|---|
| 뗌 | HIGH (3.3V) | `False` |
| 누름 (GND와 연결) | **LOW (0V)** | **`True`** |

누르면 전압은 LOW가 되지만, `gpiozero`가 알아서 **"눌림 = True"** 로 바꿔 줍니다.
이렇게 누를 때 LOW가 되는 방식을 **Active-Low**라고 합니다.

### 3. 폴링 vs 이벤트

| | 폴링 | 이벤트 |
|---|---|---|
| 방식 | 일정 간격으로 **상태를 계속 확인** | **상태가 바뀌는 순간** 함수 실행 |
| 비유 | 1분마다 택배 왔나 문 열어 보기 | 초인종 울리면 나가기 |
| 단점 | 주기가 느리면 입력을 놓침 | - |

### 4. 바운스와 디바운싱

실제 버튼은 한 번 눌러도 접점이 아주 짧게 **여러 번 튀어서** 여러 번 눌린 것처럼 인식될 수 있습니다. 이걸 **바운스**라고 해요.
`bounce_time`을 설정하면 짧은 흔들림을 **한 번의 입력**으로 정리해 줍니다. 이걸 **디바운싱**이라고 합니다.

### 5. 4핀 푸시버튼 구조

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/053be8bc-d58c-4b2a-9faa-b46c10dc249c" />


### 핀 연결
- 같은 쪽 두 핀(**A1–A2, B1–B2**)은 내부적으로 **항상 연결**
- 버튼을 **누르면 A쪽과 B쪽이 연결**됨 → 스위치 역할은 A쪽 ↔ B쪽 사이

### 브레드보드 배치
- 스위치는 **중앙 홈을 가로질러** 꽂는다
- **올바른 연결**: 한쪽 핀 → GPIO17, 반대쪽 핀 → GND
- **잘못된 연결**: 같은 쪽 두 핀에 GPIO17과 GND 연결 → 항상 연결 상태라 버튼이 동작하지 않음

---

## 실습

### 실습 1. 버튼 누를 때까지 기다리기 — `wait_press.py`

```python
button = Button(17)
button.wait_for_press()   # 눌릴 때까지 여기서 멈춤
print("버튼이 눌렸습니다.")
```

**결과:** 버튼을 누르기 전까지 프로그램이 멈춰 있다가, 누르는 순간 메시지가 출력됩니다.

---

### 실습 2. 폴링 — `polling.py`

```python
while True:
    if button.is_pressed:
        print("PRESSED")
    else:
        print("RELEASED")
    sleep(0.1)   # 0.1초마다 확인
```

**결과:** 누르고 있는 동안 `PRESSED`가 **계속 반복** 출력됩니다.

| 폴링 주기 | 결과 |
|---|---|
| `sleep(2.0)` | 짧게 누르면 입력을 놓침 |
| `sleep(0.1)` | 적당함 |
| `sleep(0.001)` | 너무 자주 확인함 (불필요한 반복) |


---

### 실습 3. 이벤트 — `event pressed.py`, `event_press_release.py`

```python
button.when_pressed = pressed     # 누르는 순간
button.when_released = released   # 떼는 순간
pause()                           # 이벤트 기다리기
```

**결과:** 폴링과 달리 누를 때 **한 번만** 출력됩니다.


---

### 실습 4. 버튼으로 LED 켜기 — `led_button.py`

```python
button.when_pressed = led.on    # 누르면 켜기
button.when_released = led.off  # 떼면 끄기
```


**실습 영상**


https://github.com/user-attachments/assets/174ed5d1-7f42-4ade-985d-192bd9f47e02

>**결과:** 버튼을 누르는 동안만 LED가 켜집니다.

---

### 실습 5. 토글 — `toggle.py`

```python
button = Button(17, bounce_time=0.1)

def toggle_led():
    led.toggle()   # 켜짐 ↔ 꺼짐
```

**실습 영상**


https://github.com/user-attachments/assets/38e2db3e-af92-4cd2-a8ef-f06861fcaa92

> **결과:** 누를 때마다 LED가 **ON ↔ OFF**로 바뀝니다.

---

### 실습 6. 디바운싱 — `debounce count.py`

```python
button = Button(17, bounce_time=0.1)

def count_press():
    count += 1
    print(f"count={count}")
```

**방법:** 버튼을 **10번** 누르고 count 값을 비교합니다.


**실습 영상**


https://github.com/user-attachments/assets/846b65b9-144a-487f-af17-c71fb454ebb8

>**결과:** 누를 때마다 카운트 횟수가 증가합니다. 

---

### 실습 7. 길게 누르기 — `hold.py`

```python
button = Button(17, bounce_time=0.1, hold_time=2.0)
button.when_pressed = pressed   # 누르는 순간
button.when_held = held         # 2초 이상 누르고 있으면
```



> 길게 누르기는 **초기화·종료처럼 실수하면 안 되는 명령**의 확인 동작으로 쓰기 좋습니다.

**실습 영상**


https://github.com/user-attachments/assets/9897d775-b7e2-4d41-9715-62c640b75ffc

>**결과:**
>- 짧게 누름 → `짧게 누름`만 출력
>- 2초 이상 누름 → `짧게 누름` 출력 후, 2초 뒤 `2초 이상 누름` 추가 출력

---

## 정리

> **GPIO 입력은 물리적 상태 변화를 프로그램의 사건으로 바꿉니다.**

| 단계 | 핵심 |
|---|---|
| **회로** | 내부 풀업으로 기본 상태를 고정한다 |
| **코드** | 폴링 또는 이벤트로 변화를 감지한다 |
| **현실** | 바운스를 디바운싱으로 안정화한다 |