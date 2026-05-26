# Studio Portfolio — Codex × Claude Collaboration Workflow

Shared workflow document for the studio portfolio. Read this first when starting
a new ticket. Both Codex and Claude agents update it as work lands.

## Repositories

| Repo                                                              | Role                            | Local path                                   |
|-------------------------------------------------------------------|---------------------------------|----------------------------------------------|
| [studio-web](https://github.com/youngsoosoo/studio-web)           | Frontend (Vite + React + TS + Tailwind) | `studio/studio-web`                  |
| [studio-api](https://github.com/youngsoosoo/studio-api)           | Backend (Spring Boot + JPA + PostgreSQL) | `studio/studio-api`                 |
| [studio-docs](https://github.com/youngsoosoo/studio-docs)         | Shared workflow + ticket log    | `studio/studio-docs`                         |

## Stack

- **Frontend** — React 19, TypeScript 5, Vite 8, Tailwind CSS 3.4, react-router-dom 6.
- **Backend** — Spring Boot 3.5, Java 17, Gradle, Spring Data JPA, PostgreSQL driver, H2 for tests.
- **Tooling** — Conventional Commits, Gradle wrapper, npm scripts.

## Branch strategy

```
feature/{TICKET_ID}-{short-description}
        │
        ▼ PR
       dev   ── integration branch, no direct commits
        │
        ▼ PR (after integration verification)
       main  ── stable / deployable, no direct commits
```

Rules:
1. `main` and `dev` never receive direct commits. PR merges only.
2. Feature branches are cut from the **latest dev**.
3. After feature work completes → open `feature/* → dev` PR.
4. Once integration on `dev` is verified → open `dev → main` PR.
5. If `dev` does not exist in a repo yet, create it from `main` and push it.

## Ticket workflow

1. Pull the freshest `main` and `dev` in each repo you'll touch.
2. Cut `feature/{TICKET_ID}-{short-description}` from `dev`.
3. Implement in small, Conventional-Commit-sized chunks.
4. Run the relevant tests (`npm run build` / `./gradlew test`).
5. Push the feature branch.
6. Append a "Ticket result" entry to this document with:
   - Repos / branches touched
   - Commits and changed files
   - Tests executed and outcomes
   - Open follow-ups
   - PR drafts (feature → dev) and the dev → main checklist
7. Open the `feature → dev` PR in each repo.
8. After `dev` integration verification passes, open the `dev → main` PR.

## Secrets and configuration

- Never commit `.env*`, `application-local.*`, deployment secrets, or real credentials.
- Use env-var-driven defaults in committed config (`${VAR:default}` style).

---

## Ticket log

### PF-001 — Project Setup (2026-05-26)

**Author:** Claude (Opus 4.7), session driven by youngsoosoo@.

**Scope:** Bootstrap all three repos with a working scaffold, workflow doc, and a
verified `/api/health` endpoint. Frontend renders mock data through a routed
home page. Backend ships an `ApiResponse` envelope and an H2-backed test
profile so tests run without a live Postgres.

#### Repos & branches

| Repo        | Base (created) | Feature branch                  | Status (local commits) |
|-------------|----------------|---------------------------------|------------------------|
| studio-web  | `main` → `dev` | `feature/PF-001-project-setup`  | 5 commits ahead of dev |
| studio-api  | `main` (bootstrapped first commit) → `dev` | `feature/PF-001-project-setup`  | 6 commits ahead of dev |
| studio-docs | `main` → `dev` | `feature/PF-001-project-setup`  | 2 commits ahead of dev |

> **Note:** GitHub HTTPS auth was not configured on the workstation, so no
> branches were pushed. The list below shows local-only branches. See
> "Outstanding push tasks" at the bottom.

#### studio-web — what changed

Commits (oldest → newest):
1. `chore: initialize vite react-typescript project`
2. `chore: configure tailwind and add router dependencies`
3. `chore: scaffold app directory structure`
4. `feat: add home page with mock project data`
5. `docs: document frontend setup in readme`

Key files added/changed:
- `package.json`, `package-lock.json`, `vite.config.ts`, `tsconfig*.json`, `index.html`, `eslint.config.js`
- `tailwind.config.js`, `postcss.config.js`
- `src/index.css` — replaced default styles with Tailwind directives
- `src/main.tsx` — imports `./app/App`
- `src/app/App.tsx`, `src/app/routes.tsx` — BrowserRouter + route table
- `src/pages/HomePage.tsx` — Tailwind card grid driven by mock data
- `src/data/mock/mockProjects.ts` — three fixture projects
- `src/features/.gitkeep`, `src/shared/components/.gitkeep`, `src/shared/lib/.gitkeep`
- `README.md` — run/folder/conventions section

Tests / verification:
- `npm run build` → ✅ TypeScript build + Vite production build (~2s, 209 kB JS, 6 kB CSS gzipped to ~67 kB / 2 kB).
- Dev server / browser smoke test was **not** executed (no UI verification available in this session).

Open follow-ups (for a separate cleanup ticket):
- Remove default Vite scaffold artifacts that were left in place because file
  deletion was blocked: `src/App.tsx`, `src/App.css`, `src/assets/hero.png`,
  `src/assets/react.svg`, `src/assets/vite.svg`, `public/icons.svg`. They are
  orphaned (not imported by any module) and harmless, but the repo will be
  tidier without them.

#### studio-api — what changed

Bootstrap (on `main`, required to establish the default branch in the empty repo):
1. `chore: bootstrap repository` — initial `README.md` + `.gitignore`

Feature branch commits (oldest → newest):
1. `chore: initialize spring boot gradle project`
2. `chore: configure postgres datasource and test profile`
3. `feat: add common api response envelope`
4. `feat: add health check endpoint`
5. `test: cover health endpoint and context load`
6. `docs: document backend setup in readme`

Key files added/changed:
- `build.gradle`, `settings.gradle`, `gradlew`, `gradlew.bat`, `gradle/wrapper/*`, `.gitattributes`
- `.gitignore` — Initializr default + appended secrets/log/OS rules
- `src/main/java/com/studio/api/StudioApiApplication.java` (Initializr)
- `src/main/java/com/studio/api/common/ApiResponse.java` — `{status, data, error}` envelope record
- `src/main/java/com/studio/api/common/ErrorPayload.java` — `{code, message}` record
- `src/main/java/com/studio/api/health/HealthController.java` — `GET /api/health`
- `src/main/java/com/studio/api/config/.gitkeep`
- `src/main/resources/application.yml` — env-driven Postgres config, `ddl-auto: validate`, `open-in-view: false`
- `src/test/resources/application-test.yml` — H2 with PostgreSQL compatibility mode for tests
- `src/test/java/com/studio/api/StudioApiApplicationTests.java` — `@ActiveProfiles("test")` context-load
- `src/test/java/com/studio/api/health/HealthControllerTest.java` — `@WebMvcTest` slice for the envelope
- `README.md` — run/config/endpoint/layout section

Tests / verification:
- `./gradlew test` → ✅ **BUILD SUCCESSFUL** (2m 26s, first-time Gradle 8.14.4 download included).
  - `com.studio.api.StudioApiApplicationTests` — 1 test, 0 failures, 0 errors (1.54s)
  - `com.studio.api.health.HealthControllerTest` — 1 test, 0 failures, 0 errors (0.64s)

Open follow-ups:
- No live PostgreSQL was attached. `./gradlew bootRun` will fail at JPA validation
  until a DB exists. Add a `docker-compose.yml` for local Postgres in a future ticket.
- Lombok was intentionally **not** added (out of scope).
- CORS, authentication, error handler advice, and global exception mapping are
  out of scope for PF-001.

#### studio-docs — what changed

Commits:
1. `docs: add portfolio collaboration workflow` — this document.
2. `docs: link workflow doc from readme` — root README pointer.

---

## PR drafts (feature → dev)

### studio-web

**Title:** `PF-001: Scaffold Vite + React + TS + Tailwind frontend`

**Body:**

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
- README rewritten with run / layout / conventions.

## Test plan
- [x] `npm install`
- [x] `npm run build` (TS + Vite production build passes)
- [ ] Browser smoke test of `/` — not executed this session; reviewer please verify.

## Follow-ups
- Default Vite artifacts (`src/App.tsx`, `src/App.css`, `src/assets/*`, `public/icons.svg`) are orphaned and can be removed in a cleanup ticket; deletion was blocked in the original workstation.
```

### studio-api

**Title:** `PF-001: Bootstrap Spring Boot backend with health endpoint`

**Body:**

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
- README with run / config / layout / endpoint table.
- `.gitignore` extended with `.env*`, `application-local.*`, logs, OS junk.

## Test plan
- [x] `./gradlew test` — both tests green (BUILD SUCCESSFUL).
- [ ] `./gradlew bootRun` against a real Postgres — not run; needs a DB.

## Notes
- `main` was empty on origin, so the initial bootstrap commit (`chore: bootstrap repository`) was added directly on `main` to establish the default branch. `dev` and this feature branch were cut from there.
- No secrets, real DB URLs, or credentials are committed. Use `application-local.yml` (gitignored) for overrides.
```

### studio-docs

**Title:** `PF-001: Add collaboration workflow and PF-001 record`

**Body:**

```markdown
## Summary
- Author the Codex × Claude collaboration workflow doc.
- Record the PF-001 result (repos, branches, commits, files, tests, follow-ups).
- Link the workflow doc from the root README.

## Changes
- `docs/portfolio-codex-claude-workflow.md` — workflow + PF-001 ticket log.
- `README.md` — pointer to the workflow doc.

## Test plan
- [x] Markdown renders / no broken anchors (visual review).
```

---

## dev → main verification checklist (run before opening dev → main PRs)

After all three `feature → dev` PRs are merged, perform the following on `dev`:

**studio-web**
- [ ] `npm install` clean
- [ ] `npm run build` succeeds
- [ ] `npm run lint` succeeds (or known waivers listed)
- [ ] `npm run dev` boots; `/` renders three mock project cards
- [ ] No console errors in browser dev tools
- [ ] Tailwind utility classes apply (visual check)

**studio-api**
- [ ] `./gradlew test` succeeds (both context-load and health slice)
- [ ] `./gradlew build` succeeds
- [ ] `./gradlew bootRun` boots against a real Postgres (set `DB_URL/USERNAME/PASSWORD`)
- [ ] `curl http://localhost:8080/api/health` returns the documented envelope with `data.status=UP`
- [ ] No secrets present in committed files (`git grep -E 'password|secret|token'` review)

**studio-docs**
- [ ] Workflow doc accurately reflects what shipped (commit list, file list, tests)
- [ ] No broken inter-repo links

**Cross-cutting**
- [ ] All three feature branches deleted on origin after merge to dev
- [ ] Tags/releases NOT created yet (deferred until PF-00X delivery)

---

## Outstanding push tasks

The workstation that ran PF-001 did not have GitHub auth configured (no SSH key,
no credential helper). Branches exist **locally only**. The next operator should
run the following from the matching local repo path:

```bash
# studio-web (push main is a no-op since it already exists on origin)
git push -u origin dev
git push -u origin feature/PF-001-project-setup

# studio-api (default branch did not exist on origin yet)
git push -u origin main
git push -u origin dev
git push -u origin feature/PF-001-project-setup

# studio-docs
git push -u origin dev
git push -u origin feature/PF-001-project-setup
```

After push, open the three feature → dev PRs using the drafts above.

---

## Handoff notes for the next ticket

- Frontend home page is mock-driven. The next frontend ticket should likely
  introduce `src/features/projects/` with an API client and replace
  `mockProjects` with a fetch against `/api/projects` (not yet implemented).
- Backend has no domain model yet. The next backend ticket should add the first
  JPA entity (e.g. `Project`) plus a repository, service, and `GET /api/projects`
  endpoint that returns `ApiResponse<List<ProjectSummary>>`.
- Add `docker-compose.yml` with a `postgres` service so `bootRun` works
  out-of-the-box locally. Consider this PF-002 or PF-003.
- Wire CORS in studio-api to allow the Vite dev origin (`http://localhost:5173`)
  before any browser-side integration ticket starts.
