---
name: uawa-slack-ops-notifications
description: Explains UserAdminWebApp's Slack ops-notification plumbing — SlackNotificationFacade's init/shutdown tie-in to ServerRunner, the startup-success ping, and the WARNING-vs-ALARM channel split in SpringMVCGlocalExceptionHandler, including which context fields actually get sent. Use when touching ServerRunner, SpringMVCGlocalExceptionHandler, slack.properties, or when deciding where a new exception/alert should route.
---

# UAWA Slack ops notifications

UAWA depends on `com.exoreaction:slack-notification-library` (version pinned in
`pom.xml` via `<exoreaction-slack-notification-library.version>`, currently `1.0.17`)
and talks to it entirely through the static singleton
`com.exoreaction.notification.SlackNotificationFacade`. In this repo there are
exactly **two** call sites: `ServerRunner` (lifecycle + startup ping) and
`SpringMVCGlocalExceptionHandler` (the three `@ExceptionHandler` methods). Everything
below was checked against those two files plus the decompiled class files of the
cached jar (1.0.19/1.0.24 — the exact 1.0.17 the pom pins wasn't in the local repo
cache, but the facade's public static API is stable across those).

## Lifecycle: tied to `ServerRunner`, not a shutdown hook

`ServerRunner.main()` (`src/main/java/net/whydah/identity/ServerRunner.java`) does,
in this order:

```java
serverRunner.start();                 // Jetty is already serving requests here
printConfiguration(...);
log.info("UserAdminWebApp started OK. ...");

SlackNotificationFacade.initialize("UAWA", ApplicationMode.getApplicationMode());
SlackNotificationFacade.notifyStartupSuccess(PORT_NO, CONTEXT,
        ServerRunner.class.getPackage().getImplementationVersion());

serverRunner.join();
```

Gotchas worth knowing before touching this:

- **Init happens after the server is already accepting traffic**, not before. If
  `initialize()`/`notifyStartupSuccess()` throws, it's uncaught here — there's no
  try/catch around it in `main()` — and it would blow up startup even though Jetty
  is already listening.
- **Two different `ApplicationMode` classes exist** and `ServerRunner` uses the
  "wrong-looking" one. `ServerRunner.java` imports
  `net.whydah.sso.config.ApplicationMode` (external `whydah-sso` dependency), while
  `AppConfig.readProperties()` (`admin/config/AppConfig.java`) uses the repo's own
  `net.whydah.identity.admin.config.ApplicationMode`
  (`admin/config/ApplicationMode.java`). Both expose a static
  `getApplicationMode()` returning `PROD`/`TEST`/`TEST_LOCALHOST`/`DEV` from the
  `IAM_MODE` env var or system property, and both `System.exit()` if it's unset —
  but they are separate classes. The string handed to Slack as the "environment"
  comes from the SSO one.
- **`"UAWA"` as the service name is a hardcoded literal in two separate places**:
  `ServerRunner.main()` passes it as `initialize("UAWA", ...)`, and
  `SpringMVCGlocalExceptionHandler` has its own `private String serviceName="UAWA"`
  field. There's no shared constant — if the service is ever renamed, both need
  updating by hand.
- `notifyStartupSuccess`'s third argument,
  `ServerRunner.class.getPackage().getImplementationVersion()`, reads the
  `Implementation-Version` from the jar manifest. Running from exploded
  classes/IDE (no manifest) gives `null` here — don't be surprised if the Slack
  startup message shows a blank version outside of the packaged artifact.
- **`SlackNotificationFacade.shutdown()` is realistically dead code in production.**
  `ServerRunner.stop()` calls `server.stop()` then
  `SlackNotificationFacade.shutdown(); //Cleanup Slack service` — but nothing in
  `main()` ever calls `serverRunner.stop()` (no `Runtime.addShutdownHook`, no
  signal handling). The only caller of `.stop()` anywhere in the repo is
  `ServerStarterTest.shutdown()` (`src/test/java/net/whydah/ServerStarterTest.java`).
  In the real deployed service the process is just killed (see `scripts/*.sh`), so
  the "cleanup" never runs there.
- That test path also never calls `initialize()` at all (it only does
  `serverRunner.start()`), yet its `@AfterClass` still calls `.stop()` →
  `shutdown()`. This is harmless only because the decompiled `shutdown()` null-checks
  its singleton `instance` first and silently no-ops if `initialize()` was never
  called — it won't throw, but it also won't do anything.

## Startup-success notification is the *only* lifecycle notification used here

The facade exposes `notifyStartupSuccess`, `notifyStartupFailure`, and
`notifyShutdown` (multiple overloads each). This repo only ever calls
`notifyStartupSuccess`. There is no call anywhere to `notifyStartupFailure` or
`notifyShutdown` — a failed startup or a graceful shutdown currently produces no
dedicated Slack event from this app (a startup exception would just crash the JVM
with whatever default logging happens first).

## WARNING vs ALARM: the split lives entirely in `SpringMVCGlocalExceptionHandler`

`src/main/java/net/whydah/identity/errorhandling/SpringMVCGlocalExceptionHandler.java`
is a `@ControllerAdvice` with three handlers that call Slack, each wrapped in its own
try/catch so a Slack failure (`logger.error("Failed to send Slack notification", ...)`)
never breaks the HTTP response:

| Exception type | Facade call | Channel | Message prefix |
|---|---|---|---|
| `AppException` | `handleExceptionAsWarning(ex, uri, msg, context)` | WARNING (`slack.warning.channel`) | `"Application exception in " + serviceName` |
| `java.nio.file.AccessDeniedException` | `handleExceptionAsWarning(ex, uri, msg, context)` | WARNING | `"Access denied - Security alert in " + serviceName` |
| `Throwable` (catch-all) | `handleException(ex, uri, msg, context)` | ALARM (`slack.alarm.channel`) — code comment says "sends to the 'errors' channel with full stack trace" | `"Unhandled exception in " + serviceName` |

Two things that are easy to get wrong here:

- **The `AccessDeniedException` handler is framed as a "Security alert" but still
  routes to WARNING, not ALARM.** If you're adding a new security-sensitive
  exception and expect it to page someone via the ALARM channel, it won't unless
  you explicitly call `handleException` (not `handleExceptionAsWarning`).
- The `AccessDeniedException` here is `java.nio.file.AccessDeniedException`, not a
  Spring Security type — this repo doesn't use Spring Security for this check, so
  don't assume Spring's own access-denied machinery is involved.

## Context payload: two different shapes, not one

There are two separate context-builder methods, and they are **not** interchangeable:

- `buildExceptionContext(Throwable, HttpServletRequest)` — used by both the
  `AppException` and the catch-all `Throwable` handlers. Always includes `method`,
  `uri`, `queryString`, `remoteAddr`, `userAgent`, `exceptionType`,
  `exceptionMessage`, `service` ("UAWA"), `timestamp`; conditionally includes `user`
  (only if `request.getUserPrincipal() != null`) and `sessionId` (only if
  `request.getSession(false) != null`, i.e. it won't create a session just to
  report one). For `AppException` specifically it also adds `errorCode`
  (`AppException.getCode()`), `httpStatus` (`getStatus().value()`), and
  `developerMessage` (only if non-null).
- `buildSecurityContext(Throwable, HttpServletRequest)` — used **only** by the
  `AccessDeniedException` handler. Different field set: `uri`, `method`,
  `remoteAddr`, `userAgent`, plus `referer` and `origin` headers that the other
  context never reads; the user field is named `attemptedUser` instead of `user`
  (same `getUserPrincipal()` lookup, different key); `service`, `securityEvent`
  (hardcoded `"ACCESS_DENIED"`), `timestamp`. **It never includes
  `exceptionType`/`exceptionMessage`/any `AppException`-specific fields** — if
  you're debugging why an access-denied Slack alert's structured context doesn't
  show the exception class or message, this is why; the exception detail only
  shows up in the Slack message text/stack trace that the facade formats itself,
  not in this context map.

## `slack.properties`

Root-level `slack.properties` (not under `src/main/resources`, so it's read from the
working directory / classpath root the facade looks at, independent of
`AppConfig`'s own `IAM_CONFIG`-driven properties loading) configures the facade
itself: `slack.enabled`, `slack.token`, `slack.alarm.channel`,
`slack.warning.channel`, `slack.channels` (JSON array of `{name,id}`),
`slack.state.directory`, `slack.state.persist`. `AppConfig.java` never reads this
file — it's consumed directly by the slack-notification-library's own config
loader, triggered by `SlackNotificationFacade.initialize(...)`.
