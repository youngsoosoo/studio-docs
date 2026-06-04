# Studio Portfolio — Codex × Claude 협업 워크플로

studio 포트폴리오 작업을 위한 공유 워크플로 문서. 새 티켓을 시작할 때 가장 먼저
읽는다. Codex 와 Claude 에이전트가 작업을 마칠 때마다 이 문서를 갱신한다.

## 레포지토리

| 레포                                                              | 역할                              | 로컬 경로                            |
|-------------------------------------------------------------------|-----------------------------------|--------------------------------------|
| [studio-web](https://github.com/youngsoosoo/studio-web)           | 프론트엔드 (Vite + React + TS + Tailwind) | `studio/studio-web`           |
| [studio-api](https://github.com/youngsoosoo/studio-api)           | 백엔드 (Spring Boot + JPA + PostgreSQL)  | `studio/studio-api`           |
| [studio-docs](https://github.com/youngsoosoo/studio-docs)         | 공유 워크플로 + 티켓 로그          | `studio/studio-docs`                 |

## 기술 스택

- **프론트엔드** — React 19, TypeScript 5, Vite 8, Tailwind CSS 3.4, react-router-dom 6
- **백엔드** — Spring Boot 3.5, Java 17, Gradle, Spring Data JPA, PostgreSQL 드라이버, 테스트용 H2
- **도구** — Conventional Commits, Gradle wrapper, npm scripts

## 브랜치 전략

```
feature/{TICKET_ID}-{short-description}
        │
        ▼ PR
       dev   ── 통합 브랜치. 직접 커밋 금지
        │
        ▼ PR (통합 검증 완료 후)
       main  ── 안정 / 배포 가능. 직접 커밋 금지
```

규칙:
1. `main` 과 `dev` 에는 직접 커밋하지 않는다. PR 머지만 허용.
2. feature 브랜치는 **항상 최신 dev** 에서 분기한다.
3. feature 작업이 끝나면 → `feature/* → dev` PR 을 연다.
4. `dev` 통합 검증이 끝나면 → `dev → main` PR 을 연다.
5. 어떤 레포에 `dev` 가 아직 없다면 `main` 에서 만들어 push 한다.

## 티켓 절차

1. 작업할 모든 레포에서 `main` 과 `dev` 를 최신 상태로 pull 한다.
2. `dev` 에서 `feature/{TICKET_ID}-{short-description}` 브랜치를 분기한다.
3. Conventional Commits 단위로 작게 끊어 구현한다.
4. 관련 테스트를 실행한다 (`npm run build` / `./gradlew test`).
5. feature 브랜치를 push 한다.
6. 본 문서의 "티켓 로그" 에 결과 항목을 추가한다.
   - 작업한 레포 / 생성한 브랜치
   - 커밋 목록과 변경 파일
   - 실행한 테스트와 결과
   - 미해결 후속 작업
   - feature → dev PR 초안 및 dev → main 체크리스트
7. 각 레포에서 `feature → dev` PR 을 연다.
8. `dev` 통합 검증이 통과하면 `dev → main` PR 을 연다.

## 시크릿 / 설정

- `.env*`, `application-local.*`, 배포 시크릿, 실제 자격증명은 절대 커밋하지 않는다.
- 커밋되는 설정 파일에는 환경 변수 기반 기본값(`${VAR:default}` 형식)만 사용한다.

---

## 티켓 로그

### PF-001 — Project Setup (2026-05-26)

**작업자:** Claude (Opus 4.7), youngsoosoo@ 가 운영한 세션.

**범위:** 세 레포에 동작 가능한 scaffold, 워크플로 문서, 검증된 `/api/health`
엔드포인트를 부트스트랩한다. 프론트엔드는 라우팅된 홈 페이지에서 목업
데이터를 렌더하고, 백엔드는 `ApiResponse` 응답 봉투와 H2 기반 테스트
프로파일을 도입해 PostgreSQL 없이도 테스트가 통과되도록 만든다.

#### 레포지토리 & 브랜치

| 레포        | 베이스 브랜치 (이번에 생성)                    | feature 브랜치                  | 상태 (로컬 커밋) |
|-------------|------------------------------------------------|---------------------------------|------------------|
| studio-web  | `main` → `dev`                                 | `feature/PF-001-project-setup`  | dev 대비 5 커밋  |
| studio-api  | `main` (첫 커밋 부트스트랩) → `dev`            | `feature/PF-001-project-setup`  | dev 대비 6 커밋  |
| studio-docs | `main` → `dev`                                 | `feature/PF-001-project-setup`  | dev 대비 2 커밋  |

> **주의:** 작업 환경에 GitHub HTTPS 인증이 설정되어 있지 않아 어떤 브랜치도
> 원격에 push 되지 않았다. 위 목록은 모두 **로컬에만 존재**한다. 자세한
> 명령은 하단 "남아 있는 push 작업" 참조.

#### studio-web — 변경 사항

커밋 (오래된 순):
1. `chore: initialize vite react-typescript project`
2. `chore: configure tailwind and add router dependencies`
3. `chore: scaffold app directory structure`
4. `feat: add home page with mock project data`
5. `docs: document frontend setup in readme`

주요 추가 / 변경 파일:
- `package.json`, `package-lock.json`, `vite.config.ts`, `tsconfig*.json`, `index.html`, `eslint.config.js`
- `tailwind.config.js`, `postcss.config.js`
- `src/index.css` — 기본 스타일을 Tailwind 디렉티브로 교체
- `src/main.tsx` — `./app/App` 을 import 하도록 정리
- `src/app/App.tsx`, `src/app/routes.tsx` — BrowserRouter + 라우트 테이블
- `src/pages/HomePage.tsx` — 목업 데이터 기반 Tailwind 카드 그리드
- `src/data/mock/mockProjects.ts` — 더미 프로젝트 3건
- `src/features/.gitkeep`, `src/shared/components/.gitkeep`, `src/shared/lib/.gitkeep`
- `README.md` — 실행 / 폴더 구조 / 컨벤션 정리

테스트 / 검증:
- `npm run build` → ✅ TypeScript 빌드 + Vite 프로덕션 빌드 (약 2초, JS 209KB / gzip 67KB, CSS 6KB / gzip 2KB).
- 개발 서버 / 브라우저 smoke 테스트는 **수행하지 않음** (이번 세션에서 UI 확인 도구 부재).

후속 정리 (별도 cleanup 티켓에서):
- 파일 삭제가 환경적으로 차단되어 남겨둔 Vite 기본 scaffold 파일들 제거:
  `src/App.tsx`, `src/App.css`, `src/assets/hero.png`,
  `src/assets/react.svg`, `src/assets/vite.svg`, `public/icons.svg`. 어떤
  모듈에서도 import 되지 않아 무해하지만, 정리하면 레포가 더 깔끔해진다.

#### studio-api — 변경 사항

부트스트랩 (`main`. 빈 원격 레포의 default 브랜치를 확립하기 위해 필요):
1. `chore: bootstrap repository` — 초기 `README.md` + `.gitignore`

feature 브랜치 커밋 (오래된 순):
1. `chore: initialize spring boot gradle project`
2. `chore: configure postgres datasource and test profile`
3. `feat: add common api response envelope`
4. `feat: add health check endpoint`
5. `test: cover health endpoint and context load`
6. `docs: document backend setup in readme`

주요 추가 / 변경 파일:
- `build.gradle`, `settings.gradle`, `gradlew`, `gradlew.bat`, `gradle/wrapper/*`, `.gitattributes`
- `.gitignore` — Initializr 기본값 + 시크릿 / 로그 / OS 규칙 추가
- `src/main/java/com/studio/api/StudioApiApplication.java` (Initializr 결과)
- `src/main/java/com/studio/api/common/ApiResponse.java` — `{status, data, error}` 응답 봉투 record
- `src/main/java/com/studio/api/common/ErrorPayload.java` — `{code, message}` record
- `src/main/java/com/studio/api/health/HealthController.java` — `GET /api/health`
- `src/main/java/com/studio/api/config/.gitkeep`
- `src/main/resources/application.yml` — 환경 변수 기반 PostgreSQL 설정, `ddl-auto: validate`, `open-in-view: false`
- `src/test/resources/application-test.yml` — 테스트용 H2 (PostgreSQL 호환 모드)
- `src/test/java/com/studio/api/StudioApiApplicationTests.java` — `@ActiveProfiles("test")` 로 컨텍스트 로딩 검증
- `src/test/java/com/studio/api/health/HealthControllerTest.java` — `@WebMvcTest` 슬라이스로 봉투 검증
- `README.md` — 실행 / 설정 / 엔드포인트 / 구조 정리

테스트 / 검증:
- `./gradlew test` → ✅ **BUILD SUCCESSFUL** (2분 26초. Gradle 8.14.4 첫 다운로드 포함).
  - `com.studio.api.StudioApiApplicationTests` — 1 test, 0 failures, 0 errors (1.54초)
  - `com.studio.api.health.HealthControllerTest` — 1 test, 0 failures, 0 errors (0.64초)

후속 정리:
- 실제 PostgreSQL 인스턴스를 연결하지 않아 `./gradlew bootRun` 은 JPA 검증
  단계에서 실패한다. 이후 티켓에서 로컬 PostgreSQL 용 `docker-compose.yml`
  추가 필요.
- Lombok 은 의도적으로 도입하지 않음 (범위 외).
- CORS, 인증, 글로벌 예외 핸들러는 PF-001 범위 밖이다.

#### studio-docs — 변경 사항

커밋:
1. `docs: add portfolio collaboration workflow` — 본 문서
2. `docs: link workflow doc from readme` — 루트 README 에 링크 추가

### PF-002 — 공개 포트폴리오 Mock API + 화면 (2026-06-03)

**작업자:** Claude (Opus 4.8), youngsoosoo@ 가 운영한 세션.

**범위:** 공개 포트폴리오 페이지(PF-002)를 구현하되, 데이터는 프론트의 정적 목업이
아니라 **백엔드가 Mock 데이터를 선제적으로 내려주는 REST API**에서 가져온다. DB 없이
동작하는 in-memory Mock 서비스를 도입하고, 프론트는 단일 `GET /api/portfolio` 호출로
전체 페이지를 렌더한다. 이후 화면을 **이력서형 섹션 + 섹션 레지스트리(순서·표시여부·CSS를
섹션 타입으로 제어) + 우측 sticky 목차 + 하단 푸터** 구조로 확장했다. 관리자 CMS(PF-003)는 범위 외.

> **커밋 / 푸시 현황 (2026-06-04):**
> - **studio-web** — 아래 변경을 5개 커밋으로 정리해 `origin/feature/PF-002-portfolio-page` 에 **푸시 완료**.
> - **studio-api / studio-docs** — 변경은 **로컬에만** 존재(아직 커밋/푸시 안 됨).
>   프론트가 기대하는 신규 섹션 API(`achievements / education / awards / certifications`)가
>   studio-api 로컬 변경에 포함되어 있으므로, 프론트가 정상 동작하려면 백엔드도 커밋/푸시해야 한다.

#### 레포지토리 & 브랜치

> **베이스 주의:** PF-001 이 아직 `dev` 로 머지되지 않아(원격에 PF-001 브랜치만
> 존재), PF-002 는 `dev` 가 아니라 **`feature/PF-001-project-setup` 위에 스택**으로
> 분기했다. PF-001 → dev PR 이 머지되면 PF-002 를 `dev` 로 리베이스한다.

| 레포        | 베이스 브랜치                       | feature 브랜치                       |
|-------------|-------------------------------------|--------------------------------------|
| studio-api  | `feature/PF-001-project-setup`      | `feature/PF-002-portfolio-mock-api`  |
| studio-web  | `feature/PF-001-project-setup`      | `feature/PF-002-portfolio-page`      |
| studio-docs | `feature/PF-001-project-setup`      | `feature/PF-002-portfolio-mock-api`  |

#### studio-api — 변경 사항

주요 추가 파일:
- `src/main/resources/application-mock.yml` — DataSource / JPA 오토컨피그 제외.
  `./gradlew bootRun --args='--spring.profiles.active=mock'` 로 **PostgreSQL 없이 부팅**.
- `src/main/java/com/studio/api/config/WebCorsConfig.java` — `/api/**` 에
  `http://localhost:5173` origin(GET/OPTIONS) 허용.
- `src/main/java/com/studio/api/portfolio/dto/*.java` (record 15개) —
  `Profile, About, Strength, Experience, ProjectSummary, TechItem, TechStackGroup,
  TimelineEntry, Contact, SocialLink, PortfolioResponse` + **이력서형 신규 4종
  `Achievement(핵심 성과), Education(학력), Award(수상·활동), Certification(자격증)`**.
  `PortfolioResponse` 에 위 4개 필드 추가(비파괴적). `ProjectSummary` 의 앞 5필드는
  프론트 기존 `MockProject` 와 동일한 상위집합.
- `src/main/java/com/studio/api/portfolio/PortfolioService.java` — in-memory Mock
  데이터(`List.of(...)`). 박용수/검진센터 페르소나의 한국어 mock + 신규 4섹션 데이터.
  JPA/엔티티 없음. **실제 DB 교체 시 유일한 seam**.
- `src/main/java/com/studio/api/portfolio/PortfolioController.java` —
  `GET /api/portfolio`(집계, 프론트가 사용) + 섹션별 12개 엔드포인트
  (`/profile`, `/about`, `/strengths`, `/achievements`, `/experiences`, `/projects`,
  `/tech-stack`, `/education`, `/awards`, `/certifications`, `/timeline`, `/contact`).
  전부 `ApiResponse<T>` 봉투.
- `src/test/java/com/studio/api/portfolio/PortfolioControllerTest.java` —
  `@WebMvcTest` + `@Import(PortfolioService.class)` 슬라이스. 신규 섹션
  (`achievements/education/awards/certifications/timeline`) 존재 어서션 추가.

미수정: `build.gradle`, `application.yml`, `application-test.yml`,
`StudioApiApplication`, `ApiResponse`, `ErrorPayload`, `HealthController`,
기존 테스트(전부 그대로 통과).

테스트 / 검증:
- `./gradlew test` → ✅ **BUILD SUCCESSFUL** (health + portfolio + 컨텍스트 로딩).
- `./gradlew bootRun --args='--spring.profiles.active=mock'` → ✅ **PostgreSQL 미기동
  상태에서 부팅**, `curl /api/portfolio` 가 `status:"success"` + 채워진 `data` 반환.
- CORS preflight/GET (origin 5173) → ✅ `Access-Control-Allow-Origin: http://localhost:5173`.

#### studio-web — 변경 사항

**데이터 / API 레이어**
- `.env.example` (커밋) + `.env` (gitignore — `.gitignore` 에 `.env`/`.env.*` 추가) —
  `VITE_API_BASE_URL=http://localhost:8080`.
- `src/shared/lib/env.ts` — `API_BASE_URL` (env 없으면 8080 기본값).
- `src/shared/lib/apiClient.ts` — `ApiResponse` 봉투를 언랩하는 typed `apiGet`.
- `src/shared/lib/useApi.ts` — fetch 훅 (`{data, loading, error}`, AbortController,
  loading 파생 — effect 본문 동기 setState 없음).
- `src/shared/lib/useClipboard.ts` — 클립보드 복사 훅(Clipboard API + execCommand 폴백,
  1.5초 `copied` 표시).
- `src/features/portfolio/types.ts` — 백엔드 DTO 1:1 미러(신규 4종 포함).
- `src/features/portfolio/usePortfolio.ts` — `useApi<PortfolioResponse>('/api/portfolio')`.

**섹션 레지스트리 (핵심 아키텍처)**
- `src/features/portfolio/sections/registry.tsx` — `SECTION_REGISTRY`(키→
  `{navLabel, title, eyebrow, available, render}`). 키를 고르면 해당 섹션 컴포넌트와
  CSS/레이아웃이 자동 적용. 데이터 없으면 `available` 로 자동 숨김.
- `src/features/portfolio/sections/order.ts` — `SECTION_ORDER` 배열. **이 배열만 편집**하면
  본문과 우측 목차 순서/표시여부가 함께 바뀐다. 현재 순서: 소개 → 핵심 성과 → 업무 경험 →
  프로젝트 → 전문 분야 → 학력 → 수상 및 활동 → 수료 및 자격증 → 타임라인.
  (연락처는 히어로/푸터에 이미 노출되어 기본 순서에서 제외 — `'contact'` 추가 시 부활.)
- `src/features/portfolio/sections/useActiveSection.ts` — IntersectionObserver 로 현재
  화면 상단 섹션을 추적(목차 하이라이트).

**컴포넌트 (`src/features/portfolio/components/`)**
- `Section.tsx` — 라벨(좌)·값(우) 2열 셸 + 앵커 id.
- `HeroSection.tsx` — 좌측 **사진 자리 플레이스홀더**(이미지 없으면 이니셜+"Photo",
  onError 폴백) + 우측 텍스트 2열.
- 섹션 콘텐츠 컴포넌트(내용 전용): `About, Strengths, Achievements, Experience, Projects,
  TechStack(전문 분야), Education, Awards, Certifications, Timeline, Contact`.
- `OnThisPageNav.tsx` — 우측 sticky 목차(`lg` 전용, 활성 항목 하이라이트).
- `Footer.tsx` — 미니 프로필 + 둘러보기(섹션 링크) + 소셜. **콘텐츠 열 끝에 위치해
  sticky 목차가 마지막 섹션까지 상단 고정되도록 하는 스크롤 트랙 역할** 겸함.
- `SocialLinks.tsx` / `CopyButton.tsx` — 소셜 링크(chip/icon/text 변형). **이메일은
  mailto 대신 주소를 클립보드에 복사하고 "복사됨!" 피드백** 표시.
- `index.css` — `word-break: keep-all`(+overflow-wrap)로 한국어 단어 단위 줄바꿈.
- `src/pages/HomePage.tsx` — `SECTION_ORDER`×`SECTION_REGISTRY` 로 본문 구성 +
  우측 목차(2열 레이아웃). loading 스켈레톤 / error / empty 상태 처리.
- 삭제: `src/data/mock/mockProjects.ts` (미사용 → 죽은 코드).

미수정: `app/App.tsx`, `app/routes.tsx`, `main.tsx`, build/tsconfig/tailwind/eslint 설정
(신규 의존성 없음 — 네이티브 fetch + 훅).

테스트 / 검증:
- `npm run lint` → ✅ clean. `npm run build`(`tsc -b && vite build`) → ✅ 통과.
- `npm run dev` (5173) — 백엔드(8080 mock)와 동시 기동 시 이력서형 섹션 + 우측 목차 렌더.

커밋 (오래된 순, `origin/feature/PF-002-portfolio-page` 푸시 완료):
1. `style(web): 한국어 텍스트를 단어 단위로 줄바꿈`
2. `feat(web): studio-api 포트폴리오 데이터 레이어 추가`
3. `feat(web): 섹션 셸·소셜 링크·이메일 복사 추가`
4. `feat(web): 이력서형 섹션·푸터·우측 목차 추가`
5. `feat(web): 섹션 레지스트리 기반으로 페이지 구성`

후속:
- **브라우저 자동 스크린샷 미수행** — 이번 세션 환경에서 Chrome 확장(MCP) 오프라인으로
  자동 캡처 불가. 다음 작업자가 `localhost:5173` 시각 확인 권장.

#### studio-docs — 변경 사항

- 본 PF-002 항목 추가 후, 프론트 UI 재설계(이력서형 섹션·레지스트리·사진 자리·우측
  목차·푸터·이메일 복사·연락처 제외)와 백엔드 신규 4섹션 반영, studio-web 커밋/푸시
  현황을 갱신. (로컬 변경, 아직 커밋 전)

---

## feature → dev PR 초안

### studio-web

**제목:** `PF-001: Scaffold Vite + React + TS + Tailwind frontend`

**본문:**

```markdown
## Summary
- Scaffold Vite + React + TypeScript frontend (PF-001).
- Wire Tailwind CSS 3.4 and react-router-dom 6.
- Lay out `src/{app,pages,features,shared,data/mock}` and render a mock-data home page.

## Changes
- Vite scaffold (`npm create vite@latest -- --template react-ts`) + dependencies.
- Tailwind 3.4 config + `@tailwind base/components/utilities` in `src/index.css`.
- `src/app/App.tsx`, `src/app/routes.tsx` — BrowserRouter + route table.
- `src/pages/HomePage.tsx` — Tailwind card grid backed by `src/data/mock/mockProjects.ts`.
- `.gitkeep` placeholders in `features/` and `shared/{components,lib}/`.
- README rewritten (Korean) with run / layout / conventions.

## Test plan
- [x] `npm install`
- [x] `npm run build` (TS + Vite production build passes)
- [ ] Browser smoke test of `/` — not executed this session; reviewer please verify.

## Follow-ups
- Default Vite artifacts (`src/App.tsx`, `src/App.css`, `src/assets/*`, `public/icons.svg`) are orphaned and can be removed in a cleanup ticket; deletion was blocked in the original workstation.
```

### studio-api

**제목:** `PF-001: Bootstrap Spring Boot backend with health endpoint`

**본문:**

```markdown
## Summary
- Initialize Spring Boot 3.5 + Java 17 + Gradle project (PF-001).
- Add PostgreSQL JPA wiring with env-driven config and a separate H2-backed test profile.
- Introduce a common `ApiResponse<T>` envelope and a `GET /api/health` endpoint.

## Changes
- Spring Initializr starter (`web`, `data-jpa`, `postgresql`, `validation`).
- `application.yml` (env-driven Postgres, `ddl-auto: validate`, `open-in-view: false`) + `application-test.yml` (H2).
- `com.studio.api.common.{ApiResponse, ErrorPayload}` — `{status, data, error}` record envelope.
- `com.studio.api.health.HealthController` — `GET /api/health` returns `{status:"UP", service, time}`.
- `HealthControllerTest` (`@WebMvcTest`) + `StudioApiApplicationTests` (`@SpringBootTest @ActiveProfiles("test")`).
- README (Korean) with run / config / layout / endpoint table.
- `.gitignore` extended with `.env*`, `application-local.*`, logs, OS junk.

## Test plan
- [x] `./gradlew test` — both tests green (BUILD SUCCESSFUL).
- [ ] `./gradlew bootRun` against a real Postgres — not run; needs a DB.

## Notes
- `main` was empty on origin, so the initial bootstrap commit (`chore: bootstrap repository`) was added directly on `main` to establish the default branch. `dev` and this feature branch were cut from there.
- No secrets, real DB URLs, or credentials are committed. Use `application-local.yml` (gitignored) for overrides.
```

### studio-docs

**제목:** `PF-001: Add collaboration workflow and PF-001 record`

**본문:**

```markdown
## Summary
- Author the Codex × Claude collaboration workflow doc (Korean).
- Record the PF-001 result (repos, branches, commits, files, tests, follow-ups).
- Link the workflow doc from the root README.

## Changes
- `docs/portfolio-codex-claude-workflow.md` — workflow + PF-001 ticket log.
- `README.md` — pointer to the workflow doc.

## Test plan
- [x] Markdown renders / no broken anchors (visual review).
```

---

## dev → main 머지 전 검증 체크리스트

세 개의 `feature → dev` PR 이 모두 머지된 뒤, `dev` 브랜치에서 아래를 확인한다.

**studio-web**
- [ ] `npm install` 클린 통과
- [ ] `npm run build` 성공
- [ ] `npm run lint` 성공 (또는 알려진 예외 명시)
- [ ] `npm run dev` 기동, `/` 에서 목업 프로젝트 카드 3개 렌더 확인
- [ ] 브라우저 콘솔 에러 없음
- [ ] Tailwind 유틸리티 적용 (시각 확인)

**studio-api**
- [ ] `./gradlew test` 통과 (컨텍스트 로딩 + health 슬라이스)
- [ ] `./gradlew build` 통과
- [ ] 실제 PostgreSQL 을 띄운 상태에서 `./gradlew bootRun` 부팅 (`DB_URL/USERNAME/PASSWORD` 주입)
- [ ] `curl http://localhost:8080/api/health` 응답이 문서화된 봉투와 일치하고 `data.status=UP`
- [ ] 커밋된 파일에 시크릿이 없는지 확인 (`git grep -E 'password|secret|token'`)

**studio-docs**
- [ ] 워크플로 문서가 실제 머지된 내용과 일치 (커밋 / 파일 / 테스트 결과)
- [ ] 레포 간 링크가 깨지지 않음

**공통**
- [ ] dev 머지 완료 후 원격의 feature 브랜치 삭제
- [ ] tag / release 는 아직 생성하지 않음 (PF-00X 산출물 시점까지 보류)

---

## 남아 있는 push 작업

PF-001 을 진행한 워크스테이션에 GitHub 인증이 설정되어 있지 않았다 (SSH 키
없음, credential helper 없음). 모든 브랜치는 **로컬에만 존재**한다. 다음
작업자는 해당 로컬 레포 경로에서 아래 명령을 실행하면 된다.

```bash
# studio-web (main 은 이미 원격에 있어서 push 가 no-op)
git push -u origin dev
git push -u origin feature/PF-001-project-setup

# studio-api (원격에 default 브랜치 자체가 없었음)
git push -u origin main
git push -u origin dev
git push -u origin feature/PF-001-project-setup

# studio-docs
git push -u origin dev
git push -u origin feature/PF-001-project-setup
```

push 가 끝나면 위의 PR 초안 세 개를 GitHub 웹에서 생성한다.

---

## 다음 티켓 인수인계 메모

- 프론트엔드 홈 페이지는 목업 기반이다. 다음 프론트 티켓은
  `src/features/projects/` 에 API 클라이언트를 도입하고 `mockProjects` 를
  `/api/projects` 에 대한 실제 fetch 로 교체하는 흐름이 적절하다.
- 백엔드에는 도메인 모델이 아직 없다. 다음 백엔드 티켓은 첫 JPA 엔티티
  (예: `Project`) 와 그에 대응하는 repository / service, 그리고
  `ApiResponse<List<ProjectSummary>>` 를 반환하는 `GET /api/projects` 를
  추가하는 흐름이 자연스럽다.
- `docker-compose.yml` 에 `postgres` 서비스를 추가해 `bootRun` 이 박스 밖에서
  바로 동작하게 만든다. PF-002 또는 PF-003 후보.
- 프론트 / 백엔드 통합 티켓이 시작되기 전에 studio-api 에 Vite 개발 origin
  (`http://localhost:5173`) 을 허용하는 CORS 설정을 미리 도입한다.
