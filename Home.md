# posselect-shell 위키

`posselect-shell`은 PosSelect 전 프론트엔드가 `<script>` 태그로 런타임 로드하는 **공통 Header / Footer 웹 컴포넌트 마이크로프론트엔드**입니다(`shell.posselect.com`).

## 핵심 설계

- **독립 IIFE + Shadow DOM**: 호스트 앱의 React 버전이나 CSS 에 의존하지 않도록 React/ReactDOM 과 `SHELL_CSS` 를 IIFE 번들 내부에 포함해 Shadow DOM 으로 격리 마운트합니다(`v1/header.js`, `v1/footer.js`).
- **즉시 반영 캐시 정책 (`nginx.conf`)**: `Cache-Control: no-cache` 로 브라우저 휴리스틱 장기 캐싱을 막아 배포 직후 다음 페이지 로드부터 새 셸을 받도록 보장합니다.
- **Storybook 통합**: `storybook.posselect.com/shell/**` 로 `posselect-ui` Storybook 허브에 Composition 됩니다.

## 페이지

- [셸 계약 · 런타임 통합](Shell-Contract-and-Integration) — `<posselect-header>` / `<posselect-footer>` v1 속성 계약, `window.posselect.recentlyViewed` 전역 API, Shadow DOM 격리
- [알림함 · 최근 본 상품 · 푸터](Features-Notifications-and-History) — 60초 폴링 알림함, origin 단위 localStorage 최근 본 상품, 사용자 설명서
- [로컬 개발 · 배포 가이드](Local-Development-and-Deployment) — Vite 2단계 빌드, Vitest/Storybook 테스트, `shell-contract-guard`, CI/CD

## 관련 링크

- 알림함 사용자 설명서: [notifications.md](https://github.com/lee-dohyun/posselect-shell/blob/main/docs/user-guide/notifications.md)
- 캐시 정책 결정: [ADR-0006](https://github.com/lee-dohyun/gateway/wiki/Architecture-Decision-Records)
