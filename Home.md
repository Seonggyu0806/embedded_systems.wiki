# Embedded_Systems

## Raspberry Pi 4를 이용한 실습 및 프로젝트

> PC/노트북 + **Raspberry Pi 4** + 센서 엑추에이터 -> GitHub Wiki 보고서 

### 팀프로젝트

> 기대효과

* 임베디드 시스템의 기초 부터 응용 가능

* 하드웨어 + 소프트웨어 통합 역량 강화 

* 실생활 문제를 해결하는 프로젝트 경험

---

# Embedded_Systems 목차 작업 로그

| 주차 | 위키 링크 | 주요 작업 내용 (요약) |
| :---: | :--- | :--- |
| **1주차** | [🔗 1-week 바로가기](https://github.com/Seonggyu0806/embedded_systems/wiki/01-week-Raspberry-Pi-4와-첫-부팅) | Raspberry Pi 4와 첫 부팅 |
| **2주차** | [🔗 2-week 바로가기](https://github.com/Seonggyu0806/embedded_systems/wiki/02-week-원격-개발-환경) | 원격 개발 환경 |
| **3주차** | [🔗 3-week 바로가기](https://github.com/Seonggyu0806/embedded_systems/wiki/03-week-OS-%EC%84%A4%EC%B9%98%EC%99%80-%EC%9B%90%EA%B2%A9%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD) |OS 설치와 원격개발 |
| **4주차** | [🔗 4-week 바로가기](https://github.com/Seonggyu0806/embedded_systems/wiki/04-week-GPIO-%EC%B6%9C%EB%A0%A5%EA%B3%BC-LED-%EC%A0%9C%EC%96%B4) |GPIO 출력과 LED 제어|
| **5주차** | [🔗 5-week 바로가기] |휴강|
| **6주차** | [🔗 6-week 바로가기](https://github.com/Seonggyu0806/embedded_systems/wiki/06-week-GPIO-%EC%9E%85%EB%A0%A5%EA%B3%BC-%EC%8A%A4%EC%9C%84%EC%B9%98-%EC%A0%9C%EC%96%B4) |GPIO 입력과 스위치 제어|
| **7주차** | [🔗 7-week 바로가기](https://github.com/Seonggyu0806/embedded_systems/wiki/07-week-%EC%84%BC%EC%84%9C-%EC%9D%B8%ED%84%B0%ED%8E%98%EC%9D%B4%EC%8A%A4%EC%99%80-%EC%98%A8%C2%B7%EC%8A%B5%EB%8F%84-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%B8%A1%EC%A0%95)|센서 인터페이스와 온·습도 데이터 측정|
| **7주차** | [🔗 7-week 바로가기](https://github.com/Seonggyu0806/embedded_systems/wiki/07-week-I%C2%B2C-%ED%86%B5%EC%8B%A0%EA%B3%BC-OLED-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%8B%9C%EA%B0%81%ED%99%94)|I²C 통신과 OLED 데이터 시각화|
| **8주차** | [🔗 8-week 바로가기](https://github.com/Seonggyu0806/embedded_systems/wiki/08-week-%ED%8C%80%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EA%B8%B0%ED%9A%8D%EC%84%9C) |팀프로젝트 기획서|
| **9주차** | [🔗 9-week 바로가기] |휴강|
| **10주차**| [🔗 10-week 바로가기](https://github.com/Seonggyu0806/embedded_systems/wiki/10-week-%EC%84%BC%EC%84%9C%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%A0%80%EC%9E%A5:-CSV%EC%97%90%EC%84%9C-SQLite%EC%99%80-%EC%9E%90%EB%8F%99-%EB%A6%AC%ED%8F%AC%ED%8A%B8%EA%B9%8C%EC%A7%80) |센서데이터 저장: CSV에서 SQLite와 자동 리포트까지|
| **11주차**| [🔗 11-week 바로가기](https://github.com/Seonggyu0806/embedded_systems/wiki/11-week-%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC%EC%99%80-%EC%9B%B9-%EC%A0%9C%EC%96%B4-REST-API%EC%99%80-%EB%8C%80%EC%8B%9C%EB%B3%B4%EB%93%9C)|네트워크와 웹 제어 REST API와 대시보드|

# Embedded_Systems 팀프로젝트 작업 보고서

| 주차 | 위키 링크 | 팀 프로젝트 작업 내용 (요약) |
| :---: | :--- | :--- |
| **1주차** | [🔗 1-week 바로가기](https://github.com/Seonggyu0806/embedded_systems/wiki/%ED%8C%80-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EB%B3%B4%EA%B3%A0%EC%84%9C-1-week-%5B2026%E2%80%9011%E2%80%9002%5D) | 준비단계 |
| **2주차** | [🔗 2-week 바로가기](https://github.com/Seonggyu0806/embedded_systems/wiki/%ED%8C%80-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EB%B3%B4%EA%B3%A0%EC%84%9C-2-week-%5B2026%E2%80%9011%E2%80%9009%5D) | 인식·해석 |
| **3주차** | [🔗 3-week 바로가기](https://github.com/Seonggyu0806/embedded_systems/wiki/%ED%8C%80-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EB%B3%B4%EA%B3%A0%EC%84%9C-3-week-%5B2026%E2%80%9011%E2%80%9016%5D) |인식·해석 마무리|
| **4주차** | [🔗 4-week 바로가기](https://github.com/Seonggyu0806/embedded_systems/wiki/%ED%8C%80-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EB%B3%B4%EA%B3%A0%EC%84%9C-4-week-%5B2026%E2%80%9011%E2%80%9023%5D) |개선·이식|
| **5주차** | [🔗 5-week 바로가기](https://github.com/Seonggyu0806/embedded_systems/wiki/%ED%8C%80-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EB%B3%B4%EA%B3%A0%EC%84%9C-5-week-%5B2026%E2%80%9011%E2%80%9030%5D) |직원에게 전달·쌍방향|
| **6주차** | [🔗 6-week 바로가기](https://github.com/Seonggyu0806/embedded_systems/wiki/%ED%8C%80-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EB%B3%B4%EA%B3%A0%EC%84%9C-6-week-%5B2026%E2%80%9012%E2%80%907%5D) |시연 및 피드백 마무리|

> 📘 **[팀 프로젝트 개요](https://github.com/Seonggyu0806/embedded_systems/wiki/%ED%8C%80-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EA%B0%9C%EC%9A%94)** — 장치 구성, 시연 시나리오, 왜 이렇게 만들었나

> 📍 **[팀 프로젝트 작업현황 로드맵](https://github.com/Seonggyu0806/embedded_systems/wiki/%ED%8C%80-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%9E%91%EC%97%85%ED%98%84%ED%99%A9-%EB%A1%9C%EB%93%9C%EB%A7%B5)** — 단계별 진행 상황

>📋 **[팀 프로젝트 최종보고서](https://github.com/Seonggyu0806/embedded_systems/wiki/%ED%8C%80-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%B5%9C%EC%A2%85-%EB%B3%B4%EA%B3%A0%EC%84%9C)** - 프로젝트 내용과,팀원들 느낀점 





