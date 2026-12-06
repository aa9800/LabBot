# LabKeeper — Physical AI 기반 지능형 연구실 자율 방범 로봇

**Raspberry Pi 5 (Raspbot) + NVIDIA Isaac Sim 기반 엣지 Physical AI 전환 프로젝트**

## English summary

LabKeeper is an autonomous lab-security and inventory robot system for biotech labs that handle hazardous materials. It combines a Raspberry Pi 5 robot (Raspbot) with a digital twin of the lab built in NVIDIA Isaac Sim, so an administrator can manage item loans and stock and watch for night-time safety and security events from a web console.

**Key features**
- Edge Physical AI: the robot itself runs perception and safety decisions on the Pi 5, without depending on a PC inference server during operation.
- One unified YOLO11 nano model (10 lab item classes plus person), converted to NCNN and measured on the device (about 25.6 FPS inference at 320 input, 2 threads; AI is set to 10 FPS for thermal headroom).
- Automatic AI actions default to Shadow Mode until verified in a real lab; the person class is still bootstrap-level and is not used for auto-tracking or alarms.
- Web console with robot control, item management and an SVG top-down map that maps Isaac Sim coordinates 1:1.
- Direct low-latency video from the robot (`:8080`) to the web, bypassing a PC inference server.

**Tech stack** — Raspberry Pi 5, Python (`run_real.py`, `ai_vision/`), YOLO11 + NCNN, NVIDIA Isaac Sim, Supabase (DB), web frontend (`web/`).

**Quick start** — the robot runs as a systemd service on the Raspberry Pi 5 (see `robot-sim/README.md`). To open the web console from a PC on the same network, copy `web/js/config.example.js` to `web/js/config.js`, fill in your Supabase URL and anon key, then:
```sh
cd web
python -m http.server 3000
```
and open http://localhost:3000.

**Team project** — Team project of two. I built the robot software on the Raspberry Pi, the edge AI vision, the Isaac Sim digital twin, the virtual lab, the admin and safety features, and the Supabase backend. A teammate built the first version of the web frontend (rentals, inventory, chatbot and notification UI).

**Screenshots** (web console served locally without a database connection, so live inventory and robot status are empty)

| Web console | Digital twin map (Isaac Sim coordinates, 1:1) |
|---|---|
| ![LabBot web console home](docs/screenshots/web-console-home.png) | ![Digital twin top view](docs/screenshots/digital-twin-map.png) |

_한국어 설명은 아래에 있습니다._


LabKeeper는 위험물이 많은 생명공학 연구실의 **물품 대여/재고 관리**와 **야간 안전/방범 감시**를 돕는 지능형 자율주행 로봇 시스템입니다. 실물 로봇과 디지털 트윈(가상 실험실)을 연동하여 관리자가 웹에서 연구실 상황을 실시간으로 직관적으로 통제할 수 있습니다.

## 📂 저장소 구조

```text
LabKeeper/
├── docs/                     # Physical AI 아키텍처 마스터 설계도 및 DB 스키마
├── robot-sim/                # 로봇 자율주행 제어 및 내장형 AI 비전 엔진 (라즈베리파이용)
│   ├── ai_vision/            # 로봇 내장 AI 엔진 (안전규정 판단, 비주얼 서보잉)
│   ├── isaac_project/        # NVIDIA Isaac Sim 가상 실험실 디지털 트윈
│   └── run_real.py           # Physical AI 메인 통합 실행 루프
├── web/                      # 사용자 웹 프론트엔드 (로봇 콘솔, 물품 관리, SVG 탑다운 맵)
└── supabase/                 # 백엔드 DB 연동
```

## 🛠️ 핵심 아키텍처: 엣지 Physical AI

이 프로젝트는 운영 중 PC AI 서버에 의존하지 않고, **로봇(Raspberry Pi 5)이 현장에서 직접 보고 판단하며 안전하게 움직이는 Physical AI 아키텍처**를 사용합니다. 통합 YOLO11 NCNN 모델, 카메라 프레임 공유, 임무·야간경비 엔진과 `:8080` API가 Pi에서 동작하며 웹의 운영 경로는 PC `:8081`을 사용하지 않습니다. 자동 AI 행동은 실제 연구실 검증 전까지 Shadow Mode가 기본입니다.

1. **지능형 메인 제어 (`run_real.py`)**
   - 로봇 내부에서 자율 주행 제어와 AI 비전 판단을 통합 수행합니다.
   - 장애물 정지·안전 판단은 네트워크나 추론 지연과 분리하며, 사람 자동 추적은 안전 검증 이후에만 적용합니다.
2. **경량화된 내장형 AI 비전**
   - 연구실 물품 10종과 사람을 하나의 YOLO11 nano 모델로 통합하고 **NCNN으로 변환·실기기 측정**했습니다.
   - RTX 5070 PC는 학습·변환에 사용하고, Pi 운영 런타임에는 무거운 학습 프레임워크를 넣지 않는 것을 원칙으로 합니다.
   - Pi 5 실측값은 320 입력·2 threads에서 약 25.6 FPS 추론 가능이며, 지속 운용 열 여유를 위해 AI 10 FPS로 설정합니다. 원본 영상은 약 32 FPS를 유지합니다.
   - 사람 클래스는 초기 부트스트랩 데이터 수준이므로 자동 추적·경보 구동에는 아직 사용하지 않습니다.
3. **디지털 트윈 & 초저지연 웹 관제 (`web/`)**
   - 로봇이 자체 분석한 AI 영상을 PC 추론 서버를 거치지 않고 `:8080`에서 웹으로 직결 송출합니다.
   - NVIDIA Isaac Sim의 실제 좌표 데이터를 웹 SVG 맵에 1:1로 매핑하여 로봇의 위치와 연구실 상태를 한눈에 파악합니다.

## 📄 핵심 문서 안내

| 문서 | 용도 |
|---|---|
| `docs/PHYSICAL_AI_EDGE_TRANSITION_PLAN.md` | **현재 상태, 전환 순서, 완료 기준을 정한 최우선 실행 문서** |
| `docs/LABKEEPER_MASTER_BLUEPRINT.md` | 전체 제품 비전과 개념 설계도 |
| `docs/ARCHITECTURE_PHYSICAL_AI.md` | 목표 Physical AI 아키텍처 참고 문서 |
| `docs/labbot_schema.sql` | Supabase DB 세팅 스키마 파일 |
| `robot-sim/README.md` | 로봇 실행 방법 가이드 |

## 🚀 시작하기

로봇 실행 방법은 `robot-sim/README.md`를 참고해 주세요. 웹 UI는 `web/js/config.example.js`를 `web/js/config.js`로 복사해 Supabase 주소와 anon key를 채운 뒤, `web/` 폴더에서 `python -m http.server 3000`을 실행하고 `http://localhost:3000`으로 접속해 확인하실 수 있습니다.
