# 셸 계약 · 런타임 통합

## 1. `<script>` 및 커스텀 엘리먼트 v1 계약

호스트 앱(`store.front`, `customer.front`, `product.front`)은 빌드 타임 패키지가 아니라 런타임 `<script>` 로 마운트합니다.

```html
<script src="https://shell.posselect.com/v1/header.js"></script>
<posselect-header></posselect-header>
...
<script src="https://shell.posselect.com/v1/footer.js"></script>
<posselect-footer></posselect-footer>
```

### `<posselect-header>` 속성 (`src/header.tsx`)
속성 미지정 시 기본값이 적용되며, **`attribute=""` (빈 문자열)** 를 넘기면 동일 출처 상대경로로 동작하도록 `el.hasAttribute()` 로 판별합니다.

| 속성 | 기본값 | 용도 |
|---|---|---|
| `search-href` | `https://product.posselect.com` | 검색 제출 이동 대상 |
| `auth-api-base` | `https://customer.posselect.com` | `/api/auth/me`, 알림함 API 베이스 |
| `cart-api-base` | `https://product.posselect.com` | 장바구니 API 베이스 |
| `categories-api-base` | `https://product.posselect.com` | 카테고리 목록 API 베이스 |

- **로고 링크 고정**: 헤더 로고 이동 대상(`HOME_URL`)은 호스트별 분기를 막기 위해 `https://home.posselect.com` 상수로 고정되어 있습니다.
- **브랜드 로고**: `https://image.posselect.com/cdn/logos/posselect-logo-hires-no-r.webp` 사용.

---

## 2. 전역 API (`window.posselect.recentlyViewed`)

호스트 앱이 import 없이 최근 본 상품 이력을 기록·조회할 수 있도록 `src/header.tsx` 가 전역 객체를 노출합니다.

- `window.posselect.recentlyViewed.add(item)`
- `window.posselect.recentlyViewed.get()`
- `window.posselect.recentlyViewed.clear()`

---

## 3. 번들링 및 스타일 격리 (`vite.*.config.ts`)

1. **`vite.header.config.ts`**: `emptyOutDir: true`, `cssCodeSplit: false`, IIFE 단일 파일 `dist/v1/header.js` 생성.
2. **`vite.footer.config.ts`**: `emptyOutDir: false` (`header.js` 보존), IIFE 단일 파일 `dist/v1/footer.js` 생성.
3. **`process.env.NODE_ENV`**: 브라우저 IIFE 런타임 오류 방지를 위해 빌드 타임에 `"production"` 으로 치환합니다.
4. **Shadow DOM (`attachShadow({ mode: 'open' })`)**: `src/styles.ts` 의 `SHELL_CSS` 를 Shadow Root 내부 `<style>` 에 주입해 호스트 앱 스타일과 충돌하지 않습니다.
