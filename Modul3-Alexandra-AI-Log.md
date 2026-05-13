# Context Log

---

## [2026-05-10] Sprint 4 Planning — Images, Notifications, Code Quality
**Type:** planning + team assignments
**Added via:** Session continuation (Alexandra)

**Team assignments for Sprint 4:**

**Alexandra (You):**
- Article image implementation: Add `imageUrl` column to Article entity, build Reddit-style article creation form (title + content + image upload), integrate with Florentina's S3 upload endpoint
- Profile picture (avatar) system: Add `avatarUrl` to User entity, build avatar upload UI in AccountSettings, use same S3 endpoint as Florentina provides
- Create `ImageMetadata` entity to track which S3 keys belong to which articles/users (Florentina will return S3 keys from her endpoint, you store the URL in the entity)

**Florentina:**
- AWS S3 image upload endpoint: `POST /api/v1/images/upload` accepts multipart file, returns `{"key": "...", "url": "..."}` (both needed — key for tracking, URL for display)
- Endpoint should be public (for logged-in users only via @AuthenticationPrincipal)
- Return structure: `{key, url, uploadedAt, uploadedBy}` so Alexandra can store the metadata

**Alexandru:**
- Notification system: Inject NotificationService into CommentService, trigger notifications when:
  1. Someone comments on your setup/article → notify post owner
  2. Someone replies to your comment → notify comment author
  3. (Likes already work from LikeService)
- Must include proper authorization checks in CommentService (verify notification ownership before mark-as-read)
- Add pagination to NotificationController (currently returns all notifications at once)

**Code Quality (Critical bugs to fix before Florentina starts S3):**
- Remove CORS wildcard from NotificationController (`@CrossOrigin(origins = "*")` → specify localhost:3000, localhost:5173)
- Add authorization checks to NotificationController (verify authenticated user matches requested username)
- Add DTO validation to UserController (replace `Map<String, String>` with proper DTOs)
- Add global `@RestControllerAdvice` exception handler (all errors should return consistent format with error messages)
- Revoke AWS credentials exposed in application-dev.properties (immediately — SES, Google OAuth, Facebook OAuth, PostgreSQL password all exposed)
- Add `.example` template files for properties

---

## [2026-04-22] Security fixes + Wishlist persistence + Real-time username validation
**Type:** implementation + bug-fixes
**Added via:** Session continuation (Alexandra)

**Security & API fixes:** Fixed SecurityConfig to distinguish public vs authenticated endpoints — only GET requests to `/api/v1/setups/**` and `/api/v1/articles/**` are permitAll(); POST/DELETE now require JWT auth (fixes 401 error on wishlist/like/comment POST). Fixed WishlistController endpoint path mismatch: `/api/v1/wishlists/{id}` → `/api/v1/setups/{id}/wishlist` to match frontend calls. **Wishlist persistence:** Removed localStorage approach (client-side only, not shared). Wishlist page now fetches real saved setups from backend via `GET /api/v1/wishlists` endpoint (paginated, requires auth). Wishlist count on detail pages fetches from `GET /api/v1/setups/{id}/wishlist-count` (public endpoint). **Real-time username validation:** Added POST `/api/v1/auth/check-username` endpoint (public) that checks if username exists in DB. Frontend debounces (500ms) as user types, shows live checkmark (green ✓) if available or X (red ✗) if taken. Error message ("This username is already taken") persists at top of page as sticky/fixed banner with red styling (#d32f2f text, light red background #ffe0e0, red border) until user fixes username or clicks Cancel. Implemented `usernameExists()` service method. **Rate limiting:** Made environment-specific: dev profile allows 200 req/min, prod allows 10 req/min (hardcoded defaults). Config via `app.rate-limit.capacity` and `app.rate-limit.minutes` properties. Created `application-prod.properties` template with all production-ready configs (database, JWT, email, OAuth2, logging, caching). **Error handling:** Added null-checks in UserController for @AuthenticationPrincipal, returns 401 if user not authenticated. Settings page now checks if token exists before API calls, clears error on Cancel or when username becomes available. **Wishlist count display:** SetupDetailPage and ArticleDetailPage fetch and display bookmark count next to bookmark icon (only on detail pages, not community grid). See [[Wishlist-System]] and [[UserController]].

---

## [2026-04-22] Sprint 2 — Likes & Comments for Community Page
**Type:** implementation
**Added via:** Session continuation (Alexandra)

**Community Likes:** Implemented Like entity with polymorphic design (Setup OR Article). Toggle endpoint (POST) adds/removes like (idempotent), returns `{isLiked, likeCount}`. Count endpoints (GET) are public. Heart icon fills RED (#e74c3c) on like, displays count badge. State tracked in CommunityPage via Map. **Community Comments:** Implemented Comment entity with polymorphic design. Full CRUD: create comment (requires auth), list comments (public, paginated), delete own comments. CommentsSection component is reusable, shows comments with author/timestamp, form to add comment, delete button only for author. Message icon opens modal with comments list. Comment counts displayed as badge. **Backend:** 9 files created (Like/Comment entity, repository, service, controller, DTO). **Frontend:** CommentsSection component + CSS, updated CommunityPage with like/comment state and modal. **Config:** Fixed Spring warnings: added `spring.jpa.open-in-view=false`, named unique constraints. See [[Sprint2-Community-Likes-Comments]].

---

## [2026-04-22] Sprint 3 Settings Page + 401 Authentication Fix
**Type:** implementation + bug-fix
**Added via:** Session 8 (continuation)

**Settings/Profile page implementation:** Created complete user account settings UI with username editing, email editing, 2FA toggle management, and delete account (danger zone). All features include confirmation popups with format "Are you sure you want to change your X from old to new?", keyboard support (Enter to save, Escape to cancel), and success/error alerts. Backend validation ensures username/email uniqueness via AuthService methods with proper error messages. **401 Unauthorized fix:** Discovered root cause: user update endpoints were in AuthController under `/api/v1/auth/**` which is in SecurityConfig.permitAll(), making them public but attempting to use @AuthenticationPrincipal (requires auth). Solution: Created separate UserController at `/api/v1/users/**` (NOT in permitAll) with 3 authenticated endpoints: PUT /username, PUT /email, POST /mfa/toggle. **Security:** Proper JWT authentication enforced via JwtAuthenticationFilter, user isolation via email lookup from JWT token, database constraints prevent duplicates. **Documentation:** Created Settings-Profile-Page.md (features, API endpoints, styling, token management) and UserController.md (architecture, security, troubleshooting). See [[Sprint3-Session1]].

---

## [2026-04-21] Sprint 2 Phase 2 — Draft/Publish + Wishlist features
**Type:** implementation
**Added via:** Session 7 (continuation)

**Setup lifecycle:** Added `status` ENUM field (DRAFT|PUBLISHED) to distinguish incomplete from public setups. DRAFT are editable/deletable; PUBLISHED are immutable (no edit/delete). **Copy flow:** Modified to require custom name via `CopySetupRequest` — user provides name when copying, creates DRAFT automatically. **Publish validation:** Added requirement ≥1 device to publish, 400 error otherwise. **Delete restrictions:** Blocking deletion of published setups (400 error), only DRAFT deletable. **Wishlist system:** New `Wishlist` entity (many-to-many User-Setup) with unique constraint. Toggle endpoint (POST idempotent) adds/removes from wishlist. **Documentation:** Created 5 community docs (stack, pageable, draft-publish flow, wishlist, API endpoints) in `/02 - Stack & Architecture/community/`. All 12 backend files implemented, zero new exceptions added. See [[Sprint2-Session2]].

---

## [2026-04-21] Sprint 2 implementation begins — Setup & Article backend
**Type:** implementation
**Added via:** Session 6

**Setup entity** created with CRUD + copy endpoint. Key decision: `deviceIds` stored as JSON for flexibility. Copy endpoint creates private duplicate. **Article entity** mirrors Setup design but ALL articles are public (no isPublic flag). Key decision: Articles also reference devices via `deviceIds` JSON to link content to products (discovery + context). **Polymorphic design deferred:** Comments and Likes to use single table with `targetType` ENUM (Florentina implements). **Search deferred:** Spring Data @Query approach for now, upgrade to Hibernate/ES if needed (Alexandru). Total 12 files created, all tested in isolation. See [[Sprint2-Community-Architecture]] and [[Sprint2-Session1]].

---

## [2026-04-09] Sprint 2 planning — Community page
**Type:** planning
**Added via:** Session 5

Planned next sprint: Community page with Setups, Articles, Comments, Likes. Backend: 4 new entities + full CRUD endpoints, public read / auth-required write. Frontend: CommunityPage feed, detail pages, CreateArticle, ShareSetup, reusable CommentsSection + LikeButton. API contract should be agreed before frontend starts. Known blocker: auth token refresh interceptor not built — authenticated calls will fail after 15min. See [[Sprint 2 — Community Page Plan]].

---

## [2026-04-08] Remove duplicate backend folder from git
**Type:** chore
**Added via:** Session 5

`Backend/SmartHouseBuilder/` (old, from Alexandru's earlier commits, no longer on disk) removed from git tracking with `git rm -r --cached`. Active backend is `Backend/Backend/SmartHouseBuilder/` — this is the version with all security hardening, MFA, and DTO validation fixes applied. Committed and pushed to `echipa3-user-auth`.

---

## [2026-04-07] Security audit and hardening for Amazon competition
**Type:** security
**Added via:** Session 4

Full security audit of the auth backend — DTO validation hardening, security headers, CORS, JWT claims, rate limiting. See [[Auth Security Hardening — Competition Audit]].

---

## [2026-04-07] Navbar auth state + forgot/reset password pages
**Type:** feature
**Added via:** Session 5

Navbar updated to show MFA + Logout buttons when `accessToken` is in localStorage, Login + Register when logged out. Created `ForgotPasswordPage.jsx` (`/forgot-password`) and `ResetPasswordPage.jsx` (`/reset-password?token=...`). Reset email link fixed from port 3000 → 5173. LoginPage now displays "Password reset successful" message via router location state. See [[ForgotResetPassword]].

---

## [2026-04-07] MFA full implementation + password match feedback
**Type:** feature
**Added via:** Session 5

Discovered MFA backend (TOTP via `dev.samstevens.totp`) was complete but zero frontend UI existed. Built `MfaSetupPage`, `MfaVerifyPage`, `MfaSettingsPage` + updated routing and login flow. Installed `qrcode.react` for client-side QR rendering (no secret leak to third party). Added real-time ✓/✗ password match indicator to `RegisterPage`. Fixed backend: `isMfaEnabled()` guard in `verifyMfa()`, remaining Romanian error messages, all DTO validation gaps. See [[MFA-Flow]] and [[RegisterPage]]. Found and fixed: user enumeration in exception messages, missing Bean Validation on ForgotPasswordRequest/ResetPasswordRequest, weak password policy (no complexity requirements), missing `@Valid` on new endpoints, missing HTTP security headers, CORS wildcard header misconfiguration with credentials, missing JWT issuer/audience claims, and rate limiting bypass via X-Forwarded-For spoofing. See [[Auth Security Hardening — Competition Audit]] for full details.

---

## [2026-04-06] EmailService bugs fixed + properties setup documented
**Type:** implementation
**Added via:** Session 4

Two bugs found and fixed in `EmailService.java`:

**Bug 1 — wrong exception type caught:**
`mailSender.send()` throws `MailException` (RuntimeException), not `MessagingException` (checked). The catch block only had `MessagingException`, so SMTP auth failures escaped silently and hit `GlobalExceptionHandler` as `{"error": "Authentication failed"}` with no stack trace. Fixed by catching both: `catch (MessagingException | MailException e)`.

**Bug 2 — wrong property for sender address:**
`fromAddress` was injected from `${spring.mail.username}`, which is the SES SMTP credential username (e.g. `AKIA...`) — not an email address. SES rejects it as a `From:` header. Fixed by introducing a dedicated property `app.mail.from` and reading from that instead.

**GlobalExceptionHandler improvement:**
Added `@Slf4j` and `log.error(...)` to the `handleRuntime` handler so unhandled exceptions always produce a stack trace in the console. Previously, all 500 errors were silent.

**New property required in `application-dev.properties`:**
```properties
app.mail.from=YOUR_SES_VERIFIED_EMAIL_ADDRESS
```

**New file committed to git:** `application-dev.properties.example` — template with all keys and placeholders so teammates know what to configure. Copy it to `application-dev.properties` and fill in real values.

See [[EmailService]] for the full setup guide including how to get SES SMTP credentials.

---

Auto-populated via `/btw` command. Each entry is a piece of context added during a Claude session.

---

## [2026-04-03] Full app description and product vision
**Type:** project
**Added via:** session context

Smart House Builder is a PCPartPicker-inspired app for smart home IoT setup configuration. Key features: device discovery by category, a "Create Setup" wizard with home layout configuration, real-time pricing from Amazon/Newegg via affiliate API, compatibility checking and smart warnings, build suggestion engine, and community/social features (shared setups, guides, reviews). Domain: smartbuildup.com.

---

## [2026-04-03] Project stack and team structure
**Type:** technical
**Added via:** session context

Spring Boot 3.4.5, Java 21, Maven, PostgreSQL on AWS RDS (Stockholm). 3 backend engineers + Scrum Master. Strict git rules: feature branches only, no direct push to main/development, no self-merging. DB creds only in application-dev.properties.

---

## [2026-04-03] User entity and repository created
**Type:** implementation
**Added via:** Session 2

Created `entity/User.java` (JPA entity, mapped to `users` table — "user" is a reserved keyword in PostgreSQL) with fields: Long id (PK auto-gen), String email (unique, not null), String username (not null), String password (not null). Full Lombok. Created `repository/UserRepository.java` extending `JpaRepository<User, Long>` with `findByEmail(String email)` custom method. Also added `spring.jpa.hibernate.ddl-auto=update` to `application-dev.properties`.

---

## [2026-04-03] Full authentication backend implemented
**Type:** implementation
**Added via:** Session 2

Implemented complete auth system across new packages:
- **dto/**: `RegisterRequest`, `LoginRequest`, `AuthResponse` — Bean Validation annotations (@NotBlank, @Email, @Size)
- **security/**: `JwtUtil` (JJWT 0.12.6 — generate/validate/extract), `JwtAuthenticationFilter` (OncePerRequestFilter — reads Bearer token), `UserDetailsServiceImpl` (Spring Security bridge to UserRepository), `OAuth2LoginSuccessHandler` (find-or-create user after Google/Facebook login, issues JWT, redirects), `SecurityConfig` (filter chain, BCrypt bean, AuthManager bean, stateless sessions)
- **service/**: `AuthService` (register with BCrypt hash, login via AuthenticationManager)
- **controller/**: `AuthController` (POST /api/auth/register, POST /api/auth/login)
- **User entity** modified: added `provider` and `providerId` fields; `password` made nullable (OAuth2 users have no password)
- 5 new dependencies added to pom.xml: spring-boot-starter-security, spring-security-oauth2-client, jjwt-api, jjwt-impl, jjwt-jackson (0.12.6)
- JWT and OAuth2 property keys added to application-dev.properties (placeholders — user must fill in real values)

---

## [2026-04-04] CORS and API versioning added
**Type:** implementation
**Added via:** Session 3

Added CORS configuration to `SecurityConfig.java`: `CorsConfigurationSource` bean allowing `http://localhost:3000`, all HTTP methods, all headers, credentials enabled. Wired via `.cors(cors -> cors.configurationSource(...))` in the filter chain — must be in Spring Security, not just Spring MVC, because Security intercepts first. Added `CORS.md` to vault explaining preflight requests. All endpoints versioned: `AuthController` updated from `/api/auth` to `/api/v1/auth`; permit rule in SecurityConfig updated to match `/api/v1/auth/**`. Postman base URL updated accordingly.

---

## [2026-04-04] Insights should be saved to Decisions folder using Haiku
**Type:** preference
**Added via:** /btw

When ★ Insight blocks are written during a Claude session, they should be documented in the Obsidian vault `04 - Decisions/` folder using Haiku. Purpose: make insights reusable across sessions and visible to the whole team, not just in the chat transcript.

---

## [2026-04-04] Alexandru are și MFA în taskuri
**Type:** team
**Added via:** /btw

Alexandru are asignate atât OAuth2 (Google + Facebook) cât și MFA (Multi-Factor Authentication via TOTP). `03 - Team/Alexandru.md` actualizat cu secțiune MFA: dependență `totp-spring-boot-starter`, câmpuri noi în User entity (`mfaSecret`, `mfaEnabled`), flow complet de activare și verificare, endpoint-uri noi (`/api/v1/auth/mfa/*`). Branch recomandat schimbat în `feature/oauth2-mfa-auth`.

---

## [2026-04-04] OAuth2 scos din codul Alexandrei + cleanup securitate
**Type:** implementation
**Added via:** Session 3

OAuth2 (Google/Facebook) scos complet din codul Alexandrei și assignat lui Alexandru:
- `spring-security-oauth2-client` scos din `pom.xml` — cauza erorii `ClientRegistrationRepository not found`
- `SecurityConfig.java` curățat: referințe OAuth2 eliminate, adăugat `exceptionHandling` cu `authenticationEntryPoint` → acum returnează **401** în loc de **403** pentru requesturi neautentificate
- `OAuth2LoginSuccessHandler.java` păstrat cu comentar TODO pentru Alexandru
- `application-dev.properties`: credențialele OAuth2 rămân comentate
- `TestController.java` creat temporar pentru verificarea JWT (`GET /api/v1/hello`)
- Autentificarea email+parolă testată complet în Postman: register ✅ login ✅ JWT protection ✅
- Baza de date schimbată local: PostgreSQL local (`localhost:5432/smarthouse`) în loc de AWS RDS (IAM-only, neaccesibil fără configurare echipă)
- Vault actualizat: `Tasks.md` restructurat, `03 - Team/Alexandru.md` creat cu pași OAuth2 detaliați, `03 - Team/Florentina.md` creat cu ghid conectare backend-frontend

---

## [2026-04-03] Obsidian vault documentation for auth classes
**Type:** documentation
**Added via:** Session 2

Created 11 new notes in `02 - Stack & Architecture/` explaining every auth class and underlying concept at Year 2 CS student level: JWT, Spring Security, BCrypt, OAuth2, AuthService, AuthController, JwtUtil, JwtAuthenticationFilter, SecurityConfig, UserDetailsServiceImpl, OAuth2LoginSuccessHandler. All notes include wikilinks, "Why it exists" sections, tables, and code examples.

---