# 🥬 냉장고를 부탁해 (Please Take Care of My Fridge)

우리집 냉장고 내 식재료의 유통기한을 체계적으로 관리하여 음식물 쓰레기를 줄이고 식비를 절약할 수 있도록 돕는 스마트한 단일 페이지 웹 애플리케이션(SPA)입니다.

---

## ✨ 핵심 기능

1. **사용자 인증 (Authentication)**
   - 가상 JWT 토큰 기반 세션 유지 (새로고침 시 로그인 상태 보존).
   - 이메일 정규식 유효성 확인 및 비밀번호 강도 조건 검사 (영문+숫자 혼합 8자 이상).
2. **스마트 식재료 관리 (Ingredient CRUD)**
   - 식재료 등록 시 과거 유통기한 날짜 지정 방지 유효성 검사.
   - 증감 단추를 통한 간편 수량 변경 지원.
   - 삭제 작업 전 최종 승인을 묻는 모던한 커스텀 삭제 확인 모달 적용.
3. **유통기한 정렬 및 등급별 시각적 경고**
   - 유통기한 잔여 일수(D-Day)를 기준으로 목록 자동 오름차순 정렬.
   - **유통기한 3일 미만 임박 식재료**: 빨간색 텍스트 강조 및 카드 좌측 테두리 빨간색 깜빡임 애니메이션 효과 적용.
   - **7일 이하 주의 식재료**: 주황색 테두리 및 뱃지 적용.
   - **신선 식재료 / 만료 식재료**의 직관적 색상 분류.
4. **강력한 필터링 및 검색**
   - 검색창 입력을 통한 실시간 이름 매칭 검색.
   - 유통기한 상태 등급별 (전체, 임박, 주의, 신선, 만료) 필터링.
   - 카테고리 탭 (채소, 육류, 수산물, 과일, 유제품, 소스, 음료 등) 실시간 분류.

---

## 🛠️ 기술 스택 및 구조

- **Frontend**: Semantic HTML5, Vanilla CSS, JS (ES6)
- **Database / Session**: Browser LocalStorage, Session Token API
- **Icon Assets**: Inline SVG Vector Icons (별도 외부 아이콘 폰트 설치 불필요)

### 프로젝트 구조

```text
fridge-app/
├── index.html          # SPA 메인 마크업
├── style.css           # 모던 다크 글래스모피즘 테마 및 CSS 스타일
├── .gitignore          # Git 제외 파일 설정
├── README.md           # 프로젝트 소개서
└── js/
    ├── app.js          # UI 컨트롤 및 라우팅 오케스트레이터
    ├── db.js           # LocalStorage DB CRUD 모듈
    ├── auth.js         # 인증 유효성 검사 및 가상 토큰 모듈
    └── ingredients.js  # 식재료 비즈니스 로직 및 D-Day 연산 모듈
```

---

## 🚀 실행 및 배포 방법

### 1. 로컬에서 실행하기
본 프로젝트는 **브라우저 로컬 구동에 최적화**되어 있습니다.
- [index.html](index.html) 파일을 크롬(Chrome), 엣지(Edge) 등의 웹 브라우저로 더블 클릭하여 실행하면 바로 사용할 수 있습니다.

### 2. GitHub Pages로 배포하기 (무료 정적 웹 호스팅)
서버 코드가 필요 없는 정적 웹 애플리케이션이므로 GitHub Pages를 이용해 1분 만에 웹상에 배포할 수 있습니다.

1. **GitHub 저장소 생성 및 푸시**:
   - GitHub에서 새 리포지토리(Repository)를 만듭니다.
   - `fridge-app` 폴더 내의 모든 파일(`.gitignore`, `README.md`, `index.html`, `style.css`, `js/`)을 업로드하거나 푸시합니다.
2. **GitHub Pages 설정**:
   - 생성한 리포지토리의 **Settings** 메뉴로 이동합니다.
   - 왼쪽 메뉴에서 **Pages** 탭을 클릭합니다.
   - **Build and deployment** 섹션의 Source를 **Deploy from a branch**로 설정합니다.
   - Branch를 `main` (또는 `master`)으로 선택하고 폴더는 `/ (root)`로 지정한 뒤 **Save**를 누릅니다.
3. **배포 확인**:
   - 1~2분 뒤 페이지가 새로고침되면 상단에 웹사이트 주소(예: `https://<유저이름>.github.io/<리포지토리이름>/`)가 생성됩니다. 해당 주소를 통해 어디서나 냉장고를 관리하실 수 있습니다.
