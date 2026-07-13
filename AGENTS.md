# AGENTS.md

## Cursor Cloud specific instructions

### 프로젝트 개요
- 이 저장소는 단일 정적 HTML 페이지(`index.html`)로 구성된 개인 프로필 웹사이트입니다.
- Tailwind CSS는 CDN(`https://cdn.tailwindcss.com`)으로 로드하며, 별도의 빌드 단계나 패키지 의존성이 없습니다.
- `package.json`, 테스트 스위트, 린트 설정, 빌드 스크립트가 존재하지 않습니다.

### 개발 서버 실행
- 정적 파일이므로 아무 정적 파일 서버로 서빙하면 됩니다. 의존성 설치가 필요 없는 방법을 권장합니다:
  - `python3 -m http.server 8000` (권장, 설치 불필요)
  - 이후 `http://localhost:8000/` 에서 `index.html` 확인
- Tailwind가 CDN에서 로드되므로 스타일이 올바르게 표시되려면 브라우저에 네트워크 접근이 필요합니다.

### 참고 사항
- 린트/테스트/빌드 명령이 없습니다. 변경 사항은 브라우저에서 페이지를 열어 육안으로 확인합니다.
