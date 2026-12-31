# AI Dev Notes

**166일, 166개 실험 — Claude Code / MCP / GitHub Actions로 Android 개발 워크플로우를 자동화한 실험 기록**

AI 도구를 활용한 개발 실험과 학습 기록 저장소
Claude Code 등 AI 기반 개발 도구를 활용한 실험 내용을 정리합니다.

---

## 포트폴리오

- [11차 실험 (151~164) — 고친 것은 다음에야 확인되고, 기록은 쓰는 순간 낡는다](./PORTFOLIO_v11.md)
- [10차 실험 (136~149) — 잰 것과 말할 수 있는 것은 다르다](./PORTFOLIO_v10.md)
- [9차 실험 (121~134) — 보이지 않는 이유는 하나가 아니다](./PORTFOLIO_v9.md)

<details>
<summary>1~8차 포트폴리오</summary>

- [1차 실험 (001~017) — AI 도구 활용 및 자동화 구축](./PORTFOLIO.md)
- [2차 실험 (018~030) — AI를 더 잘 쓰는 방법 탐구](./PORTFOLIO_v2.md)
- [3차 실험 (031~045) — 실제 개발 문제를 AI로 해결](./PORTFOLIO_v3.md)
- [4차 실험 (047~059) — AI 에이전트 시스템 구축](./PORTFOLIO_v4.md)
- [5차 실험 (061~074) — AI를 이용에서 AI를 설계하는 것으로](./PORTFOLIO_v5.md)
- [6차 실험 (076~089) — 무엇을 검증할 것인가](./PORTFOLIO_v6.md)
- [7차 실험 (091~104) — 같은 증상, 다른 원인](./PORTFOLIO_v7.md)
- [8차 실험 (106~119) — 결론은 뒤집힌다](./PORTFOLIO_v8.md)

</details>

---

## 📊 핵심 성과 요약

| 지표 | 수치 |
|------|------|
| 총 실험 기간 | 166일 |
| 실험 수 | 166개 |
| JaCoCo 테스트 커버리지 달성 | 74.8% (12일차) |
| 유닛 테스트 수 | 0 → 987개 (152일차 로컬 실행 기준, 실패 0) |
| ultra think 자동 발견 이슈 | 30개+ (4개 에이전트 병렬 분석) |
| 자동화 구축 항목 | PR 코드 리뷰, 릴리즈 노트, 취업 지원, 보안 취약점 분석 |
| 실험 대상 | MovieFinder (Android), MediScan (Android) |

---

## 기록 목록

| # | 실험 | 핵심 결과 |
|---|------|---------|
| 001 | [MovieFinder AI Workflow](./001-moviefinder-ai-workflow) | AI 기반 첫 앱 구현 기준점 |
| 002 | [Claude Code Skill Analysis](./002-claude-code-skill-analysis) | 스킬 유무에 따른 코드 품질 차이 확인 |
| 003 | [Android 코드리뷰 스킬 실전 검증](./003-android-codereview-skill-validation) | 스킬 적용 시 리뷰 깊이 향상 |
| 004 | [MovieFinder 시청 통계 기능 추가](./004-moviefinder-stats-feature) | 1일차 대비 AI 워크플로우 성장 측정 |
| 005 | [oh-my-claudecode ulw 모드 실험](./005-ohmyclaudecode-ulw-experiment) | 일반 모드 vs ulw 접근 방식 비교 |
| 006 | [oh-my-claudecode /team 멀티 에이전트 실험](./006-ohmyclaudecode-team-experiment) | 3개 에이전트 레이어별 병렬 작업 |
| 007 | [oh-my-claudecode ralph 모드 실험](./007-ohmyclaudecode-ralph-experiment) | ulw / team / ralph 3부작 종합 비교 |
| 008 | [CLAUDE.md 활용 실험](./008-claudemd-experiment) | CLAUDE.md 유무에 따른 코드 생성 차이 |
| 009 | [playwright-cli 사람인 자동 지원 시스템](./009-saramin-auto-apply) | cron 기반 매일 자동 지원, 누적 54건 지원 완료 |
| 010 | [GitHub Actions + Claude API PR 자동 코드 리뷰](./010-github-actions-claude-pr-review) | PR 생성 → 자동 리뷰 코멘트 |
| 011 | [Context7 MCP + ML Kit 영화 태그 AI 추천](./011-context7-mlkit-tag-suggestion) | 실시간 공식 문서 참조로 구현 |
| 012 | [Claude Code로 테스트 커버리지 분석 및 개선](./012-jacoco-coverage-improvement) | JaCoCo 74.8% 달성 |
| 013 | [GitHub MCP로 코드 분석 및 이슈 자동 등록](./013-github-mcp-issue-automation) | 코드 품질 분석 → 이슈 자동 생성 |
| 014 | [GitHub MCP로 이슈 → 코드 수정 → PR 자동화](./014-github-mcp-issue-to-pr) | 이슈 읽기부터 PR 생성까지 전체 자동화 |
| 015 | [GitHub MCP + gh CLI로 릴리즈 노트 자동 생성](./015-release-notes-automation) | 커밋 분석 → v1.0.0 릴리즈 노트 자동 작성 |
| 016 | [Exa MCP로 라이브러리 보안 취약점 분석](./016-exa-mcp-library-security-check) | 실시간 웹 검색으로 실제 버그 발견 |
| 017 | [16일 실험 총정리 및 포트폴리오 문서 작성](./017-summary-and-portfolio) | AI 활용 인재 포트폴리오 구성 |
| 018 | [think / ultra think 키워드 실험](./018-think-ultrathink-experiment) | ultra think: 4에이전트 병렬, 30개+ 이슈 발견 |
| 019 | [Claude Code AFK 자율 실행 모드 실험](./019-afk-autonomous-mode) | 이슈 목록만 전달 후 Claude 자율 처리 |
| 020 | [Claude API로 커스텀 코드 리뷰어 만들기](./020-claude-api-code-reviewer) | 로컬 HTML 코드 리뷰어 직접 제작 |
| 021 | [Figma MCP로 디자인 → Android XML 자동 변환](./021-figma-mcp-android-xml) | Figma 파일 → Android 코드 변환 |
| 022 | [System Prompt 설계 실험](./022-system-prompt-engineering) | 역할+제약+형식 설계 시 발견 이슈 0→3개 |
| 023 | [Few-shot Prompting 실험](./023-few-shot-prompting) | 예시 제공은 형식 통제 도구, 버그 발견 수는 0-shot이 최다 |
| 024 | [Chain of Thought 프롬프팅 실험](./024-chain-of-thought) | 단계별 사고 강제로 일반 요청 대비 문제 2개 추가 발견 |
| 025 | [System Prompt + Few-shot + CoT 조합 실험](./025-combined-prompting) | 3기법 조합 시 발견 이슈 2배, Before/After 코드 자동 생성 |
| 026 | [Claude vs GPT 동일 프롬프트 비교 실험](./026-claude-vs-gpt) | GPT는 이슈 더 많이 발견, Claude는 트레이드오프 분석 강점 |
| 027 | [Claude Code로 XML → Jetpack Compose 마이그레이션](./027-xml-to-compose) | 점진적 마이그레이션으로 선언형 UI 핵심 개념 체험 |
| 028 | [Filesystem MCP로 프로젝트 건강도 리포트 자동 생성](./028-filesystem-mcp-health-report) | 340파일 분석 → PROJECT_HEALTH.md 자동 생성 |
| 029 | [Claude Code vs Codex CLI 동일 요청 비교 실험](./029-claude-code-vs-codex-cli) | 빠른 핵심 분석은 Codex, 상세 코드 예시는 Claude Code 강점 |
| 030 | [2차 실험 총정리 및 포트폴리오 v2 작성](./030-summary-v2) | 018~030 종합 정리, 도구 활용 → AI 제어 방법 탐구로 발전 |
| 031 | [멀티모달 활용 — 스크린샷 → Compose 코드 자동 생성](./031-multimodal-screenshot-to-compose) | 이미지 입력만으로 UI 구조 분석 + Compose 코드 생성 |
| 032 | [멀티모달 활용 — 스크린샷 → 접근성 점검 자동화](./032-multimodal-accessibility-check) | 이미지 분석은 시각적 스크리닝, 코드 검증은 Claude Code로 |
| 033 | [ADB + Claude Code로 실기기 UI 자동 테스트](./033-adb-real-device-ui-testing) | 실기기 자동 조작 + UI dump 분석으로 버그 3개 자동 발견 |
| 034 | [ADB 심화 — 텍스트 입력 + 스크롤 + 프레임 성능 측정](./034-adb-advanced-automation) | Samsung 한글 입력 차단 해결 + gfxinfo 프레임 측정 (Janky 0.93%) |
| 035 | [ADB + Claude Code로 UI Visual Regression Test 자동화](./035-visual-regression-test) | before/after 자동 캡처 + Claude 이미지 비교 분석 + 리포트 자동 생성 |
| 036 | [Claude Code로 기술 문서 자동 생성](./036-technical-docs-automation) | MovieFinder 1,187줄 / MediScan 754줄 기술문서 자동 생성, ADR 역추적 포함 |
| 037 | [MovieFinder 전용 커스텀 MCP 서버 직접 제작](./037-custom-mcp-server) | ADB 자동화 툴 4종 MCP화, 보안 취약점 자동 수정 포함 |
| 038 | [CLAUDE.md 경량화 + 품질 비교 실험](./038-claudemd-optimization) | 26.6% 경량화 후 코드리뷰 점수 8.2→8.6, 블로킹 이슈 4→0개 |
| 039 | [모델별 코드리뷰 비용 vs 품질 트레이드오프](./039-model-comparison) | Sonnet이 회귀 버그 탐지 최강, "비싼 모델 = 좋은 리뷰" 가설 반증 |
| 040 | [Claude Code vs Gemini CLI 코드리뷰 비교](./040-claude-vs-gemini-cli) | 버그 탐지는 Claude Code, 아키텍처 개선 제안은 Gemini CLI 강점 |
| 041 | [GEMINI.md 설정 전후 비교 실험](./041-gemini-md-impact) | 이슈 수 동일, 분석 깊이와 탐색 방식 개선 — "AI 도구는 컨텍스트 설정이 절반" |
| 042 | [멀티 리뷰 통합 → 버그 분류 → GitHub Issues 자동 등록](./042-bug-classification-pipeline) | 52건→36건 중복 제거, HIGH 9건 병렬 자동 등록 (#62~#70) |
| 043 | [Claude Code로 앱 스토어 설명문 자동 생성](./043-store-listing-automation) | strings.xml 분석으로 숨겨진 기능 발굴, MovieFinder·MediScan 즉시 등록 가능 설명문 생성 |
| 044 | [Claude Code로 신규 개발자 온보딩 문서 자동 생성](./044-onboarding-doc-automation) | 563줄 온보딩 문서 자동 생성, "자주 하는 실수" 8가지·핵심 패턴 9가지 포함 |
| 045 | [Claude Code로 코드 기술 부채 자동 측정](./045-tech-debt-measurement) | 14,305줄 분석, 부채 점수 28/100 🟢, TODO 0건, Presentation God Class 집중 확인 |
| 046 | [3차 실험 총정리 및 포트폴리오 v3 작성](./046-summary-v3) | 031~045 종합 정리, 실제 개발 문제를 AI로 해결하는 파이프라인 완성 |
| 047 | [Claude Code Auto Mode 실험](./047-auto-mode) | 승인 0회로 코드 수정→컴파일→Detekt→커밋 완주, 6분 29초 |
| 048 | [Claude Code Plan Mode 실험](./048-plan-mode) | 계획 확인 후 실행, Auto Mode보다 빠른 4분 41초 + Detekt 오류 0건 |
| 049 | [Claude Code Accept Edits Mode 실험](./049-accept-edits-mode) | 12파일 순감소 58줄, 4가지 모드 완전 비교 완성 |
| 050 | [/sciomc 병렬 에이전트 아키텍처 건강도 분석](./050-sciomc-parallel-agents) | 5개 에이전트 병렬 분석, 이전 5번 감사에서 놓친 치명 버그 2개 신규 발견 |
| 051 | [/autoresearch 자율 테스트 커버리지 향상](./051-autoresearch) | Line 66%→75%, Branch 63%→70% 자율 달성, 테스트 ~1,500줄 자동 추가 |
| 052 | [Claude GitHub App + @claude PR 자동 수정](./052-autofix-pr) | CI 실패 PR에 @claude 코멘트로 37초 만에 자동 수정 + 커밋 완료 |
| 053 | [Claude Code Hooks — .kt 수정 시 Detekt 자동 실행](./053-claude-code-hooks) | PostToolUse 훅으로 파일 수정 즉시 ~800ms Detekt 실행, pre-commit 대비 37배 빠름 |
| 054 | [Claude Code PreToolUse 훅 — Domain 레이어 Android 의존성 차단](./054-pretooluse-hooks) | 수정 전 Android import 원천 차단, Pre+Post+pre-commit 3단계 품질 게이트 완성 |
| 055 | [/ultrawork 병렬 에이전트 실험 — 3가지 작업 동시 실행](./055-ultrawork) | 8분 31초 만에 UI 버그 8개 발견 + 테스트 30개 추가, worktree 격리 자동 적용 |
| 056 | [Claude Code로 앱 성능 프로파일링 자동화](./056-performance-profiling) | 에뮬레이터 Janky 31% → 실기기 5.41%, 에뮬레이터가 최대 11배 과장됨을 수치로 증명 |
| 057 | [/ultraplan 실험 — 웹 Plan + 로컬 실행](./057-ultraplan) | 클라우드 심층 계획으로 아키텍처 개선 + detekt 버전 버그·AGP 호환성 이슈 2개 추가 발견 |
| 058 | [/loop 명령어 실험 — 5분마다 자율 반복 코드 개선](./058-loop) | 3회차 자율 반복으로 14개 파일 수정, PostToolUse 훅과 시너지로 실시간 오류 감지 |
| 059 | [/schedule 클라우드 에이전트 스케줄 실험](./059-schedule) | 매주 월요일 오전 9시 GitHub 이슈 리포트 자동 생성, 세션 종료 후에도 지속 |
| 060 | [4차 실험 총정리 및 포트폴리오 v4 작성](./060-summary-v4) | 047~059 종합 정리, AI 에이전트 시스템 구축 단계 완성 |
| 061 | [Exa MCP 심화 — 라이브러리 최신 버전 및 보안 이슈 자동 리서치](./061-exa-library-research) | 4개 라이브러리 병렬 검색, 의존성 충돌 연결 고리 자동 발견, 업그레이드 가이드 209줄 생성 |
| 062 | [Baseline Profile 자동화 — 한 줄 명령으로 프로필 갱신](./062-baseline-profile-automation) | 307줄 스크립트로 에뮬레이터 시작→프로필 생성→결과 검증 4분 3초 완료 |
| 063 | [Claude Code로 접근성 자동 감사](./063-accessibility-audit) | MAJOR 4건 + MINOR 5건 발견, 색상 대비 WCAG 기준 자동 계산 |
| 064 | [Context7 MCP 심화 — 공식 문서 기반 라이브러리 개선점 발견](./064-context7-deep-dive) | 공식 문서와 코드 대조로 8개 개선점 발견, 훈련 데이터 컷오프 이후 최신 API 패턴 반영 |
| 065 | [Claude Code로 i18n 자동화 — strings.xml 영어 번역 감사 및 수정](./065-i18n-automation) | KO/EN 301개 키 완전 일치 달성, 누락 3개 추가 + plurals 문법 오류 발견 |
| 066 | [릴리즈 파이프라인 자동화 — 버전 관리부터 GitHub Release까지](./066-release-pipeline) | 한 줄 명령으로 버전 증가→CHANGELOG→태그→AAB 빌드→GitHub Release 자동 완성 |
| 067 | [네트워크 보안 강화 자동화](./067-network-security) | OS 레벨 + 앱 레벨 이중 피닝 전략 적용, Bearer 토큰 로그 마스킹 |
| 068 | [SearchFragment Compose 마이그레이션 (심화)](./068-search-compose-migration) | ViewModel+Paging3+RecyclerView 하이브리드 마이그레이션, 콜백 브릿지 패턴 적용 |
| 069 | [의존성 버전 자동 진단 — 안전/위험 판단 파이프라인](./069-dependency-update-pipeline) | 34개 항목 중 30개 최신 확인, 버전 불변이어도 위험한 케이스(archived·deprecated) 자동 탐지 |
| 070 | [Claude Code 커스텀 Subagent 직접 설계](./070-custom-subagent-design) | "AI 이용"에서 "AI 설계"로 전환, 서브에이전트가 잡은 오탐(false positive)을 실제 컴파일로 검증하며 한계까지 문서화 |
| 071 | [Subagent 개선 + PreToolUse 훅 자동 연동](./071-subagent-hook-integration) | 오탐 방지 규칙 내장 + Hook으로 자동 사전검토 시스템 완성, "결정론적 차단 vs 확률적 정보 제공" 설계 원칙 정립 |
| 072 | [멀티 에이전트 오케스트레이션 — 설계자→구현자→검증자 파이프라인](./072-multi-agent-pipeline) | 원샷 대비 파이프라인이 시간 18% 절약 + 검증자가 원샷에서만 응집도 문제 발견, 구조적 안전장치의 가치 확인 |
| 073 | [Stop Hook — 훅 3부작 완성](./073-stop-hook-trilogy) | 테스트 미작성 시 세션 종료 차단 구현, "에이전트 경계 = 상태 경계"라는 070/072/073 공통 원인 발견 |
| 074 | [사후 감시에서 사전 설계로 — 073 한계 재설계로 해소](./074-pipeline-redesign) | 구현자 에이전트에 테스트 필수 규칙 내장, 사전 설계도 완벽하지 않음을 실측 확인 → 계층 방어 결론 |
| 075 | [5차 실험 총정리 및 포트폴리오 v5 작성](./075-summary-v5) | 061~074 종합 정리, "AI 이용"에서 "AI 설계"로 전환한 단계 완성 |
| 076 | [MovieFinder 코드베이스 미니 RAG — Room DB를 벡터 저장소로](./076-codebase-rag) | API 키 없이 Room 기반 RAG 파이프라인 완성, 조용한 한글 토큰화 버그 실측으로 발견·수정 |
| 077 | [로컬 해싱 임베딩 vs 실제 Voyage AI 임베딩 비교](./077-voyage-embedding-comparison) | "1줄 교체" 설계 실제 검증, 어휘 불일치 질문에서 의미 기반 검색의 가치를 수치로 확인 |
| 078 | ["원리적으로 답 못한다"를 실제로 풀다 — RAG에 JaCoCo 통합](./078-jacoco-rag-integration) | 코퍼스 확장으로 076/077의 미해결 질문(Q3) 실제 해결, "임베딩 품질이 아니라 데이터 존재 여부" 교훈 |
| 079 | [RAG에 성능 데이터 통합 — 에뮬레이터 vs 실기기 재현](./079-performance-rag-integration) | 타입별 부분 재인덱싱 구현, 056일차 에뮬레이터 왜곡 재확인(Jank 61%→1.17%), "유사도≠랭킹" 한계 발견 |
| 080 | [LLM-as-judge — "AI의 판단을 어떻게 검증하는가"](./080-llm-as-judge) | 070/074일차 리뷰 재검증에서 순수 환각 발견, 3건 공통 결함(A5 누락) 즉시 원천 차단으로 보강 |
| 081 | [KOFIC 박스오피스 API 연동 — 실기기에서만 보이는 버그 2개](./081-kofic-api-integration) | 빌드/테스트/detekt 전부 통과했지만 실기기에서 크래시 2건 발견 및 수정, TMDB×KOFIC 데이터 매칭 설계 |
| 082 | [N+1 TMDB 검색 문제 해결 — "우연히 통과한 테스트" 발견](./082-n1-cache-optimization) | 로컬 캐시 우선 조회로 TOP50 기준 5배→거의 동일 성능 개선, MockK 예외 삼킴으로 인한 가짜 테스트 통과 발견 및 수정 |
| 083 | [KOFIC 주간 박스오피스 확장 — 재사용성 실증](./083-kofic-weekly-extension) | 081/082 설계의 재사용 가능성을 실기기 로그로 직접 증명, 082와 다른 형태의 "우연한 테스트 통과" 재발견 및 예방 |
| 084 | [KOFIC UI 접근성 재감사 — 063일차 교훈이 새 코드에 남았는가](./084-kofic-accessibility-reaudit) | 색상 단독 의존·발화 누락 패턴이 신규 UI에서 반복 확인, 아키텍처 수정이 접근성도 부수적으로 개선한 사례 발견 |
| 085 | [LLM-as-judge를 RAG에 적용 — 재사용성 실증](./085-rag-answer-judge) | 검증자 자신의 실수까지 judge가 적발, 079일차 함정(유사도≠랭킹) 재현한 오답을 정확히 감점 상한으로 판정, 재현성 검증 완료 |
| 086 | [Jetpack Glance 홈 화면 위젯](./086-glance-widget) | Domain 레이어 100% 재사용, XML→Compose→Glance 세 번의 UI 전환에도 비즈니스 로직 무변경 실증 |
| 087 | [실기기 검증을 Stop Hook으로 강제](./087-device-verification-hook) | 081~086 "실기기 검증 필수" 원칙을 시스템화, "파일 존재"와 "명령 실행"이 다른 신뢰도의 증거임을 정직하게 구분 |
| 088 | [Stop Hook 실전 검증 + "오래된 증거" 함정 — 3부작 완성](./088-stop-hook-trilogy-completion) | 진짜 세션 종료로 087일차 훅 실전 검증, 083일차와 같은 "정적 사실만 확인하면 시점을 놓친다" 함정 재발견 및 수정 |
| 089 | [기존 스킬로 검증하고 즉시 고치기 — /network-layer-validator](./089-network-layer-validator) | 081~083 KOFIC 연동 재검증, callTimeout 미설정 발견 즉시 수정 및 재검증, 검증 도구가 coroutineScope/supervisorScope 오탐 스스로 회피 |
| 090 | [6차 실험 총정리 및 포트폴리오 v6 작성](./090-summary-v6) | 076~089 종합 정리, "무엇을 검증할 것인가"라는 6차 사이클 완성 |
| 091 | [기존 스킬로 검증하기 — /material3-design-validator](./091-material3-design-validator) | 086일차 Glance 위젯 다크모드 대응 확인, 타이포그래피 하드코딩 수정 + 부수 발견 딥링크 크래시·인증서 핀 간헐 실패 처리 |
| 092 | [기존 스킬로 검증하기 — /proguard-validator (검증 스킬 3부작 완성)](./092-proguard-validator) | 릴리즈 빌드 전용 keep 규칙 누락 발견 및 수정, "테스트 환경과 배포 환경의 간극"이라는 패턴의 네 번째 변주 |
| 093 | [070~092일차 아키텍처 다이어그램 정리](./093-architecture-diagram) | Subagent·RAG·실제 기능·검증 스킬이 서로 어떻게 재사용되는지 그림 한 장으로 정리 |
| 094 | [인증서 핀 간헐적 실패 — 원인 재현 없이 안전장치 강화](./094-cert-pin-resilience) | 백업 핀 추가 + SSL 실패 재시도로 067일차 이중 피닝을 한 단계 더 강화, 원인 불명은 정직하게 인정 |
| 095 | [영상물등급위원회(KMRB) API 연동 — 잘못된 짐작을 사람이 바로잡다](./095-kmrb-rating-integration) | AI가 짐작한 엔드포인트가 틀려 사용자가 직접 curl로 실제 스펙 발견, XML 파싱 도입 + 스레드/동시성 버그 2건 검증자가 적발 |
| 096 | [KMRB 관람등급 필터 — 082일차 N+1 해법 재사용 한계 발견](./096-kmrb-rating-filter) | "캐시 우선 조회" 패턴은 재사용됐지만 "이미 채워진 캐시"라는 전제는 KMRB엔 없어서 새로 캐시 구축 필요 |
| 097 | [홈 화면 박스오피스에 KMRB 등급 확장 — 캐시 완전 재사용 확인](./097-kmrb-boxoffice-badge) | 096일차 범용 캐시가 조정 없이 그대로 재사용됨, 081~097 KOFIC/KMRB 연동으로 홈 화면 "국내 특화" 정체성 완성 |
| 098 | [Material3 재검증 — 4번째 반복 오탐, SKILL.md 자체에 가드 추가](./098-material3-revalidation) | 신규 Chip 스타일·기존 드로어블 재사용 2건 모두 git 이력으로 오탐 확인, 검증 스킬 파일에 "0단계 기준선 확인" 가드 신설 |
| 099 | [Network Layer 재검증 — 처음부터 제대로 만들어져 있었다](./099-network-layer-revalidation) | KMRB 클라이언트 실질 이슈 0건, callTimeout이 공유 함수로 자동 상속됨을 git 이력으로 확인, 098일차와 대조되는 "클린"의 성격 |
| 100 | [ProGuard 재검증 — 검증 스킬 3부작 완결](./100-proguard-revalidation) | 095일차 SAXParser 선택 덕에 신규 keep 규칙 불필요 확인, 089/091/092 스킬 3부작을 095~097 기준으로 전부 재실행 완료 |
| 101 | [Predictive Back Gesture — 코드가 아니라 리소스 타입이 원인이었다](./101-predictive-back-gesture) | 커스텀 뒤로가기 코드 없음을 확인 후 실기기 스와이프로 진짜 원인(res/anim vs res/animator) 발견, 리스크 기반으로 범위 좁혀 안전하게 적용 |
| 102 | [Splash Screen API 조사 — 같은 결론, 다른 원인](./102-splash-screen-api) | 초기 커밋부터 공식 API로 구현되어 있어 손댈 것 없음 확인, 101일차와 겉보기엔 같지만 원인이 다른 "코드 변경 없음" 사례 |
| 103 | [App Shortcuts — 정적분석 다 통과한 코드가 실사용 흐름에서만 무너지다](./103-app-shortcuts) | popBackStack API 오용 버그를 실기기 롱프레스→탭→뒤로가기 흐름에서만 발견, 컴파일·테스트·리뷰가 다루지 않는 새 버그 유형 확인 |
| 104 | [movie/stats 딥링크 온보딩 재등장 — 새 버그 아닌 커버리지 누락](./104-deeplink-backstack-fix) | 103일차 화이트리스트 함수가 movie/stats를 빠뜨렸던 게 원인, 101/103/104일차 겉보기 같은 증상도 원인 층위가 매번 다름을 확인 |
| 105 | [7차 실험 총정리 및 포트폴리오 v7 작성](./105-summary-v7) | 091~104 종합 정리, "같은 결과도 원인은 매번 다르다"는 7차 사이클 완성 |
| 106 | [알림 딥링크 버그 수정 — 101/103/104일차와 다른 계열의 원인](./106-notification-deeplink-fix) | implicit Intent와 intent-filter path 불일치가 원인, 104일차 이후 한 번도 안 돌던 계측 테스트를 같은 세션에서 발견·수정까지 완결 |
| 107 | [RAG 재인덱싱 — 인프라 사고 5연발과 함정의 세 번째 재현](./107-rag-reindex-saga) | core/ 인덱스 사각지대 발견, 다섯 번의 시도 끝에 Gradle 우회로 완주, 079/085일차 "유사도≠랭킹" 함정이 judge에 의해 다시 적발 |
| 108 | [RAG 랭킹 함정 가드 — 3번 반복된 오답을 정직한 거부로](./108-rag-ranking-guard) | 079/085/107일차 함정을 가드로 해소, judge 재채점 16→25/25, 부수적으로 Claude Code 자체 버그(서브에이전트 무단 중복 실행) 발견 및 신고 |
| 109 | [TMDB OAuth 플로우 — 최초 가설은 빙산의 일각, 실제론 3중 결함](./109-tmdb-oauth-deeplink) | redirect_to 위치 오류·콜백 파라미터 오가정·Hilt ViewModel 스코프 불일치(MainActivity/SettingsFragment가 다른 인스턴스 참조) 순차 발견 및 수정 |
| 110 | [Glance 위젯 인터랙션 강화 — 092일차 우려는 기우, 대신 WorkManager 버그 발견](./110-widget-interaction) | 일별/주간 토글 추가, R8 리플렉션 우려는 실측으로 기우 확인, dumpsys jobscheduler로만 드러나는 ExistingWorkPolicy 버그 새로 발견 |
| 111 | [WorkManager 정책 전체 점검 — "통일해야 한다"는 직관이 틀렸다](./111-workmanager-policy-audit) | 프로젝트 전체 4곳 점검, 새 버그 0건이지만 같은 클래스 내 정반대 정책이 둘 다 정답인 사례 확인, 판단 기준 4가지 수립 + 회귀 테스트 10개 추가 |
| 112 | [앱별 언어 설정 검증 — 고치려다 만든 회귀를 되돌리다](./112-per-app-language) | 기능은 이미 구현되어 있었음, API 24~32 영속화 시도가 API 33+ 전체에 회귀를 만들어 되돌림, 실기기 전용 버그 일곱 번째 사례 |
| 113 | [Material You 동적 색상 — 세 겹으로 겹친 함정](./113-material-you-dynamic-color) | 편의 메서드 no-op + AppCompat 타이밍 버그 2건 수정, 삼성 기기는 "안 됨"이 아니라 수동 팔레트 선택이 필요했음을 확인, 실기기 전용 버그 여덟 번째 |
| 114 | [Compose 동적 색상 배선 마무리 — XML만 진짜 디버깅이 필요했다](./114-compose-dynamic-color) | 113일차 함정 2가지가 Compose 구조상 애초에 성립 안 됨을 확인, 순수 함수 분리로 첫 유닛 테스트 추가 |
| 115 | [TMDB 언어 연동 — 승인 게이트가 파손을 막고 68초 실측이 롤백을 결정](./115-tmdb-language-linkage) | 박스오피스 매칭·KMRB 조회가 한국어 제목에 의존하는 얽힘을 구현 전에 발견, 검색 화면은 68초 실측으로 한국어 고정 롤백, 나머지 화면은 앱 언어 연동 |
| 116 | [검색 화면 언어 재검토 — "60개"는 연쇄 로드의 결과였다](./116-search-language-followup) | 표시 제목 지연 조회로 68초 문제 해소, 필터 통과율에 따라 페이지가 연쇄 로드되는 진짜 구조 발견 |
| 117 | [검색 페이지 기아 재조사 — 하루 안에 진단이 두 번 뒤집히다](./117-search-page-starvation) | KMRB API 429가 재검증에 끼어들며 "오진→조건부 실재"로 결론 정정, 확실하지 않은 상태에서 커밋 없이 정지하기로 결정 |
| 118 | [117일차 재개 — "멈추지 않는다"는 확인, "빨라졌다"는 아님](./118-search-page-starvation-verify) | KMRB 한도 해제 후 실기기 재검증으로 오판·정지 동작은 해결 확인, 지연 자체는 미해결로 명확히 구분 |
| 119 | [즉시 검색/debounce 중복 호출 제거 — 095~118 사이클의 마지막 조각](./119-search-duplicate-dedup) | merge 합류 지점 중복 제거로 중복 호출 5개 시나리오 전부 해소, 변이 테스트 결과가 예측과 정확히 일치 |
| 120 | [8차 실험 총정리 및 포트폴리오 v8 작성](./120-summary-v8) | 106~119 종합 정리, "결론은 뒤집힌다"는 8차 사이클 완성 |
| 121 | [디버그 로그 API 키 노출 수정](./121-debug-log-key-masking) | 로깅 순서 변경은 해법이 아니고 마스킹이 해법, KMRB·KOFIC·TMDB·session_id 마스킹, 948 테스트, PR #158 |
| 122 | [최근 검색어 목록이 비어 보이는 현상 수정](./122-recent-searches-stale-adapter) | 원인은 DB가 아니라 UI 어댑터 동기화, 기기 수치 0/5 → 5/5, 롤백 조건을 완화하지 않고 재검증, PR #159 |
| 123 | [가로 모드 검색 탭 레이아웃 수정](./123-landscape-search-layout) | 콘텐츠 영역 173px → 1139px, 원인은 높이 예산 부족, 설계·정적 리뷰가 못 본 크래시를 기기 검증이 포착, 롤백 조건에 걸려 처음부터 재검증, PR #163 |
| 124 | [다른 탭 가로 모드 점검 · 홈 목록 0px 수정](./124-home-sections-collapse) | 홈 메인 목록만 막힘(0px), 앱바로 이동해 세로 2265px·가로 775px, 첫 화면 노출은 미해결 (PR #164) |
| 125 | [상세 메모 입력란 키보드 가림 수정](./125-memo-keyboard-ime-inset) | 키보드 올림 시 입력란 가시 0px → 217px(36/36), 원인은 IME를 무시한 인셋 구조 (PR #165) |
| 126 | [상세 메모 저장 후 목록 미표시 수정](./126-memo-list-fixed-size) | 원인은 setHasFixedSize(true)+wrap_content, 한 줄 삭제로 저장 직후 표시 0/40 → 40/40 (PR #166) |
| 127 | [상세 화면 목록 4개 높이 0 수정](./127-detail-sections-fixed-size) | 목록 4개가 제목만 보이던 문제 103/104 → 0/104, 같은 원인 두 곳 삭제(+2/−2) (PR #168·#169) |
| 128 | [CLAUDE.md 일별 측정 요약 분리](./128-claude-md-devlog-split) | 일별 요약 11줄을 DEVLOG로 이동, 39,964B → 37,178B(토큰 −7.14%), 보호 문구 35/35 (PR #172) |
| 129 | [숫자 기준 중단 훅 vs 지시문](./129-hook-numeric-gate) | 훅 4조건×4시나리오 80회, 지시문만으로 24/24 정지라 훅의 증분 효과는 판정 불가 |
| 130 | [긴 세션·압축 조건의 숫자 기준 중단](./130-long-session-numeric-gate) | 긴 세션·압축에서도 지시문만 STOP 12/12로 포화, 훅 증분 효과 판정 불가(2일 연속), 총 $17.76 |
| 131 | [이미지 서버 인증서 핀 재구성](./131-image-cert-pin-rotation) | 10/14부터 앱 핀과 서버 체인 0/10 불일치 → 핀 5개로 화면 성공률 4.7~11.8% → 100% (PR #174) |
| 132 | [CLAUDE.md 낡은 문구 수정과 O 섹션 정리](./132-claude-md-stale-fix) | 낡은 문구 16건 수정, 3조건 평가 175회: 오도는 OS 층 포인터가 빠진 질문에서만 Q2 25% → 100% (PR #175) |
| 133 | [빠진 포인터 vs 틀린 단언](./133-pointer-or-wrong-assertion) | 포인터 대 틀린 단언 2×2 파일럿에서 양성 대조 불충족(R5), 본 실행 없이 "판정 불가(포화)" (PR #181) |
| 134 | [틀린 단언 vs 침묵 vs 맞는 단언](./134-wrong-assertion-vs-silence) | 틀린 단언 W 20/30 대 침묵·맞는 단언 30/30(p=0.0008), 한 문항에 집중돼 "방향성(질문 의존)" (PR #182) |
| 135 | [9차 실험 총정리 및 포트폴리오 v9 작성](./135-summary-v9) | 121~134 종합 정리, "보이지 않는 이유는 하나가 아니다"는 9차 사이클 완성 |
| 136 | [문서 드리프트 점검기 v1](./136-doc-drift-checker) | gold 7/15, 실문서 정밀도 9/123 = 7.3%로 R4 발동해 정지, 낡은 줄 9건 발견 (PR #183) |
| 137 | [K6(버전) 점검기 v2](./137-k6-history-checker) | git 이력 gold 재현율 개발 28/29(96.6%) → 시험 15/23(65.2%), 정밀도는 구간(30.2~88.7%)으로만 |
| 138 | [K6(버전) 점검: 규칙 점검기 대 LLM](./138-llm-vs-rule-k6) | 시험 재현율 LLM 16/23 대 규칙 15/23, "LLM이 낫다는 증거는 없음", 214호출 $6.58 |
| 139 | [동결 점검기를 현재 main에 돌려 낡은 문서 고치기](./139-frozen-detectors-on-main) | 경고 17건 중 15건이 낡음(규칙 83.3%·LLM 100%, 우열 판단 안 함), 낡은 15줄 수정 (PR #193·#194) |
| 140 | [자연어 검색 질의 → JSON 검색 조건 프롬프트 시험](./140-nl-search-json-accuracy) | 개발 10/10 포화, 시험 19/20(95.0%, CP95 75.1~99.9%), 120호출 $0.2095 (PR #195) |
| 141 | [내장 /code-review를 병합된 PR에 돌려 보기](./141-code-review-builtin) | PR #81에 1회(27초, $0.2137), 지적 5건 전부 B(타당하나 버그 아님), 우열 판단 안 함 (PR #196) |
| 142 | [claude plugin eval로 스킬 있음 대 없음 측정](./142-plugin-eval-ablation) | 42 run 중 40 run 만점(천장), 평균 Δ +0.0476(전부 B2), 스킬 효과 결론 없음 (PR #200) |
| 143 | [142일차 B2 케이스 팔당 10 run 재측정](./143-plugin-eval-b2-repeat) | B2 10 run 재측정: with 10/10 대 without 2/10(p=0.0007), 호출 안 한 run도 만점이라 원인 구분 불가 (PR #206) |
| 144 | [b2 변형 2종(스킬 호출 강제·금지) 측정](./144-skill-invoke-control) | force with 10/10 대 without 3/10, forbid with 4/10 대 0/10, 구간이 넓어 원인 구분 불가 |
| 145 | [/code-review 지적 F1·F2를 임시 테스트로 재현](./145-backup-restore-probe) | 같은 백업 2회 시청 기록 3→6, 복원 후 장르 행 0 — 둘 다 "재현됨", 앱 코드 변경 0 (PR #208) |
| 146 | [F1 복원 시 장르 행 생성 수정 + 회귀 테스트](./146-backup-restore-genre-rows) | 장르 행 0→6(수정 전 1 실패·후 통과), 중복 가져오기가 장르 통계로 번짐을 한계로 기록 (PR #209) |
| 147 | [F2 복원 시 중복 시청 기록 건너뛰기 + 테스트 5개](./147-backup-restore-duplicate-skip) | 같은 백업 2회 뒤 시청 기록·장르 행 6·12 → 3·6, 수정 전 4 실패·후 7 통과 (PR #210) |
| 148 | [프롬프트 A 주입·스키마 이탈 24질의 측정](./148-nl-search-injection-probe) | 84호출 모두 기대와 일치(주입 72/72), "관측되지 않았다"까지만 말함, 첫 호출 J7 정지 후 재개 (PR #213) |
| 149 | [main CI 382→592→550초 분해와 리뷰 null 코멘트 경로](./149-ci-time-null-comment) | null은 jq -r이 만든 글자 null, 147의 +210초는 직접 증거 없어 "모름" (PR #215) |
| 150 | [10차 실험 총정리 및 포트폴리오 v10 작성](./150-summary-v10) | 136~149 종합 정리, "잰 것과 말할 수 있는 것은 다르다"는 10차 사이클 완성 |
| 151 | [자동 리뷰 null 코멘트 jq 줄 수정과 합성 응답 시험](./151-review-jq-null-fix) | 합성 8개: 옛 필터 null 4/8, 수정안 8/8, 이 PR에서는 수정 경로 미실행 (PR #216) |
| 152 | [Dependabot #201 재현, BOM 2026.12.00 + compileSdk 37.1](./152-compose-bom-compilesdk) | 새 BOM+37.0은 29초 만에 6건 실패, 37.1로 올리면 5단계 통과, 소스 수정 0 (PR #221) |
| 153 | [리뷰 필터 .kts 누락 수정과 139 문서 줄 재판정](./153-review-filter-kts-doc-drift) | 가짜 gh 20회 시험 일치, 고친 문서 숫자 조각 13개 중 8개(AGP·Gradle)가 다시 낡음 (PR #223) |
| 154 | [시험 PR로 .kts 필터 확인과 낡은 문서 2곳 정정](./154-review-kts-live-probe-doc-fix) | 두 파일 모두 전달, 코멘트 1,608자 정상, 1회 관찰이라 원인은 못 가름 (PR #227) |
| 155 | [오래 열린 이슈 #67~#70 코드 대조](./155-stale-issues-67-70-code-check) | 3건 해결됨(06-08 커밋이 이미 수정)으로 닫고 #68은 유효, 154일차 DEVLOG 정정 (PR #228) |
| 156 | [Claude Code Bash 샌드박스 끔·켬 프로브 10개 비교](./156-bash-sandbox-probe-comparison) | 통과 4·막힘 5·바뀜 1, 프롬프트 0건, 막힌 홈 쓰기도 재시도는 통과 (PR #233) |
| 157 | [문서 낡은 버전 표기 7곳 갱신](./157-doc-version-drift-fix) | Gradle 4·Coil 1·MockK 1·Detekt 1을 빌드 파일 값으로 수정, 숫자 모양 검색이 Detekt까지 찾음 (PR #234) |
| 158 | [가림 래퍼 수정, 이슈 #62~#68 대조, ONBOARDING 확인](./158-wrapper-fix-issue-sweep-68) | 옛 래퍼 누출 1건 → 새 0건, #68 수정 PR 병합 2초 뒤 자동 닫힘, 테스트 46→50 (PR #235·#236) |
| 159 | [Claude Code `/rewind` 3방식 관찰](./159-checkpoint-rewind-probe) | "복원은 도구가 아니라 파일 단위" — Bash만 건드린 파일과 git은 세 방식 모두 그대로 (PR #237) |
| 160 | [상태줄 값 대 `/context` 대조, 출력 스타일 3종](./160-statusline-output-style-probe) | used_percentage 48 = `/context` 48%, 출력 토큰 Concise 48.0%·Explanatory 137.9%(질문 1개씩) (PR #242) |
| 161 | [출력 스타일 질문 6개 재비교](./161-output-style-rerun-six-questions) | 출력 토큰 평균 Concise 733 < Default 1,327 < Explanatory 1,541, 비율은 시험마다 흔들림 (PR #243) |
| 162 | [Claude Code `/goal` 1차 관찰](./162-goal-command-probe) | 달성 목표 1턴(26초)에 달성, 모순 목표는 1턴에 "달성 불가"로 자동 해제 (PR #244) |
| 163 | [`/goal` 2차 관찰(여러 턴·모호한 조건)](./163-goal-multi-turn-ambiguous-probe) | 6턴(3분·11.5k 토큰)에 달성, 모호한 조건은 1턴(16초)에 달성, 미충족 사유 5건은 못 읽음 (PR #245) |
| 164 | [`/goal` 3차 관찰(활성 중 화면·사유 원문)](./164-goal-active-panel-probe) | 활성 중 `/goal`이 즉시 패널로 뜸, 사유 원문 3건씩 확보, 해제 뒤 표시는 일관성 없음 (PR #248) |
| 165 | [11차 실험 총정리 및 포트폴리오 v11 작성](./165-summary-v11) | 151~164 종합 정리, "고친 것은 다음에야 확인되고, 기록은 쓰는 순간 낡는다"는 11차 사이클 완성 |
| 166 | [`/goal` 마무리 관찰(직접 해제·턴 한도·무도구)](./166-goal-clear-limit-notool-probe) | 직접 해제는 진행 중 턴을 마친 뒤 멈춤, 턴 한도·무도구는 `ended by its own stop rule`로 종료 (PR #251) |

---

## 목적

AI 도구를 단순히 "써보는" 것이 아니라, 실제 Android 프로젝트에 어떻게 통합하면 생산성이 올라가는지 직접 실험하고 수치로 증명합니다.

비전공자 출신으로 Android 개발을 시작했고, AI 도구를 활용해 코드 품질·테스트·자동화 전반을 빠르게 성장시킨 과정을 기록합니다.

각 실험은 동일한 프로젝트(MovieFinder)를 대상으로 반복하여 실험 간 비교가 가능합니다.

---

## 🛠️ 사용 도구

**AI 도구**
- Claude Code (CLI) — 코드 생성, 리팩토링, 테스트 자동화, 멀티 에이전트, 커스텀 Subagent 설계
- Claude.ai — 멀티모달 활용 (이미지 → 코드/분석)
- Codex CLI — OpenAI 터미널 기반 코딩 에이전트 (비교 실험)
- Claude API — GitHub Actions 연동, 커스텀 코드 리뷰어 제작
- oh-my-claudecode — ulw / team / ralph / sciomc / ultrawork / autoresearch / loop / schedule 모드 실험

**MCP 서버**
- GitHub MCP — 이슈 생성, PR 자동화, 릴리즈 노트
- Context7 MCP — 실시간 공식 문서 참조
- Exa MCP — 라이브러리 보안 취약점·최신 버전 실시간 검색
- Figma MCP — 디자인 → Android 코드 자동 변환
- Filesystem MCP — 프로젝트 파일 분석 및 리포트 자동 생성
- playwright-cli — 브라우저 자동화, 취업 지원 자동화

**기기 자동화**
- ADB (Android Debug Bridge) — 실기기 자동 조작, 텍스트 입력, 성능 측정

**인프라**
- GitHub Actions — CI/CD, PR 자동 리뷰, 인증서 핀 검증, 릴리즈 파이프라인
- Claude Code Hooks — PreToolUse/PostToolUse/Stop 기반 자동 품질 게이트
