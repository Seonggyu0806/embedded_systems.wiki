# 10주차 실습 보고서 — 센서 데이터 저장: CSV에서 SQLite와 자동 리포트까지

## 1. 실습 목표
- 시간과 상태가 포함된 센서 레코드를 설계한다.
- CSV와 SQLite에 측정값을 안전하게 저장·조회한다.
- 기간 통계와 자동 리포트를 생성하고, CSV·DB·리포트 결과가 서로 일치하는지 검증한다.

## 2. 실습 환경
| 항목 | 내용 |
|---|---|
| 보드 | Raspberry Pi 4 (접속: SSH `seongq@sq.local`, VS Code Remote-SSH) |
| 센서 | AM2302(DHT22) 온·습도 센서 |
| 기타 | 암-암 점퍼선 3개 |
| 언어 | Python 3.13 (가상환경 `10week/.venv`) |
| 라이브러리 | `adafruit-circuitpython-dht` / 표준 라이브러리 `csv`, `sqlite3`, `zoneinfo`, `queue`, `threading` |
| 저장 파일 | `environment.csv`, `sensors.db`, `reports/report_2026-11-03.html`, `daily_export.csv` |

## 3. 이론 정리

### 3.1 왜 저장하는가
| 관점 | 설명 |
|---|---|
| 현재 상태 | 화면에 보이는 값은 지금 상태만 알려 준다. |
| 변화 추적 | 기록이 있어야 상승·하락·반복 패턴을 찾을 수 있다. |
| 증거와 재현 | 오류 시점의 값과 상태를 남겨야 원인을 재현할 수 있다. |

<img width="800" height="450" alt="임베디드시스템_DB_한글주석_최종 pptx" src="https://github.com/user-attachments/assets/7e3f758d-8cce-4f29-a7c8-b9605a44851f" />

>센서 데이터 처리 흐름** (센서 측정 → 검증 → 타임스탬프 → 이중 저장 → 통계·리포트)

센서 값은 바로 저장되지 않고 여러 단계를 거쳐야 "분석 가능한 기록"이 된다.

| 단계 | 하는 일 | 이번 실습의 구현 |
|---|---|---|
| ① 센서 측정 | DHT22가 온도·습도를 측정 | DHT22, DATA = GPIO17 |
| ② 데이터 획득 | Raspberry Pi가 주기적으로 센서를 읽음 | `csv_logger.py`, 5초 주기 |
| ③ 검증 | 값 존재 여부, 온도 -40~80℃, 습도 0~100% 범위, 센서 오류 확인 | `validate()`, 실패 시 `status=ERROR` |
| ④ 타임스탬프 | Asia/Seoul 타임존이 포함된 측정 시각 부여 | `now_text()` → `2026-11-03T14:40:19+09:00` |
| ⑤ 이중 저장 | 공유·백업이 쉬운 CSV와 조회·무결성에 강한 SQLite에 모두 저장 | `environment.csv`, `sensors.db` |
| ⑥ 통계·리포트 | 평균·최소·최대·개수를 계산해 리포트로 출력 | `query.py`, `report.py` → `report_2026-11-03.html` |

그림의 CSV는 날짜별 파일(`data_2026-07-25.csv`)로 나누어 저장하지만, 이번 실습은 측정 기간이 짧아 `environment.csv` 하나에 저장했다. 장기간 기록할 때는 날짜별로 파일을 나누면 파일 하나가 계속 커지는 것을 막고 백업·삭제 단위를 정하기 쉽다.

### 3.2 레코드 설계 (스키마)
측정값만 저장하면 언제·어디서 측정했는지, 정상인지 알 수 없다. 하나의 레코드에 **값·맥락·품질**을 함께 담았다.

| 필드 | 분류 | 타입 | 예시 | 설명 |
|---|---|---|---|---|
| `timestamp` | 맥락 | TEXT | `2026-11-03T14:40:19+09:00` | 타임존 포함 ISO 8601 측정 시각 |
| `temperature` | 값 | REAL | `23.8` | 온도(℃), 실패 시 빈 칸/NULL |
| `humidity` | 값 | REAL | `49.7` | 상대습도(%), 실패 시 빈 칸/NULL |
| `status` | 품질 | TEXT | `OK` / `ERROR` | 정상·오류 구분 |
| `device_id` | 맥락 | TEXT | `rpi-01` | 측정 장치 식별자 |
| `error_message` | 품질 | TEXT | `Checksum did not validate. Try again.` | 오류 원인, 정상이면 비움 |

**스키마 규칙**
- **일관된 필드**: 모든 행이 같은 이름과 순서로 저장된다.
- **일관된 단위**: 온도는 ℃, 습도는 %로 고정한다.
- **일관된 결측값**: 측정 실패를 0으로 저장하지 않고 `status=ERROR`와 빈 칸(NULL)으로 표현한다. 0℃는 실제로 가능한 온도이므로 0으로 저장하면 실패와 정상값을 구분할 수 없고, 평균 같은 통계도 왜곡된다.

### 3.3 타임존이 포함된 시간
```python
KST = ZoneInfo("Asia/Seoul")
datetime.now(KST).isoformat(timespec="seconds")   # 2026-11-03T14:40:19+09:00
```
- `+09:00`은 UTC와의 차이로, 다른 지역·서버의 데이터와 합쳐도 시각이 어긋나지 않는다.
- 같은 타임존·형식이면 문자열 비교만으로 시간순 정렬과 기간 조회가 가능하다.

### 3.4 측정 주기
| 너무 짧음 | 너무 김 | 선택 기준 |
|---|---|---|
| 중복 값·저장장치 쓰기 증가, 센서 사양 위반 가능 | 급격한 변화나 짧은 오류 구간을 놓침 | 센서 응답 시간, 변화 속도, 보존 기간, 분석 목적 |

DHT22는 약 2초보다 빠르게 읽으면 실패할 수 있고, 실내 온·습도는 천천히 변하므로 **5초**로 설정했다.

### 3.5 CSV와 SQLite 비교
| 구분 | CSV | SQLite |
|---|---|---|
| 구조 | 쉼표로 구분된 텍스트 행 | 타입이 있는 테이블과 스키마 |
| 검색 | 파일을 앞에서부터 읽으며 필터링 | SQL로 필터·정렬·집계·기간 조회 |
| 동시 접근 | 여러 스레드가 쓰면 행이 섞일 수 있음 | 트랜잭션과 잠금으로 안전 |
| 구조 변경 | 열·타입 규칙을 파일이 강제하지 않음 | `NOT NULL` 등 제약을 DB가 강제 |
| 적합한 상황 | 빠른 실험, 공유, 내보내기 | 장기 운영, 통계·분석, 대시보드 |

<img width="800" height="450" alt="임베디드시스템_DB_한글주석_최종1 pptx" src="https://github.com/user-attachments/assets/76557e0a-2bf6-4736-9662-6be1bedc38a3" />

>CSV와 SQLite 비교**

- **CSV**는 쉼표로 구분된 텍스트라서 사람이 바로 열어 보고, 다른 도구로 공유·내보내기 쉽다. 하지만 "특정 시간대의 평균"을 구하려면 파일을 처음부터 읽으며 직접 계산해야 한다.
- **SQLite**는 열마다 타입이 있는 테이블에 저장하고, 그림의 예시 쿼리처럼 `WHERE`로 기간을 거르고 `GROUP BY`·`AVG()`로 시간대별 평균을 SQL 한 번에 계산한다.
- 그림 아래쪽처럼 **빠른 실험·공유에는 CSV, 검색·통계·장기 운영에는 SQLite**를 선택한다. 이번 실습은 두 형식에 같은 레코드를 저장해 각각의 장점을 모두 활용하고, 두 결과가 일치하는지 교차 검증했다.

SQLite는 서버 없이 `sensors.db` 파일 하나로 동작하는 관계형 데이터베이스로, 이동·백업이 쉽다.

### 3.6 SQLite 사용 절차와 트랜잭션
연결 → 테이블 생성 → 삽입 → 조회 → 집계 순서로 사용한다.
- **매개변수 INSERT**: 값을 SQL 문자열에 직접 이어 붙이지 않고 `?` 자리에 바인딩한다. 따옴표 등으로 SQL이 깨지거나 조작되는 것을 막고, Python `None`이 SQL `NULL`로 저장된다.
- **트랜잭션**: `with conn:` 블록은 성공하면 commit, 예외가 나면 rollback해 저장 중 오류가 나도 일부만 저장되는 상태를 막는다.

<img width="800" height="450" alt="임베디드시스템_DB_한글주석_최종2 pptx" src="https://github.com/user-attachments/assets/52cf1d1f-6e1a-4b61-8dd9-7c6333fb2a4b" />

>SQLite 처리 절차와 트랜잭션**

| 단계 | 코드 | 이번 실습 |
|---|---|---|
| ① 연결 | `sqlite3.connect("sensors.db")` | 파일이 없으면 새로 생성 |
| ② 테이블 생성 | `CREATE TABLE IF NOT EXISTS readings (...)` | 이미 있으면 다시 만들지 않음 |
| ③ 삽입 | `INSERT ... VALUES (?, ?, ...)` | `csv_to_sqlite.py`, 매개변수 바인딩 |
| ④ 조회 | `ORDER BY timestamp DESC LIMIT 1`, 기간 조회 | `query.py` 최신 기록·오늘 기록 |
| ⑤ 집계 | `AVG`, `MIN`, `MAX`, `COUNT` | `query.py`, `report.py` 오늘 통계 |
| 트랜잭션 | 성공 → `commit()`, 예외 → `rollback()` | `with conn:` 블록으로 자동 처리 |

그림과 이번 구현은 두 군데가 다르다.
- **NULL 허용**: 그림의 테이블은 `temperature REAL NOT NULL`이지만, 이번 실습은 측정 실패를 0이 아닌 NULL로 저장하기 위해 온도·습도 열에 NULL을 허용했다. 대신 `status`, `timestamp`, `device_id`는 `NOT NULL`로 두었다.
- **기간 경계**: 그림은 `BETWEEN ? AND ?`를 쓰지만 `BETWEEN`은 끝 시각도 포함하므로, 하루 단위로 나눌 때 자정 데이터가 두 날짜에 모두 포함될 수 있다. 이번 실습은 `timestamp >= ? AND timestamp < ?`로 끝 시각을 제외해 날짜 경계가 겹치지 않게 했다.

### 3.7 Queue와 DB 저장 스레드
여러 스레드가 같은 SQLite 연결에 직접 동시에 쓰면 잠금 충돌이나 손상이 생길 수 있다. 생산자는 레코드를 **Queue**(스레드 안전 FIFO)에 넣고, **DB 저장 스레드 1개**만 꺼내서 INSERT한다. 작업이 끝나면 `None`을 종료 신호로 넣어, 저장 스레드가 남은 레코드를 모두 처리한 뒤 연결을 닫게 한다.

<img width="800" height="450" alt="임베디드시스템_DB_한글주석_최종4 pptx" src="https://github.com/user-attachments/assets/9abbcf7c-7350-4a72-a093-ff497e9cb315" />

> Queue와 DB 저장 스레드 구조**

| 구성 | 역할 | 이번 실습 (`csv_to_sqlite.py`) |
|---|---|---|
| 생산자 스레드 | timestamp가 포함된 레코드를 만들어 Queue에 넣음 | 메인 스레드가 CSV를 한 줄씩 읽어 `records.put()` |
| Queue | 스레드 안전 FIFO 버퍼. 가득 차면 생산자가 대기해 속도를 맞춤 | `Queue(maxsize=200)` |
| DB 저장 스레드 1개 | Queue에서 꺼내 INSERT·commit | `db_writer()` |
| 안전 종료 | `None` 수신 → 남은 항목 처리 → 연결 닫기 | `records.put(None)` → `writer.join()` → `conn.close()` |

그림 오른쪽의 **"직접 동시 쓰기 금지"**처럼 센서·GPIO·시스템 상태 스레드가 각자 같은 DB에 바로 쓰면 잠금 충돌이나 데이터 손상이 생길 수 있다. 생산자가 몇 개로 늘어나도 DB에 쓰는 곳은 한 곳으로 모으는 것이 핵심이다. 이번 실습의 생산자는 하나지만, 같은 구조라서 나중에 센서 수집 스레드나 이벤트 스레드를 추가해도 저장 코드를 바꿀 필요가 없다.

### 3.8 자동 리포트

<img width="800" height="450" alt="임베디드시스템_DB_한글주석_최종3 pptx" src="https://github.com/user-attachments/assets/fee84d3d-9245-405b-bcef-77529378b3e7" />

>  자동 리포트 흐름** (SQLite → 기간 SQL → 정제·집계 → 통계 카드 → 차트 → HTML·CSV → 브라우저)

자동 리포트는 **조회 → 집계 → 시각화 → 내보내기**를 하나로 연결해, 사람이 매번 DB를 열지 않아도 결과를 확인할 수 있게 한다.

| 단계 | 그림 | 이번 실습 (`report.py`) |
|---|---|---|
| 기간 조회 | 시간 범위 SQL 쿼리 | 오늘 00:00 ~ 내일 00:00(KST)의 정상 기록 |
| 정제·집계 | 오류 제외, 통계 계산 | `WHERE status = 'OK'`, `AVG/MIN/MAX/COUNT` + 오류 건수 |
| 통계 카드 | 평균 온도·습도, 최솟값·최댓값, 측정 수, 오류 수 | HTML 목록으로 평균 24.3℃, 23.8/24.6℃, 53.6%, 정상 25건·오류 5건 |
| 시계열 차트 | 온도·습도 그래프 | 이번 실습에서는 구현하지 않음 (다음 주 웹 대시보드에서 확장) |
| 리포트·내보내기 | HTML 보고서, CSV 내보내기 | `reports/report_2026-11-03.html`, `daily_export.csv` |
| 자동 실행 | 매일 1회 실행 (예: 00:10) | 이번 실습은 직접 실행. `cron`에 등록하면 매일 자동 생성 가능 |

통계 카드의 **측정 수와 오류 수**는 통계가 얼마나 믿을 만한지 판단하는 근거다. 평균만 보면 급격한 순간 변화가 가려지므로 최솟값·최댓값과 데이터 개수를 함께 표시했다.

## 4. 회로 구성

<img width="800" height="600" alt="week10_wiring" src="https://github.com/user-attachments/assets/c7021408-e9a3-4d3e-ae19-ebbbf62998ec" />

>DHT22 배선도

| DHT22 | Raspberry Pi | 선 |
|---|---|---|
| VCC | 17번 (3.3V) | 암-암 |
| DATA | 11번 (BCM GPIO17) | 암-암 |
| GND | 9번 (GND) | 암-암 |

- 7주차와 같은 직접 연결 방식이며 브레드보드는 사용하지 않았다.
- 코드의 `board.D17`은 BCM GPIO17 = 물리 11번 핀이다.
- 센서는 격자면이 앞을 보게 놓고 왼쪽부터 1~4번이며, 3번(NC)은 사용하지 않는다.

<img width="500" height="1000" alt="실제 배선도" src="https://github.com/user-attachments/assets/48df88a3-c155-47f4-8cfa-5f90784e6b3c" />


>(실제 배선 사진)

## 5. 개발 환경 구축
```bash
cd ~/embedded_systems
mkdir 10week && cd 10week
python3 -m venv .venv
source .venv/bin/activate
pip install adafruit-circuitpython-dht
pip freeze > requirements.txt
```
- `csv`, `sqlite3`, `zoneinfo`, `queue`, `threading`은 Python 표준 라이브러리라 별도 설치가 필요 없다.
- `.venv`는 `.gitignore`로 제외하고 `requirements.txt`로 환경을 기록했다.

## 6. 실습 구성
수업 흐름에 맞춰 1차시(CSV)와 2차시(SQLite·통계·리포트)를 별도 파일로 나눴다.

| 차시 | 파일 | 미션 | 슬라이드 |
|---|---|---|---|
| 1차시 | `csv_logger.py` | 미션 1·2: 5초마다 측정해 CSV에 30건 이상 축적 | 9, 12~14쪽 |
| 1차시 | `check_csv.py` | 확인: 헤더 1개·시간 순서·열 개수·오류 원인 검증 | 15, 18쪽 |
| 2차시 | `csv_to_sqlite.py` | 미션 A: CSV와 같은 레코드를 SQLite에 저장 | 23~25, 34~35쪽 |
| 2차시 | `query.py` | 미션 B: 최신값·오늘 기간·평균/최소/최대/개수 조회 | 26~28쪽 |
| 2차시 | `report.py` | 미션 C: HTML 리포트·CSV 내보내기·행 수 비교 | 31~33쪽 |

**실행 순서**
```bash
cd ~/embedded_systems/10week
source .venv/bin/activate
python csv_logger.py      # 1차시 미션 1·2
python check_csv.py       # 1차시 확인
python csv_to_sqlite.py   # 2차시 미션 A
python query.py           # 2차시 미션 B
python report.py          # 2차시 미션 C
```

## 7. 1차시 — 기록 설계와 CSV

### 7.1 코드 (`csv_logger.py`)
**검증과 레코드 생성**
```python
def validate(t, h):
    """값 존재 여부와 허용 범위 검사. 통과하면 소수 1자리로 반올림"""
    if t is None or h is None:
        raise ValueError("missing value")
    if not (-40.0 <= t <= 80.0):
        raise ValueError("temperature range")
    if not (0.0 <= h <= 100.0):
        raise ValueError("humidity range")
    return round(t, 1), round(h, 1)


def read_record(sensor):
    """센서를 한 번 읽어 스키마에 맞는 레코드(dict)를 만든다"""
    timestamp = now_text()
    try:
        t, h = validate(sensor.temperature, sensor.humidity)
        status, error = "OK", None
    except (RuntimeError, ValueError) as exc:
        t, h = None, None             # 실패를 0으로 저장하지 않음
        status, error = "ERROR", str(exc)
    return {"timestamp": timestamp, "temperature": t, "humidity": h,
            "status": status, "device_id": DEVICE_ID, "error_message": error}
```
**CSV 저장**
```python
def ensure_csv_header():
    """파일이 처음 생성될 때만 헤더를 기록"""
    new_file = not CSV_PATH.exists()
    with CSV_PATH.open("a", newline="", encoding="utf-8") as file:
        if new_file:
            csv.writer(file).writerow(FIELDS)


def append_csv(record):
    """레코드 한 건을 헤더와 같은 열 순서로 추가 (None은 빈 칸)"""
    with CSV_PATH.open("a", newline="", encoding="utf-8") as file:
        csv.writer(file).writerow([record[f] for f in FIELDS])
        file.flush()
```
**5초 주기 유지**
```python
started = time.monotonic()
record = read_record(sensor)
append_csv(record)
...
time.sleep(max(0.0, INTERVAL - (time.monotonic() - started)))
```

| 요소 | 설명 |
|---|---|
| `"a"` 모드 | 기존 내용을 보존하고 끝에 추가. 다시 실행해도 데이터가 이어서 쌓임 |
| 헤더 1회 기록 | 파일이 없을 때만 헤더를 써서 재실행해도 헤더가 중복되지 않음 |
| `newline=""` | CSV 모듈이 줄바꿈을 직접 처리하게 해 빈 줄이 끼지 않게 함 |
| `file.flush()` | Python 버퍼를 OS로 넘겨 중간에 종료돼도 기록이 남게 함 |
| 오류 레코드 | 측정값은 `None`(CSV 빈 칸), `status=ERROR`, 원인은 `error_message`에 저장 |
| 주기 보정 | 센서 읽기·저장에 걸린 시간을 빼고 대기해 실제 간격을 5초로 유지 |
| `finally: sensor.exit()` | Ctrl+C로 중단해도 센서 자원 정리 |

### 7.2 실행 결과 (미션 1·2)
측정 중간에 DATA 선을 잠시 분리해 오류 레코드도 함께 기록되게 했다. 30건을 채운 뒤 Ctrl+C로 종료했다.

<img width="800" height="400" alt="KakaoTalk_20261103_150242556_05" src="https://github.com/user-attachments/assets/08af9ba0-ccc4-474b-8984-0b77b7f908d6" />


>(`python csv_logger.py` 실행 결과 캡처)

```
25 2026-11-03T14:42:14+09:00 | OK    | 24.6 C | 49.7 %
26 2026-11-03T14:42:19+09:00 | OK    | 24.6 C | 49.5 %
27 2026-11-03T14:42:24+09:00 | OK    | 24.6 C | 49.4 %
28 2026-11-03T14:42:29+09:00 | OK    | 24.6 C | 49.1 %
29 2026-11-03T14:42:34+09:00 | OK    | 24.6 C | 49.0 %
30 2026-11-03T14:42:39+09:00 | OK    | 24.6 C | 49.1 %
^C
사용자 종료 (Ctrl+C)

결과: OK 25건 / ERROR 5건 (총 30건)
```

**저장된 CSV (`head -5 environment.csv`)**
```
timestamp,temperature,humidity,status,device_id,error_message
2026-11-03T14:40:14+09:00,,,ERROR,rpi-01,Checksum did not validate. Try again.
2026-11-03T14:40:19+09:00,23.8,49.7,OK,rpi-01,
2026-11-03T14:40:24+09:00,23.8,49.7,OK,rpi-01,
2026-11-03T14:40:29+09:00,23.8,49.6,OK,rpi-01,
```
- 정상 행과 오류 행이 **같은 6개 열 구조**로 저장되었다.
- 오류 행은 온도·습도가 빈 칸이고, 원인이 마지막 열에 남았다.
- 시각이 14:40:14 → 19 → 24 → 29로 정확히 5초 간격이며 `+09:00` 타임존이 포함되어 있다.

### 7.3 CSV 검증 (1차시 확인)
`check_csv.py`로 슬라이드 18쪽의 확인 항목(헤더 1개·시간 순서·열 개수·오류 원인)과 결측값 규칙을 자동으로 점검했다.

<img width="800" height="400" alt="KakaoTalk_20261103_150242556_06" src="https://github.com/user-attachments/assets/c4d99546-6c0e-42b4-8b26-98469e765fbf" />

> (`python check_csv.py` 실행 결과 캡처)

```
전체 레코드: 30건 (OK 25 / ERROR 5)
헤더 수: 1
열 개수: 모두 6개
기간: 2026-11-03T14:40:14+09:00 ~ 2026-11-03T14:42:39+09:00
오류 원인: {'Checksum did not validate. Try again.': 3, 'DHT sensor not found, check wiring': 2}
30건 이상: 통과

검사 결과: 모두 통과
```

| 검사 항목 | 결과 |
|---|---|
| 헤더 | 첫 줄에 1번만 존재 |
| 열 개수 | 모든 행 6개 |
| 시간 순서 | 역순 없음, 모든 행에 타임존 포함 |
| 상태 규칙 | OK 행은 값 있음·원인 없음, ERROR 행은 값 없음·원인 있음 |
| 레코드 수 | 30건 (미션 2 기준 30건 이상) |

**오류 원인 분석**
| 원인 | 건수 | 의미 |
|---|---|---|
| `Checksum did not validate` | 3 | 데이터는 받았지만 체크섬이 맞지 않음 → 전송 중 비트 오류 |
| `DHT sensor not found, check wiring` | 2 | DATA 선을 분리했을 때 센서 응답이 없음 |

DATA 선 분리로 생긴 오류가 원인과 함께 기록되어, 나중에 로그만 보고도 "배선 문제였다"는 것을 재현·판단할 수 있다.

## 8. 2차시 — SQLite·통계·리포트

### 8.1 미션 A: CSV → SQLite (`csv_to_sqlite.py`)
**테이블 생성**
```sql
CREATE TABLE IF NOT EXISTS readings (
    id INTEGER PRIMARY KEY AUTOINCREMENT,  -- 고유 번호
    timestamp TEXT NOT NULL,               -- 측정 시각
    temperature REAL,                      -- 온도 (실패 시 NULL)
    humidity REAL,                         -- 습도 (실패 시 NULL)
    status TEXT NOT NULL,                  -- OK / ERROR
    device_id TEXT NOT NULL,               -- 장치 식별자
    error_message TEXT                     -- 오류 원인
)
```
**매개변수 INSERT와 트랜잭션**
```python
INSERT_SQL = """
INSERT INTO readings (
    timestamp, temperature, humidity,
    status, device_id, error_message
) VALUES (?, ?, ?, ?, ?, ?)
"""

def insert_record(conn, record):
    try:
        with conn:      # 성공 시 commit, 예외 시 rollback
            conn.execute(INSERT_SQL, tuple(record[f] for f in FIELDS))
    except sqlite3.Error as exc:
        print("DB 저장 실패:", exc)
        raise
```
**Queue와 DB 저장 스레드**
```python
records = Queue(maxsize=200)

def db_writer():
    conn = sqlite3.connect(DB_PATH)
    create_table(conn)
    with conn:
        conn.execute("DELETE FROM readings")   # 재실행 시 중복 방지
    try:
        while True:
            record = records.get()
            try:
                if record is None:      # 종료 신호
                    break
                insert_record(conn, record)
            finally:
                records.task_done()
    finally:
        conn.close()

# main: 저장 스레드 시작 → CSV를 한 줄씩 읽어 put → put(None) → join
```
**CSV 문자열 → DB 타입 변환**
```python
"temperature": float(row["temperature"]) if row["temperature"] else None,
"error_message": row["error_message"] or None,
```

| 요소 | 설명 |
|---|---|
| `NOT NULL` | 시각·상태·장치는 반드시 있어야 하므로 DB가 강제 |
| 온도·습도 NULL 허용 | 측정 실패를 0이 아닌 NULL로 저장하기 위함 |
| 빈 칸 → `None` | CSV의 빈 칸을 SQL `NULL`로 변환 |
| 저장 스레드 1개 | 메인 스레드(생산자)는 Queue에 넣기만 하고 DB 쓰기는 한 스레드가 전담 |
| `put(None)` 후 `join()` | 남은 레코드를 모두 저장한 뒤 연결을 닫고 종료 |
| `DELETE FROM readings` | CSV가 기준 데이터이므로 다시 실행하면 DB를 CSV와 똑같이 다시 맞춤 |

<img width="800" height="400" alt="KakaoTalk_20261103_150242556_07" src="https://github.com/user-attachments/assets/778d261b-c941-450d-a1b4-cb687d75397f" />


> (`python csv_to_sqlite.py` 실행 결과 캡처)

```
CSV 레코드: 30건
DB 저장   : 30건 (OK 25 / ERROR 5)
DB COUNT  : 30건 -> 일치
DB: /home/seongq/embedded_systems/10week/sensors.db
```
CSV 30건이 OK·ERROR 구성까지 그대로 SQLite에 저장되었다.

### 8.2 미션 B: 조회와 통계 (`query.py`)
**최신 기록**
```sql
SELECT timestamp, temperature, humidity, status, error_message
FROM readings
ORDER BY timestamp DESC, id DESC
LIMIT 1
```
**오늘 기간 조회와 통계**
```python
today = datetime.now(KST).replace(hour=0, minute=0, second=0, microsecond=0)
start_ts = today.isoformat(timespec="seconds")                       # 오늘 00:00 (포함)
end_ts = (today + timedelta(days=1)).isoformat(timespec="seconds")   # 내일 00:00 (제외)
```
```sql
SELECT AVG(temperature), MIN(temperature), MAX(temperature),
       AVG(humidity), COUNT(*)
FROM readings
WHERE status = 'OK'
  AND timestamp >= ?
  AND timestamp < ?
```

| 요소 | 설명 |
|---|---|
| `ORDER BY timestamp DESC, id DESC` | 시각 내림차순. 같은 시각이면 나중에 저장된 행을 우선 |
| `[시작, 끝)` 구간 | 시작은 포함, 끝은 제외해 날짜 경계가 겹치지 않음 |
| 기간을 `?`로 전달 | 기간 조회도 매개변수로 처리 |
| `WHERE status = 'OK'` | 통계는 정상 데이터만으로 계산 |
| `AVG` | NULL은 자동으로 제외 |

<img width="800" height="400" alt="KakaoTalk_20261103_150242556_04" src="https://github.com/user-attachments/assets/7a7d3d4d-b4ef-4038-88b1-b2cf42ef0c4c" />


> (`python query.py` 실행 결과 캡처)

```
[전체] 30건 (OK 25 / ERROR 5)

[최신 기록] ('2026-11-03T14:42:39+09:00', 24.6, 49.1, 'OK', None)
[최신 정상] ('2026-11-03T14:42:39+09:00', 24.6, 49.1)

[오늘 정상 기록] 2026-11-03T00:00:00+09:00 ~ 2026-11-04T00:00:00+09:00 : 25건
   ('2026-11-03T14:40:19+09:00', 23.8, 49.7)
   ('2026-11-03T14:40:24+09:00', 23.8, 49.7)
   ('2026-11-03T14:40:29+09:00', 23.8, 49.6)
   ('2026-11-03T14:40:34+09:00', 23.8, 49.7)
   ('2026-11-03T14:40:44+09:00', 23.8, 56.1)
   ... 외 20건

[오늘 통계]
  평균 온도: 24.3 C
  최저/최고: 23.8 / 24.6 C
  평균 습도: 53.6 %
  정상 25건 / 오류 5건
```
- 최신 기록은 측정을 종료한 마지막 시각(14:42:39)과 일치한다.
- 오늘 정상 기록에서 14:40:39가 빠진 것은 그 시각이 오류 행이기 때문이다. `WHERE status = 'OK'`로 오류 행이 제외되었음을 확인할 수 있다.

**통계 해석**
| 항목 | 값 | 해석 |
|---|---|---|
| 평균 온도 | 24.3 ℃ | 실내 온도로 타당한 값 |
| 최저/최고 | 23.8 / 24.6 ℃ | 약 2분 25초 동안 0.8℃ 상승. 범위 안의 완만한 변화 |
| 평균 습도 | 53.6 % | 실내 습도로 타당한 값 |
| 개수 | 정상 25 / 오류 5 | 오류율 약 17%. 이 중 2건은 의도적으로 선을 분리한 결과 |

평균은 전체 경향만 보여 주므로 최솟값·최댓값과 데이터 개수를 함께 봐야 한다. 이번 통계는 약 2분 25초 동안의 25건으로 계산한 값이라, 하루 전체의 대표값으로 쓰기에는 기록이 짧다.

### 8.3 미션 C: 리포트·내보내기·교차 검증 (`report.py`)
**HTML 리포트**
```python
def fmt(value):
    """정상 0건이면 None이므로 .1f 대신 '-' 표시"""
    return "-" if value is None else f"{value:.1f}"

REPORT_DIR.mkdir(exist_ok=True)
report_path = REPORT_DIR / f"report_{day}.html"
report_path.write_text(build_report(day, stats, errors), encoding="utf-8")
```
**CSV 내보내기**
```python
with EXPORT_PATH.open("w", newline="", encoding="utf-8") as file:
    writer = csv.writer(file)
    writer.writerow(["timestamp", "temperature", "humidity"])
    writer.writerows(rows)      # 오늘 정상 기록 조회 결과
```
**교차 검증**
원본 CSV를 다시 읽어 DB COUNT, 리포트 수치, 내보내기 행 수와 비교한다.

| 요소 | 설명 |
|---|---|
| 날짜별 파일명 | `report_2026-11-03.html`. 같은 날 다시 실행하면 덮어씀 |
| `fmt()` | 정상 기록이 0건이면 통계가 `None`이라 `.1f`에서 오류가 나므로 `-`로 표시 |
| 내보내기 `"w"` 모드 | 실행할 때마다 새로 만들어 이전 결과와 섞이지 않음 |

<img width="800" height="400" alt="KakaoTalk_20261103_150242556" src="https://github.com/user-attachments/assets/349dd758-5c35-4234-af13-b6e8ea3241af" />

> (`python report.py` 실행 결과 캡처)

```
리포트 생성: /home/seongq/embedded_systems/10week/reports/report_2026-11-03.html
CSV 내보내기: /home/seongq/embedded_systems/10week/daily_export.csv

[교차 검증]
  전체 행 수      (원본 CSV vs DB COUNT): 30 / 30 -> 일치
  오늘 정상 행 수 (원본 CSV vs 리포트): 25 / 25 -> 일치
  오늘 정상 행 수 (리포트 vs 내보내기): 25 / 25 -> 일치
  오늘 오류 행 수 (원본 CSV vs 리포트): 5 / 5 -> 일치
```

<img width="800" height="400" alt="KakaoTalk_20261103_150242556_02" src="https://github.com/user-attachments/assets/3483efea-6693-4742-ba09-df1ee0994f35" />

> (브라우저로 연 HTML 리포트 캡처)

| 리포트 항목 | 값 |
|---|---|
| 평균 온도 | 24.3 °C |
| 최저/최고 | 23.8 / 24.6 °C |
| 평균 습도 | 53.6 % |
| 건수 | 정상 25건 · 오류 5건 |

리포트의 수치가 `query.py`의 통계와 같고, 네 가지 행 수 비교가 모두 일치했다. **원본 CSV → SQLite → SQL 조회 → HTML 리포트 → CSV 내보내기**의 모든 단계에서 데이터가 빠지거나 중복되지 않았음을 확인했다.

## 9. 설계 시 고려한 점
슬라이드의 코드 조각을 실행 가능한 프로그램으로 연결하면서 다음을 보완했다.

| 항목 | 내용 |
|---|---|
| 차시별 분리 | 1차시는 CSV만 저장하고, 2차시에 그 CSV를 SQLite로 옮겨 "CSV 30개 기록과 같은 레코드"를 보장 |
| 측정 주기 보정 | 측정·저장 시간을 뺀 만큼만 대기해 실제 간격을 5초로 유지 (7.2의 시각에서 확인) |
| 재실행 안전성 | CSV 헤더는 1회만 기록, SQLite는 옮길 때 기존 행을 지워 중복 방지 |
| 동일 시각 정렬 | 슬라이드 26쪽 안내대로 `ORDER BY timestamp DESC, id DESC` 지정 |
| 정상 0건 처리 | 슬라이드 31쪽 안내대로 `None`을 `-`로 표시 |
| 자동 검증 | 1차시 확인과 미션 C 행 수 비교를 `check_csv.py`, `report.py`에서 자동으로 점검 |


## 10. 결론

**1. 타임존 없는 시간은 어떤 문제를 만드는가?**
`2026-11-03T14:40:19`만으로는 한국 시각인지 UTC인지 알 수 없다. 다른 지역의 장치나 UTC로 동작하는 서버 데이터와 합치면 9시간 어긋날 수 있고, 기간 조회 경계도 잘못 잡힌다. 이번 실습은 `+09:00`을 포함해 저장했기 때문에 오늘 00:00~내일 00:00(KST) 구간 조회가 정확하게 동작했다.

**2. 센서 실패를 0으로 저장하면 왜 위험한가?**
0℃·0%는 실제로 가능한 값이라 실패와 정상값을 구분할 수 없다. 이번 데이터의 오류 5건을 0으로 저장했다면 평균 온도가 24.3℃가 아니라 약 20.3℃로 계산되어 통계가 크게 왜곡된다. 실패는 `status=ERROR`, 빈 칸/NULL, 원인 메시지로 남겨야 통계에서 제외하면서도 원인 분석에 쓸 수 있다.

**3. CSV가 적합한 상황과 한계는 무엇인가?**
CSV는 텍스트 편집기·Excel·Python에서 바로 열 수 있어 빠른 실험과 공유, 내보내기에 적합하다. 하지만 기간 검색 시 파일 전체를 읽어야 하고, 여러 스레드가 동시에 쓰면 행이 섞일 수 있으며, 열·타입 규칙을 파일이 강제하지 않는다. 장기 운영과 통계에는 타입·제약·트랜잭션·SQL 집계를 지원하는 SQLite가 더 적합하다.

**4. 저장 코드가 올바른지 어떻게 확인했는가?** (슬라이드 38쪽)
| 관점 | 확인 내용 |
|---|---|
| 스키마 | 필드 이름·단위·타임존·NULL 규칙을 CSV와 DB에서 동일하게 유지 |
| 안전성 | 매개변수 INSERT, `with conn` 트랜잭션, 예외 처리, 저장 스레드의 연결 종료 |
| 검증 | CSV 30건 = DB COUNT 30건, 정상 25건 = 리포트 = 내보내기, 오류 5건 일치 |

좋은 데이터 저장은 값을 많이 쌓는 것이 아니라, **시간·품질·조회 방법을 함께 설계**하고 저장 결과가 서로 일치하는지 검증하는 일이다.
