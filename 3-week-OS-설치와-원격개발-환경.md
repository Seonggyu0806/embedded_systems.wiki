<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Raspberry Pi 4 원격 개발 환경 구축</h1>
<blockquote>
<p>컴퓨터공학과 임베디드 시스템 실습
핫스팟 무선 연결 → SSH 접속 → VS Code Remote-SSH → Python 실행 → GitHub 업로드</p>
</blockquote>
<hr>
<h2>목차</h2>
<ol>
<li><a href="https://claude.ai/chat/670f3410-5d97-4f90-aa61-d945194bb4a6#1-%EC%8B%A4%EC%8A%B5-%ED%99%98%EA%B2%BD">실습 환경</a></li>
<li><a href="https://claude.ai/chat/670f3410-5d97-4f90-aa61-d945194bb4a6#2-%EB%85%B8%ED%8A%B8%EB%B6%81%EC%97%90%EC%84%9C-raspberry-pi-%EC%B0%BE%EA%B8%B0">노트북에서 Raspberry Pi 찾기</a></li>
<li><a href="https://claude.ai/chat/670f3410-5d97-4f90-aa61-d945194bb4a6#3-%EC%B2%AB-ssh-%EC%A0%91%EC%86%8D%EA%B3%BC-%ED%98%B8%EC%8A%A4%ED%8A%B8-%ED%82%A4-%ED%99%95%EC%9D%B8">첫 SSH 접속과 호스트 키 확인</a></li>
<li><a href="https://claude.ai/chat/670f3410-5d97-4f90-aa61-d945194bb4a6#4-raspberry-pi-%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC-%EC%83%81%ED%83%9C-%ED%99%95%EC%9D%B8">Raspberry Pi 네트워크 상태 확인</a></li>
<li><a href="https://claude.ai/chat/670f3410-5d97-4f90-aa61-d945194bb4a6#5-%ED%95%AB%EC%8A%A4%ED%8C%9F-%EC%84%A4%EC%A0%95">핫스팟 설정</a></li>
<li><a href="https://claude.ai/chat/670f3410-5d97-4f90-aa61-d945194bb4a6#6-vs-code-remote-ssh-%EC%97%B0%EA%B2%B0">VS Code Remote-SSH 연결</a></li>
<li><a href="https://claude.ai/chat/670f3410-5d97-4f90-aa61-d945194bb4a6#7-%EC%9B%90%EA%B2%A9-python-%ED%8C%8C%EC%9D%BC-%EC%9E%91%EC%84%B1%EA%B3%BC-%EC%8B%A4%ED%96%89">원격 Python 파일 작성과 실행</a></li>
<li><a href="https://claude.ai/chat/670f3410-5d97-4f90-aa61-d945194bb4a6#8-git-%EC%84%A4%EC%A0%95%EA%B3%BC-%EC%A0%80%EC%9E%A5%EC%86%8C-clone">Git 설정과 저장소 clone</a></li>
<li><a href="https://claude.ai/chat/670f3410-5d97-4f90-aa61-d945194bb4a6#9-%EC%BB%A4%EB%B0%8B%EA%B3%BC-github-%EC%97%85%EB%A1%9C%EB%93%9C">커밋과 GitHub 업로드</a></li>
<li><a href="https://claude.ai/chat/670f3410-5d97-4f90-aa61-d945194bb4a6#11-%EC%8B%A4%EC%8A%B5-%EA%B2%B0%EA%B3%BC-%EC%A0%95%EB%A6%AC">실습 결과 정리</a></li>
</ol>
<hr>
<h2>1. 실습 환경</h2>

항목 | 값
-- | --
보드 | Raspberry Pi 4
OS | Raspberry Pi OS (64-bit), Debian 13 Trixie (aarch64)
사용자 이름 / 호스트 이름 | seongq / sq
네트워크 | 핫스팟 Wi-Fi (wlan0)
Raspberry Pi IP | 10.xx.xx.86/24
노트북 IP | 10.xx.xx.198
게이트웨이 (핫스팟) | 10.xx.xx.91
개발 도구 | VS Code + Remote - SSH 확장
GitHub 저장소 | https://github.com/Seonggyu0806/embedded_systems


<hr>
<h2>실습 결과 정리</h2>
<ul>
<li>[x] 노트북과 Raspberry Pi가 같은 핫스팟 네트워크(<code>10.xx.xx.0/24</code>)에 연결</li>
<li>[x] <code>sq.local</code> / <code>10.xx.xx.86</code>으로 Pi 확인</li>
<li>[x] SSH 첫 접속 및 호스트 키 등록</li>
<li>[x] VS Code Remote-SSH로 Pi의 원격 폴더 열기</li>
<li>[x] <code>remote_check.py</code> 작성 → Pi에서 실행 (<code>Linux</code>, <code>aarch64</code> 확인)</li>
<li>[x] Git 작성자 설정 및 저장소 clone</li>
<li>[x] PAT 인증으로 GitHub <code>main</code> 브랜치에 push 완료</li>
</ul>
<blockquote>
<p>🔒 이 문서의 IP 주소, MAC 주소, 호스트 키 지문, 핫스팟 이름·암호, 이메일은 가림 처리했다.</p>
<p>🔒 캡처 제출 시 비밀번호, Wi-Fi 암호, 토큰, 인증 코드, QR 코드가 보이지 않도록 한다.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html> Raspberry Pi 4 원격 개발 환경 구축

> 핫스팟 무선 연결 → SSH 접속 → VS Code Remote-SSH → Python 실행 → GitHub 업로드

---

## 목차

1. [[실습 환경](https://claude.ai/chat/670f3410-5d97-4f90-aa61-d945194bb4a6#1-%EC%8B%A4%EC%8A%B5-%ED%99%98%EA%B2%BD)](1-실습-환경)
2. [[노트북에서 Raspberry Pi 찾기](https://claude.ai/chat/670f3410-5d97-4f90-aa61-d945194bb4a6#2-%EB%85%B8%ED%8A%B8%EB%B6%81%EC%97%90%EC%84%9C-raspberry-pi-%EC%B0%BE%EA%B8%B0)](2-노트북에서-raspberry-pi-찾기)
3. [[첫 SSH 접속과 호스트 키 확인](https://claude.ai/chat/670f3410-5d97-4f90-aa61-d945194bb4a6#3-%EC%B2%AB-ssh-%EC%A0%91%EC%86%8D%EA%B3%BC-%ED%98%B8%EC%8A%A4%ED%8A%B8-%ED%82%A4-%ED%99%95%EC%9D%B8)](3-첫-ssh-접속과-호스트-키-확인)
4. [[Raspberry Pi 네트워크 상태 확인](https://claude.ai/chat/670f3410-5d97-4f90-aa61-d945194bb4a6#4-raspberry-pi-%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC-%EC%83%81%ED%83%9C-%ED%99%95%EC%9D%B8)](4-raspberry-pi-네트워크-상태-확인)
5. [[핫스팟 설정](https://claude.ai/chat/670f3410-5d97-4f90-aa61-d945194bb4a6#5-%ED%95%AB%EC%8A%A4%ED%8C%9F-%EC%84%A4%EC%A0%95)](5-핫스팟-설정)
6. [[VS Code Remote-SSH 연결](https://claude.ai/chat/670f3410-5d97-4f90-aa61-d945194bb4a6#6-vs-code-remote-ssh-%EC%97%B0%EA%B2%B0)](6-vs-code-remote-ssh-연결)
7. [[원격 Python 파일 작성과 실행](https://claude.ai/chat/670f3410-5d97-4f90-aa61-d945194bb4a6#7-%EC%9B%90%EA%B2%A9-python-%ED%8C%8C%EC%9D%BC-%EC%9E%91%EC%84%B1%EA%B3%BC-%EC%8B%A4%ED%96%89)](7-원격-python-파일-작성과-실행)
8. [[Git 설정과 저장소 clone](https://claude.ai/chat/670f3410-5d97-4f90-aa61-d945194bb4a6#8-git-%EC%84%A4%EC%A0%95%EA%B3%BC-%EC%A0%80%EC%9E%A5%EC%86%8C-clone)](8-git-설정과-저장소-clone)
9. [[커밋과 GitHub 업로드](https://claude.ai/chat/670f3410-5d97-4f90-aa61-d945194bb4a6#9-%EC%BB%A4%EB%B0%8B%EA%B3%BC-github-%EC%97%85%EB%A1%9C%EB%93%9C)](9-커밋과-github-업로드)
10. [[실습 결과 정리](https://claude.ai/chat/670f3410-5d97-4f90-aa61-d945194bb4a6#11-%EC%8B%A4%EC%8A%B5-%EA%B2%B0%EA%B3%BC-%EC%A0%95%EB%A6%AC)](10-실습-결과-정리)

---

## 1. 실습 환경

| 항목 | 값 |
| --- | --- |
| 보드 | Raspberry Pi 4 |
| OS | Raspberry Pi OS (64-bit), Debian 13 Trixie (`aarch64`) |
| 사용자 이름 / 호스트 이름 | `seongq` / `sq` |
| 네트워크 | 핫스팟 Wi-Fi (`wlan0`) |
| Raspberry Pi IP | `10.xx.xx.86/24` |
| 노트북 IP | `10.xx.xx.198` |
| 게이트웨이 (핫스팟) | `10.xx.xx.91` |
| 개발 도구 | VS Code + Remote - SSH 확장 |
| GitHub 저장소 | `https://github.com/Seonggyu0806/embedded_systems` |

### 노트북과 Raspberry Pi의 역할

| 구분 | Windows 노트북 | Raspberry Pi |
| --- | --- | --- |
| 화면과 입력 | VS Code 화면, 키보드 | 원격 개발 서버 |
| 프로젝트 파일 | 원격 파일을 화면에 표시 | microSD에 저장 |
| Python 실행 | 실행 명령 전달 | Linux에서 코드 실행 |
| Git 작업 | 원격 터미널 조작 | commit 생성, push 수행 |

---

## 2. 노트북에서 Raspberry Pi 찾기

> 실행 위치: **Windows 명령 프롬프트 / PowerShell**

### 호스트 이름으로 IP 확인

```powershell
ping -4 sq.local
```

<img width="632" height="300" alt="라즈베리 연결" src="https://github.com/user-attachments/assets/0b3edbe0-4ad7-4e46-88c2-89a9ec4f40c0" />

- `sq.local`이 `10.xx.xx.86`으로 응답 → Raspberry Pi를 찾음
- 손실 0% → 노트북과 Pi가 같은 네트워크에서 정상 통신

### ARP 테이블 확인

```powershell
arp -a
```

```
인터페이스: 10.xx.xx.198 --- 0x10
  인터넷 주소          물리적 주소           유형
  10.xx.xx.86        xx-xx-xx-xx-xx-xx     동적
  10.xx.xx.91        xx-xx-xx-xx-xx-xx     동적
  ...
```

- 노트북(`10.xx.xx.198`)과 Pi(`10.xx.xx.86`)가 같은 `10.xx.xx.0/24` 대역에 있음
- `10.xx.xx.91`은 핫스팟(게이트웨이)
- ARP 목록은 **최근 통신한 장치만** 보여주므로 네트워크의 모든 장치를 보장하지는 않음

---

## 3. 첫 SSH 접속과 호스트 키 확인

> 실행 위치: **Windows 명령 프롬프트 / PowerShell**

```powershell
ssh seongq@10.xx.xx.86
```

```
The authenticity of host '10.xx.xx.86 (10.xx.xx.86)' can't be established.
ED25519 key fingerprint is SHA256:**************************(가림).
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '10.xx.xx.86' (ED25519) to the list of known hosts.
seongq@10.xx.xx.86's password:
Linux sq 6.18.50+rpt-rpi-v8 #1 SMP PREEMPT Debian 1:6.18.50-1+rpt1 (2026-09-11) aarch64
...
seongq@sq:~ $
```

### 메시지 의미

| 메시지 | 의미 |
| --- | --- |
| `authenticity of host ... can't be established` | 처음 접속하는 서버라 신원을 확인할 기록이 없음 |
| `ED25519 key fingerprint is SHA256:...` | 서버의 호스트 키 지문 (서버 고유값) |
| `Are you sure you want to continue connecting?` | 이 서버를 신뢰하고 접속할지 확인 |
| `Permanently added ... to the list of known hosts` | `known_hosts` 파일에 저장됨 → 다음부터는 묻지 않음 |

- 의도한 장치가 맞으면 `yes` 입력 (`y`만 입력하면 안 됨)
- 비밀번호 입력 시 화면에 아무것도 표시되지 않는 것이 정상
- 프롬프트 `seongq@sq` → `사용자이름@호스트이름`

> ⚠️ 이후 같은 IP로 접속할 때 `REMOTE HOST IDENTIFICATION HAS CHANGED!` 경고가 나오면 서버 재설치 또는 중간자 공격 가능성이 있음.
> 서버를 새로 설치한 것이 확실할 때만 `ssh-keygen -R 10.xx.xx.86`으로 기존 기록을 지우고 재접속한다.

---

## 4. Raspberry Pi 네트워크 상태 확인

> 실행 위치: **SSH로 접속한 Raspberry Pi**

### IP 주소 확인

```bash
ip -br -4 address
```

```
lo      UNKNOWN   127.0.0.1/8
wlan0   UP        10.xx.xx.86/24
```

### 라우팅 확인

```bash
ip -4 route
```

```
default via 10.xx.xx.91 dev wlan0 proto dhcp src 10.xx.xx.86 metric 600
10.xx.xx.0/24 dev wlan0 proto kernel scope link src 10.xx.xx.86 metric 600
```

- 기본 게이트웨이: `10.xx.xx.91` (핫스팟)
- `proto dhcp` → 핫스팟에서 DHCP로 IP를 자동 할당받음

### 활성 연결 확인

```bash
nmcli connection show --active
```

```
NAME                             TYPE      DEVICE
netplan-wlan0-<핫스팟 이름>      wifi      wlan0
lo                               loopback  lo
```

- `wlan0`이 핫스팟 Wi-Fi에 연결된 상태
- 유선(`eth0`) 연결은 없음

### 주소 충돌 점검 (arping)

```bash
sudo arping -D -I eth0 -c 3 -w 4 10.xx.xx.86
```

```
ARPING 10.xx.xx.86 from 0.0.0.0 eth0
Sent 3 probes (3 broadcast(s))
Received 0 response(s)
```

<img width="786" height="127" alt="고정 IP 확인" src="https://github.com/user-attachments/assets/8dd759ba-a4a3-4da8-8e5d-09ffa95d4817" />


- `-D`는 **중복 주소 탐지** 모드
- 응답 0건 → 같은 IP를 쓰는 다른 장치가 없음
- `eth0`은 LAN 케이블이 연결되지 않은 상태이므로 실제 의미 있는 확인은 `wlan0` 결과
- 응답이 없다고 영구적으로 미사용임을 보장하지는 않음

---

## 5. 핫스팟 설정

Windows 설정 → 네트워크 및 인터넷 → 모바일 핫스팟 → 속성 **편집**

| 항목 | 설정값 |
| --- | --- |
| 네트워크 이름 (SSID) | *(비공개)* |
| 네트워크 암호 | *(비공개)* |
| 네트워크 대역 | **2.4GHz** |

- Raspberry Pi 4의 Wi-Fi 호환성을 위해 2.4GHz 대역 선택
- Wi-Fi 암호와 SSH 로그인 비밀번호는 **서로 다른 용도**
- 핫스팟 SSID·암호를 미리 설정해도 IP는 고정되지 않음 → 연결 후 실제 IP를 확인해야 함

### 설치 후 Pi의 Wi-Fi 접속 대상 변경 (참고)

OS를 다시 설치하지 않고 `nmcli`로 새 핫스팟에 연결할 수 있다.

```bash
nmcli device status
sudo nmcli device wifi list ifname wlan0
sudo nmcli --ask device wifi connect "핫스팟SSID" ifname wlan0
ip -4 address show wlan0
```

- `--ask`는 암호를 명령줄에 직접 적지 않고 입력받는 옵션

---

## 6. VS Code Remote-SSH 연결

### 1) 확장 설치

VS Code 확장에서 Microsoft의 **Remote - SSH** 설치

### 2) 원격 접속

1. `Ctrl + Shift + P` → `Remote-SSH: Connect to Host...` 선택
2. `seongq@10.xx.xx.86` 입력
3. 운영체제를 물으면 **Linux** 선택
4. Pi 계정 비밀번호 입력

### 3) 원격 폴더 열기

- 연결되면 탐색기에 `원격에 연결되었습니다.` 표시
- **폴더 열기** → `/home/seongq/Desktop/embedded` 선택
- 탐색기 상단에 `EMBEDDED [SSH: 10.xx.xx.86]` 표시 → 원격 폴더가 열린 상태

<img width="862" height="290" alt="python 확인" src="https://github.com/user-attachments/assets/5d085ee7-9cfd-4339-8003-39d151d7e162" />

---

## 7. 원격 Python 파일 작성과 실행

VS Code 탐색기에서 새 파일 `remote_check.py` 생성 후 작성, `Ctrl + S`로 저장
→ 별도 업로드 없이 **Raspberry Pi에 바로 저장**됨

### remote_check.py

```python
import platform
import socket
from pathlib import Path

print("host:", socket.gethostname())
print("os:", platform.system())
print("cpu:", platform.machine())
print("file:", Path(__file__).resolve())
```

### 실행

VS Code 메뉴 **Terminal → New Terminal** (원격 터미널 = Pi의 Linux 셸)

```bash
cd ~/Desktop/embedded
python3 remote_check.py
```

### 실행 결과

```
host: sq
os: Linux
cpu: aarch64
file: /home/seongq/Desktop/embedded/remote_check.py
```

| 출력 | 의미 |
| --- | --- |
| `host: sq` | Pi의 호스트 이름 |
| `os: Linux` | 노트북(Windows)이 아닌 Pi(Linux)에서 실행됨 |
| `cpu: aarch64` | 64비트 ARM (Raspberry Pi 4) |
| `file: /home/seongq/...` | 파일이 Pi 안에 저장되어 있음 |

→ VS Code 화면은 노트북에 있지만, **파일 저장과 실행은 모두 Pi에서** 이루어짐을 확인

---

## 8. Git 설정과 저장소 clone

> 실행 위치: **Raspberry Pi**

### Git / GitHub CLI 설치 확인

```bash
sudo apt install gh
sudo apt-get install git
```

```
gh is already the newest version (2.46.0-3).
git is already the newest version (1:2.47.3-0+deb13u1).
```

### 커밋 작성자 설정

```bash
git config --global user.name "Seonggyu"
git config --global user.email "본인 이메일"
git config --global --list
```

- `user.name`, `user.email`은 **커밋에 남는 이름표**일 뿐, GitHub 로그인 정보가 아님

### 저장소 clone

```bash
cd ~/Desktop/embedded
git clone https://github.com/Seonggyu0806/embedded_systems.git
```

```
Cloning into 'embedded_systems'...
remote: Enumerating objects: 3, done.
...
Receiving objects: 100% (3/3), done.
```

- `git clone`은 현재 폴더 안에 **새 하위 폴더**(`embedded_systems/`)를 만든다
- 실제 Git 저장소는 `~/Desktop/embedded/embedded_systems`

---

## 9. 커밋과 GitHub 업로드

### 파일을 저장소 폴더로 이동

```bash
cd ~/Desktop/embedded
mv remote_check.py embedded_systems/
cd embedded_systems
git status
```

### 커밋

```bash
git add remote_check.py
git commit -m "파이썬 스크립트 추가"
```

### push

```bash
git push origin main
```

- Username: GitHub 사용자 이름 (`Seonggyu0806`)
- Password: **Personal Access Token (PAT)** 붙여넣기 (계정 비밀번호 X)

```
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 4 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 409 bytes | 204.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/Seonggyu0806/embedded_systems.git
   7cc2757..7bfbc9a  main -> main
```

→ `main` 브랜치에 업로드 완료 (`7cc2757` → `7bfbc9a`)

### Git과 GitHub의 차이

| 구분 | Git | GitHub |
| --- | --- | --- |
| 무엇인가 | 변경 이력 관리 도구 | 온라인 저장소 서비스 |
| 위치 | Raspberry Pi 프로젝트 폴더 | github.com |
| 주요 작업 | add, commit, log | 코드 열람, 공유, 협업 |
| 인터넷 | commit에는 불필요 | push에 필요 |

> 파일 저장, commit, push는 각각 **별도의 단계**다. commit은 Pi에만 기록되고, push를 해야 GitHub에 올라간다.

---

## 10. 실습 결과 정리

- [x] 노트북과 Raspberry Pi가 같은 핫스팟 네트워크(`10.xx.xx.0/24`)에 연결
- [x] `sq.local` / `10.xx.xx.86`으로 Pi 확인
- [x] SSH 첫 접속 및 호스트 키 등록
- [x] VS Code Remote-SSH로 Pi의 원격 폴더 열기
- [x] `remote_check.py` 작성 → Pi에서 실행 (`Linux`, `aarch64` 확인)
- [x] Git 작성자 설정 및 저장소 clone
- [x] PAT 인증으로 GitHub `main` 브랜치에 push 완료

> 🔒 이 문서의 IP 주소, MAC 주소, 호스트 키 지문, 핫스팟 이름·암호, 이메일은 가림 처리했다.
>
> 🔒 캡처 제출 시 비밀번호, Wi-Fi 암호, 토큰, 인증 코드, QR 코드가 보이지 않도록 한다.