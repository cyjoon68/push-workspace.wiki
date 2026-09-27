# AI 워크플로우 백엔드

## 문제

공고 URL 하나로 이력서, 포트폴리오, 자기소개서를 만드는 작업은 여러 단계로 이뤄진다. AI 호출이 일회성 요청이면 중간에 끊겨도 이어 받을 방법이 없고, 승인 장치가 없으면 단계를 건너뛸 수 있었다.

## 해결

- **그래프**: FastAPI와 LangGraph로 단계 파이프라인을 구성했다. 각 노드가 한 단계의 산출물을 만들고, 다음 단계로 넘어가는 조건을 구조로 강제했다.
- **상태**: 각 단계의 산출물을 파일로 남겨 현재 Phase를 파일 존재로 역산하게 했다.
- **승인**: 단계 경계마다 GATE로 사용자 승인을 받은 뒤에야 다음 단계로 넘어간다.
- **실행**: 작업은 `chat_jobs` 테이블에 쌓고 `FOR UPDATE SKIP LOCKED` 워커가 가져가게 해 재시작 후에도 중단된 작업을 이어 처리한다.
- **스트림**: 진행 이벤트는 `seq`로 순서를 고정해 클라이언트가 재연결 시 중복과 유실을 걸러낸다.

## 근거

- `push-be/app/graph/` — LangGraph 워크플로 그래프
- `push-be/app/infrastructure/store_chat_jobs.py` — 작업 큐 저장소
- `push-be/migrations/0008_chat_jobs.sql` — chat_jobs 스키마
- `push-be/app/domain/services/resume_workflow.py` — 단계 오케스트레이션
- `push-workspace/docs/screenshots/04-gate-*.png` — GATE 승인 화면
