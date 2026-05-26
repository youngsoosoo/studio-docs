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
