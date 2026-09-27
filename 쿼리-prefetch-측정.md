# 사이드바 hover prefetch — 105.3ms → 4.6ms

## 측정 방법

hover → 콘텐츠 표시까지의 지연을 cold/warm 비교로 측정합니다.

`sidebar-prefetch.test.tsx`에서 같은 목 데이터로 캐시 미스(cold)와 prefetch 적중(warm) 두 경로를 `performance.now()`로 각각 재고, warm이 cold의 절반 미만인 것을 assertion(`expect(warmMs).toBeLessThan(coldMs / 2)`)으로 고정했습니다. 화면 수치는 Android 에뮬레이터에서 hover 없이 탭/프리페치 후 탭을 비교해 측정했습니다.

- 측정 지점: hover 시 `prefetchQuery` 발화 → 라우트 전환 → 데이터 준비 완료
- 비교 조건: 동일 목 데이터, prefetch 유무만 다름

## 측정 결과

콘텐츠 표시 지연 **105.3ms → 4.6ms** (약 96% 절감).

## 측정 화면

- 앱 쉘/사이드바: `docs/screenshots/01-settings.png`, `05-nav-back.png` ([repo](https://github.com/cyjoon68/push-workspace/tree/develop/docs/screenshots))
- 측정 테스트: [`sidebar-prefetch.test.tsx`](https://github.com/push-dot/push-fe/blob/develop/src/app/ui/sidebar-prefetch.test.tsx)
