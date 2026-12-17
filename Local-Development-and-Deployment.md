# 로컬 개발 · 배포 가이드

## 1. 스택 및 명령어 (`package.json`)

- **스택**: React `^19.0.0`, Vite `^7.1.0`, TypeScript `^5.6.0`, Vitest `^4.1.12`, Storybook `10.6.10`, `@posselect/ui`

```bash
npm test              # vitest run --project unit (notifications, recentlyViewed 단위 테스트)
npm run build         # vite header + footer 순차 빌드 -> dist/v1/{header,footer}.js
npm run storybook     # 로컬 Storybook (:6007)
npm run build-storybook
```

푸시 전 `scripts/verify.sh` 와 서브에이전트 `shell-contract-guard` 로 v1 계약·반응형·전역 네임스페이스 회귀를 점검합니다.

---

## 2. CI/CD 및 nginx 캐시 설정

- **배포 파이프라인 (`.github/workflows/docker-image.yml`)**: `main` push 시 `dist/v1/*.js` 와 Storybook(`/storybook/`)을 nginx 이미지에 담아 빌드·푸시한 뒤 `posselect-shell` Deployment 를 롤아웃합니다.
- **`nginx.conf`**: 모든 응답에 `add_header Cache-Control "no-cache";` 를 설정해 브라우저가 매 로드마다 ETag 재검증을 수행하도록 합니다.
- **Storybook Composition**: `storybook.posselect.com/shell/**` 로 프록시되므로 상대경로 에셋 참조를 깨뜨리는 base 경로 변경을 피해야 합니다.
