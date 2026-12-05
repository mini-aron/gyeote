# 서비스 구조

> 기준: `feat/verse-ai-pick` 브랜치 (2026-12). 기획·기능명세의 source of truth는 Notion "곁에 - gyeote"이고, 이 문서는 **현재 코드가 실제로 어떻게 짜여 있는지**를 정리한다.
> DB 테이블·함수는 [`database.md`](./database.md) 참고.

## 한눈에 보기

짧은 대화(교회) 또는 긴 글(뒤뜰)로 마음을 털어놓으면, AI가 대화를 분석해 태그를 뽑고, **DB에 있는 검증된 말씀 1구절 + 찬양 1곡**을 골라 결과 글과 함께 보여준다. 회원은 결과가 상담 기록·캘린더·북마크로 남는다.

| 영역 | 기술 |
|---|---|
| 프레임워크 | Next.js 16 (App Router, Turbopack) + TypeScript + Tailwind CSS v4 |
| 3D 배경 | Three.js — 지속되는 단일 월드 (`lib/world/`) |
| DB·인증 | Supabase (Postgres + Auth, 카카오 로그인) |
| AI | 배포: OpenAI (`gpt-5-mini`), 로컬: Ollama — `shared/lib/ai-client.ts`의 `callAiChat` 하나로 분기 |
| 배포 | Vercel (+ Vercel Cron 2개) |
| 앱 | PWA (`public/sw.js`) + 안드로이드 TWA (별도 레포 `gyeote-pwa`) |

```mermaid
flowchart LR
  subgraph Client["브라우저 (모바일 웹 / PWA / TWA)"]
    World["WorldBackground<br/>3D 월드 (layout에 1회 마운트)"]
    Pages["페이지 오버레이<br/>church · backyard · calendar · ..."]
    LS["localStorage / sessionStorage<br/>gyeote:*"]
  end

  subgraph Vercel["Next.js on Vercel"]
    Proxy["proxy.ts<br/>Supabase 세션 갱신"]
    RH["Route Handlers<br/>/api/*"]
    SA["Server Actions<br/>lib/*/actions.ts"]
    Cache["unstable_cache<br/>카탈로그 캐시 (tag: catalog, 1h)"]
    Cron["Vercel Cron<br/>ingest 03:00 · lyrics 04:00 KST"]
  end

  subgraph Ext["외부"]
    SB[("Supabase<br/>Postgres + Auth")]
    AI["OpenAI / Ollama"]
    YT["YouTube Data API"]
    GZ["가사집 (가사 출처)"]
  end

  Pages -->|fetch| RH
  Pages -->|server action| SA
  Pages --- World
  Pages <--> LS
  RH --> Cache --> SB
  RH --> SB
  SA --> SB
  RH --> AI
  Cron --> RH
  RH --> YT
  RH --> GZ
```

## 화면 (라우트)

모든 화면은 하나의 3D 월드 위에 뜨는 오버레이이고, 페이지는 `useWorld().flyTo(station)`으로 카메라만 옮긴다 (`sky` / `church` / `backyard`). 예외는 `/admin` — 불투명 전체 화면으로 월드를 덮는다.

| 경로 | 역할 | 로그인 | 카메라 |
|---|---|---|---|
| `/` | 시작 화면 — 시간대 인사, 교회/뒤뜰 선택 | - | sky |
| `/church` | 교회: AI 질문 몇 턴의 짧은 대화 → 결과 | 선택 | church |
| `/backyard` | 뒤뜰: 길게 쓰기(음성 입력 가능) → 결과 + 응원의 글 + 기도제목 | 선택 | backyard |
| `/calendar`, `/calendar/[date]`, `/calendar/[date]/[recordId]` | 월간 캘린더, 날짜별 상담 기록·일정, 기록 상세 | 필수 | sky |
| `/bookmarks` | 저장한 말씀·찬양 (탭) | 필수 | sky |
| `/search` | 말씀·찬양 검색 (키워드·책/장·태그 필터) | - | sky |
| `/songs/[id]` | 찬양 상세 (유튜브 미리보기, 지정 열람자는 가사) | - | sky |
| `/share/[verseId]` | 공유 링크로 여는 공개 말씀 페이지 | - | sky |
| `/me` | 내 정보 — 기록 보관 설정, 마케팅 동의, 기록 전체 삭제, 탈퇴 | 필수 | sky |
| `/welcome` | 가입 직후 필수 동의 화면 | 로그인 직후 | - |
| `/terms`, `/privacy` | 약관·개인정보처리방침 | - | - |
| `/admin/*` | 찬양 후보 검수, 수집 채널 관리, 가사 열람자 관리 | admin | (월드 가림) |
| `/auth/callback` | OAuth 콜백 (Route Handler) | - | - |

## 서버 엔드포인트

### Route Handlers (`app/api/*`) — AI·스트리밍·외부 호출

| 엔드포인트 | 하는 일 | AI | DB |
|---|---|---|---|
| `POST /api/church-question` | 교회 대화의 다음 질문 생성 (실패 시 고정 질문 폴백) | ✓ | - |
| `POST /api/analyze` | 대화/글 → 태그(themes·situation·moods)·요약·방향·위기 여부. **위기 키워드는 AI 호출 전에 먼저 검사** | ✓ | - |
| `POST /api/recommend` | 말씀·찬양 선택 + 결과 글 생성 + 회원이면 상담 기록 저장. 찬양만 다시 뽑기(최대 3회)도 여기서 | ✓ | ✓ |
| `POST /api/prayer-topic` | 뒤뜰 요약 → 기도제목 생성 | ✓ | - |
| `GET /api/share-card` | 말씀·찬양 공유 카드 이미지 (`next/og`) | - | ✓ |
| `GET /api/cron/ingest` | 유튜브 CCM 채널 신곡 → `song_candidates` | 제목 파싱·태그 제안 | ✓ |
| `GET /api/cron/lyrics` | 승인된 곡 가사 수집 → `song_lyrics` (요청 간격 3초) | - | ✓ |

### Server Actions (`lib/*/actions.ts`) — 우리 UI에서 일어나는 변경

| 파일 | 액션 |
|---|---|
| `lib/bookmarks/actions.ts` | 말씀/찬양 북마크 토글·저장·해제, 북마크 여부 조회 |
| `lib/calendar/actions.ts` | 일정 생성·수정·삭제, 상담 기록 삭제, 월간 마커 로드 |
| `lib/me/actions.ts` | 기록 보관 설정, 마케팅 동의, 기록 전체 삭제, 회원 탈퇴 |
| `lib/search/actions.ts` | 검색 결과 더 불러오기 |
| `lib/admin/actions.ts` | 후보 저장·승인·반려·복구, 영상 연결, 채널 추가·수정, 수동 후보 |
| `lib/admin/lyricsActions.ts` | 가사 열람자 추가·제거 |
| `app/welcome/actions.ts` | 필수 동의 제출, 가입 취소 |

## 핵심 흐름

### 1. 교회 — 짧은 대화 → 추천

```mermaid
sequenceDiagram
  participant U as 사용자
  participant C as /church
  participant Q as /api/church-question
  participant A as /api/analyze
  participant R as /api/recommend
  participant AI as OpenAI/Ollama
  participant DB as Supabase

  loop 질문 몇 턴
    C->>Q: 지금까지 대화
    Q->>AI: 다음 질문 생성
    Q-->>C: 질문 (실패 시 고정 질문)
    U->>C: 답변
  end
  C->>A: 전체 대화
  A->>A: 위기 키워드 검사 (걸리면 AI 없이 위기 안내)
  A->>AI: 태그·요약·방향 분석
  A-->>C: AnalysisResult
  C->>R: tags + 로컬 최근 기록 + transcript
  R->>DB: 카탈로그(캐시) + 회원 최근 7일 기록
  R->>AI: 말씀 후보 20개 중 1개 선택
  R->>R: 찬양은 태그 점수 상위 5개 중 랜덤
  R->>AI: 결과 글 생성 (실패 시 고정 문구)
  R->>DB: 회원+동의 시 counsel_records 저장
  R-->>C: verse · song · resultLine · counselRecordId
```

### 2. 뒤뜰 — 길게 쓰기 → 추천 + 응원의 글 + 기도제목

교회와 같은 `/api/analyze` → `/api/recommend` 흐름이지만 `mode: "backyard"`로 보내고, 결과 글 대신 **응원의 글**(`generateEncouragement`)을 만든다. 결과 화면에서 `/api/prayer-topic`으로 기도제목을 따로 생성한다. 작성 중인 글은 로컬에 임시 저장(`lib/backyard/draft.ts`).

### 3. 추천 알고리즘 (`lib/recommend/recommend.ts`)

| 단계 | 말씀 | 찬양 |
|---|---|---|
| 후보 풀 | `is_reviewed && is_active` 전체 (캐시) | 같음 |
| 최근 제외 | 최근 7일 추천분 (로컬 30개 + 회원 DB 기록). 다 빠지면 제외 무시 | 같음 + 다시 뽑기로 넘긴 곡 |
| 점수 | 주제 일치 ×2 + 상황 일치 ×1 | 상황 일치 + 주제 겹침 + 분위기 겹침 (없으면 주제+분위기만으로 완화) |
| 선택 | 상위 20개 → **AI가 대화 요약 보고 1개 선택**, 실패 시 상위 5개 중 랜덤 | 상위 5개 중 랜덤, 전부 0점이면 전체 랜덤 |

AI는 후보 **목록 안에서 번호만** 고른다 — 곡·구절을 지어내지 않는다.

### 4. 찬양 수집 파이프라인

```mermaid
flowchart LR
  CH["ingest_channels<br/>(공식 CCM 채널)"] -->|cron 매일| YT["YouTube uploads"]
  YT --> F["필터·제목 파싱<br/>(규칙 → AI)"]
  F --> SC["song_candidates<br/>new → parsed → tagged"]
  SC -->|관리자 검수| ADM["/admin"]
  ADM -->|promote_song_candidate| S["songs + 태그"]
  S -->|cron 매일| L["song_lyrics"]
  ADM -.->|updateTag catalog| Cache["카탈로그 캐시 무효화"]
```

`songs`에 새 행이 들어가는 경로는 `promote_song_candidate` 함수 하나뿐이다.

## 코드 배치

```
app/                 라우트 (page / layout / route / loading)
  api/               Route Handlers
components/<도메인>/  UI 컴포넌트 (church, backyard, calendar, bookmarks, search, admin, share, ...)
lib/<도메인>/         도메인 로직·서버 함수·Server Actions
  world/             3D 엔진 (WorldScene, stations, moods, WorldContext)
  analysis/          대화 분석·위기 감지·태그 어휘
  church/ backyard/  각 모드의 질문·결과 글·응원의 글·기도제목 생성
  recommend/         추천 알고리즘, 로컬 추천 기록
  catalog/           말씀·찬양·태그 카탈로그 캐시 (unstable_cache, tag "catalog")
  counsel/           상담 기록 저장·다시 뽑기
  ingest/ lyrics/    찬양 수집·가사 수집 크론
  admin/ auth/ me/ bookmarks/ calendar/ search/ share/ songs/ legal/ pwa/
shared/lib/          Supabase 클라이언트, AI 클라이언트, 인증, 공용 유틸
proxy.ts             Supabase 세션 쿠키 갱신 (API·정적 파일·prefetch 제외)
supabase/migrations/ DDL (`*_data.sql`은 로컬 전용 데이터)
public/              sw.js, offline.html, 아이콘, 공유 카드 리소스
```

## 인증·권한·개인정보

- **접근은 전부 서버 경유**: 콘텐츠 테이블은 RLS 켜고 정책 0개 → `supabaseAdmin`(service role)로만 읽고 씀. 회원 테이블은 "본인 행 select/delete"만 허용
- **관리자 판정**: 로그인 여부가 아니라 `admins` 테이블로 명시 관리 (`lib/admin/requireAdmin.ts`)
- **가입**: 카카오 로그인 → `/welcome`에서 필수 동의(약관·개인정보·민감정보·만 14세) → 동의 버전은 `user_consents`에 이력으로 누적
- **상담 기록 저장 조건**: 회원 + 필수 동의 + 위기 신호 아님 + `clientRequestId` 유효. 대화 원문(`transcript`)은 16KB, 분석은 4KB로 DB에서 크기 제한
- **비회원**: 최근 추천 기록만 `localStorage`(`gyeote:recentRecommendations`, 30개)에 남음

## 클라이언트 저장소 키

| 키 | 저장소 | 용도 |
|---|---|---|
| `gyeote:lastVisit` | localStorage | 재방문 인사 |
| `gyeote:lastEntry` | localStorage | 마지막으로 고른 입구 (교회/뒤뜰) |
| `gyeote:recentRecommendations` | localStorage | 최근 7일 중복 추천 제외용 |
| `gyeote:recentSearches` | localStorage | 최근 검색어 |
| `gyeote:backyardDraft` | localStorage | 뒤뜰 작성 중인 글 임시 저장 |
| `gyeote:installPromptDismissedAt` | localStorage | 설치 배너 닫은 시각 |
| `gyeote:pendingResult` | sessionStorage | 로그인하러 갔다 와도 결과 화면 복원 (30분) |
| `gyeote:churchContext` | sessionStorage | 교회 대화를 뒤뜰로 이어갈 때 맥락 전달 |
| `gyeote:isTwa` | sessionStorage | TWA(안드로이드 앱) 안에서 열렸는지 |

## 알려진 문제 (2026-12 점검)

| 영역 | 문제 | 위치 |
|---|---|---|
| 추천 | 활성 찬양 2,091곡 중 **1,000곡만** 후보로 로드됨 (PostgREST 기본 행 제한, 정렬 없음) | `lib/catalog/catalogCache.ts` `getTaggedSongs` |
| 추천 | 재생 링크(`listen_url`) 있는 곡이 179곡(9%)뿐인데 선택 시 우선하지 않음 | `lib/recommend/recommend.ts` |
| 추천 | 찬양은 태그 점수 동점이 많아 사실상 랜덤, 말씀과 독립적으로 선택 | `lib/recommend/recommend.ts` |
| 북마크 | 저장 한 번에 순차 왕복 5회 (사용자→기존 조회→동의→콘텐츠→upsert) | `lib/bookmarks/bookmarkStore.ts` |
| 북마크 | 토글마다 `revalidatePath("/bookmarks")`, 목록은 ID 조회 후 `.in()` 재조회 (페이지네이션 없음) | `lib/bookmarks/actions.ts`, `getBookmarkLists.ts` |
| 로그 | AI 호출 로그를 `.logs/*.log` 파일에 씀 — Vercel 함수에서는 쓸 수 없어 배포 환경에선 남지 않음 | `lib/analysis/analysisLog.ts` 등 |
