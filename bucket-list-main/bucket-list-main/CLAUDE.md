# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 앱 실행 방법

빌드 단계나 패키지 매니저가 없습니다. `index.html`을 브라우저로 직접 열거나, 로컬 서버로 실행하세요:

```bash
python -m http.server 8000
# 브라우저에서 http://localhost:8000 접속
```

Tailwind CSS는 CDN으로 로드되므로 별도 설치가 필요 없습니다.

## 아키텍처

프레임워크 없이 2계층으로 분리된 구조입니다:

- **`js/storage.js`** — 데이터 계층 전담. `BucketStorage`는 객체 리터럴로, LocalStorage의 모든 읽기/쓰기를 담당합니다. 각 메서드 호출마다 `localStorage['bucketList']`(JSON 배열)에서 load → save하며, 메모리 내 캐시는 없습니다.

- **`js/app.js`** — UI 계층 전담. `BucketListApp` 클래스가 DOM 이벤트를 처리하고, 변경이 생길 때마다 `bucketListContainer.innerHTML`을 전체 교체하는 방식으로 리스트를 재렌더링합니다. 데이터 조작은 모두 `BucketStorage`에 위임하며, LocalStorage에 직접 접근하지 않습니다.

전역 `app` 인스턴스는 `DOMContentLoaded` 시점에 생성되어 `window.app`으로 노출됩니다. 각 항목 버튼이 `onclick="app.handleToggle(...)"` 형태의 인라인 핸들러를 사용하기 때문입니다.

## 데이터 구조

LocalStorage에 저장되는 각 항목:
```js
{ id: "timestamp", title: string, completed: boolean, createdAt: ISO8601, completedAt: ISO8601|null }
```
ID는 `Date.now().toString()`을 사용합니다. 새 항목은 `unshift`로 배열 앞에 추가되어 최신 항목이 상단에 표시됩니다.

## 주요 규칙

- **XSS 방지**: 사용자 입력 텍스트는 반드시 `escapeHtml()`(`div.textContent` 활용)을 거친 후 innerHTML에 삽입해야 합니다. 우회 금지.
- **재렌더링 패턴**: 모든 데이터 변경 후 `this.render()`를 호출해 스토리지에서 전체 리스트를 다시 빌드합니다. 부분 DOM 업데이트는 없습니다.
- **CSS**: Tailwind 유틸리티 클래스가 레이아웃·색상을 담당하고, `css/styles.css`는 애니메이션, 필터 버튼 활성 상태, 모바일 반응형, 다크 모드 오버라이드만 추가합니다.
