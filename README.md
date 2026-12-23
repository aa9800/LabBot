# LabKeeper: Physical AI Lab Security & Inventory Robot

![Raspberry Pi 5](https://img.shields.io/badge/Edge-Raspberry%20Pi%205-C51A4A?style=flat-square)
![YOLO11 NCNN](https://img.shields.io/badge/Vision-YOLO11%20%2B%20NCNN-0A66C2?style=flat-square)
![NVIDIA Isaac Sim](https://img.shields.io/badge/Digital%20Twin-NVIDIA%20Isaac%20Sim-76B900?style=flat-square)

LabKeeper is a lab-security and inventory robot for biotech labs handling hazardous materials, built twice: a Raspberry Pi 5 robot (Raspbot) that runs perception and safety decisions on-device, and the same robot in an NVIDIA Isaac Sim model of a lab. One web console handles loans, stock and night-time monitoring, and can switch its controls between the real robot and Isaac Sim.

**Simulation at a glance** ([`robot-sim/isaac_project/`](robot-sim/isaac_project/)): a 14 × 26 m lab generated as a USD scene from Python ([`build_lab_asset.py`](robot-sim/isaac_project/build_lab_asset.py)), a skid-steer robot using the measured wheel diameter and track width, and a headless patrol test over a 23-point route ([`isaac_patrol_route_test.py`](robot-sim/isaac_project/isaac_patrol_route_test.py)). On 2026-12-22 one simulated lap ended 0.161 m from its start ([measurement](docs/measurements/2026-12-22-isaac-patrol.md)). The simulated robot is kinematic, so wheel slip and friction are not simulated.

| The robot in the Isaac Sim lab | Recorded path of one patrol lap |
| :---: | :---: |
| ![Isaac Sim render of the robot on the lab floor](docs/screenshots/isaac-sim-robot.jpg) | ![Top view of the lab with the recorded patrol path in green](docs/screenshots/isaac-sim-patrol-lap.jpg) |

[한국어 설명으로 이동](#한국어-설명)

---

## Screenshots

> [!NOTE]
> All web console screenshots below were captured from the real web console served locally against a **local mock of the Supabase API** populated with **sample data** from [`docs/labbot_seed_items.sql`](docs/labbot_seed_items.sql) and [`docs/labbot_seed_items_v3_grad_expansion.sql`](docs/labbot_seed_items_v3_grad_expansion.sql). Stock counts are sample values, badges such as `SUPABASE LIVE` reflect that local mock (not a live Supabase connection), and the robot is offline (`ISAAC 연결 대기`).

| Digital Twin (Isaac Sim Top View, 1:1) — Sample Data | Admin Inventory Dashboard — Sample Data |
| :---: | :---: |
| ![Digital twin top view with a freezer item selected, sample data](docs/screenshots/digital-twin-map.png) | ![Admin dashboard with item table and status counters, sample data](docs/screenshots/admin-inventory.png) |
| Storage zones and fixtures from the Isaac Sim USD scene, drawn to scale in HTML/CSS with an SVG route overlay. Selecting an item displays its stock, expiry, shelf code, Isaac coordinates, robot stop pose, and USD prim path. Items without an individual mapped position fall back to the center coordinates and USD path of the fixture linked to their storage zone (for example, the selected `DNA ladder` displays `/World/East/Freezer_80C_1` for `LAB-F01`). | Stock, loans, damage reports, safety events, audits, inquiries, and users in a single view. The low-stock counter combines low-stock and out-of-stock items; expiry is shown as a status badge per item. |

| Item Catalog — Sample Data | Home (Borrow & Return Guide) — Local Mock |
| :---: | :---: |
| ![Item catalog with category filters, sample data](docs/screenshots/items-catalog.png) | ![Home page with the borrow and return guide](docs/screenshots/web-console-home.png) |
| Search and filter by location and category (equipment, reagent, consumable, PPE, safety). Each item can be reserved or located directly on the digital twin. | Guided borrow and return flows: for borrowing, reserve an item, start pickup on My Page, and confirm with a QR scan; for returns, start a return from an active loan and re-scan the QR to restock. When the robot can move and the item's storage location is mapped, it guides to that item's storage location; QR confirmation still proceeds if it cannot move. |

---

## Highlights & Architecture

- **Edge Physical AI**: Driving, detection, and safety stops run directly on the Raspberry Pi 5 without relying on a PC inference server during operation.
- **On-Device Unified Vision**: Runs YOLO11 nano converted to NCNN directly on Pi 5. The current default model (`lab_guardian_unified90_ncnn`) unifies 90 classes (80 COCO classes + 10 lab item classes) at `416` input size (`416×320`). An earlier 11-class baseline (10 lab item classes + `person`) measured **~25.6 FPS** pure inference on Pi 5 (`320` input, `2` threads). The default systemd service sets the active inference target to **10 FPS** (`LABKEEPER_AI_TARGET_FPS=10`, dropping to a **3 FPS** idle default target) for thermal headroom. The transition plan recorded **~32 FPS** raw video; the current camera config locks capture at **30 FPS**, encoding raw MJPEG at **30 FPS** with active viewers and **2 FPS** when idle.
- **Safety-First Control**: Ultrasonic obstacle stops and safety priorities execute ahead of AI and are decoupled from network or inference latency; automatic person tracking is only enabled after separate safety verification.
- **Direct Web-to-Robot API (`:8080`)**: Raw video, AI stream, telemetry, and robot commands travel directly between the web console and the robot's `:8080` API.
- **1:1 Digital Twin**: The web console renders an HTML/CSS + SVG top-down map aligned 1:1 with NVIDIA Isaac Sim coordinates.
- **Supabase Backend**: Handles database, authentication, and row-level security (RLS), with Edge Functions for the chatbot and damage-report assessment.

## Tech Stack

| Layer | Technology |
| --- | --- |
| **Edge Robot** | Raspberry Pi 5 (Raspbot), Python (`robot-sim/run_real.py`, `robot-sim/ai_vision/`) |
| **Edge AI Vision** | YOLO11 nano + NCNN (trained/converted on RTX 5070 PC; lightweight inference runtime on Pi) |
| **Digital Twin** | NVIDIA Isaac Sim (USD) |
| **Web Console** | Static HTML, CSS, JavaScript (`web/`), SVG top-down map |
| **Backend** | Supabase (PostgreSQL, Auth, RLS, Edge Functions) |

## Repository Structure

```text
LabBot/
├── docs/                 # Physical AI architecture docs, DB schema, migrations, seed data
├── robot-sim/            # Raspberry Pi autonomous control & on-device AI vision
│   ├── ai_vision/        # On-device AI engine (safety rules, visual servoing)
│   ├── isaac_project/    # NVIDIA Isaac Sim virtual lab digital twin
│   └── run_real.py       # Main Physical AI runtime loop
├── web/                  # Static web console (robot control, inventory, SVG top-down map)
└── supabase/             # Supabase Edge Functions (chatbot, damage assessment)
```

## Quick Start

### 1. Robot & Digital Twin
- **Raspberry Pi 5 robot**: Runs as a systemd service (`labkeeper-robot.service`). See [`robot-sim/README.md`](robot-sim/README.md) for setup and manual execution.
- **Isaac Sim digital twin**: See [`robot-sim/isaac_project/README.md`](robot-sim/isaac_project/README.md).

### 2. Web Console (PC)
1. Copy [`web/js/config.example.js`](web/js/config.example.js) to `web/js/config.js` and enter your Supabase project URL and anon key (`config.js` is git-ignored).
2. On a fresh Supabase project, run [`docs/labbot_schema.sql`](docs/labbot_schema.sql), followed by the QR permission migration [`docs/migrations/2026-08-31_qr_visible_to_borrower.sql`](docs/migrations/2026-08-31_qr_visible_to_borrower.sql). Without this migration, regular users cannot view the QR code for items they reserved.
3. *(Optional, fresh demo DB only)* Load sample items with [`docs/labbot_seed_items.sql`](docs/labbot_seed_items.sql), then [`docs/labbot_seed_items_v3_grad_expansion.sql`](docs/labbot_seed_items_v3_grad_expansion.sql).
   > [!WARNING]
   > **Use seed files only on a fresh demo database.** `docs/labbot_seed_items.sql` executes `delete from items where id not in (select distinct item_id from loans)`, deleting every existing item that has no loan history.
4. Sign up in the web console, then promote your account to `admin` in the Supabase SQL Editor (new accounts default to `user`, and admin pages/RLS check `profiles.role`):
   ```sql
   update profiles set role = 'admin' where id = '<your auth user id>';
   ```
5. Serve the static files from the repository root and open `http://localhost:3000`:
   ```sh
   python -m http.server 3000 -d web
   ```

> Without a Supabase connection, the static home page still loads, but database-backed pages (catalog, admin, My Page) cannot load data. The digital twin still renders the Isaac map and polls robot status from `:8080/telemetry` on the host serving the page.

## Limitations & Current Status

- **Shadow Mode for tracking & security alarms**: Automatic person tracking and security alarms remain disabled (Shadow Mode) until verified in a real lab; however, during coordinate patrol, person detection is already used by default to pause in front of a person and sound a warning beep.
- **Real-lab validation pending for `person` detection**: The earlier 11-class baseline used bootstrap-level `person` data; the current 90-class model was retrained with COCO replay data, but still requires real-lab verification before enabling automatic person tracking or security alarms.
- **One remaining PC `:8081` call**: AI checkout verification on My Page (`verifyCheckoutItem` in [`web/js/robot-console-data.js`](web/js/robot-console-data.js), `/checkout/verify`) still calls a PC server on `:8081`. If that server is unreachable, loans still proceed through QR and database (RPC) checks.
- **Mock data in screenshots**: Screenshots were captured using a local mock of the Supabase API with sample seed data; `SUPABASE LIVE` indicates the local mock rather than a live backend connection, and the robot is offline (`ISAAC 연결 대기`).

## Role & Team

2-person team project:
- **My role**: Raspberry Pi robot software, edge AI vision, NVIDIA Isaac Sim digital twin, virtual lab, admin and safety features, and Supabase backend.
- **Teammate**: First version of the web frontend (rentals, inventory, chatbot, and notification UI).
- **AI tools**: AI coding tools (Claude) helped write the code; the commits record it as co-author.

## Documentation

| Document | Purpose |
| --- | --- |
| [`docs/PHYSICAL_AI_EDGE_TRANSITION_PLAN.md`](docs/PHYSICAL_AI_EDGE_TRANSITION_PLAN.md) | Primary execution plan: current status, transition order, and completion criteria |
| [`docs/LABKEEPER_MASTER_BLUEPRINT.md`](docs/LABKEEPER_MASTER_BLUEPRINT.md) | Overall product vision and conceptual blueprint |
| [`docs/ARCHITECTURE_PHYSICAL_AI.md`](docs/ARCHITECTURE_PHYSICAL_AI.md) | Target Physical AI architecture reference |
| [`docs/labbot_schema.sql`](docs/labbot_schema.sql) | Supabase PostgreSQL schema |
| [`robot-sim/README.md`](robot-sim/README.md) | Raspberry Pi 5 robot setup and runtime guide |
| [`robot-sim/isaac_project/README.md`](robot-sim/isaac_project/README.md) | NVIDIA Isaac Sim digital twin guide |
| [`supabase/functions/README.md`](supabase/functions/README.md) | Supabase Edge Functions backup and deployment guide |

---

## 한국어 설명

**Raspberry Pi 5 (Raspbot) + NVIDIA Isaac Sim 기반 엣지 Physical AI 연구실 자율 방범·물품 관리 로봇**

LabKeeper는 위험물을 다루는 생명공학 연구실의 **물품 대여/재고 관리**와 **야간 안전/방범 감시**를 지원하는 자율주행 로봇 시스템입니다. 실물 로봇(Raspberry Pi 5)에서 비전 추론과 안전 판단을 직접 수행하고, NVIDIA Isaac Sim 1:1 디지털 트윈과 웹 콘솔을 연동해 관리자가 웹에서 연구실 상황을 실시간으로 관제·통제할 수 있습니다.

### 핵심 아키텍처 및 성능

1. **로봇 내장형 통합 제어 (`robot-sim/run_real.py`)**
   - 운영 중 PC AI 서버에 의존하지 않고 Raspberry Pi 5가 직접 보고 판단하며, 카메라 프레임 공유(`FrameBroker`), 임무·야간경비 엔진, `:8080` API를 Pi에서 함께 실행합니다.
   - 초음파 장애물 정지와 안전 우선순위를 AI보다 먼저 적용해 네트워크·추론 지연과 분리하며, 사람 자동 추적은 별도 안전 검증 이후에만 적용합니다.
2. **경량 엣지 AI 비전 (YOLO11 nano + NCNN)**
   - 현재 기본 배포 모델(`lab_guardian_unified90_ncnn`)은 COCO 80종과 연구실 물품 10종을 통합한 **90클래스 NCNN 모델**이며 입력 크기 설정값은 `416`(`416×320`)입니다.
   - 이전 11클래스 통합 모델(연구실 물품 10종 + 사람)의 **Pi 5 실측 성능**은 `320` 입력·`2` threads 기준 순수 추론 **약 25.6 FPS**였습니다.
   - RTX 5070 PC는 학습·변환에 사용하고, Pi 운영 런타임에는 무거운 학습 프레임워크를 넣지 않는 것을 원칙으로 합니다.
   - 지속 운용 열 여유를 위해 기본 서비스(`labkeeper-robot.service`)의 활성 시 추론 목표는 **10 FPS**(`LABKEEPER_AI_TARGET_FPS=10`), 대기 중 기본 목표는 **3 FPS**로 조절합니다. 전환 계획 문서는 원본 영상을 **약 32 FPS**로 기록했으나, 현재 카메라 설정은 **30 FPS** 캡처로 고정되며 시청자가 있으면 **30 FPS**, 없으면 **초당 2장(2 FPS)**으로 인코딩합니다.
3. **디지털 트윈과 저지연 웹 관제 (`web/`)**
   - 영상, AI 스트림, 텔레메트리, 로봇 명령을 PC 추론 서버 없이 로봇 `:8080` API와 직접 주고받습니다.
   - NVIDIA Isaac Sim 실제 좌표를 웹 HTML/CSS + SVG 탑다운 맵에 1:1로 매핑하여 디지털 트윈에서 로봇의 위치와 연구실 상태를 한눈에 확인합니다.

### 기술 스택

| 영역 | 기술 |
| --- | --- |
| **엣지 로봇** | Raspberry Pi 5 (Raspbot), Python (`run_real.py`, `ai_vision/`) |
| **엣지 AI 비전** | YOLO11 nano + NCNN (RTX 5070 PC 학습·변환 / Pi 경량 추론) |
| **디지털 트윈** | NVIDIA Isaac Sim (USD) |
| **웹 콘솔** | 정적 HTML/CSS/JS (`web/`), SVG 탑다운 맵 |
| **백엔드** | Supabase (PostgreSQL, Auth, RLS, Edge Functions) |

### 시작하기

로봇 실행 방법은 [`robot-sim/README.md`](robot-sim/README.md), Isaac Sim 실행 방법은 [`robot-sim/isaac_project/README.md`](robot-sim/isaac_project/README.md)를 참고하세요. 웹 콘솔은 아래 순서로 준비합니다.

1. [`web/js/config.example.js`](web/js/config.example.js)를 `web/js/config.js`로 복사해 Supabase 주소와 anon key를 입력합니다(`config.js`는 git 제외).
2. 새 Supabase 프로젝트에 [`docs/labbot_schema.sql`](docs/labbot_schema.sql)을 실행하고, 이어서 QR 권한 마이그레이션 [`docs/migrations/2026-08-31_qr_visible_to_borrower.sql`](docs/migrations/2026-08-31_qr_visible_to_borrower.sql)을 적용합니다. 미적용 시 일반 사용자가 자신이 예약한 물품의 QR을 볼 수 없습니다.
3. *(선택, 새 데모 DB 전용)* 샘플 물품 시드([`docs/labbot_seed_items.sql`](docs/labbot_seed_items.sql), [`docs/labbot_seed_items_v3_grad_expansion.sql`](docs/labbot_seed_items_v3_grad_expansion.sql))는 **새 데모 DB에서만** 실행합니다. 첫 번째 파일은 대여 이력이 없는 기존 물품을 모두 삭제합니다.
4. 웹에서 가입한 뒤 Supabase SQL 편집기에서 `profiles.role`을 `admin`으로 변경해야 관리자 화면을 사용할 수 있습니다.
5. 저장소 루트에서 아래 명령을 실행하고 `http://localhost:3000`으로 접속합니다.
   ```sh
   python -m http.server 3000 -d web
   ```

### 현재 한계 및 주의사항

- **자동 추적·방범 경보 Shadow Mode**: 사람 자동 추적과 방범 경보는 실제 연구실 검증 전까지 Shadow Mode로 비활성화됩니다. 다만 기본 설정에서도 좌표 순찰 중 사람 탐지 결과로 앞 사람 대기 및 경고음은 작동합니다.
- **사람 탐지 실환경 검증 필요**: 초기 부트스트랩 데이터 한계는 이전 11클래스 모델 기준이며, 현재 90클래스 모델은 COCO 데이터를 섞어 재학습했습니다. 다만 실제 연구실 검증이 남아 있어 자동 추적과 방범 경보는 비활성 상태를 유지합니다.
- **PC `:8081` 잔여 호출 1건**: 마이페이지의 AI 대여 확인(`verifyCheckoutItem`, `/checkout/verify`)은 PC `:8081` 서버를 호출합니다. 서버에 연결할 수 없어도 QR·DB(RPC) 검증으로 대여는 정상 진행됩니다.
- **스크린샷 안내**: 상단 스크린샷은 로컬 mock Supabase API에 샘플 시드 데이터를 넣어 촬영했습니다. 화면에 보이는 `SUPABASE LIVE` 배지는 실제 Supabase 연결이 아니라 로컬 mock 기준이며, 로봇은 오프라인(`ISAAC 연결 대기`) 상태입니다.

### 역할 및 팀 구성

2인 팀 프로젝트입니다.
- **본인 담당**: 라즈베리파이 로봇 소프트웨어, 엣지 AI 비전, Isaac Sim 디지털 트윈, 가상 실험실, 관리자·안전 기능, Supabase 백엔드
- **팀원 담당**: 웹 프론트엔드 첫 버전(대여, 재고, 챗봇, 알림 화면)
- **AI 도구**: 코드 작성에 AI 코딩 도구(Claude)의 도움을 받았으며, 커밋에 공동 작성자로 기록되어 있습니다.

### 핵심 문서

| 문서 | 용도 |
| --- | --- |
| [`docs/PHYSICAL_AI_EDGE_TRANSITION_PLAN.md`](docs/PHYSICAL_AI_EDGE_TRANSITION_PLAN.md) | **현재 상태, 전환 순서, 완료 기준을 정한 최우선 실행 문서** |
| [`docs/LABKEEPER_MASTER_BLUEPRINT.md`](docs/LABKEEPER_MASTER_BLUEPRINT.md) | 전체 제품 비전과 개념 설계도 |
| [`docs/ARCHITECTURE_PHYSICAL_AI.md`](docs/ARCHITECTURE_PHYSICAL_AI.md) | 목표 Physical AI 아키텍처 참고 문서 |
| [`docs/labbot_schema.sql`](docs/labbot_schema.sql) | Supabase DB 스키마 |
| [`robot-sim/README.md`](robot-sim/README.md) | 라즈베리파이 로봇 실행 방법 |
| [`robot-sim/isaac_project/README.md`](robot-sim/isaac_project/README.md) | NVIDIA Isaac Sim 디지털 트윈 안내 |
| [`supabase/functions/README.md`](supabase/functions/README.md) | Supabase Edge Functions 백업·배포 안내 |
