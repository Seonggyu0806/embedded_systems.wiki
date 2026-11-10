# 11주차 실습 보고서 — 네트워크와 웹 제어: REST API와 대시보드

## 1. 실습 목표
- 클라이언트·서버·IP·포트와 HTTP 요청/응답을 설명한다.
- Flask로 상태 조회 REST API와 브라우저 대시보드를 구현한다.
- 원격 명령을 검증·Queue로 처리하고, 실패와 보안 경계를 점검한다.

## 2. 실습 환경
| 항목 | 내용 |
|---|---|
| 보드 | Raspberry Pi 4 (접속: SSH `seongq@sq.local`, VS Code Remote-SSH) |
| 센서 | AM2302(DHT22) 온·습도 센서 — DATA = BCM GPIO17 (10주차와 동일) |
| 출력 | LED + 330Ω 저항 — BCM GPIO27 |
| 네트워크 | 스마트폰 핫스팟 — Pi `10.163.214.86`, 노트북 `10.163.214.198`, 스마트폰 `10.163.214.65` |
| 클라이언트 | 노트북 Chrome·PowerShell `curl.exe`, 스마트폰 브라우저, Pi 로컬 `curl` |
| 언어 | Python 3.13 (가상환경 `11week/.venv`) |
| 라이브러리 | `flask`, `adafruit-circuitpython-dht`(Blinka `board`·`digitalio` 포함) / 표준 `sqlite3`, `threading`, `queue`, `logging` |
| 데이터 | 10주차 `sensors.db`를 복사해 `readings` 테이블에 계속 누적 |

## 3. 이론 정리

### 3.1 전체 구조
로컬에서만 돌던 센서·GPIO·DB를 웹 서버가 **URL로 공개**하면, 노트북·스마트폰 브라우저가 같은 네트워크에서 상태를 보고 장치를 제어할 수 있다.

```mermaid
flowchart LR
    DHT[DHT22<br/>GPIO17] -->|5초 주기| SW[센서 워커]
    SW -->|갱신 + Lock| ST[(공유 상태)]
    SW -->|레코드| SQ[[저장 Queue]] --> DBW[DB 저장 워커] --> DB[(SQLite<br/>sensors.db)]
    subgraph Pi[Raspberry Pi · 10.163.214.86:5000]
      SW; ST; SQ; DBW; DB; API; CQ; LW
      API[Flask 웹 서버<br/>REST API]
      CQ[[제어 Queue]]
      LW[LED 워커]
    end
    ST --> API
    DB --> API
    API -->|명령 검증 후 put| CQ --> LW -->|GPIO27| LED[LED]
    SW -.AUTO 규칙.-> CQ
    B1[노트북 브라우저] <-->|HTTP GET/POST · JSON| API
    B2[스마트폰 브라우저] <-->|HTTP| API
```

| 구성 요소 | 역할 | 구현 |
|---|---|---|
| 센서 워커 | DHT22를 5초마다 읽어 공유 상태 갱신 | `device_worker.sensor_worker()` |
| 저장 Queue + DB 워커 | DB 쓰기를 한 스레드로 모음 | `save_queue`, `db_writer()` |
| 공유 상태 + Lock | 여러 스레드가 같은 dict를 안전하게 읽고 씀 | `system_state`, `state_lock` |
| Flask 웹 서버 | 상태·기록을 JSON으로, 대시보드를 HTML로 제공 | `app.py` |
| 제어 Queue + LED 워커 | GPIO 쓰기를 한 스레드로 모음 | `command_queue`, `led_worker()` |

### 3.2 클라이언트·서버·프로토콜
| 구분 | 설명 | 이번 실습 |
|---|---|---|
| 클라이언트 | 요청을 시작하는 프로그램 | 브라우저, `curl` |
| 서버 | 요청을 기다리고 응답을 만드는 프로그램 | Flask (`app.py`) |
| 프로토콜 | 메시지 형식과 순서의 약속 | HTTP/1.1 |

### 3.3 IP·포트·URL
- **IP**는 네트워크에서 **컴퓨터**를, **포트**는 그 컴퓨터 안의 **서비스(프로세스)**를 찾아간다.
- URL `http://192.168.0.25:5000/api/readings?limit=20`
  | 부분 | 값 | 의미 |
  |---|---|---|
  | 스킴 | `http://` | 통신 방식 |
  | 호스트·포트 | `192.168.0.25:5000` | Pi와 Flask 프로세스 |
  | 경로 | `/api/readings` | 요청할 자원 |
  | 쿼리 | `?limit=20` | 조회 조건 |
- `host="0.0.0.0"`은 Pi의 모든 네트워크 인터페이스(wlan0·eth0)에서 접속을 받겠다는 뜻이다. `127.0.0.1`로 띄우면 Pi 자신만 접속할 수 있다.

### 3.4 HTTP 요청/응답과 메서드
HTTP는 **요청 1번 → 응답 1번**이 기본 단위다. 요청에는 메서드·경로·헤더·(본문), 응답에는 상태 코드·헤더·본문이 들어간다.

| 메서드 | 의미 | 서버 상태 변경 |
|---|---|---|
| GET | 상태·기록 조회 | 바꾸지 않음 |
| POST | 제어 명령·레코드 제출 | 바꿈 |

| 상태 코드 | 의미 | 이번 실습에서 나오는 경우 |
|---|---|---|
| 200 OK | 성공 | 조회, 모드 변경 |
| 202 Accepted | **접수**만 됨 (처리는 나중) | LED 명령이 Queue에 들어감 |
| 400 Bad Request | 잘못된 입력 | `state`가 on/off가 아님, JSON 깨짐 |
| 404 / 405 | 없는 경로 / 허용 안 된 메서드 | `/api/nothing`, `GET /api/led` |
| 409 Conflict | 현재 상태와 충돌 | AUTO 모드에서 수동 LED 명령 |
| 500 | 서버 내부 오류 | 처리 중 예외 |
| 503 | 일시적으로 처리 불가 | 제어 Queue가 가득 참 |

### 3.5 REST API 설계 규칙
| 규칙 | 적용 |
|---|---|
| 자원 이름은 명사 | `/api/status`, `/api/readings`, `/api/led`, `/api/mode` |
| JSON 계약 | 필드 이름·타입·단위·`null` 규칙을 모든 응답에서 동일하게 유지 |
| 오류 계약 | 실패도 상태 코드 + `{"error": "..."}` JSON으로 반환 (HTML 오류 페이지 X) |

### 3.6 대시보드: HTML·CSS·JavaScript
| 기술 | 역할 | 파일 |
|---|---|---|
| HTML | 값이 들어갈 자리·버튼 구조 | `templates/index.html` |
| CSS | 색·간격·상태 배지 | `static/style.css` |
| JavaScript | `fetch`로 API 호출, 화면 갱신 | `static/dashboard.js` |

- `.py` 파일은 **Pi에서만** 실행되고, HTML·CSS·JS 3개 파일만 브라우저로 전송되어 **사용자 기기에서** 실행된다. JS는 GPIO를 직접 만질 수 없고, 반드시 API를 거쳐야 한다.
- **폴링**: `setInterval` 대신 "조회가 끝난 뒤 2초 후 다음 조회"(`setTimeout`)로 예약해 요청이 겹치지 않게 했다.

### 3.7 원격 명령 흐름과 AUTO/MANUAL
```mermaid
sequenceDiagram
    participant B as 브라우저
    participant F as Flask
    participant Q as 제어 Queue
    participant W as LED 워커
    B->>F: POST /api/led {"state":"on"}
    F->>F: JSON·허용값·모드 검증
    alt 검증 실패
        F-->>B: 400 / 409
    else Queue 가득 참
        F-->>B: 503
    else 접수
        F->>Q: put(command, timeout=0.2)
        F-->>B: 202 {"accepted":true}
        Q->>W: get()
        W->>W: 모드 재확인 → GPIO27 HIGH
        W->>W: led_state="on", last_command 기록
        B->>F: GET /api/status (2초 폴링)
        F-->>B: led_state="on" ← 실제 적용 확인
    end
```

| 모드 | LED 결정권 | 브라우저 명령 |
|---|---|---|
| AUTO | 임계값 규칙 (온도 ≥ 28.0℃ → ON) | 409로 거부 |
| MANUAL | 브라우저 | 실행, 자동 규칙 중지 |
| 공통 | 명령 출처·시각·결과·최종 상태를 로그와 `last_command`에 기록 | |

**202는 "접수"이지 "완료"가 아니다.** 실제 적용 여부는 워커가 처리한 뒤의 `led_state`로 확인한다.

### 3.8 보안 경계
| 항목 | 이번 실습의 선택 |
|---|---|
| 노출 범위 | 신뢰 가능한 로컬 Wi-Fi에서만 사용, 공유기 포트포워딩 하지 않음 |
| 입력 | `state`·`mode` 허용 목록 검증, `limit` 1~100으로 제한 |
| 비밀 | 비밀번호·토큰을 코드에 넣지 않음 |
| 개발 서버 | `debug=False` (debug 모드는 브라우저에서 코드 실행이 가능한 디버거가 열림) |
| 운영 시 필요 | HTTPS · 인증 · 방화벽 · 역방향 프록시 · 운영용 WSGI 서버(gunicorn 등) |

## 4. 회로 구성

<img width="400" height="800" alt="KakaoTalk_20261110_185242832" src="https://github.com/user-attachments/assets/bcc9552b-6420-423e-a099-71a11035ec12" />

> 실제 배선도

<img width="800" height="400" alt="week11_breadboard" src="https://github.com/user-attachments/assets/3ca0d72d-e487-487e-8da1-0465274cb648" />

> 배선도 이미지

| 부품 | 핀 | 연결 | 선 |
|---|---|---|---|
| DHT22 | 1 VCC | Pi 17번 (3.3V) | 암-암 |
| DHT22 | 2 DATA | Pi 11번 (BCM GPIO17) | 암-암 |
| DHT22 | 3 NC | 연결 안 함 | — |
| DHT22 | 4 GND | Pi 9번 (GND) | 암-암 |
| 330Ω 저항 | 양쪽 다리 | 브레드보드 c14 ~ c20 | — |
| LED | 애노드(+, 긴 다리) | 브레드보드 e14 (저항과 같은 14번 줄) | — |
| LED | 캐소드(−, 짧은 다리) | 브레드보드 e12 | — |
| 점퍼 | GPIO27 | Pi 13번 → a20 | 암-수 (주황) |
| 점퍼 | GND | Pi 14번 → a12 | 암-수 (검정) |

- 슬라이드는 LED를 GPIO17에 연결하지만, GPIO17은 10주차부터 DHT22 DATA로 쓰고 있어 **LED를 GPIO27(물리 13번)로 옮겼다.** 코드의 `LED_PIN = 27`이 이를 반영한다.
- 전류 경로: GPIO27 → 330Ω → LED(+) → LED(−) → GND. 전류 ≈ (3.3V − 2.0V) / 330Ω ≈ 3.9mA (4주차와 동일).
- 브레드보드는 같은 세로줄 a~e가 내부에서 연결된다. LED의 두 다리는 서로 다른 줄(12, 14)에 꽂아야 합선되지 않는다.

## 5. 개발 환경 구축
```bash
cd ~/embedded_systems
mkdir 11week && cd 11week          # app.py, device_worker.py, templates/, static/ 복사
python3 -m venv .venv
source .venv/bin/activate
pip install flask adafruit-circuitpython-dht
cp ../10week/sensors.db .          # 10주차 기록을 이어서 사용
```
- LED도 DHT22와 같은 Blinka(`board`, `digitalio`)로 제어해 GPIO 라이브러리를 하나로 통일했다.
- 새 가상환경에서 처음 실행하자 Blinka가 `gpiod`, `Adafruit-Blinka-Raspberry-Pi-PWM`, `rpi_ws281x`가 없다며 설치 여부를 물었고(`Y`), 설치 후 `pip freeze > requirements.txt`로 환경을 다시 기록했다.

> 첫 실행 — Blinka 의존성 설치 후 워커 시작

**프로젝트 구조**
```
11week/
├── app.py              # Flask 웹 서버 (API·대시보드·요청 로그)
├── device_worker.py    # 공유 상태, 센서·DB·LED 워커, AUTO 규칙
├── db_latest.py        # SQLite 최신 N행 직접 조회 (미션 3 비교용)
├── api_check.sh        # API 계약 시험 + 결과 저장 (evidence/)
├── templates/index.html
├── static/dashboard.js
├── static/style.css
├── sensors.db
└── logs/server.log     # 실행 시 자동 생성
```

## 6. 실습 구성
| 차시 | 미션 | 내용 | 슬라이드 |
|---|---|---|---|
| 1차시 | 미션 1 | `/health`, `/api/status` 구현, localhost에서 시험 | 12~13, 17 |
| 1차시 | 미션 2 | `host=0.0.0.0`으로 실행, 노트북에서 `IP:5000` 접속 | 8, 12 |
| 1차시 | 미션 3 | `/api/readings?limit=5` JSON과 SQLite 최신 5행 비교 | 16 |
| 2차시 | 상태 조회 | 대시보드에서 센서 값·시간·상태 2초마다 갱신 | 22~27 |
| 2차시 | 원격 제어 | MANUAL에서 LED ON/OFF → 실제 상태 재확인 | 28~31 |
| 2차시 | 장애 시험 | 서버 중지 · 잘못된 JSON · AUTO 충돌 → 화면·로그·복구 | 32~37 |

**실행**
```bash
cd ~/embedded_systems/11week
source .venv/bin/activate
python app.py                         # 터미널 1: 서버 (Ctrl+C로 종료, 종료 시 LED OFF)
./api_check.sh                        # 터미널 2: API 계약 시험 → evidence/
python db_latest.py 5                 # 터미널 2: DB 직접 조회
```


## 7. 1차시 — 웹 서버와 REST API

### 7.1 IP와 포트 확인
```bash
hostname -I
ss -ltnp | grep 5000
```
```
10.163.214.86 2001:e60:9561:83eb:da3a:ddff:fee1:ea9c
```
- 첫 번째 `10.163.214.86`이 Pi의 IPv4 주소이고, 뒤는 IPv6 주소다. 이번 실습은 IPv4를 사용했다.
- 핫스팟을 쓰므로 주소가 `192.168.x.x`가 아닌 `10.x.x.x` 형태였다. 핫스팟을 다시 켜면 바뀔 수 있어 접속이 안 될 때는 `hostname -I`부터 확인했다.

| 서버 상태 | `ss -ltnp \| grep 5000` |
|---|---|
| 실행 전 / 중지 후 | 출력 없음 (5000번에서 기다리는 프로세스 없음) |
| 실행 중 | `LISTEN ... 0.0.0.0:5000` |

<img width="900" height="300" alt="IP와 포트 확인" src="https://github.com/user-attachments/assets/2aa81f87-935a-4e9f-b517-e636a1b9bf94" />

> 서버 실행 전 — `ss` 출력 없음

<img width="700" height="200" alt="서버 켜졌나 확인" src="https://github.com/user-attachments/assets/02c079cd-626a-419f-99e3-d0ef4855b3bf" />

> 서버 실행 중 — `0.0.0.0:5000` LISTEN (python, pid 3661)

### 7.2 미션 1: `/health`, `/api/status` (localhost)
```python
@app.get("/health")
def health():
    return jsonify(status="ok", service="embedded-web"), 200

@app.get("/api/status")
def api_status():
    return jsonify(dw.snapshot()), 200   # Lock을 잡고 공유 상태를 복사한 사본
```
```bash
curl -i http://localhost:5000/health
curl -s http://localhost:5000/api/status | python3 -m json.tool
```
- `/health`는 `HTTP/1.1 200 OK`, `Content-Type: application/json`, `{"service":"embedded-web","status":"ok"}`를 반환했다.
- `/api/status`는 센서 값·LED·모드가 담긴 상태 JSON을 반환했다.

<img width="700" height="200" alt="서버 200 뜸" src="https://github.com/user-attachments/assets/12a1f445-4fb0-458f-aee3-cdee4f6f6548" />

> Pi에서 `curl -i localhost:5000/health` — 200 OK, application/json

- 노트북 브라우저의 `localhost:5000`으로도 대시보드를 열 수 있었다. VS Code Remote-SSH가 Pi의 5000번 포트를 노트북으로 **포트 포워딩**(VS Code `포트` 탭)하기 때문이다. 이 경우 요청이 SSH 터널을 거쳐 Pi 내부에서 들어오므로 서버 로그에는 `127.0.0.1`로 찍힌다. 반면 7.3처럼 `10.163.214.86`으로 접속하면 노트북의 실제 IP가 찍힌다.

<img width="1500" height="800" alt="로컬 서버로 HTML" src="https://github.com/user-attachments/assets/a0410f5c-f5f0-4dac-80c8-722c2d679f65" />


> VS Code 포트 포워딩으로 연 localhost:5000 대시보드

### 7.3 미션 2: 다른 기기(노트북)에서 접속
VS Code Remote-SSH 터미널은 노트북 화면에 보이지만 **Pi에서 실행**된다. 처음에 그 터미널에서 시험하자 `ping`이 0.05ms(자기 자신)로 나오고 `curl.exe: command not found`가 떠서, 노트북의 Windows PowerShell을 따로 열어 다시 시험했다.

| 출발지 | `ping 10.163.214.86` 평균 | 의미 |
|---|---|---|
| Pi 자신 | 0.070 ms | 네트워크를 거치지 않음 |
| 노트북 (핫스팟) | 14 ms (8~19 ms) | 무선 네트워크를 거쳐 다른 기기에 도달 |

```powershell
PS> curl.exe -i http://10.163.214.86:5000/health
HTTP/1.1 200 OK
Server: Werkzeug/3.1.9 Python/3.13.5
Date: Tue, 10 Nov 2026 08:57:51 GMT
Content-Type: application/json
Content-Length: 41
Connection: close

{"service":"embedded-web","status":"ok"}

PS> curl.exe -s http://10.163.214.86:5000/api/status
{"checked_at":"2026-11-10T17:57:56+09:00","error_message":null,"humidity":44.0,
 "last_command":{"at":"2026-11-10T17:53:04+09:00","result":"applied","source":"browser","state":"off"},
 "led_state":"off","mode":"MANUAL","sensor_status":"OK","temperature":25.6,
 "updated_at":"2026-11-10T17:57:56+09:00"}
```
- `Server: Werkzeug`: Flask의 개발용 서버로 응답했다. 운영 배포에는 운영용 WSGI 서버를 따로 써야 한다(슬라이드 35).
- `Date: 08:57:51 GMT` ↔ `updated_at: 17:57:56+09:00`: HTTP 헤더는 표준대로 GMT, 데이터는 KST로 표시되어 9시간 차이가 나지만 같은 순간이다. 타임존을 함께 저장해야 하는 이유(10주차)를 다시 확인했다.
- 노트북 Chrome에서 `http://10.163.214.86:5000/api/status`를 열자 같은 JSON이 표시되었다. 1분 뒤라 온도는 25.4℃로 갱신되어 있었다. 주소창의 `⚠ 주의 요함`은 HTTPS가 아닌 평문 HTTP라는 경고다(3.8 보안 경계).

<img width="400" height="200" alt="핑확인" src="https://github.com/user-attachments/assets/b7b325a8-3687-4221-8b91-6d9a2b43117a" />


> Pi 자신에게 ping — 0.07ms 안팎

<img width="800" height="400" alt="노트북 파이 연결" src="https://github.com/user-attachments/assets/669ce735-6d5a-43ca-bcc7-e653e6d69b79" />


> 노트북 PowerShell — ping 평균 14ms, `/health` 200, `/api/status` JSON

<img width="1535" height="814" alt="미션 2 로컬 접속 로그" src="https://github.com/user-attachments/assets/b925b757-97cc-4133-801f-965b540d533e" />

> 노트북 Chrome에서 `/api/status` (pretty print)

- 서버 로그에는 노트북 IP가 찍혔다: `10.163.214.198 GET /api/status 200`. 브라우저는 같은 시각 `/favicon.ico`도 자동 요청했고, 없는 경로라 `404`가 기록되었다. 클라이언트가 우리가 의도하지 않은 요청도 보낸다는 예다.

### 7.4 미션 3: `/api/readings`와 SQLite 비교
```python
@app.get("/api/readings")
def api_readings():
    limit = request.args.get("limit", 20, type=int)
    limit = max(1, min(limit, 100))          # 상한 100, 하한 1
    ...
        ORDER BY timestamp DESC, id DESC
        LIMIT ?
    """, (limit,))                            # 매개변수 바인딩
```
```bash
curl -s "http://localhost:5000/api/readings?limit=5" | python3 -m json.tool; python db_latest.py 5
```
두 명령 사이에 새 측정이 끼어들지 않도록 한 줄로 이어서 실행했다.

| timestamp | API temperature / humidity / status | SQLite 직접 조회 | 일치 |
|---|---|---|---|
| 2026-11-10T18:01:41+09:00 | `null` / `null` / ERROR | - / - / ERROR | ✅ |
| 2026-11-10T18:01:36+09:00 | 25.4 / 44.6 / OK | 25.4 / 44.6 / OK | ✅ |
| 2026-11-10T18:01:31+09:00 | 25.4 / 44.5 / OK | 25.4 / 44.5 / OK | ✅ |
| 2026-11-10T18:01:26+09:00 | 25.4 / 44.4 / OK | 25.4 / 44.4 / OK | ✅ |
| 2026-11-10T18:01:21+09:00 | 25.5 / 44.3 / OK | 25.5 / 44.3 / OK | ✅ |

- 5행 모두 시각·값·상태가 일치했다 (`readings 총 192행 중 최신 5행`).
- 측정 실패 행은 API에서 `null`, DB에서 `-`(NULL)로 나타나 **실패를 0으로 바꾸지 않는 10주차 규칙**이 API까지 유지되었다.
- 총 192행은 10주차 기록에 이번 주 측정이 계속 누적된 결과로, 저장 Queue와 DB 저장 워커가 동작함을 보여 준다.

<img width="1000" height="700" alt="미션 2 단계 5" src="https://github.com/user-attachments/assets/49e2df52-fe6d-4379-8196-b0700de50cd9" />


> `/api/readings?limit=5`와 `db_latest.py 5` 결과 비교

## 8. 2차시 — 대시보드와 안전한 원격 제어

### 8.1 대시보드 (`GET /`)
`templates/index.html`의 값 자리를 `dashboard.js`가 2초마다 `/api/status`, `/api/readings?limit=5` 결과로 채운다. 노트북(Chrome)과 스마트폰에서 `http://10.163.214.86:5000/`에 동시에 접속해 같은 상태를 확인했다.

| 슬라이드 27 기준 | 화면 표시 |
|---|---|
| 값과 단위 | 25.5 °C / 45.3 % |
| 품질과 시간 | 센서 `OK`/`ERROR`(원인 포함), 갱신 시각 + `최신`/`오래됨`/`연결 끊김` 배지 |
| 제어 상태 | `LED(실제)`, 모드 `MANUAL`/`AUTO`, 마지막 명령(출처·결과) |

- 최근 기록 표에는 18:03:36 측정 실패가 `ERROR`로 남았지만, 위쪽 카드는 다음 측정(18:03:41)이 성공해 `OK`와 정상값을 보여 주었다. **현재 상태와 기록을 분리**해서, 한 번의 실패로 화면이 `--`로 깜빡이지 않으면서도 실패 기록은 보존된다.

<img width="1000" height="650" alt="서버 연거를 캡쳐" src="https://github.com/user-attachments/assets/ac85ce38-b2a4-4c63-8906-e67400b3a395" />

> 노트북 대시보드 — 표에는 ERROR 기록, 카드는 최신 정상값

<img width="500" height="1200" alt="KakaoTalk_20261110_185242832_01" src="https://github.com/user-attachments/assets/992764c6-62c7-4145-aa81-383dd42845ea" />


> 스마트폰 대시보드

### 8.2 LED 제어 API (`POST /api/led`)
```python
@app.post("/api/led")
def api_led():
    body = request.get_json(silent=True)
    if not isinstance(body, dict):
        return jsonify(error="request body must be JSON object"), 400
    state = body.get("state")
    if state not in {"on", "off"}:                       # 허용 목록
        return jsonify(error="state must be on or off"), 400
    if dw.snapshot()["mode"] != "MANUAL":                # 모드 정책
        return jsonify(error="manual mode required"), 409
    command = {"type": "SET_LED", "state": state, "source": "browser", "at": dw.now_text()}
    try:
        dw.command_queue.put(command, timeout=0.2)
    except Full:
        return jsonify(error="command queue full"), 503
    return jsonify(accepted=True, command=command), 202
```
- 웹 요청 스레드는 GPIO를 직접 만지지 않고 **Queue에 넣기만** 한다. GPIO는 `led_worker` 하나만 쓴다.
- 워커는 명령을 꺼낸 시점에 **모드를 한 번 더 확인**한다. 접수 후 AUTO로 바뀌었다면 `rejected (mode=AUTO)`로 기록하고 적용하지 않는다.


### 8.3 원격 제어 결과 (MANUAL)
- 노트북 대시보드에서 **LED ON**을 누르자 "명령 접수: on"이 뜨고, `LED(실제)`가 `on`으로 바뀌고, 실제 LED가 켜졌다. **LED OFF**로 꺼짐도 확인했다.
- 스마트폰은 아무것도 누르지 않았지만 폴링으로 2초 안에 같은 `LED(실제): on`이 표시되었다.
- 서버 로그에는 접수(202)와 적용(applied)이 순서대로 기록되었다.
```
18:05:17,599 INFO web: 10.163.214.198 POST /api/led 202 1.0ms
18:05:17,600 INFO device: LED command source=browser state=on -> applied
18:05:17,645 INFO web: 10.163.214.198 GET /api/status 200 0.4ms
...
18:05:21,701 INFO web: 10.163.214.65 GET /api/status 200 0.2ms          ← 스마트폰
18:05:21,750 INFO web: 10.163.214.65 GET /api/readings?limit=5 200 1.5ms
...
18:05:30,896 INFO web: 10.163.214.198 POST /api/led 202 0.4ms
18:05:30,896 INFO device: LED command source=browser state=off -> applied
```
- `POST 202`(접수)와 `applied`(적용)가 1ms 안에 이어졌다. 웹 스레드가 Queue에 넣고, LED 워커가 꺼내 GPIO에 적용한 흐름이 로그 두 줄로 보인다.
- 같은 시간대에 노트북(`.198`)과 스마트폰(`.65`)이 각각 2초 간격으로 폴링했다. 두 클라이언트가 하나의 서버 상태를 공유한다는 증거다.

<img width="705" height="428" alt="LED 정상 작동 로그" src="https://github.com/user-attachments/assets/9d231191-9845-49ff-a187-60668df3f11f" />

> LED ON/OFF 원격 제어 로그 — 노트북(.198)·스마트폰(.65)

<img width="500" height="1000" alt="KakaoTalk_20261110_191249272" src="https://github.com/user-attachments/assets/11eb5cea-75e3-4be3-b40b-db1d0bc2eac6" />

> LED ON 상태

### 8.4 장애 시험과 복구

**① 서버 중지 → 자동 복구**

| 상황 | 화면 | 실패 구분 (슬라이드 34) |
|---|---|---|
| 서버 중지 후 이미 열린 대시보드 | `연결 오류: Failed to fetch`, `연결 끊김` 배지, 마지막 값(27.0℃)은 그대로 | 연결 실패: 응답 자체를 못 받음 |
| 서버 중지 후 새로고침 | Chrome `ERR_CONNECTION_REFUSED` | IP에는 도달했지만 5000번 포트에 LISTEN 중인 프로세스가 없음 |
| 서버 재시작 | 새로고침 없이 2초 안에 값 갱신, `연결 복구` + `최신` | — |

- 서버가 꺼진 동안에도 화면에는 마지막 값과 `OK`가 남아 있었다. `연결 끊김` 배지와 오류 메시지가 없으면 **오래된 값을 현재 값으로 착각**할 수 있다.
- 처음 구현에서는 복구 후에도 빨간 오류 메시지가 남아 있어, 응답을 다시 받으면 `연결 복구`로 바꾸도록 `dashboard.js`를 수정했다. JS는 브라우저에서 실행되므로 서버 재시작 없이 새로고침만으로 적용되었다(슬라이드 29).
- 최근 기록에서 18:16:57 다음 행이 18:17:18이었다. 이 약 20초 공백이 서버가 꺼져 있던 구간이다. 센서 워커가 Flask와 같은 프로세스에서 돌기 때문에 **웹 서버가 멈추면 측정·저장도 함께 멈춘다.** 운영에서는 측정 프로세스와 웹 서버를 분리하는 것을 고려해야 한다.

<img width="1500" height="800" alt="서버 연결 끊긴 화면" src="https://github.com/user-attachments/assets/ecd329a8-1482-4866-9ab3-93bd446c6a09" />

> 서버 중지 — 마지막 값은 남고 `연결 끊김` + `Failed to fetch`

<img width="1500" height="800" alt="연결 끊김" src="https://github.com/user-attachments/assets/e4d32eac-9024-48d0-a023-376cb29b9ed9" />

> 서버 중지 후 새로고침 — ERR_CONNECTION_REFUSED

<img width="698" height="509" alt="서버 종료" src="https://github.com/user-attachments/assets/00c617d4-abdb-43bb-acb5-55bfbbce46f7" />


> Ctrl+C 종료 — `workers stopped, LED off`로 정리 후 종료

| 수정 전 | 수정 후 |
|---|---|
|<img width="700" height="350" alt="다시 연결" src="https://github.com/user-attachments/assets/55fdf824-dacb-47ae-b3bd-21c10e79a651" /> |<img width="700" height="350" alt="연결복구 " src="https://github.com/user-attachments/assets/a0e1c62c-7bae-4868-803b-ed54b2b2c818" />|
| 값은 돌아왔지만 빨간 `연결 오류`가 남음 | `연결 복구` 표시 |

**② API 계약 시험 (`./api_check.sh`)**

| # | 요청 | 기대 | 실제 |
|---|---|---|---|
| 1 | `GET /health` | 200 | 200 ✅ |
| 2 | `GET /api/status` | 200 | 200 ✅ |
| 3 | `GET /api/readings?limit=5` | 200, 5행 | 200, 5행 ✅ |
| 4 | `GET /api/readings?limit=-1` | 200, 1행 (하한 보정) | 200, 1행 ✅ |
| 5 | `POST /api/mode {"mode":"MANUAL"}` | 200 | 200 ✅ |
| 6 | `POST /api/led {"state":"on"}` | 202 | 202 ✅ |
| 7 | `GET /api/status` (on 이후) | 200, `led_state: on` | 200 ✅ |
| 8 | `POST /api/led {"state":"off"}` | 202 | 202 ✅ |
| 9 | `{"state":"blink"}` | 400 `state must be on or off` | 400 ✅ |
| 10 | 깨진 JSON `{"state":` | 400 `request body must be JSON object` | 400 ✅ |
| 11 | `POST /api/mode {"mode":"AUTO"}` | 200 | 200 ✅ |
| 12 | AUTO에서 `{"state":"on"}` | 409 `manual mode required` | 409 ✅ |
| 13 | `GET /api/led` | 405 | 405 ✅ |
| 14 | `GET /api/nothing` | 404 | 404 ✅ |
| 15 | `POST /api/mode {"mode":"MANUAL"}` | 200 | 200 ✅ |

<img width="931" height="663" alt="서버 코드 정상으로 뜨는거 증명" src="https://github.com/user-attachments/assets/14b56b4c-6f2e-42b1-bb79-8cf4ab248d64" />

> `grep -E "^###|^HTTP|^\{\"error" evidence/api_check_*.txt` 요약 — 15건 모두 기대한 상태 코드

**③ AUTO 충돌과 자동 제어**
- 대시보드에서 AUTO를 누르면 LED 버튼이 비활성화된다(화면에서 차단). curl로 직접 보내도 409로 거부된다(서버에서 차단). 화면만 막으면 curl 같은 다른 클라이언트로 우회할 수 있으므로 **최종 검증은 서버가 한다.**
- 실내 온도가 26.9℃여서 `TEMP_THRESHOLD=27.5 python app.py`로 기준을 낮추고 AUTO로 전환했다. DHT22를 손으로 감싸 27.5℃를 넘기자 LED가 자동으로 켜지고, 마지막 명령이 `auto → on (applied)`로 바뀌었다. 손을 떼자 기준 아래에서 자동으로 꺼졌다.
```
18:23:38,708 INFO web: 10.163.214.198 GET /api/readings?limit=5 200 1.7ms
18:23:39,530 INFO device: LED command source=auto state=on -> applied
18:23:40,750 INFO web: 10.163.214.198 GET /api/status 200 0.5ms
```
- 브라우저 요청 없이 `source=auto` 명령이 적용되었다. 자동 규칙도 웹 명령과 **같은 제어 Queue와 LED 워커**를 거치므로 GPIO를 쓰는 곳은 여전히 하나다.

<img width="1535" height="815" alt="오토 모드 정상 작동" src="https://github.com/user-attachments/assets/c0a22776-1742-4b1e-ad6c-b7ca2ef4b296" />


> AUTO 모드 — LED 버튼 비활성화

<img width="658" height="189" alt="오토 모드로 온도에 반응 LED" src="https://github.com/user-attachments/assets/93d246a4-6dea-49f5-a011-24fad12f8cb8" />

> 온도 상승 → `source=auto state=on -> applied`

**④ 센서 실패율 관찰**
웹 서버를 붙인 뒤 DHT22 측정 실패(`Checksum did not validate`, `A full buffer was not returned`)가 더 자주 나타났다(18:03:01~18:03:21 5행 중 3행, 18:14:22 ~ 18:14:42 5행 중 3행이 ERROR).
- 7주차부터 DATA선에 **풀업 저항(4.7~10kΩ) 없이** 연결해 신호가 약하다.
- `use_pulseio=False`는 Python이 μs 단위 신호 타이밍을 직접 읽는다. 같은 프로세스의 Flask 스레드가 노트북·스마트폰의 폴링 요청(2초마다)을 처리하면서 센서 스레드의 타이밍을 방해했을 가능성이 있다.
- 실패는 `ERROR`와 원인으로 기록되고 0으로 바뀌지 않으며, 화면은 마지막 정상값과 `updated_at`으로 최신성을 보여 주어 기능에는 지장이 없었다. 개선하려면 10kΩ 풀업 저항을 추가하거나 센서 측정을 별도 프로세스로 분리한다.

### 8.5 요청 로그
```python
@app.after_request
def log_request(response):
    elapsed_ms = (monotonic() - g.started) * 1000
    log.info("%s %s %s %s %.1fms", request.remote_addr, request.method,
             request.full_path.rstrip("?"), response.status_code, elapsed_ms)
    return response
```
- 클라이언트 IP를 함께 남겨 Pi 자신·포트 포워딩(`127.0.0.1`), 노트북(`10.163.214.198`), 스마트폰(`10.163.214.65`)의 요청을 구분했다(7.2, 8.3 로그). 로그는 `logs/server.log`에도 저장된다.
- 대시보드를 열어 두면 2초마다 `GET /api/status 200`, `GET /api/readings?limit=5 200`이 반복되어 폴링이 로그로 확인된다.


## 9. API 계약
기본 주소: `http://<Pi IP>:5000` · 모든 API 응답은 `Content-Type: application/json`

| 메서드 | 경로 | 요청 | 성공 응답 | 실패 응답 |
|---|---|---|---|---|
| GET | `/health` | — | 200 `{"status":"ok","service":"embedded-web"}` | — |
| GET | `/api/status` | — | 200 상태 객체 (아래) | — |
| GET | `/api/readings` | 쿼리 `limit` (기본 20, 1~100으로 보정) | 200 기록 배열 (최신순) | — |
| POST | `/api/led` | `{"state":"on" \| "off"}` | 202 `{"accepted":true,"command":{...}}` | 400 입력 오류 · 409 AUTO 모드 · 503 Queue 가득 참 |
| POST | `/api/mode` | `{"mode":"AUTO" \| "MANUAL"}` | 200 `{"mode":"AUTO"}` | 400 입력 오류 |
| GET | `/` | — | 200 대시보드 HTML | — |
| * | 없는 경로 / 메서드 | — | — | 404 `{"error":"not found"}` · 405 `{"error":"method not allowed"}` |

**상태 객체 (`GET /api/status`)**
| 필드 | 타입 | 단위·규칙 |
|---|---|---|
| `temperature` | number \| null | ℃, 소수 1자리. 측정 전 `null`, 실패 시 마지막 정상값 유지 |
| `humidity` | number \| null | %RH, 소수 1자리 |
| `sensor_status` | string | `INIT` / `OK` / `ERROR` |
| `error_message` | string \| null | 센서 오류 원인 |
| `updated_at` | string \| null | 마지막 **정상** 측정 시각 (ISO 8601, `+09:00`) |
| `checked_at` | string \| null | 마지막 측정 **시도** 시각 |
| `led_state` | string | `on` / `off` — 워커가 GPIO에 실제 적용한 값 |
| `mode` | string | `AUTO` / `MANUAL` |
| `last_command` | object \| null | `{source, state, result, at}` — `result`: `applied` / `rejected (mode=...)` |

**기록 객체 (`GET /api/readings`)**
| 필드 | 타입 | 규칙 |
|---|---|---|
| `timestamp` | string | ISO 8601, `+09:00` |
| `temperature`, `humidity` | number \| null | 측정 실패 행은 `null` (10주차 규칙 유지) |
| `status` | string | `OK` / `ERROR` |

**오류 응답 형식**: 항상 `{"error": "<원인>"}`


## 10. 설계 시 고려한 점
| 항목 | 내용 |
|---|---|
| 핀 충돌 해결 | 슬라이드의 LED GPIO17은 DHT22와 겹쳐 GPIO27로 변경 |
| `limit` 하한 | 슬라이드 코드는 상한만 제한한다. SQLite는 `LIMIT -1`을 "제한 없음"으로 처리하므로 `?limit=-1`이면 전체 행이 반환된다 → `max(1, ...)`로 하한 추가 (`api_check.sh` 4번에서 1행 반환 확인) |
| 깨진 JSON | `get_json(silent=True)`가 `None`이거나 객체가 아니면 400으로 명시 |
| 202와 실제 상태 분리 | 응답은 접수만 알리고, 화면의 `LED(실제)`는 워커가 적용한 `led_state`를 표시 |
| 단일 GPIO·DB 작성자 | GPIO는 LED 워커, DB는 DB 저장 워커만 쓰고 웹 요청은 Queue에 넣기만 함 |
| 접수 후 모드 변경 | 워커가 처리 직전 모드를 다시 확인해 AUTO 전환 후 남은 수동 명령을 거부 |
| 화면·서버 이중 차단 | AUTO에서 버튼 비활성화 + 서버 409. 서버 검증이 최종 기준 |
| 센서 실패 표시 | 실패를 0으로 바꾸지 않고, 마지막 정상값 + `ERROR` + `updated_at`으로 최신성 판단 |
| 연결 상태 표시 | 폴링 실패 시 `연결 끊김`, 복구 시 `연결 복구` (실습 중 발견해 수정) |
| 오류도 JSON | 404·405·500도 HTML이 아닌 JSON으로 반환해 `fetch`에서 일관되게 처리 |
| 종료 처리 | Ctrl+C 시 워커 정지, LED OFF, 센서·GPIO 반환 |

## 11. 결론 (1차시 형성평가 · 2차시 검증)

**1. IP 주소와 포트 번호는 각각 무엇을 식별하는가?**
IP는 네트워크 안의 **컴퓨터**를, 포트는 그 컴퓨터 안에서 요청을 받을 **프로세스**를 식별한다. 이번 실습에서 `10.163.214.86`은 Raspberry Pi를, `5000`은 Flask 서버를 가리켰다. 서버를 끄자 ping(IP)은 그대로 됐지만 브라우저는 `ERR_CONNECTION_REFUSED`(포트에 프로세스 없음)를 보여, 두 주소가 서로 다른 대상을 식별한다는 것을 확인했다.

**2. `GET /api/status`의 요청과 응답에는 무엇이 들어 있는가?**
요청에는 메서드 `GET`, 경로 `/api/status`, `Host` 등 헤더가 들어 있다 (본문 없음). 응답에는 상태 줄 `HTTP/1.1 200 OK`, `Server`·`Date`·`Content-Type: application/json`·`Content-Length` 헤더, 그리고 온도·습도·센서 상태·LED·모드·시각이 담긴 JSON 본문이 들어 있다.

**3. 200·202·400·500은 어떤 상황인가?**
200은 조회 성공, 202는 LED 명령이 Queue에 **접수**된 상태(적용은 워커가 나중에), 400은 `state` 값이 틀리거나 JSON이 깨진 잘못된 입력, 500은 서버 처리 중 예외다. 이번 실습은 추가로 409(AUTO 모드 충돌), 503(Queue 포화), 404·405(없는 경로·메서드)를 구분해 반환했다.

**4. API·화면·장치는 서로 일치했는가?** (슬라이드 38)
| 관점 | 확인 내용 | 결과 |
|---|---|---|
| API | curl 상태 코드·JSON 필드, `/api/readings` 5행 = SQLite 최신 5행 | 일치 |
| 화면 | 값·단위·상태·갱신 시각·오류/복구 메시지, 노트북과 스마트폰 동일 표시 | 일치 |
| 장치 | 202 접수 로그 → 워커 `applied` 로그 → 실제 LED → `led_state` | 일치 |

웹 연결은 화면을 붙이는 일이 아니라, 장치의 상태와 명령을 **검증 가능한 HTTP 계약**으로 공개하고 실패와 권한의 경계를 세우는 일이다. 이번 실습에서도 서버 중지, 센서 실패, 모드 충돌처럼 정상 경로가 아닌 상황에서 화면·로그·상태 코드가 각각 무엇을 보여 주는지가 시스템을 믿을 수 있게 만드는 근거였다.

<details>
<summary>api_check 전체 출력 (클릭해서 펼치기)</summary>

```
(cat evidence/api_check_*.txt 내용을 그대로 붙여넣기)
```
</details>
