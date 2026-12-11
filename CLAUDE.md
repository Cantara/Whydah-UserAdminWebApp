# Whydah-UserAdminWebApp

## Purpose
Administration web UI for managing Whydah users, their role mappings, application assignments, and organization memberships. Provides a browser-based interface for administrators to perform user management operations.

## Tech Stack & Version
- Language: Java 21
- Framework: Jersey 1.x, Spring 5.x, Jetty 9.x — re-verify these two each visit (they drift less often than the app version, but do drift): `grep -i 'spring\|jetty' pom.xml | grep version`
- Build: Maven
- Key dependencies: Whydah-Admin-SDK, Jersey, Spring, Jetty
- **Current version**: don't hardcode a number here — it goes stale (this file previously said `2.30.2-SNAPSHOT` while `pom.xml` had moved to `2.31.23-SNAPSHOT`). Check it instead:
  ```bash
  grep -m1 '<version>' pom.xml
  # or
  mvn help:evaluate -Dexpression=project.version -q -DforceStdout
  ```
- Maven coordinates: `net.whydah.identity:UserAdminWebApp`

## Architecture
Standalone web application with an embedded Jetty server. The backend is a hybrid of JAX-RS-annotation and Spring-MVC-dispatch controllers — `UASProxyController`, `UAWAController`, `HealthController` all carry both `@GET`/`@Produces` *and* `@Controller`/`@RequestMapping`, but Spring's `DispatcherServlet` does the actual routing (see `uawa-hybrid-jersey-spring-dispatch` skill for why the JAX-RS annotations aren't dead weight regardless). The frontend is AngularJS 1.x with no package manager — JS/CSS libraries are vendored directly under `src/main/resources/js/lib` and `css/`. The app proxies almost everything to backend services: UserAdminService (UAS), StatisticsService, CRMService, and UserStateService. Administrator authentication goes through SSOLoginWebApp/SecurityTokenService (STS) via cookie + ticket (see `uawa-cookie-session-management`). Users need a UserAdmin role defined in UserIdentityBackend to access the UI at all.

## Package layout
Real root: **`net.whydah.identity.admin`** (`src/main/java/net/whydah/identity/admin/`) — *not* `net.whydah.useradmin`, which doesn't exist in this tree (knowledge.yaml's old `webapp` unit path claimed it; fixed in this same manifest now).
- `net.whydah.identity.admin` — `UASProxyController.java`, `UAWAController.java`, `HealthController.java`, `CookieManager.java`
- `net.whydah.identity.admin.config` — `AppConfig.java`, `SSLTool.java`
- `net.whydah.identity.admin.dao` — `SessionUserAdminDao.java`
- `net.whydah.identity.admin.innsyn` — `InnsynReport.java` (GDPR Article 15 export)
- `net.whydah.identity.errorhandling` — `AppException.java`, `AppExceptionCode.java`, `SpringMVCGlocalExceptionHandler.java`, `ExceptionConfig.java`
- `net.whydah.identity` — `ServerRunner.java` (entry point / main)

## The one file every change probably touches
**`UASProxyController.java`** (2200+ lines) is the de facto REST API surface — users, roles, applications, tags, password reset, usage logs, innsyn/GDPR export, usercrm, all in one `@Controller`. Don't re-derive its endpoint list by reading all 2200 lines: the **`uawa-uas-proxy-controller-map`** skill is a maintained reference map of its endpoint families and the `checkLogin()`/`handleResponse()` boilerplate every handler repeats.

## Runtime configuration (IAM_MODE / IAM_CONFIG)
`AppConfig` reads env var or system property `IAM_MODE` — must be one of `PROD`, `TEST`, `TEST_LOCALHOST`, `DEV`, or the process exits (no stack trace, just an exit code). That selects which classpath resource loads: `src/main/resources/useradminwebapp.<IAM_MODE>.properties`. An optional `IAM_CONFIG` system property points at a file whose properties are merged on top (override, not replace). Full load-order detail, the dead "~5% reload" cache hack, and the duplicate/dead local `ApplicationMode` class: see **`uawa-config-properties-and-iam-mode`**.

Properties the app actually reads (grepped from every `getProperty()` call site):
`applicationid`, `myuri`, `logonservice`, `useradminservice`, `statisticsservice`, `crmservice`, `userstateservice`, `securitytokenservice`, `cookiedomain`, `sslverification` (plus `standalone`, `myapp`, `applicationname`). `applicationsecret` and `DEFCON` ship in every properties file but are never read by this repo's own code.

## knowledge.yaml is stale — fix in the next PR that meaningfully touches it
As of this update it's already been partially corrected (version bumped to match `pom.xml`, `webapp` unit's `path` fixed to the real `net.whydah.identity.admin` package, 16 `kind: skill` units added for `.claude/skills/`). What's still outstanding and pre-existing (not introduced by this change — `kcp validate knowledge.yaml` shows the same errors before and after): the manifest's top-level `id` field vs. the CLI's expected `project` field, and the `webapp`/`user-management`/`application-management` units missing `intent`/`audience` (and `path` for the latter two) under the full schema. Don't let the version/path drift further regardless — re-check both on every visit.

## Skills
See `.claude/skills/` for 16 topic-specific skills covering config loading, the UASProxyController endpoint map, AngularJS frontend architecture, cookie/session handling, GDPR innsyn export, the SSL-verification-disable gotcha, token revocation caching, Windows service packaging, and more. Each `SKILL.md` names exactly when to use it. They're also declared as `kind: skill` units in `knowledge.yaml` for KCP-aware agents.

For the cross-repo picture (this repo plus SSOLoginWebApp), see the `whydah-frontend-development` skill in the skill register.

## Development
```bash
# Build
mvn clean install

# Run
java -jar target/UserAdminWebApp-*.jar

# Health check (HealthController, mounted at /health)
curl http://localhost:9996/useradmin/health
```

## Domain Context
Whydah IAM administration frontend. The primary UI for system administrators to manage users, roles, applications, and organizations within a Whydah deployment.
