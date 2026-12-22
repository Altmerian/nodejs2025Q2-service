# Project TODO Tracker

> Progress checklist corresponding to `/docs/implementation-plan.md`.

## Phase Checklist
- [x] Phase 1 – Custom LoggingService
  - [x] Implement `LoggingService` & `LoggingModule`
  - [x] Expose logging env vars (`LOG_LEVEL`, `LOG_DIR`, `LOG_MAX_SIZE_KB`) via `ConfigService`
- [x] Phase 2 – Request / Response Logging
  - [x] Build `RequestLoggingMiddleware`
  - [x] Build `ResponseLoggingInterceptor`
- [x] Phase 3 – Unified Exception Handling
  - [x] Inject `LoggingService` into `HttpExceptionFilter`
  - [x] Add `uncaughtException` / `unhandledRejection` listeners
- [x] Phase 4 – Auth Module Scaffolding
  - [x] Create `AuthModule`, DTOs, controller & service
  - [x] `/auth/signup` & `/auth/login` routes functional
- [x] Phase 5 – JWT Generation & Protection
  - [x] Implement JWT issuing & verification (access / refresh)
  - [x] Add `JwtAuthGuard` & global guard exclusions
  - [x] Expose JWT env vars via `ConfigService`
  - [x] `/auth/refresh` functional
- [x] Phase 6 – Final Integration & Cleanup
  - [x] Auto-create `logs` dir on startup
  - [x] Run e2e suite & fix lint issues
  - [x] Update README with usage & env variables

## Notes
- Keep rotated log files ≤ 10.
- All new env variables added to `.env.example`.
- The same variable should be copied to `.env`.
- after each implementation step make sure tests pass. Run appropriate npm script to run e2e tests and lint. Check the app is up and running on docker before running tests.

*Last updated: 2025-06-14*
