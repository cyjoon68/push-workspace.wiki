# Optimistic 액션

## 문제

생성 응답을 기다리면 액션마다 화면 반영이 늦었다.

## 해결

TanStack Query mutation의 `onMutate`에서 임시 행을 먼저 넣고, 성공하면 서버가 돌려준 행으로 교체하고, 실패하면 롤백하게 설계했다.

## 근거

- `push-fe/src/features/chat/` — mutation과 캐시 갱신 로직
