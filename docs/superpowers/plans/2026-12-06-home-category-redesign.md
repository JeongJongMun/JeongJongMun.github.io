# Home과 카테고리 통합 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Home 한 페이지에 공개 글 전체를 두고 카테고리 버튼으로 즉시 거르며, 목록 보기와 카드 보기를 전환할 수 있게 한다.

**Architecture:** Jekyll이 `_layouts/home.html`에서 `site.posts` 전체를 목록용(연도별 한 줄)과 카드용 두 형태로 그리고, 각 항목에
`data-category`를 단다. 인라인 스크립트가 버튼 클릭으로 항목을 숨기고, 보기 선택을 localStorage에 저장한다. 카테고리 데이터는
`_posts`의 front matter를 1단으로 바꾼다.

**Tech Stack:** Jekyll 4.4.1, jekyll-theme-chirpy(로컬 `_layouts`, `_includes`, `_sass` 사용), Liquid, Sass, 바닐라 JS.

**Spec:** `docs/superpowers/specs/2026-12-06-home-category-redesign-design.md`

## Global Constraints

- 브랜치 `feat/home-category-redesign`. 서브 에이전트는 커밋하지 않는다. 커밋은 오케스트레이터가 스펙의 순서대로 만든다.
- git에 올라가지 않은 글 5개와 `_tabs/portfolio.md`는 수정해도 되지만(Task 1만) 절대 스테이징하지 않는다.
- 짧은 이름: `운영체제 아주 쉬운 세 가지 이야기` → `OSTEP`, `OpenGL ES를 이용한 3차원 컴퓨터 그래픽스 입문` → `OpenGL ES 입문`.
- 목록 보기가 기본. localStorage 키 `home-view`, 값 `list` 또는 `card`.
- 색은 `_sass/themes/_light.scss`, `_dark.scss`의 기존 CSS 변수만 쓴다.
- 빌드 검증은 서로 겹치지 않게 각자 다른 출력 폴더로: `bundle exec jekyll build -d <폴더> --disable-disk-cache`.
  `_site`와 `.jekyll-cache`는 쓰지 않는다.
- 코드: 한 줄에 문장 하나, 중괄호는 자기 줄.

## Review Focus

- 특수문자 카테고리(`C++`, `CSharp`, 한글 `개발 일지`): `C++` 버튼은 C++ 글만 남긴다. slugify가 아니라 원래 이름 그대로 비교. (Task 2 검증)
- localStorage를 못 쓰는 환경(사파리 비공개 모드에서 예외)이나 이상한 저장값: 오류 없이 목록 보기로 연다. (Task 2 검증)
- 다크 모드: 버튼, 선택 상태, 목록 줄의 글자와 구분선이 다크 테마 변수로 보인다. (Task 2 검증)
- 좁은 화면(375px): 버튼 줄이 줄바꿈되고, 긴 제목은 말줄임, 보기 전환 버튼이 화면 밖으로 밀리지 않는다. (Task 2 검증)
- JavaScript가 꺼진 환경: 목록 보기로 전체 글이 보인다. (Task 2 검증)

---

### Task 1: 카테고리 1단 변환 (서브 에이전트 A)

**Files:**
- Modify: `_posts/**/*.md`의 `categories:` 줄만 (170개, 비공개와 미커밋 글 포함)

**Interfaces:**
- Produces: 모든 글의 `categories:`가 `[하위]` 또는 기존 1단 `[이름]`.

- [ ] **Step 1:** 변환 전 상태 기록: `categories:` 줄이 두 항목인 파일 수와 목록을 출력한다(기대: 2단 145개 안팎).
- [ ] **Step 2:** `categories: [A, B]` → `categories: [B]`로 바꾸는 스크립트를 스크래치 폴더에 작성해 실행한다. 줄바꿈(CRLF/LF)과
  파일 인코딩(UTF-8)을 보존하고 다른 줄은 건드리지 않는다.
- [ ] **Step 3:** 검증: 두 항목 이상인 `categories:`가 0개, `git diff --stat -- _posts`의 변경 줄이 파일당 1삽입 1삭제,
  카테고리 종류가 19개(공개 18 + ICT Internships)인지 출력한다.

### Task 2: Home 다시 작성 (서브 에이전트 B)

**Files:**
- Modify: `_layouts/home.html` (전체 다시 작성)
- Modify: `_sass/pages/_home.scss` (버튼 줄, 보기 전환, 목록 보기 스타일 추가. 기존 `#post-list` 카드 스타일 유지)
- Modify: `_includes/head.html` (home에서만 쓰는 깜빡임 방지 인라인 스크립트)
- Create: `_data/category-labels.yml`

**Interfaces:**
- Consumes: 글의 카테고리는 `post.categories | last`로 읽는다(Task 1 전후 모두 동작).
- Produces (DOM 계약):
  - 버튼: `<button type="button" class="cat-chip" data-category="이름" aria-pressed="true|false">짧은이름 <span>글수</span></button>`,
    전체 버튼은 `data-category=""`.
  - 보기 전환: `<button type="button" class="view-btn" data-view="list|card" aria-pressed aria-label>` 두 개(Font Awesome 아이콘).
  - 목록 보기: `#post-rows` 안에 연도별 `<section class="year-group">`(제목 `<h2>`연도) + `<li data-category>`(날짜 `MM.DD`, 제목 링크, 짧은 이름).
  - 카드 보기: 기존 `#post-list`의 `article`에 `data-category` 추가.
  - `<html data-home-view="card">`이면 카드 보기, 속성이 없거나 `list`면 목록 보기.

- [ ] **Step 1:** `_data/category-labels.yml`에 Global Constraints의 짧은 이름 두 개를 적는다. Liquid에서
  `site.data['category-labels'][name] | default: name`으로 읽는다.
- [ ] **Step 2:** `home.html`: `site.posts | where_exp: 'p', 'p.hidden != true'`로 전체를 그린다. 버튼 순서는 글 수 내림차순, 같으면 이름순.
  paginator와 post-paginator include는 쓰지 않는다. 카드 마크업은 기존 home.html의 article 블록을 그대로 쓰되 `<img>`에 `loading="lazy"`.
- [ ] **Step 3:** 필터와 보기 전환 스크립트를 home.html 끝에 인라인으로: 버튼 클릭 시 `aria-pressed` 갱신, 해당하지 않는 항목과 비게 된
  `year-group`에 `hidden`. 보기 선택은 `try { localStorage.setItem('home-view', v) } catch (e) { }`.
- [ ] **Step 4:** `head.html`에서 `page.layout == 'home'`일 때만, `theme.min.js` 앞에 저장값이 `card`면 `document.documentElement.dataset.homeView = 'card'`를
  다는 try/catch 인라인 스크립트. CSS로 `[data-home-view="card"]`에서 `#post-rows` 숨김, 그 외에는 `#post-list` 숨김.
- [ ] **Step 5:** 빌드 `bundle exec jekyll build -d <스크래치>/site-b --disable-disk-cache` 후 `index.html` 검사:
  `li[data-category]` 수 = 공개 글 수(155), `article[data-category]` 수 = 155, `cat-chip` 수 = 카테고리 수 + 1, `published: false` 글 제목이 없음,
  `OSTEP`와 `OpenGL ES 입문`이 버튼에 있음.
- [ ] **Step 6:** 빌드 결과를 정적 서버로 띄워 브라우저로 Review Focus 다섯 항목을 확인한다(데스크톱 1280, 모바일 375, 라이트, 다크, `C++` 버튼, 보기 전환 후 새로고침 유지).

### Task 3: 탭, 카테고리 페이지, 사이드바 트리 삭제 (서브 에이전트 C)

**Files:**
- Delete: `_tabs/categories.md`, `_tabs/archives.md`
- Delete: `_layouts/categories.html`, `_layouts/category.html`, `_layouts/archives.html`, `_sass/pages/_categories.scss`, `_sass/pages/_archives.scss`
- Modify: `_sass/pages/_index.scss` (위 두 scss의 `@forward` 제거. `category-tag`는 태그 페이지가 쓰므로 유지)
- Modify: `_includes/sidebar.html` (`tab.layout == 'categories'` 분기의 카테고리 트리 블록 제거, 일반 탭 렌더링만 남김)
- Modify: `_sass/layout/_sidebar.scss` (`nav-cats`, `cats-head`, `cat-*`, `sb-cat*` 관련 스타일 제거)

**Interfaces:**
- Consumes: 없음. `_config.yml`은 건드리지 않는다(오케스트레이터 담당).

- [ ] **Step 1:** 위 파일 삭제와 수정. 사이드바 접힘 기능, 일반 탭, HOME 항목은 그대로 동작해야 한다.
- [ ] **Step 2:** 빌드 `bundle exec jekyll build -d <스크래치>/site-c --disable-disk-cache`가 경고 없이 성공(Sass 미정의 오류 없음).
- [ ] **Step 3:** 빌드 결과에서 사이드바에 HOME, TAGS만 있고 카테고리 트리 마크업(`nav-cats`)이 없음을 확인. 태그 페이지가 정상 렌더링.

### Task 4: 오케스트레이터 마무리와 커밋

**Files:**
- Modify: `_config.yml` (`paginate: 10` 삭제 → 커밋 2, `jekyll-archives.enabled`를 `[tags]`로 → 커밋 3)
- Modify: `_layouts/post.html` (`post-tail-wrapper` 안 categories 블록 삭제 → 커밋 4)
- Modify: `.claude/CLAUDE.md` (카테고리 규칙과 front matter 예시를 1단으로 → 커밋 5)

- [ ] **Step 1:** A, B, C의 결과를 diff로 검토한다.
- [ ] **Step 2:** 전체 빌드 후 최종 확인(Task 2 Step 5 검사 재실행, `/categories/`, `/archives/`, `/page2/` 폴더가 없음).
- [ ] **Step 3:** 스펙의 커밋 단위 1~5를 순서대로, 해당 파일만 경로를 지정해 스테이징하고 커밋한다. 미커밋 글 5개와 `_tabs/portfolio.md`는 제외.
- [ ] **Step 4:** push는 하지 않는다.
