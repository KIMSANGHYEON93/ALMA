# VIVARA — The Origin of Your Life, Visualized

> 삶의 모든 데이터에 의미를 부여하고, 관계를 발견하고, 성장의 방향을 제시하는 인지 엔진

VIVARA는 사용자의 목표, 습관, 지식을 관리하고 성장을 돕는 AI 인지 엔진입니다. 대화를 기억하고, 패턴을 학습하며, 관계를 시각화하고, 반복 작업을 자동화합니다.

> **포트폴리오 프로젝트** — 1인이 설계·백엔드·프론트엔드·인프라를 모두 맡아 2026년 3월부터 개발했습니다. 상용 서비스가 아니라 설계와 구현 역량을 보여 주기 위해 공개한 저장소입니다.

## 프로젝트 요약

| 항목 | 내용 |
|------|------|
| 기간 | 2026.03 ~ 2026.09 (커밋 기준) |
| 인원 | 1인 (설계 · 백엔드 · 프론트엔드 · 인프라) |
| 핵심 아이디어 | 흩어진 대화 · 목표 · 습관 · 지식을 하나의 온톨로지 그래프로 연결하고, LLM이 그래프의 관계를 해석해 다음 행동을 제안 |
| 개발 방식 | 도메인 주도 설계(DDD), 명세 우선(spec → plan → 구현), 테스트 주도 개발, Claude Code 기반 자율 개발 + 품질 게이트 |

## 핵심 설계 결정

| 문제 | 결정 | 이유 |
|------|------|------|
| FastAPI가 슬래시 차이로 308 리다이렉트할 때 `Authorization` 헤더가 사라짐 | `redirect_slashes=False` | 리다이렉트 과정에서 인증 정보 유실 방지 |
| 사용자의 LLM API 키와 Google OAuth 토큰 저장 | Fernet 암호화 후 `users.preferences`에 저장 | DB가 유출돼도 비밀값을 바로 쓸 수 없게 함 |
| passlib 4.x와 bcrypt 호환 문제 | bcrypt 직접 사용 | 중간 라이브러리 의존 제거 |
| Supabase pgbouncer가 prepared statement를 유지하지 못함 | `statement_cache_size=0` | 연결 풀러 환경의 쿼리 오류 방지 |
| 공유 DB에서 테스트끼리 데이터 오염 | SAVEPOINT 기반 테스트 격리 | 테스트 재현성 확보 |
| LLM이 추출한 지식의 정확도가 제각각 | 신뢰도 ≥0.8 자동 확정, 0.5~0.8 검토 대기, <0.5 폐기 | 허위 정보가 그래프에 쌓이는 것을 막음 |
| 한 LLM 업체 장애 시 서비스 중단 | Claude / GPT / Gemini 폴백 체인 | 가용성과 비용 조절 |

## Features

| Feature | Description |
|---------|-------------|
| **AI Chat** | Claude/GPT/Gemini 멀티 LLM + 자동 폴백 |
| **Goals** | 목표 설정, 마일스톤 추적, 진행률 관리 |
| **Habits** | 습관 CRUD, 유연한 주기, streak 계산, 체크인 |
| **Analytics** | 히트맵, 트렌드, 완료율, 상관관계, AI 코칭 |
| **Knowledge** | 텍스트/URL 문서 수집, 벡터 검색, RAG |
| **Automation** | 이벤트 기반 패턴 감지, 자동화 규칙 실행 |
| **Retrospective** | 주간 회고, LLM 인사이트, 성장 대시보드 |
| **Calendar** | Google Calendar 연동, RRULE 반복 이벤트 |
| **Multi-Channel** | Web, CLI, Telegram |

## Architecture

```
┌────────────────────────────────────────────────────┐
│                    Frontend                         │
│         Next.js 14 · React 18 · Tailwind CSS        │
│    Chart.js · react-markdown · WebSocket client      │
└──────────────────────┬─────────────────────────────┘
                       │ REST / WebSocket
┌──────────────────────┴─────────────────────────────┐
│                     Backend                         │
│              FastAPI · Python 3.14                   │
│                                                     │
│  ┌─────────┐ ┌──────────┐ ┌────────────┐           │
│  │   API   │ │ Gateway  │ │   Core     │           │
│  │ Routers │ │ CLI/TG   │ │ Events/LLM │           │
│  └────┬────┘ └────┬─────┘ └─────┬──────┘           │
│       │           │             │                   │
│  ┌────┴───────────┴─────────────┴──────┐            │
│  │          Domain Services             │            │
│  │                                      │            │
│  │  Chat · Growth · Habit · Knowledge   │            │
│  │  Memory · Integration · Automation   │            │
│  │  Insight · Identity                  │            │
│  └──────────────────┬───────────────────┘            │
│                     │                               │
│  ┌──────────────────┴───────────────────┐            │
│  │        Infrastructure                 │            │
│  │  SQLAlchemy 2.0 · pgvector · Alembic  │            │
│  │  Claude/OpenAI/Gemini · Fernet crypto │            │
│  └──────────────────────────────────────┘            │
└──────────────────────┬─────────────────────────────┘
                       │
        ┌──────────────┴──────────────┐
        │   PostgreSQL 17 + pgvector   │
        │        (Supabase)            │
        └─────────────────────────────┘
```

### DDD Bounded Contexts

```
domain/
├── identity/       # Auth, JWT, user profiles
├── chat/           # Chat service, conversation history
├── memory/         # Vector search, embeddings
├── growth/         # Goals, milestones, progress
├── habit/          # Habits, check-ins, streaks, analytics, calendar sync
├── insight/        # Retrospectives, LLM insights
├── integration/    # Google Calendar, intent detection
├── automation/     # Event-driven rules, pattern detection
├── knowledge/      # Documents, chunking, RAG
├── notification/   # Notifications
└── ontology/       # Semantic extraction, refinement pipeline, graph reasoning
```

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python 3.14, FastAPI, SQLAlchemy 2.0 async |
| Frontend | Next.js 14, React 18, Tailwind CSS, Chart.js |
| Database | PostgreSQL 17 + pgvector (Supabase) |
| LLM | Claude API, OpenAI API, Google Gemini |
| Embeddings | Gemini / OpenAI (768d vectors) |
| Auth | JWT (access + refresh tokens) |
| Calendar | Google Calendar API + OAuth2 |
| Events | In-memory event bus + PostgreSQL event store |

## Quick Start

### Prerequisites

- Python 3.12+
- Node.js 18+
- PostgreSQL with pgvector (or Supabase account)

### Backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -e ".[dev]"

# .env 설정
cp .env.example .env
# DATABASE_URL, ANTHROPIC_API_KEY 등 설정

# DB 마이그레이션
alembic upgrade head

# 서버 시작
uvicorn alma.main:app --reload --port 8000
```

### Frontend

```bash
cd frontend
npm install

# 개발 서버 (API 프록시 → localhost:8000)
npm run dev
```

### CLI Client

```bash
cd backend
source .venv/bin/activate
python -m alma.cli --email user@example.com --password your-password
```

## API Documentation

서버 시작 후: http://localhost:8000/docs (Swagger UI)

### Key Endpoints

| Category | Endpoint | Description |
|----------|----------|-------------|
| Auth | `POST /api/auth/register` | 회원가입 |
| Auth | `POST /api/auth/login` | 로그인 |
| Chat | `WS /api/chat/ws/{id}` | WebSocket 채팅 |
| Chat | `POST /api/chat/message` | REST 채팅 (CLI/Telegram) |
| Goals | `GET/POST /api/goals` | 목표 CRUD |
| Habits | `GET/POST /api/habits` | 습관 CRUD |
| Habits | `POST /api/habits/{id}/checkin` | 체크인 |
| Habits | `GET /api/habits/today` | 오늘 요약 |
| Analytics | `GET /api/habits/analytics/*` | 통계 (히트맵/트렌드/완료율/상관관계) |
| Knowledge | `GET/POST /api/knowledge` | 지식 CRUD |
| Knowledge | `POST /api/knowledge/search` | 벡터 검색 |
| Automations | `GET/POST /api/automations` | 자동화 규칙 |
| LLM | `GET /api/llm/models` | 사용 가능한 모델 목록 |
| Settings | `GET/PUT /api/users/me/preferences` | 사용자 설정 |
| Calendar | `POST /api/integrations/google/connect` | Google Calendar 연동 |
| Telegram | `POST /api/telegram/webhook` | Telegram 봇 webhook |

## Testing

```bash
cd backend
source .venv/bin/activate
export $(grep -v '^#' .env | xargs)

# 전체 테스트
pytest tests/ -v

# 특정 모듈
pytest tests/test_habit_service.py -v
pytest tests/test_automation.py -v
pytest tests/test_knowledge.py -v

# Lint
ruff check src/ tests/
```

## Project Stats

2026년 12월 기준:

- **197 commits** on `feature/phase1-mvp`
- **337 tracked files**
- **211 test functions** in 39 test files
- **~100 API route handlers**
- **11 DDD bounded contexts**

## Environment Variables

```env
# Required
DATABASE_URL=postgresql+asyncpg://...
ANTHROPIC_API_KEY=sk-ant-...

# Optional LLM
OPENAI_API_KEY=sk-...
GEMINI_API_KEY=...

# Auth
JWT_SECRET=your-secret-key

# Google Calendar
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...
GOOGLE_REDIRECT_URI=http://localhost:8000/api/integrations/google/callback
ENCRYPTION_KEY=...

# Telegram
TELEGRAM_BOT_TOKEN=...
TELEGRAM_ALLOWED_USERS=123456,789012
```

## License

Private — All rights reserved.
