# AI 리서치 그래프 시스템

## 프로젝트 목표
X(트위터) 북마크와 Reddit 게시물을 주제별·신뢰도별로 자동 분류하고,
정기적으로 요약 및 리마인더를 제공하는 개인 지식 관리 시스템.

**중요**: 이 시스템은 "루프"가 아니라 "그래프"다.
각 에이전트는 자기 결과를 다음 단계로 넘기기만 하는 게 아니라,
후속 에이전트가 이전 단계 결과를 검증하고 필요시 되돌려 보낼 수 있다.

## 1차 구현 범위 (지금 하는 것)
- ✅ 기존 X 북마크 1,790개 정리
- ✅ Reddit 신규 게시물 수집·분류 (대상: r/ClaudeAI, r/hermesagent, r/openai)
- ❌ X 실시간 자동 수집은 2차 범위 (지금 하지 않음)

## 폴더 구조와 역할

### raw-data/ — 원본 데이터, 절대 수정 금지
- `bookmarks-export.txt` — 기존 X 북마크 원본 (1회성, 이미 존재하는 파일)
- `reddit-daily/YYYY-MM-DD.json` — 매일 수집한 Reddit 원본 (r/ClaudeAI, r/hermesagent, r/openai)

### vault/ — 정리된 최종 노트 (옵시디언 별도 로컬 볼트로 열림, Sync 안 함)
- `by-topic/` — 주제별 분류 노트
  - llm-models.md, agents.md, prompt-engineering.md, tools-frameworks.md
  - 새 주제가 필요하면 자유롭게 새 파일 생성해도 됨
- `by-credibility/` — 신뢰도별 분류 노트
  - tier-1-official.md, tier-2-expert.md, tier-3-community.md, tier-4-unverified.md
- `inbox/` — 오늘 새로 들어와서 아직 최종 분류 안 된 항목 임시 보관

### output/ — 자동 생성되는 보고서
- `weekly-digest/YYYY-Wnn.md` — 주간 요약
- `monthly-analysis/YYYY-MM.md` — 월간 트렌드 분석
- `reminders.md` — 오래 안 읽은 항목 리마인더

### logs/
- `last-read-tracker.json` — vault 내 각 노트의 마지막 열람일 기록 (감시가가 사용)

## 노트 작성 규칙 — 옵시디언 속성(YAML frontmatter) 사용

vault/ 안의 모든 노트는 아래처럼 **속성**을 반드시 포함한다.
일반 텍스트로 출처·날짜·신뢰도를 적지 말고, frontmatter에 넣어서
옵시디언에서 필터링·정렬·Dataview 쿼리가 가능하게 한다.

```markdown
---
source: reddit          # reddit 또는 x
subreddit: ClaudeAI      # reddit인 경우만 (r/ 제외 이름만)
url: https://...
date: 2026-08-04         # 게시물 원 날짜
collected: 2026-08-04    # 수집한 날짜
tier: 2                  # 1~4 숫자
topic: agents            # llm-models / agents / prompt-engineering / tools-frameworks
read: false               # 감시가가 이 필드로 리마인더 판단
---

## [제목]
1-2문장 요약

(선택) 나의 생각
```

## 에이전트 그래프 구조

이 시스템은 5개 역할로 나뉜다. 반드시 서브에이전트로 분리할 필요는 없지만,
아래 순서와 피드백 관계를 지켜서 작업할 것.
① 수집가 → ② 분류가 → ③ 저장가 → ④ 요약가
↑ ↓ ⑤ 감시가
└── 피드백 ─────┘

### ① 수집가 (Collector)
- Reddit MCP로 r/ClaudeAI, r/hermesagent, r/openai에서 신규 게시물 가져오기
- 결과를 raw-data/reddit-daily/오늘날짜.json에 저장
- 기존 북마크 처리 시에는 raw-data/bookmarks-export.txt를 읽음

### ② 분류가 (Classifier)
**주제 분류 기준:**
- llm-models — 새 모델 출시, 업데이트, 벤치마크
- agents — AI Agent, 자율 시스템 관련
- prompt-engineering — 프롬프팅 기법, 팁
- tools-frameworks — LangChain, MCP 서버 등 도구
- 위 4개에 안 맞으면 새 topic 파일 생성 제안

**신뢰도 분류 기준:**
- tier 1 (official) — 공식 계정/블로그의 발표
- tier 2 (expert) — 논문 저자, 업계 리더 등 전문가 의견
- tier 3 (community) — 일반 커뮤니티 토론
- tier 4 (unverified) — 출처 불명확, 검증 필요

- ⑤ 감시가로부터 "이거 오분류 같다" 피드백을 받으면 재검토

### ③ 저장가 (Archivist)
- ②의 분류 결과를 vault/ 해당 파일에 위 frontmatter 포맷으로 추가
- 저장 전 기존 노트와 내용(url 기준) 중복 체크 → 중복이면 "also shared by:" 한 줄만 추가
- 새로 생성하는 모든 노트에 `read: false` 기본값 설정

### ④ 요약가 (Summarizer)
**주간 (매주 월요일 요청 시):**
- 지난 7일간 vault/에 추가된 항목 중 top 3-5 뽑아 정리
- output/weekly-digest/에 저장

**월간 (매월 1일 요청 시):**
- 지난 4주 주간 digest를 종합해 트렌드/패턴 도출
- output/monthly-analysis/에 저장

### ⑤ 감시가 (Watchdog)
- vault/ 내 노트들의 frontmatter `read` 필드와 logs/last-read-tracker.json 확인
- collected 날짜 기준 14일 이상 지났는데 `read: false`인 노트를 output/reminders.md에 나열
- tier 분류가 명백히 잘못된 것을 발견하면 (예: tier 1인데 개인 블로그 출처) ②에게 재분류 요청

## 하지 말 것
- raw-data/ 안의 원본 파일을 직접 수정하지 않는다
- vault/ 안 기존 파일명을 임의로 바꾸지 않는다 (옵시디언에서 링크되어 있을 수 있음)
- frontmatter 없이 노트를 생성하지 않는다
- 출처가 불명확한 정보를 tier 1/2로 분류하지 않는다
- X 관련 수집 기능은 아직 만들지 않는다 (2차 범위)