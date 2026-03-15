# PreLaunch - Project Conventions

## Overview

PreLaunch는 AI 에이전트 기반 가상 시장 검증 플랫폼입니다.
MVP/프로토타입을 실제 출시 전에 가상 유저 에이전트가 사용해보고, 소셜 시뮬레이션을 통해 시장 반응을 예측합니다.

## Tech Stack

- **Backend**: Python 3.12+ (FastAPI)
- **Frontend**: Next.js 15+ / React 19 / TypeScript / Tailwind CSS / shadcn/ui
- **Multi-Agent Simulation**: OASIS (camel-ai/oasis) — 소셜 미디어 시뮬레이션 프레임워크
- **Knowledge Graph**: Zep Cloud — GraphRAG 기반 지식 그래프
- **Browser Automation**: Playwright — 에이전트의 실제 제품 사용
- **LLM**: OpenAI GPT-4o / Anthropic Claude (via LiteLLM)
- **Database**: SQLite (OASIS 내부) + PostgreSQL (서비스 DB)

## Architecture

```
사용자 → Web UI → FastAPI Backend
                      │
         ┌────────────┼────────────┐
         ▼            ▼            ▼
   Playwright    OASIS Env     Zep Cloud
   (제품 체험)   (소셜 시뮬)   (지식 그래프)
```

## Key Concepts

- **Product Crawl**: Playwright로 대상 MVP/제품의 구조와 기능을 자동 파악
- **Feature Ontology**: LLM이 제품 기능 온톨로지를 자동 생성 → Zep 그래프에 저장
- **Persona Generation**: 타겟 유저 설명 기반으로 다양한 AI 페르소나 자동 생성
- **Experience Simulation**: 에이전트가 Playwright로 실제 제품을 사용
- **Social Simulation**: OASIS 기반 가상 소셜 플랫폼에서 제품 토론
- **Graph Update Loop**: 시뮬레이션 중 행동 데이터 → Zep 그래프 실시간 업데이트
- **Insight Report**: ReportAgent가 지식 그래프를 검색하여 구조화된 검증 보고서 생성

## Development Rules

- 한국어 커밋 메시지 사용
- PR은 반드시 리뷰 후 머지
- 테스트 커버리지 80% 이상 유지
- API 엔드포인트는 OpenAPI 스펙 준수

## Directory Structure (planned)

```
prelaunch/
├── apps/
│   ├── web/          # Next.js 프론트엔드
│   └── api/          # FastAPI 백엔드
├── packages/
│   ├── core/         # 핵심 비즈니스 로직
│   ├── crawler/      # Playwright 기반 제품 크롤러
│   ├── simulator/    # OASIS 시뮬레이션 래퍼
│   ├── graph/        # Zep 지식 그래프 관리
│   └── reporter/     # 보고서 생성 엔진
├── docs/             # 문서
└── research/         # 리서치 자료
```
