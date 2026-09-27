# push — 기술 결정과 근거

공고 URL 하나로 이력서, 포트폴리오, 자기소개서를 만드는 AI 데스크톱 앱의 기술 결정을 측정과 코드 근거로 정리한 문서.

- [AI 워크플로우 백엔드](AI-워크플로우-백엔드) — FastAPI·LangGraph·chat_jobs 큐·GATE 승인
- [쿼리 prefetch](쿼리-prefetch) — 화면 전환 대기 105.3ms → 4.6ms
- [스트림 배칭](스트림-배칭) — 렌더 커밋 220회/초 → 60회/초
- [목록 가상화](목록-가상화) — 마운트 노드 1,000개 → 10개 안팎
- [seq 재연결 복원](seq-재연결-복원) — 스트림 유실·중복 방지
- [디자인 시스템 패키지](디자인-시스템-패키지) — vanilla-extract 토큰/variants 분리
- [Optimistic 액션](Optimistic-액션) — onMutate 임시 행과 롤백

## 저장소

- FE: https://github.com/push-dot/push-fe
- BE: https://github.com/push-dot/push-be
- Workspace: https://github.com/cyjoon68/push-workspace
