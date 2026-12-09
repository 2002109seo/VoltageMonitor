# ⚡ Voltage Monitor — 실시간 전압 모니터링·보호 시스템

<p align="center">
  <img src="https://img.shields.io/badge/C++-00599C?style=flat&logo=c%2B%2B&logoColor=white"/>
  <img src="https://img.shields.io/badge/MFC-5C2D91?style=flat&logo=visualstudio&logoColor=white"/>
  <img src="https://img.shields.io/badge/Win32%20API-0078D6?style=flat&logo=windows&logoColor=white"/>
  <img src="https://img.shields.io/badge/Arduino-00878F?style=flat&logo=arduino&logoColor=white"/>
</p>

<p align="center">
  C++ MFC + Arduino Uno 기반 실시간 전압 모니터링·과전압 보호 시스템<br/>
  전압을 실시간 그래프로 표시하고, 경고·차단 기준을 넘으면 릴레이로 부하를 자동 차단하는 2인 프로젝트입니다.
</p>

---

## 📌 프로젝트 개요

Arduino Uno가 전압 센서(A0)로 공급 전압을 10ms마다 샘플링하고, 사용자가 정한 **경고 전압**과 **차단 전압**을 기준으로 NORMAL · WARNING · DANGER 상태를 판단합니다. 차단 전압을 넘으면 Arduino가 직접 릴레이를 끊고(차단 래치), 빨강 LED와 부저로 경보를 울립니다.

PC의 MFC 프로그램은 USB 시리얼(115200bps)로 측정값을 받아 실시간 그래프와 상태를 표시하고, 보호 기준 설정(SET), 시험 시작·정지(LOAD), 차단 해제(RESET) 명령을 보낸 뒤 장치의 ACK/ERR 응답으로 실제 적용 여부를 확인합니다.

> **보호 판단은 Arduino에서 합니다.** PC 연결이 끊겨도 과전압 차단은 장치에서 계속 동작하며, MFC의 RESET은 차단 해제 요청일 뿐 부하를 켜는 LOAD ON과는 별개입니다.

---

## ⚙️ 주요 기능

### 보호 기준 설정 · 장치 제어 (담당 파트)

| 기능 | 설명 |
|------|------|
| **보호 기준 설정** | 경고 전압 · 차단 전압 입력 → `SET,<경고>,<차단>` 전송 → 장치가 범위 검사 후 `ACK` / `ERR,INVALID_RANGE` 응답 |
| **시험 시작** | 기준값 적용 확인(ACK) 후 `LOAD,ON` 전송, 릴레이 ON |
| **시험 정지 · 일시정지** | `LOAD,OFF` / 일시정지(화면·그래프 고정, 과전압 보호는 계속) |
| **차단 해제** | `RESET` — 차단 래치 해제, 릴레이는 꺼진 상태 유지 |
| **연결 해제 시 안전 처리** | 연결을 끊기 전 릴레이 OFF 명령 전송 |
| **요청–응답 확인** | 요청 ID로 명령과 `ACK` / `ERR` 응답을 짝지어 이벤트 로그에 표시 |

### 전압 모니터링 · 상태 시각화

| 기능 | 설명 |
|------|------|
| **실시간 그래프** | GDI로 전압 추이와 기준선 그리기 |
| **상태 표시** | OFF · NORMAL · WARNING · DANGER, 차단 원인 표시 |
| **이벤트 로그** | 연결, 요청, 응답, TRIP / RESET / RECOVER 이벤트 기록 |
| **포트 관리** | COM 포트 새로고침 · 연결 · 해제 |

### Arduino 펌웨어

| 기능 | 설명 |
|------|------|
| **전압 측정** | A0 ADC → 분압비 적용 전압 계산, 10ms 샘플링 · 100ms 전송 |
| **과전압 차단** | 차단 전압 이상이면 시리얼 로그보다 먼저 릴레이 OFF, 차단 래치 |
| **경보 출력** | 초록 LED(정상) · 빨강 LED · 부저(3kHz) |
| **명령 처리** | SET / LOAD / RESET 검증 후 ACK · ERR 응답 |

---

## 🔄 시스템 구조

```
[전원] ─▶ [릴레이 (D7)] ─▶ [부하]
   │
   └─▶ [전압 센서] ─A0─▶ [Arduino Uno] ◀──USB Serial 115200──▶ [MFC 모니터 (PC)]
                            │  보호 판단 · 차단 래치                실시간 그래프 · 상태
                            └─▶ 초록 LED(D8) · 빨강 LED(D9) · 부저(D10)   보호 기준 설정 · 장치 제어
```

### 시리얼 프로토콜 (ASCII, LF 종료)

| PC → Arduino | 의미 |
|---|---|
| `HELLO` | 연결 확인 |
| `SET,<경고 V>,<차단 V>` | 보호 기준 설정 |
| `LOAD,ON` · `LOAD,OFF` · `LOAD,DISABLE` | 시험 시작 · 정지 · 연결 해제 전 릴레이 OFF |
| `RESET` | 차단 해제 |

| Arduino → PC | 의미 |
|---|---|
| `ACK,<요청ID>,<명령>,<결과>` | 명령 처리 완료 |
| `ERR,<요청ID>,<명령>,<사유>` | 명령 거부 (MISSING_VALUE, INVALID_RANGE, TRIP_LATCHED 등) |
| `EVENT,...` | TRIP · RESET · RECOVER 이벤트 |
| 측정 데이터 | 전압 · ADC 값 · 상태 · 차단 원인 (100ms 주기) |

---

## 🎬 시연 영상

[![시연 영상](https://img.youtube.com/vi/fP8LLD_WiUg/0.jpg)](https://youtu.be/fP8LLD_WiUg)

> 클릭하면 영상으로 이동합니다.

---

## 📁 프로젝트 구조

```
VoltageMonitor/
├── MFC_Source/
│   ├── ArduinoMonitor.cpp/.h        # MFC 애플리케이션 진입점
│   ├── ArduinoMonitorDlg.cpp/.h     # 메인 다이얼로그 (그래프 · 설정 · 제어 · 로그)
│   ├── SerialPort.cpp/.h            # 시리얼 통신 모듈
│   ├── ArduinoMonitor.rc / resource.h
│   └── ArduinoMonitor.sln
└── VoltageStudioRealHigh/
    └── VoltageStudioRealHigh.ino    # Arduino 측정 · 보호 펌웨어
```

---

## 🛠️ 기술 스택

| 분류 | 기술 |
|------|------|
| **PC 프로그램** | C++, MFC, Win32 API, GDI |
| **펌웨어** | Arduino (C++) |
| **하드웨어** | Arduino Uno, 전압 센서 모듈, 1채널 릴레이, LED, 패시브 부저 |
| **통신** | USB Serial 115200bps, ASCII 요청–응답 프로토콜 |
| **IDE** | Visual Studio 2022, Arduino IDE |

---

## 👥 팀 구성 (2인)

| 이름 | 담당 |
|------|------|
| **장서진** | **보호 기준 설정 · 장치 제어 — 경고·차단 전압 설정, 시험 시작·정지, 차단 해제, 요청–응답 확인** |
| 정원형 | 전압 모니터링 · 상태 시각화 — 실시간 그래프, 상태 표시, 이벤트 로그 |
