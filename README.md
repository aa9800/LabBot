# LabKeeper: Physical AI lab security and inventory robot

LabKeeper is an autonomous lab-security and inventory robot system for biotech labs that handle hazardous materials. A Raspberry Pi 5 robot (Raspbot) runs perception and safety decisions on the device, and a digital twin of the lab built in NVIDIA Isaac Sim shows where every storage location and item is. Administrators manage item loans and stock and watch for night-time safety and security events from a web console.

## Key facts

- Edge Physical AI: the robot runs perception and safety decisions on the Pi 5, so driving, detection and safety stops do not depend on a PC inference server.
- One unified YOLO11 nano model (10 lab item classes plus person), converted to NCNN and measured on the device: about 25.6 FPS pure inference at 320 input with 2 threads. AI is set to 10 FPS for thermal headroom while the raw video stays at about 32 FPS.
- Automatic AI actions default to Shadow Mode until verified in a real lab. The person class is still bootstrap-level and is not used for auto-tracking or alarms.
- Ultrasonic stop and safety priorities run before AI and are kept separate from network or inference delays.
- Web console with robot control, item management and an SVG top-down map that maps Isaac Sim coordinates 1:1.
- Video, AI stream, telemetry and robot commands go straight between the web and the robot's `:8080` API. One call still goes to a PC server on `:8081`: the AI checkout check on My Page (`verifyCheckoutItem` in `web/js/robot-console-data.js`, `/checkout/verify`). If that server is unreachable, the loan still goes through the QR and database (RPC) checks.
- Supabase for the database, auth and row-level security, plus Edge Functions for the chatbot and damage-report assessment.

**Tech stack:** Raspberry Pi 5, Python (`run_real.py`, `ai_vision/`), YOLO11 + NCNN, NVIDIA Isaac Sim (USD), Supabase (Postgres, Auth, Edge Functions), static HTML/CSS/JS web console (`web/`).

## Screenshots

These were captured from the real web console served locally. The database was a local mock of the Supabase API filled with **sample data** from the repo's seed files (`docs/labbot_seed_items*.sql`). Stock numbers are sample values, badges such as "SUPABASE LIVE" refer to that local mock, and the robot is offline ("ISAAC 연결 대기").

| Digital twin (Isaac Sim top view, 1:1), sample data | Admin inventory dashboard, sample data |
|---|---|
| ![Digital twin top view with a freezer item selected, sample data](docs/screenshots/digital-twin-map.png) | ![Admin dashboard with item table and status counters, sample data](docs/screenshots/admin-inventory.png) |
| Storage zones and fixtures from the Isaac Sim USD scene, drawn to scale in HTML/CSS with an SVG route overlay. Selecting an item shows its stock, expiry, shelf code, Isaac coordinates, robot stop pose and USD prim path. An item without its own mapped location, like this one, shows the centre and USD path of its storage zone. Local mock with sample data. | Stock, loans, damage reports, safety events, audits, inquiries and users in one page. The low-stock counter counts low-stock and out-of-stock items; expiry shows as a status badge on each item. Local mock with sample data. |
| **Item catalog, sample data** | **Home** |
| ![Item catalog with category filters, sample data](docs/screenshots/items-catalog.png) | ![Home page with the borrow and return guide](docs/screenshots/web-console-home.png) |
| Search and filter by location and type (equipment, reagent, consumable, PPE, safety). Each item can be reserved or located on the twin. Local mock with sample data. | Borrow and return flow: reserve an item, follow the robot, confirm with a QR scan. Served from the same local mock. |

## Quick start

The robot runs as a systemd service on the Raspberry Pi 5. See [`robot-sim/README.md`](robot-sim/README.md) for setup and manual runs.

To open the web console from a PC:

1. Copy `web/js/config.example.js` to `web/js/config.js` and fill in your Supabase project URL and anon key. `config.js` is git-ignored.
2. On a fresh Supabase project, run [`docs/labbot_schema.sql`](docs/labbot_schema.sql), then the QR permission migration [`docs/migrations/2026-08-31_qr_visible_to_borrower.sql`](docs/migrations/2026-08-31_qr_visible_to_borrower.sql). Without it, normal users cannot see the QR of the item they reserved.
3. Optional sample items: [`docs/labbot_seed_items.sql`](docs/labbot_seed_items.sql), then [`docs/labbot_seed_items_v3_grad_expansion.sql`](docs/labbot_seed_items_v3_grad_expansion.sql). **Use them only on a fresh demo database.** The first file runs `delete from items where id not in (select distinct item_id from loans)`, which deletes every existing item that has no loan.
4. Sign up in the web console, then make your account an admin in the SQL editor (new accounts start as `user`, and the admin pages and RLS policies check `profiles.role`):

```sql
update profiles set role = 'admin' where id = '<your auth user id>';
```

5. Serve the static files and open http://localhost:3000:

```sh
python -m http.server 3000 -d web
```

Without a Supabase connection the static home page still loads, but pages that need the database (catalog, admin, My Page) cannot load their data. The digital twin still draws the Isaac map and polls robot status from `:8080/telemetry` on the host that served the page.

## Team

Team project of two. I built the robot software on the Raspberry Pi, the edge AI vision, the Isaac Sim digital twin, the virtual lab, the admin and safety features, and the Supabase backend. A teammate built the first version of the web frontend (rentals, inventory, chatbot and notification UI).

---

## 한국어 설명

**Raspberry Pi 5 (Raspbot) + NVIDIA Isaac Sim 기반 엣지 Physical AI 연구실 자율 방범 로봇**

LabKeeper는 위험물이 많은 생명공학 연구실의 **물품 대여/재고 관리**와 **야간 안전/방범 감시**를 돕는 지능형 자율주행 로봇 시스템입니다. 실물 로봇과 디지털 트윈(가상 실험실)을 연동하여 관리자가 웹에서 연구실 상황을 실시간으로 직관적으로 통제할 수 있습니다.

### 저장소 구조

```text
LabKeeper/
├── docs/                     # Physical AI 아키텍처 설계 문서, DB 스키마, 시드 데이터
├── robot-sim/                # 로봇 자율주행 제어 및 내장형 AI 비전 엔진 (라즈베리파이용)
│   ├── ai_vision/            # 로봇 내장 AI 엔진 (안전규정 판단, 비주얼 서보잉)
│   ├── isaac_project/        # NVIDIA Isaac Sim 가상 실험실 디지털 트윈
│   └── run_real.py           # Physical AI 메인 통합 실행 루프
├── web/                      # 웹 콘솔 (로봇 콘솔, 물품 관리, SVG 탑다운 맵)
└── supabase/                 # Supabase Edge Functions (챗봇, 파손 신고 분석)
```

### 핵심 아키텍처: 엣지 Physical AI

이 프로젝트는 운영 중 PC AI 서버에 의존하지 않고, **로봇(Raspberry Pi 5)이 현장에서 직접 보고 판단하며 안전하게 움직이는 Physical AI 아키텍처**를 사용합니다. 통합 YOLO11 NCNN 모델, 카메라 프레임 공유, 임무·야간경비 엔진과 `:8080` API가 Pi에서 동작하며, 웹의 영상·텔레메트리·로봇 명령은 로봇 `:8080`과 직접 주고받습니다. 남은 PC `:8081` 호출은 마이페이지의 AI 대여 확인(`/checkout/verify`) 하나이며, 이 서버에 연결할 수 없어도 QR·DB(RPC) 검증으로 대여는 계속 진행됩니다. 자동 AI 행동은 실제 연구실 검증 전까지 Shadow Mode가 기본입니다.

1. **지능형 메인 제어 (`run_real.py`)**
   - 로봇 내부에서 자율 주행 제어와 AI 비전 판단을 통합 수행합니다.
   - 장애물 정지·안전 판단은 네트워크나 추론 지연과 분리하며, 사람 자동 추적은 안전 검증 이후에만 적용합니다.
2. **경량화된 내장형 AI 비전**
   - 연구실 물품 10종과 사람을 하나의 YOLO11 nano 모델로 통합하고 **NCNN으로 변환·실기기 측정**했습니다.
   - RTX 5070 PC는 학습·변환에 사용하고, Pi 운영 런타임에는 무거운 학습 프레임워크를 넣지 않는 것을 원칙으로 합니다.
   - Pi 5 실측값은 320 입력·2 threads에서 약 25.6 FPS 추론이 가능하며, 지속 운용 열 여유를 위해 AI는 10 FPS로 설정합니다. 원본 영상은 약 32 FPS를 유지합니다.
   - 사람 클래스는 초기 부트스트랩 데이터 수준이므로 자동 추적·경보 구동에는 아직 사용하지 않습니다.
3. **디지털 트윈과 저지연 웹 관제 (`web/`)**
   - 로봇이 자체 분석한 AI 영상을 PC 추론 서버를 거치지 않고 `:8080`에서 웹으로 직접 송출합니다.
   - NVIDIA Isaac Sim의 실제 좌표 데이터를 웹 SVG 맵에 1:1로 매핑하여 로봇의 위치와 연구실 상태를 한눈에 파악합니다.

### 핵심 문서

| 문서 | 용도 |
|---|---|
| [`docs/PHYSICAL_AI_EDGE_TRANSITION_PLAN.md`](docs/PHYSICAL_AI_EDGE_TRANSITION_PLAN.md) | **현재 상태, 전환 순서, 완료 기준을 정한 최우선 실행 문서** |
| [`docs/LABKEEPER_MASTER_BLUEPRINT.md`](docs/LABKEEPER_MASTER_BLUEPRINT.md) | 전체 제품 비전과 개념 설계도 |
| [`docs/ARCHITECTURE_PHYSICAL_AI.md`](docs/ARCHITECTURE_PHYSICAL_AI.md) | 목표 Physical AI 아키텍처 참고 문서 |
| [`docs/labbot_schema.sql`](docs/labbot_schema.sql) | Supabase DB 스키마 |
| [`robot-sim/README.md`](robot-sim/README.md) | 로봇 실행 방법 |

### 시작하기

로봇 실행 방법은 [`robot-sim/README.md`](robot-sim/README.md)를 참고해 주세요. 웹 콘솔은 다음 순서로 준비합니다.

1. `web/js/config.example.js`를 `web/js/config.js`로 복사해 Supabase 주소와 anon key를 채웁니다.
2. 새 Supabase 프로젝트에 `docs/labbot_schema.sql`을 실행하고, 이어서 QR 권한 마이그레이션 `docs/migrations/2026-08-31_qr_visible_to_borrower.sql`을 실행합니다. 이것이 없으면 일반 사용자가 자기가 예약한 물품의 QR을 볼 수 없습니다.
3. 샘플 물품 시드(`docs/labbot_seed_items.sql`, `docs/labbot_seed_items_v3_grad_expansion.sql`)는 **새 데모 DB에서만** 실행합니다. 첫 파일은 대여 이력이 없는 기존 물품을 모두 삭제합니다.
4. 웹에서 가입한 뒤 SQL 편집기에서 `profiles.role`을 `admin`으로 바꿔야 관리자 화면을 쓸 수 있습니다.
5. 저장소 루트에서 `python -m http.server 3000 -d web`을 실행하고 http://localhost:3000 으로 접속합니다.

### 팀 구성

2인 팀 프로젝트입니다. 라즈베리파이 로봇 소프트웨어, 엣지 AI 비전, Isaac Sim 디지털 트윈, 가상 실험실, 관리자·안전 기능, Supabase 백엔드는 제가 만들었고, 웹 프론트엔드의 첫 버전(대여, 재고, 챗봇, 알림 화면)은 팀원이 만들었습니다.
