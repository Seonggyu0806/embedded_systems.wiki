# 2주차 · 원격 개발 환경

> Linux · SSH · VS Code · GitHub로 Raspberry Pi를 개발하기

**2주차** Linux와 SSH · Remote-SSH와 GitHub

## 목표

1. Linux 경로와 기본 명령으로 프로젝트 파일을 관리한다.
2. SSH와 VS Code Remote-SSH로 Raspberry Pi에 접속한다.
3. 가상환경과 GitHub로 실행 환경과 변경 이력을 재현한다.

---

## Linux와 SSH

### 원격 개발 구조

화면과 입력은 노트북에, **파일과 실행은 Raspberry Pi에** 있습니다. (직접 연결 / 원격 연결 / 현장 방식 중 이번 주는 원격 연결)


<img width="800" height="600" alt="01-remote-dev-overview" src="https://github.com/user-attachments/assets/10671e84-8d8c-4202-bcd5-43d483361808" />


> 확인 습관: `hostname` · `whoami` · `pwd` · `which python`으로 지금 어디서 실행 중인지 항상 확인합니다.


### Linux 기본 명령

Raspberry Pi OS는 Linux의 파일(`/` 아래 계층)·셸·권한 모델을 그대로 씁니다.


<img width="800" height="600" alt="02-filesystem-and-commands" src="https://github.com/user-attachments/assets/b437471e-d5ec-48e8-89df-5f85b20de51b" />


### 탐색 명령

```bash
pwd
ls -la
cd ~                              # 홈 디렉터리로 이동
mkdir -p ~/projects/week02
cd ~/projects/week02


### 파일 관리 명령

```bash
touch hello.py
cp hello.py hello_backup.py
mv hello_backup.py backup.py
cat hello.py
rm backup.py                      # 휴지통 없이 바로 삭제되므로 경로 확인 후 실행
```


### 실행 위치 확인용 Python 스크립트

```python
# system_info.py
import platform
import socket
from datetime import datetime

print("호스트:", socket.gethostname())
print("운영체제:", platform.system())
print("CPU:", platform.machine())
print("시간:", datetime.now().isoformat(timespec="seconds"))
```

```bash
python3 system_info.py
```

> `sudo`는 패키지·서비스·네트워크 설정 등 **시스템을 바꿀 때만** 씁니다. 이해 못 한 명령은 `sudo`로 실행하지 않습니다.

### 네트워크 연결과 SSH

Raspberry Pi를 찾으려면 **IP 주소**(장치 식별) · **포트**(SSH 서비스, 기본 TCP 22) · **사용자·인증**(계정/비밀번호) 세 가지가 필요합니다.

### 네트워크 연결 방식 

<img width="800" height="600" alt="04-wifi-ssh-separate-steps" src="https://github.com/user-attachments/assets/eed87c32-c722-4a18-8e72-037705243b01" />

> 수업 권장: **핫스팟 DHCP + 장치 목록 확인 + SSH 별칭**

### 노트북 핫스팟으로 독립 실습망 만들기

<img width="800" height="600" alt="06-laptop-hotspot-setup" src="https://github.com/user-attachments/assets/b1bd9980-2786-41c7-8f7a-f22bad0548b3" />


### 연결 점검

```bash
# Raspberry Pi에서
hostname -I
ip addr show wlan0

# 노트북에서
ping 192.168.0.25

# Raspberry Pi에서 SSH 상태 확인
systemctl status ssh
ss -ltnp | grep :22
```

- IP는 네트워크가 바뀌면 달라질 수 있습니다.
- `ping`은 기본 연결을, `ss`는 서비스 대기 상태를 확인합니다.

### SSH 접속

SSH는 **암호화된 연결**로 Raspberry Pi의 원격 셸을 엽니다.

<img width="800" height="600" alt="07-ssh-structure" src="https://github.com/user-attachments/assets/ef05666a-baa3-4120-b25e-d7b95f2fcec6" />


```bash
# 노트북 터미널
ssh student@192.168.0.25

# 접속 후 실행 위치 확인
hostname
whoami
pwd
hostname -I

# 원격 연결 종료
exit
```

### SSH 별칭 등록 (`~/.ssh/config`) 

> IP가 바뀌어도 한 곳만 고치면 됩니다.

```ssh-config
Host rpi-class
    HostName 192.168.0.25
    User student
    Port 22
```

```bash
# 이후 접속
ssh rpi-class
```

### SCP로 파일 전송

> 원본→목적지 순서, 콜론 뒤는 원격 경로입니다.

```bash
# 노트북 → Raspberry Pi
scp hello.py student@192.168.0.25:/home/student/projects/week02/

# Raspberry Pi → 현재 노트북 폴더
scp student@192.168.0.25:/home/student/projects/week02/hello.py .

# 디렉터리 전체
scp -r project student@192.168.0.25:~/projects/
```


> 명령과 코드에는 **SSH**, 그래픽 화면이 필요할 때만 **VNC**를 사용합니다.

<img width="800" height="600" alt="08-ssh-vs-vnc" src="https://github.com/user-attachments/assets/62af4433-12a8-47ac-963e-6a967886fc7e" />


### 실습 흐름

1. **연결**: IP 확인 → `ping` → SSH 접속 → `hostname`·`pwd` 확인
2. **작성·실행**: `~/projects/week02`에서 `system_info.py` 작성 후 `python3` 실행
3. **전송·종료**: SCP로 결과 파일을 가져오고 `exit`로 원격 세션 종료

### 중요 포인트

1. SSH 접속 후 `python3`는 어느 컴퓨터에서 실행되는가?
> Raspberry Pi에서 실행됩니다.

2. IP 주소와 포트 번호는 각각 무엇을 식별하는가?
>IP 주소는 네트워크 안에서 "어떤 컴퓨터"인지(Raspberry Pi 자체)를 식별하고, 포트 번호는 그 컴퓨터 안의 "어떤 서비스"인지(SSH 서비스, 기본값 TCP 22)를 식별합니다.

3. SSH와 VNC를 선택하는 기준은 무엇인가?

> 명령어·코드 작업이면 SSH, 그래픽 화면(GUI)이 꼭 필요할 때만 VNC입니다.
---

## VS Code와 GitHub로 원격 개발 흐름 완성

VS Code **화면은 노트북**, **개발 환경은 Raspberry Pi**에 있습니다.

<img width="800" height="600" alt="09-remote-ssh-architecture" src="https://github.com/user-attachments/assets/df991984-9bc8-4026-bbb4-51006c163740" />


### Remote-SSH 연결 절차

> 일반 SSH 접속이 먼저 성공해야 합니다.

1. **확장 설치**: 노트북 VS Code에 Remote-SSH 확장을 설치합니다.
2. **호스트 선택**: `Remote-SSH: Connect to Host`에서 `rpi-class`를 선택합니다.
3. **연결 확인**: 왼쪽 아래 SSH 표시와 원격 터미널의 `hostname`을 확인합니다.

### 원격 터미널에서 위치 검증

```bash
hostname
whoami
pwd
cd ~/projects/week02
code_path=$(pwd)
printf "project=%s\n" "$code_path"
python3 --version
which python3
```

- `hostname`이 Raspberry Pi인지 확인합니다.
- `pwd`는 VS Code에서 연 원격 프로젝트와 같아야 합니다.
- `which python3`는 원격 인터프리터 경로를 보여줍니다.

### 가상환경(.venv)이 필요한 이유

시스템 Python 보호·버전 재현·패키지 충돌 방지를 위해 프로젝트마다 분리합니다.

<img width="800" height="600" alt="10-venv-isolation" src="https://github.com/user-attachments/assets/687091ba-08b6-4773-acf4-6dd973e1d911" />


### 가상환경 생성·활성화

```bash
cd ~/projects/week02
python3 -m venv .venv
source .venv/bin/activate

which python
python --version
pip --version

# 필요한 패키지 설치 후 기록
pip freeze > requirements.txt

# 종료
deactivate
```

- 활성화 후 프롬프트에 `(.venv)`가 나타납니다.
- `which python`은 `.venv/bin/python`을 가리켜야 합니다.
- VS Code의 Python 인터프리터도 같은 경로를 선택합니다.

### Git과 GitHub의 역할 구분

| Git | GitHub | 작업 원칙 |
|---|---|---|
| 파일 차이·스테이징·커밋·브랜치 이력을 관리 | 원격 저장소·백업·공유·Wiki·협업을 제공 | 확인 → 선택 → 기록 → 전송 → 원격 검증 순서를 지킴 |

파일 변경은 **스테이징 → 로컬 커밋 → GitHub**로 이동합니다.

<img width="800" height="600" alt="11-git-workflow" src="https://github.com/user-attachments/assets/9c7704c8-a69d-48ab-ae72-3a61f716482a" />


### 저장소 준비

```bash
git --version
git config --global user.name "Student Name"
git config --global user.email "student@example.com"

# 저장소 복제
git clone https://github.com/account/project.git
cd project

# 현재 상태와 원격 주소
git status
git remote -v
```

- 이름과 이메일은 커밋 작성자 정보입니다.
- `clone`은 원격 저장소와 전체 이력을 처음 복제합니다.
- `remote -v`로 push 대상 저장소를 확인합니다.

### 커밋

```bash
git status
git diff

# 필요한 파일 선택
git add remote_check.py README.md .gitignore
git status
git diff --cached
git commit -m "Add week 2 remote check"
git log --oneline -5
```

- `status`와 `diff`로 의도한 변경인지 검토합니다.
- `add`는 다음 커밋에 포함할 변경을 선택합니다.
- 커밋 메시지는 변경 목적을 구체적으로 씁니다.

### 푸시 · 동기화

```bash
# 현재 브랜치 확인
git branch --show-current

# 처음 연결하는 main 브랜치
git push -u origin main

# 이후 변경
git push

# 원격 변경 가져오기
git pull
```

- `push`는 로컬 커밋을 원격 저장소로 전송합니다.
- `pull` 전후 `status`를 확인해 로컬 변경과 충돌하지 않게 합니다.
- GitHub 웹에서 커밋 ID와 파일을 검증합니다.

### .gitignore

```gitignore
.venv/
__pycache__/
*.pyc
.env
.vscode/
logs/
*.db
```

```bash
# 추적 대상 확인
git status --short
```

- `.venv/`는 용량이 크고 다른 환경에서 재생성할 수 있습니다.
- `.env`와 키·토큰은 **절대 저장소에 넣지 않습니다.**
- 이미 추적된 파일은 `.gitignore`만으로 제거되지 않습니다.

### GitHub 인증

| 사용 가능 | 공개 금지 | 검증 습관 |
|---|---|---|
| 브라우저 인증 · Personal Access Token · SSH 공개키 | 개인키 · 토큰 · 비밀번호 · 클라우드 키 · 실제 `.env` | `git diff --cached`와 GitHub 파일 목록을 푸시 전후 확인 |

### 실행 환경 재현

```bash
# 가상환경에서 패키지 목록 기록
pip freeze > requirements.txt

# 다른 Raspberry Pi에서 재현
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# 프로그램 실행
python remote_check.py
```

- `requirements.txt`는 Python 패키지 계약입니다.
- README에는 설치·활성화·실행 명령을 순서대로 씁니다.
- GPIO 등 하드웨어 조건도 문서에 함께 기록합니다.

### 전체 실습 흐름 (연결 → 실행 → Git 10단계)

연결 확인부터 GitHub 검증까지가 하나의 개발 루프입니다.

<img width="800" height="600" alt="12-full-practice-flow" src="https://github.com/user-attachments/assets/a743242e-fadd-42a9-b9c2-1342b42f0311" />


### 문제 해결 — 계층별 진단

문제는 **연결 계층 → 실행 계층 → Git 계층** 순서로 좁혀갑니다.

| 연결 계층 | 실행 계층 | Git 계층 |
|---|---|---|
| 전원 → 같은 네트워크 → IP → ping → SSH 서비스 → 인증 | Remote-SSH → 원격 폴더 → `.venv` → Python → 프로그램 출력 | `status` → remote 주소 → 인증 → `push` → GitHub 반영 |

<img width="800" height="600" alt="13-troubleshooting-flowchart" src="https://github.com/user-attachments/assets/6e278766-2c07-445e-8a9b-27f8e28a2b8d" />


무선 접속 장애는 **처음 실패한 연결 계층**에서 진단합니다 (전원 → Wi-Fi → IP → 같은 네트워크 → ping/mDNS → TCP22·SSH → 사용자 인증).

<img width="800" height="600" alt="14-wireless-diagnosis-steps" src="https://github.com/user-attachments/assets/02eac7f0-764e-41d0-9786-74ce241bfb4f" />


### 진단 명령

```bash
# 연결 시간 초과
ping <IP>

# 연결 거부
systemctl status ssh
ss -ltnp | grep :22

# 인증 실패
whoami
ssh -v student@<IP>

# Python 패키지 없음
which python
pip show <package>

# push 거부
git status
git remote -v
```

- `timed out`은 네트워크 경로부터 확인합니다.
- `refused`는 서비스와 포트를 확인합니다.
- 패키지 문제는 선택된 인터프리터가 핵심입니다.

### 통합 실습

| 미션 | 내용 |
|---|---|
| A | Remote-SSH에서 `~/projects/week02`를 열고 `.venv` Python 선택 |
| B | `remote_check.py` 실행 후 hostname·경로·시간 결과 확인 |
| C | README와 `.gitignore`를 작성하고 커밋·푸시·GitHub 검증 |

### 완료 기준 — 화면이 아니라 실행 증거로 판단

| 원격 증거 | 실행 증거 | 버전 증거 |
|---|---|---|
| SSH 표시·`hostname`·`pwd`·`which python`이 Raspberry Pi 환경과 일치 | `remote_check.py` 출력과 Raspberry Pi의 시스템 정보 확인 | 로컬 `git log`의 커밋과 GitHub 커밋 ID가 일치 |

---

## 실습 결과


## 환경
- 장치: Raspberry Pi 4
- OS: Raspberry Pi OS (버전: Linux )
- 네트워크: (Wi-Fi/Ethernet, IP:192.xxx.xxx.xxx )
- Python 버전: 3.14.4

## 절차

- SSH 별칭

- Remote-SSH 연결: 

<img width="707" height="282" alt="image" src="https://github.com/user-attachments/assets/7686d21d-5e39-4099-bd85-8d687c000820" />

- .venv:

 <img width="1217" height="273" alt="image" src="https://github.com/user-attachments/assets/07d5423c-74c4-44bd-8a26-92fbd801e16c" />

- hostname, pwd, which python 결과: 

<img width="776" height="211" alt="image" src="https://github.com/user-attachments/assets/c9bac389-191d-480f-ba48-1353cf8d03ca" />

- python 실습 결과:

<img width="751" height="115" alt="image" src="https://github.com/user-attachments/assets/8b99e568-58c2-49ce-8bdd-c1faaafa044f" />

- 커밋 링크: (GitHub 커밋 URL)

- 오류 메시지 및 해결 과정: (있었다면 기록)

---

## 오늘의 결론

> 원격 개발의 핵심은 노트북의 화면을 사용하는 것이 아니라, **Raspberry Pi의 파일·Python·하드웨어를 재현 가능한 절차로 관리하는 것**입니다.

**다음 주**: 이 원격 개발 환경에서 GPIO 출력과 LED 회로를 제어합니다.
