# SquadFlow

**경기 일정부터 출석·전술·기록·재정까지 연결하는 축구팀 운영 관리 서비스**

축구팀 운영에 어려움을 겪는 팀 회장을 보며 시작한 개인 프로젝트입니다. 서로 다른 방식으로 관리되던 경기 일정, 참석 여부, 전술, 기록, 회비를 하나의 웹 서비스에서 관리하도록 구현했습니다.

[로그인 없이 데모 체험](https://squadflow-fc.vercel.app/demo/dashboard) · [배포 서비스](https://squadflow-fc.vercel.app/)

![SquadFlow 대시보드](readme-assets/dashboard.png)

## 프로젝트 개요

| 항목 | 내용 |
| --- | --- |
| 개발 기간 | 2026.05 ~ 2026.09 |
| 개발 형태 | 개인 프로젝트 |
| 담당 범위 | 요구사항 정리, 서비스 기획, UI 및 기능 개발, 인증·데이터베이스 연동, 리팩터링, 검증, 배포 |
| 주요 기술 | Next.js, React, TypeScript, Tailwind CSS, Supabase, Zustand |

## 주요 기능

| 영역 | 구현 내용 |
| --- | --- |
| 팀·멤버 | 팀 생성, 멤버 초대 및 관리, 역할별 관리 권한 |
| 경기 운영 | 경기 일정, 참석 투표, 실제 출석, 자체전 팀 배정 |
| 전술 | 경기 조건별 포메이션, 쿼터별 선수 배치, 포지션별 선수 추천, 중복 배치 검증 |
| 기록 | 경기 기록, MVP 투표 |
| 재정 | 회비·벌금 납부, 수입 거래 연동, 자동 벌금 대상 계산 및 중복 부과 방지 |
| 운영 정보 | 대시보드, 공지사항, 알림 |
| 데모 | 로그인 없이 주요 기능의 생성·수정·삭제 흐름 체험 |

## 핵심 구현과 설계

### 1. 참석 의사와 실제 출석을 구분한 경기 운영

경기 전 참석 의사와 실제 참여 여부는 서로 다른 정보입니다. 하나의 상태로 처리하면 전술 후보나 MVP 대상이 실제 참여 정보와 어긋날 수 있어 데이터를 분리했습니다.

```text
경기 일정 → 참석 투표 → 실제 출석 → 경기 기록 → MVP
```

- 일정, 참석 투표, 실제 출석, 경기 기록, MVP를 경기 기준으로 연결했습니다.
- 참석 투표 결과는 출석·전술 후보에 반영하고, MVP 후보와 투표 자격은 실제 출석자를 기준으로 판단했습니다.
- 자체전에서는 참석 상태인 선수만 팀에 배정할 수 있도록 하고, 참석 취소 시 기존 팀 배정도 제거했습니다.

이를 통해 단계별 참여 기준을 구분하면서 경기 전후의 운영 흐름을 연결했습니다.

구현 위치: `hooks/matches/useMatchVotes.ts`, `lib/matches/match-mvp.ts`, `lib/matches/match-record-repository.ts`

### 2. 납부 상태와 수입 거래 내역 연결

납부 상태와 거래 내역을 독립적으로 수정하면 데이터가 서로 달라질 수 있습니다. 납부 처리가 재정 내역까지 이어지도록 변경 경로를 연결했습니다.

- 회비 납부 완료 시 `finance_entries`에 수입 거래를 생성했습니다.
- 벌금 납부는 상태 변경과 수입 거래를 함께 처리하는 RPC를 호출했습니다.
- 회비·벌금에서 자동 생성된 거래는 거래 화면에서 직접 삭제할 수 없도록 제한했습니다.
- 자동 벌금은 경기 투표·출석 상태, 벌금 규칙, 기존 부과 이력을 함께 계산했습니다.
- 동일한 팀·경기·선수·규칙 조합에는 upsert 충돌 키를 적용해 중복 부과를 방지하도록 구성했습니다.

화면의 상태 변경뿐 아니라 데이터 불일치를 만들 수 있는 변경 경로까지 함께 고려했습니다.

구현 위치: `hooks/finance/useFinancePayments.ts`, `hooks/finance/useFinanceTransactions.ts`, `hooks/finance/useFinanceAutoFine.ts`, `lib/finance/finance-fine-charge-repository.ts`

![회비 납부 현황](readme-assets/finance.png)

### 3. 포지션별 선수 추천과 전술 배치 검증

- 포메이션의 세부 슬롯을 기준 포지션으로 정규화한 뒤 선수의 `detailPositions`와 비교했습니다.
- 추천 선수를 후보 목록 상단에 표시하고, 같은 추천 그룹에서는 이름순으로 정렬했습니다.
- 경기 참석 선수를 배치 후보로 사용하고, 동일 쿼터 내 다른 포지션이나 팀에 이미 배치된 선수의 중복 배치를 검증했습니다.
- 포메이션 변경 시 기존 선수 배치와 세트피스 키커 정보를 초기화했습니다.

경기 조건이 바뀌는 과정에서 중복되거나 유효하지 않은 배치가 남지 않도록 구성했습니다.

구현 위치: `hooks/matches/useMatchTacticsEditor.ts`, `lib/tactics/tactics-ui.ts`, `lib/matches/match-tactics-repository.ts`

![전술 보드](readme-assets/tactics.png)

### 4. 복잡해진 컴포넌트의 책임 분리

기능이 늘어나면서 화면 렌더링, 상태 관리, 계산, 데이터 접근이 한 파일에 쌓여 수정 영향을 파악하기 어려워졌습니다. 실제로 복잡해진 지점을 기준으로 책임을 분리했습니다.

| 구성 | 책임 |
| --- | --- |
| Page / Component | 화면 조합, 렌더링, 사용자 인터랙션 연결 |
| Custom Hook | 화면에 필요한 상태·데이터 조합 및 이벤트 처리 |
| Domain Logic | 재사용 가능한 계산과 운영 규칙 |
| Repository | Supabase 조회·변경 및 RPC 호출 |

```text
Page / Component
      └─ Custom Hook
             ├─ Domain Logic
             └─ Repository → Supabase
```

화면은 Hook이 제공하는 상태와 액션을 사용하고, Hook은 도메인 함수와 Repository를 조합합니다. 관련 로직과 변경 범위를 파악하기 쉬운 구조로 점진적으로 개선했습니다.

예시: `hooks/finance/useFinancePageData.ts`, `components/finance/FinancePageClient.tsx`

### 5. 실제 화면을 재사용하는 Demo Mode

포트폴리오를 보는 사람이 계정을 만들지 않고 기능을 확인할 수 있도록 데모 모드를 구현했습니다.

- 실제 UI를 별도로 복제하지 않고 데이터를 주입받는 화면 구조를 재사용했습니다.
- Context 기반 메모리 데이터와 액션을 제공해 실제 Supabase 데이터를 변경하지 않고 기능을 체험할 수 있습니다.
- 데모의 변경 사항은 새로고침하면 초기화됩니다.

**[데모 바로가기](https://team98-urfk.vercel.app/demo/dashboard)**

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| 프레임워크·언어 | Next.js, React, TypeScript |
| 스타일링 | Tailwind CSS, Pretendard |
| 인증·데이터베이스 | Supabase |
| 클라이언트 상태 | Zustand |
| 폼·검증 | React Hook Form, Zod |
| 인터랙션·UI | dnd-kit, Radix UI, Lucide React |
| 버전 관리·배포 | Git, GitHub, Vercel |

## 폴더 구조

```text
app/           라우트 및 페이지 구성
components/    화면 및 기능별 UI
hooks/         상태·데이터 조합과 이벤트 처리
lib/           도메인 규칙, Supabase Repository 및 유틸리티
stores/        클라이언트 상태 관리
types/         공통 타입
public/        정적 리소스
```

## 로컬 실행

### 사전 준비

Supabase 프로젝트와 서비스에서 사용하는 테이블, RLS 정책, RPC 함수가 필요합니다. 프론트엔드 환경 변수만 입력해도 동일한 데이터베이스 구성이 자동으로 생성되는 것은 아닙니다. 서비스 흐름 확인은 위의 로그인 없는 데모를 이용할 수 있습니다.

### 설치 및 환경 변수

```bash
npm install
```

프로젝트 루트에 `.env.local`을 작성합니다.

```dotenv
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

### 개발 서버

```bash
npm run dev
```

브라우저에서 `http://localhost:3000`에 접속합니다.

### 코드 확인

```bash
npx tsc --noEmit
npm run lint
npm run build
```

위 항목은 타입 검사, 정적 분석, 빌드 확인입니다. 주요 운영 규칙의 자동화 테스트 보완은 별도의 개선 과제입니다.

## 개발자

[송기준 · GitHub](https://github.com/skjy1998)
