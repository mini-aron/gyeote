# DB 구조

> 기준: `supabase/migrations/` (마지막 DDL `20261019110213_add_song_lyrics.sql`). Supabase Postgres.
> 행 수는 2026-12 기준 운영 DB 스냅샷이다. 서비스 흐름은 [`service-structure.md`](./service-structure.md) 참고.

## 테이블 그룹

| 그룹 | 테이블 | 행 수 | 쓰는 주체 |
|---|---|---|---|
| **콘텐츠** | `songs` (활성·승인 2,091) | 2,524 | 승인 함수 `promote_song_candidate`만 |
| | `verses` | 624 | 마이그레이션 데이터 임포트 |
| | `bible_books` | 66 | 고정 데이터 |
| | `song_lyrics` | 2,091 | 가사 크론, 관리자 |
| **태그** | `themes` / `situations` / `moods` | 8 / 6 / 5 | 고정 어휘 (`lib/analysis/tagVocabulary.ts`와 일치) |
| | `song_themes` / `song_situations` / `song_moods` | - | 승인 함수 |
| | `verse_themes` / `verse_situations` | - | 데이터 임포트 |
| **찬양 수집** | `ingest_channels` | 34 | 관리자 |
| | `song_candidates` | 4,284 | 수집 크론, 관리자 |
| **회원** | `profiles` | 1 | 서버 |
| | `user_consents` | - | 서버 (이력 누적) |
| | `counsel_records` | 12 | `/api/recommend` |
| | `verse_bookmarks` / `song_bookmarks` | 2 / 1 | Server Action |
| | `calendar_events` | 0 | Server Action |
| **권한** | `admins` | 1 | 수동 |
| | `lyrics_viewers` | 0 | 관리자 |

## ERD

```mermaid
erDiagram
  songs ||--o{ song_themes : ""
  songs ||--o{ song_situations : ""
  songs ||--o{ song_moods : ""
  themes ||--o{ song_themes : ""
  situations ||--o{ song_situations : ""
  moods ||--o{ song_moods : ""

  verses ||--o{ verse_themes : ""
  verses ||--o{ verse_situations : ""
  themes ||--o{ verse_themes : ""
  situations ||--o{ verse_situations : ""
  bible_books ||--o{ verses : ""

  songs ||--o| song_lyrics : ""
  ingest_channels ||--o{ song_candidates : ""
  songs |o--o{ song_candidates : "song_id / possible_duplicate_song_id"

  auth_users ||--o| profiles : ""
  auth_users ||--o{ user_consents : ""
  auth_users ||--o{ counsel_records : ""
  auth_users ||--o{ calendar_events : ""
  auth_users ||--o{ verse_bookmarks : ""
  auth_users ||--o{ song_bookmarks : ""
  auth_users ||--o| admins : ""
  auth_users ||--o| lyrics_viewers : ""

  verses |o--o{ counsel_records : ""
  songs |o--o{ counsel_records : ""
  verses ||--o{ verse_bookmarks : ""
  songs ||--o{ song_bookmarks : ""

  songs {
    uuid id PK
    text title
    text artist
    text listen_url
    text summary
    text lyrics_keywords
    text youtube_video_id UK
    bool is_reviewed
    bool is_active
  }
  verses {
    uuid id PK
    text reference
    text body
    text translation
    text meaning
    text application
    smallint book_id FK
    smallint chapter
    smallint verse_start
    smallint verse_end
    bool is_reviewed
    bool is_active
  }
  counsel_records {
    uuid id PK
    uuid user_id FK
    uuid client_request_id
    text mode
    uuid verse_id FK
    uuid song_id FK
    uuid_arr previous_song_ids
    text result_line
    jsonb analysis
    jsonb transcript
    date local_date
  }
```

(`auth_users` = Supabase `auth.users`)

## 콘텐츠

### `songs`
| 컬럼 | 타입 | 비고 |
|---|---|---|
| `id` | uuid PK | |
| `title`, `artist` | text not null | |
| `listen_url` | text | 재생 링크. 활성 곡 중 179곡만 있음 |
| `summary` | text | 곡의 주제·흐름 요약 — 결과 글 생성에 참고 |
| `lyrics_keywords` | text | 검색용 |
| `youtube_video_id` | text unique | 수집 파이프라인으로 들어온 곡 |
| `video_checked_at`, `video_unavailable_at` | timestamptz | 영상 생존 확인 |
| `is_reviewed`, `is_active` | bool | **추천·검색 노출 조건은 둘 다 true** |
| `created_at` | timestamptz | |

### `verses`
| 컬럼 | 타입 | 비고 |
|---|---|---|
| `id` | uuid PK | |
| `reference` | text | 예: `시편 23:1-3` — `book_id/chapter/verse_*`로 분해되어 있음 |
| `body` | text | 본문 |
| `translation` | text | `개역개정` / `새번역` / `쉬운성경` |
| `meaning`, `application` | text | 뜻·적용 (갓피아 출처) |
| `book_id` | smallint FK → `bible_books` | not null |
| `chapter`, `verse_start` | smallint not null | |
| `verse_end` | smallint | 단일 절이면 null, 있으면 `> verse_start` |
| `is_reviewed`, `is_active` | bool | |

인덱스: `(book_id, chapter)`

### `bible_books`
`id` 1~66 (성경 순서), `name` unique, `testament` (`old`/`new`), `category` (구약: 모세오경·역사서·시가서·대선지서·소선지서 / 신약: 복음서·역사서·바울서신·일반서신·예언서).

### `song_lyrics`
| 컬럼 | 비고 |
|---|---|
| `song_id` PK/FK → `songs` | 곡당 1행 |
| `status` | `found` / `not_found` / `ambiguous` — `found`일 때만 `lyrics`가 있음 (CHECK) |
| `lyrics` | 가사 원문 — 관리자·지정 열람자(`lyrics_viewers`)만 상세에서 열람 |
| `source`, `source_ref` | `gasazip` / `manual` |

### 태그
- `themes`, `situations`, `moods`: `id uuid`, `name text unique`
- 연결 테이블은 전부 `(콘텐츠_id, 태그_id)` 복합 PK, 양쪽 `on delete cascade`
- 말씀은 주제·상황만, 찬양은 주제·상황·분위기
- 승인 함수는 찬양 승인 시 **주제 1개 이상 + 분위기 1개 이상**을 강제한다 (상황은 선택)

## 찬양 수집

### `ingest_channels`
유튜브 채널 단위 수집 대상. `youtube_channel_id` unique, `uploads_playlist_id`, `kind` (`artist`/`label`/`topic`), `default_artist`, `status` (`tracking`/`ignored`), 진행 상태(`last_checked_at`, `last_seen_published_at`, `backfill_page_token`), 실패 추적(`fail_count`, `last_error`).

### `song_candidates`
```
new → needs_video → parsed → tagged → approved
                                    ↘ rejected / duplicate / unavailable
```
| 컬럼 그룹 | 컬럼 |
|---|---|
| 출처 | `source` (`youtube`/`manual`), `youtube_video_id` unique, `channel_id`, `raw_title`, `published_at`, `embeddable`, `video_kind` |
| 파싱 결과 | `title`, `artist`, `parse_method` (`rule`/`ai`/`manual`), `dedupe_key`, `suggested_tags` (jsonb: themes/situations/moods 이름 배열), `summary` |
| 검수 | `admin_memo`, `possible_duplicate_song_id`, `song_id`(승인 결과), `reject_reason`, `reviewed_by`, `reviewed_at` |
| AI 재시도 | `ai_attempts`, `last_error` |

인덱스: `status`, `dedupe_key`. `anon`/`authenticated` 권한 전부 회수.

## 회원 데이터

모든 테이블의 `user_id`는 `auth.users(id) on delete cascade` — 탈퇴하면 전부 지워진다. 반면 회원 데이터가 가리키는 콘텐츠(`verses`, `songs`)는 `on delete restrict`라 콘텐츠는 삭제 대신 `is_active = false`로 내린다.

### `profiles`
`user_id` PK, `nickname` (1~20자), `avatar_url`, `keep_history` (기록 보관 여부, 기본 true).

### `user_consents`
동의 이력을 **덮어쓰지 않고 누적**한다. `consent_type` (`terms`/`privacy`/`sensitive`/`age14`/`marketing`), `version` (현재 `2026-10-v1`), `agreed`. 타입별 최신 행으로 판정한다.
인덱스: `(user_id, consent_type, created_at desc)`

### `counsel_records`
한 번의 추천 결과 = 1행.
| 컬럼 | 비고 |
|---|---|
| `client_request_id` | 클라이언트 생성 UUID, `(user_id, client_request_id)` unique → 중복 저장 방지 |
| `mode` | `church` / `backyard` |
| `verse_id`, `song_id` | 추천 결과 |
| `previous_song_ids` | 다시 뽑기로 넘긴 곡들, **최대 3개** (CHECK) |
| `result_line` | 결과 글 / 응원의 글 |
| `analysis` | 분석 결과 jsonb, ≤ 4KB |
| `transcript` | 대화 원문 jsonb, ≤ 16KB |
| `local_date` | 사용자 기준 날짜 — 캘린더 표시용 |

인덱스: `(user_id, local_date)`, `(user_id, created_at desc)`

### `calendar_events`
`event_date`, `event_time` (선택), `title` (1~50자), `memo` (≤300자). 인덱스 `(user_id, event_date)`.

### `verse_bookmarks` / `song_bookmarks`
`(user_id, verse_id|song_id)` 복합 PK, `created_at`. 인덱스 `(user_id, created_at desc)`.

## 권한

### `admins`
`user_id` PK. 관리자 화면·승인 함수의 유일한 판정 기준.

### `lyrics_viewers`
`user_id` PK, `granted_by`. 관리자가 이메일로 지정 → 가사 열람 가능.

## RLS 정책

| 대상 | 정책 |
|---|---|
| 콘텐츠·태그·수집·권한 테이블 | RLS ON, 정책 0개 → **service role(서버)만 접근** |
| `profiles`, `user_consents`, `counsel_records`, `calendar_events`, `verse_bookmarks`, `song_bookmarks` | `authenticated`가 **본인 행 select** 가능 |
| `counsel_records`, `calendar_events`, `verse_bookmarks`, `song_bookmarks` | `authenticated`가 **본인 행 delete** 가능 |

insert/update는 전부 서버(service role) 경유.

## DB 함수

모두 `public` 스키마, `anon`/`authenticated` 실행 권한 회수 → 서버에서 service role로만 호출.

| 함수 | 반환 | 하는 일 |
|---|---|---|
| `promote_song_candidate(p_candidate_id, p_reviewer)` | uuid (새 song id) | 관리자 확인 → `dedupe_key` advisory lock → 후보 검증(`tagged`, 영상 있음·임베드 가능, 중복 아님, 제목/가수 있음, 태그 이름 유효) → `songs` + 태그 연결 insert. **`songs` 쓰기의 유일한 경로** |
| `reroll_counsel_song(p_id, p_user_id, p_new_song_id)` | boolean | 본인 기록이고 `previous_song_ids < 3`일 때 현재 곡을 이력에 넣고 새 곡으로 교체 (원자적) |
| `search_verses(...)` | 말씀 + `total` | 키워드(토큰 AND, ilike) · 책/장/절 · 태그(전부 일치 또는 `p_match_any`) · 포함/제외 ID · 시드 셔플 · 페이지네이션(최대 500) |
| `search_songs(...)` | 찬양 + `total` | 제목·가수·요약·가사 키워드 검색 + 태그 필터, 같은 옵션 |
| `find_user_id_by_email(p_email)` | uuid | `security definer` — 가사 열람자 지정용 |

## 마이그레이션 규칙

- 파일명: `<UTC타임스탬프>_설명.sql` (Supabase CLI 형식)
- DDL만 git에 커밋하고, 데이터(INSERT/UPDATE)는 `*_data.sql`로 로컬에만 둔다
- 원격 적용은 사람이 직접 한다
