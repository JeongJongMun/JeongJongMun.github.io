# Home과 카테고리 통합 설계

## 의도

블로그 첫 화면(Home)에서 글 목록 위의 카테고리 버튼으로 바로 거를 수 있게 한다. 그러면 사이드바의 카테고리 트리,
Categories 탭, Archives 탭이 하는 일을 Home이 모두 맡게 되므로 셋 다 없앤다. 카테고리를 1단으로 바꾸는 이유는
앞으로 글을 쓸 때 front matter 관리가 쉬워지기 때문이다(사용자 판단).

참고한 모습: https://jaenam615.github.io/blog/ (버튼 줄 + 연도별 한 줄 목록).

## 목표

- Home 한 페이지에 공개 글 전체를 보여 준다. 페이지 나누기는 없앤다.
- 목록 위의 카테고리 버튼(전체 + 카테고리별, 글 수 표시)을 누르면 즉시 그 카테고리 글만 남는다.
- 글 목록은 두 가지 보기를 고를 수 있다.
  - 목록 보기: 연도별로 묶은 한 줄 목록(날짜 `MM.DD`, 제목, 오른쪽에 카테고리 짧은 이름). 처음 방문자의 기본값이다.
  - 카드 보기: 지금 Home의 카드(제목, 설명, 썸네일, 날짜, 카테고리) 그대로. 연도로 묶지 않는다.
- 고른 보기는 브라우저(localStorage)에 저장해 다음 방문에도 유지한다.
- 카테고리 데이터를 1단으로 바꾼다: `[상위, 하위]`인 글은 `[하위]`로, 이미 1단인 글은 그대로 둔다.

## 비목표

- 카테고리 선택을 URL에 반영하거나 공유 링크로 만드는 기능은 만들지 않는다.
- 태그(Tags 탭, 태그 페이지)는 건드리지 않는다.
- 블로그 전체의 색, 글꼴, 레이아웃은 바꾸지 않는다. 지금 Chirpy 테마의 모습 안에서 Home만 다시 짠다.

## 실패로 보는 경우

- 버튼을 누를 때 페이지가 이동하거나 깜빡인다.
- 목록 보기를 저장해 둔 방문자가 페이지를 열 때 카드 보기가 잠깐 보였다가 바뀐다.
- 비공개 글(`published: false`)이 목록이나 글 수에 섞인다.

## 제약

- Jekyll + jekyll-theme-chirpy(gem), GitHub Pages 배포. 이 저장소는 `_layouts`, `_includes`, `_sass`를 직접 가지고
  있어서 gem 대신 로컬 파일이 쓰인다.
- 색과 글꼴은 `_sass/themes/_light.scss`, `_dark.scss`의 기존 변수를 쓴다. 다크 모드에서도 맞아야 한다.
- 공개 글 155개, 카테고리 18개(1단 변환 후, 공개 글 기준). 글 수가 0인 카테고리는 버튼에 나오지 않는다.

## 접근 방법

1. **채택: 한 페이지에 전체를 그리고 JavaScript로 숨기기.** Jekyll이 Home에 공개 글 전체를 목록용, 카드용 두 형태로
   그리고, 각 항목에 카테고리를 `data-` 속성으로 단다. 버튼을 누르면 해당하지 않는 항목을 숨긴다. 즉시 걸러지고,
   JavaScript가 없어도 전체 목록은 보인다.
2. 카테고리별 정적 페이지(jekyll-archives): 버튼마다 페이지가 이동한다. 이번에 지우기로 한 카테고리 페이지를 다시
   만드는 셈이라 버렸다.
3. JSON을 불러와 화면을 그리기: JavaScript 없는 환경과 검색 엔진에서 목록이 비어 보여서 버렸다.

## 사용자가 정한 것

- 구조는 시안 A(버튼 줄 + 목록). 버튼은 줄바꿈으로 여러 줄을 차지해도 된다.
- 버튼에서 긴 책 이름은 짧은 이름을 쓴다: `운영체제 아주 쉬운 세 가지 이야기` → `OSTEP`,
  `OpenGL ES를 이용한 3차원 컴퓨터 그래픽스 입문` → `OpenGL ES 입문`.
- 삭제: Categories 탭, Archives 탭, `/categories/...` 페이지, 사이드바 카테고리 트리, 글 맨 아래의 카테고리 링크
  (`_layouts/post.html`의 `post-tail-wrapper` 안 categories 블록).
- 목록 보기가 기본, 카드 보기와 전환 가능.
- 별도 브랜치에서 작업하고 단위별로 커밋을 나눈다.
- git에 올라가지 않은 글 5개(Effective C++ 총정리 1, OpenGL 16장, 17장, 양자화, enable_shared_from_this)도
  카테고리를 1단으로 바꾸되 커밋에는 넣지 않는다. 수정 중인 `_tabs/portfolio.md`도 건드리지 않는다.
- 관련 글 추천(`_includes/related-posts.html`)이 같은 1단 카테고리 안으로 좁아지는 것을 받아들인다. 파일은 고치지 않는다.
- 없어지는 주소(`/categories/...`, `/archives/`, `/page2/` 이후)는 404로 둔다. 리다이렉트는 만들지 않는다.

## 바뀌는 곳

- `_layouts/home.html`: 다시 작성. `paginator` 대신 `site.posts`(숨김 글 제외) 사용.
- `_config.yml`: `paginate` 삭제, `jekyll-archives.enabled`에서 `categories` 제거(태그는 유지).
- `_tabs/categories.md`, `_tabs/archives.md` 삭제.
- `_includes/sidebar.html`: 카테고리 트리 블록과 관련 스타일 제거.
- `_layouts/post.html`: 글 맨 아래 카테고리 링크 블록 제거.
- `_sass/pages/_home.scss`: 버튼 줄, 보기 전환, 목록 보기 스타일 추가.
- 짧은 이름 대응표: `_data/category-labels.yml`(긴 이름 → 짧은 이름). 표에 없으면 원래 이름을 쓴다.
- `_posts/**`: 글 170개(비공개 포함)의 `categories:` 변환.
- `.claude/CLAUDE.md`: "카테고리는 하위 카테고리까지 지정해야 사이드바에 나타난다" 규칙과 front matter 예시
  `categories: [상위, 하위]`를 1단 기준으로 고친다.

## 커밋 단위 (브랜치 `feat/home-category-redesign`)

1. `post : 카테고리를 1단 구조로 변경` - 글 front matter 변환만.
2. `feat : 홈 목록에 카테고리 필터와 목록 보기 추가` - home.html, 스타일, 스크립트, 짧은 이름 대응표, paginate 삭제.
3. `feat : 카테고리, 아카이브 탭과 카테고리 페이지 삭제` - 탭 파일, jekyll-archives 설정, 사이드바 트리.
4. `feat : 포스트 하단 카테고리 링크 삭제` - post.html.
5. `docs : CLAUDE.md 카테고리 규칙을 1단 기준으로 수정` - CLAUDE.md와 이 설계 문서.

## 빌더에게 맡기는 것

- 버튼 순서: 글 수가 많은 순, 같으면 이름순(설계자 판단).
- 보기 전환 버튼의 위치와 아이콘: 버튼 줄 오른쪽 끝에 아이콘 두 개(설계자 판단). 아이콘은 테마가 이미 쓰는
  Font Awesome을 쓴다.
- 처음 그릴 때 깜빡임을 막는 방법(예: `<head>`에서 localStorage를 읽어 `<html>`에 클래스를 다는 짧은 인라인 스크립트).
- 카드 보기 썸네일의 lazy loading 방식.
- 더 이상 쓰이지 않는 로컬 레이아웃(`categories.html`, `category.html`, `archives.html`)과 해당 scss를 지울지:
  `_sass/pages/_index.scss`의 import까지 같이 정리할 수 있으면 지운다.
- 키보드 조작: 버튼은 `<button>`과 `aria-pressed`로 만들고 포커스 표시를 둔다.
