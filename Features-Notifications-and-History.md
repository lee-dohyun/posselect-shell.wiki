# 알림함 · 최근 본 상품 · 푸터

## 1. 회원 알림함 (`src/lib/notifications.ts`, `Header.tsx`)

- **로그인 조건부 호출**: 헤더가 `/api/auth/me` 확인에 성공한 로그인 상태에서만 알림 API 를 호출합니다(비로그인 상태에서 `customer.posselect.com` 의 302 리다이렉트로 교차 출처 fetch 가 실패하는 것을 방지).
- **폴링 주기**: `UNREAD_POLL_INTERVAL_MS` (60초) 간격으로 읽지 않은 알림 수를 조회해 배지를 갱신합니다.
- **실패 복원력**: 알림 API 오류가 발생해도 헤더 전체가 깨지지 않도록 조용히 빈 알림함으로 폴백하며, 링크 이동 전 읽음 처리는 `READ_BEFORE_NAVIGATE_TIMEOUT_MS` 타임아웃 상한을 둡니다.
- **현재 지원 알림 유형**: `ORDER_PAID` (결제 완료 시 `order.api` 가 `auth.api` `/internal/notifications` 로 적재).
- **사용자 설명서**: [notifications.md](https://github.com/lee-dohyun/posselect-shell/blob/main/docs/user-guide/notifications.md)

---

## 2. 최근 본 상품 (`src/lib/recentlyViewed.ts`)

- **저장소**: 브라우저 `localStorage` (`RECENTLY_VIEWED_STORAGE_KEY`, 최대 `MAX_ITEMS = 20`).
- **같은 탭 동기화**: 브라우저 표준 `storage` 이벤트는 변경을 일으킨 탭 자신에게는 발화하지 않으므로, `RECENTLY_VIEWED_CHANGE_EVENT` (`"posselect:recently-viewed-change"`) 커스텀 이벤트를 발행해 같은 화면의 헤더가 즉시 반영합니다.
- **origin 범위 제약**: `localStorage` 는 origin 단위(`product.posselect.com` vs `www.posselect.com`)로 분리되므로, 교차 서브도메인 공유가 필요한 경우 별도 백엔드/쿠키 설계가 필요합니다.
- **안전 처리**: 시크릿 모드 저장 공간 초과나 손상된 JSON 에서도 예외를 삼키고 빈 목록을 반환합니다.

---

## 3. 푸터 (`src/components/Footer.tsx`)

- PosSelect 브랜드 푸터, 고객센터/약관/정책 링크, SNS 채널 링크 및 앱 다운로드 배지를 포함합니다.
