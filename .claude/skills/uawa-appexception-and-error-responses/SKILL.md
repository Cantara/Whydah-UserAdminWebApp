---
name: uawa-appexception-and-error-responses
description: Covers the net.whydah.identity.errorhandling package in UserAdminWebApp — AppException/AppExceptionCode's 6000/7000/9998/9999 codes, SpringMVCGlocalExceptionHandler's @ControllerAdvice mapping and Slack notifications, and ExceptionConfig.handleSecurity's three ErrorLevels for stripping developerMessage/stack traces. Use when adding a new error code, changing what a client-facing error response exposes, wiring a new @ExceptionHandler, or debugging why a 500 response's developerMessage field is empty in production.
---

# AppException and error responses (net.whydah.identity.errorhandling)

Package: `src/main/java/net/whydah/identity/errorhandling/`. Six files: `AppException.java`,
`AppExceptionCode.java`, `SpringMVCGlocalExceptionHandler.java`, `ExceptionConfig.java`,
`ErrorMessage.java`, `AuthenticationFailedException.java` (plus `AppExceptionMapper.java`, which is
100% commented-out dead code from an old JAX-RS `ExceptionMapper` — package line even still says
`net.whydah.sso.errorhandling` inside the comment block; ignore the file, don't resurrect it).

## The catalog: `AppExceptionCode`

Not an enum — a class of `public static final AppException` constants, each pre-built with
`(HttpStatus, code, message, developerMessage, link)`:

- **6000-series** = user errors, all map to 401/403/404/406/410 depending on the case:
  `USER_AUTHENTICATION_FAILED_6000` (401), `USER_VALIDATE_FAILED_6001` (401),
  `USER_INVALID_USERTOKENID_6002` (406), `USER_USERTICKET_NOTFOUND_6003` (410, "Gone"),
  `USER_LOGIN_PIN_FAILED_6004` (406), `USER_USER_EMAIL_NOTFOUND_6005` (406),
  `USER_INVALID_PINCODE_6006` (403), `USER_ACCESS_DENIED_6007` (403).
- **7000-series** = application errors: only `APP_ILLEGAL_7000` (403, "Illegal Application.")
  currently exists.
- **`MISC_MISSING_PARAMS_9998`** (400) — not 9999. The only consumer of this whole catalog in this
  repo is `UASProxyController.checkLogin()` (lines 212/216), which throws `USER_ACCESS_DENIED_6007`
  and `USER_AUTHENTICATION_FAILED_6000`. Nothing else in `src/main` references `AppExceptionCode`.
- **9999 is not in the catalog at all.** It's hardcoded in
  `SpringMVCGlocalExceptionHandler.toResponse()` as the fallback code for any uncaught `Throwable`
  that isn't an `AppException` — i.e. "we have no specific code for this." Don't confuse it with
  `9998`.

**Gotcha — these are shared static singletons, not fresh-per-throw exceptions.** Because
`AppExceptionCode.USER_ACCESS_DENIED_6007` etc. are `static final` fields, each one is constructed
exactly once, at class-load time. `Throwable`'s constructor calls `fillInStackTrace()` then, and
`AppException` doesn't override it — so the stack trace captured on these objects points at
`AppExceptionCode`'s static initializer, **not** at wherever `throw AppExceptionCode.X` actually
ran. If you ever need the real call site (e.g. while debugging), don't trust
`ex.printStackTrace()` on one of these; log `request.getRequestURI()` / the calling method instead.
It also means calling any setter (`setLink`, `setCode`, `setDeveloperMessage`, `setStatus` —
all of which exist and return `this`) on one of these catalog constants mutates a **globally
shared** instance for every future throw of that same code, across all requests/threads. Treat the
catalog entries as read-only; if a call site needs a per-request value (e.g. a dynamic
`developerMessage`), build a new `AppException` with `new AppException(...)` instead of mutating
a constant.

`AppException` also has `AppException.getAppException(String json)`, a reverse parser that
rebuilds an `AppException` from a serialized `ErrorMessage` JSON body (for a caller that received
one of these responses and wants to reconstruct the exception). Nothing in this repo's
`src/main` or `src/test` calls it — it exists for consumers of UAWA's error responses, not for
UAWA itself. Likewise `AuthenticationFailedException` (a plain `RuntimeException` subclass) is
defined but never thrown or caught anywhere in this repo currently — dead code, not wired into
`SpringMVCGlocalExceptionHandler`.

## `SpringMVCGlocalExceptionHandler` (`@ControllerAdvice`)

Note the class name typo (`Glocal`, not `Global`) — matches the actual file/class name, don't
"fix" it in isolation or imports elsewhere break.

Four `@ExceptionHandler` methods, in file order:

1. **`AppException`** → sends a Slack **WARNING** via
   `SlackNotificationFacade.handleExceptionAsWarning(...)` (treated as expected/handled), then
   returns `ExceptionConfig.handleSecurity(new ErrorMessage(ex))` with `ex.getStatus()` as the
   HTTP status.
2. **`NoHandlerFoundException`** → always 404, no Slack notification at all.
3. **`Throwable`** (catch-all) → logs at `error`, sends Slack as an **ALARM**
   (`SlackNotificationFacade.handleException(...)`, "full stack trace" per the WebApplicationException
   comment in-code), then builds an `ErrorMessage` with `code=9999`, the raw exception message, and
   the **full stack trace** (`ex.printStackTrace(new PrintWriter(...))`) dumped into
   `developerMessage` — before `ExceptionConfig.handleSecurity` gets a chance to strip it.
4. **`AccessDeniedException`** (`java.nio.file.AccessDeniedException` — note this is the NIO one,
   not Spring Security's) → logs at `warn`, sends a WARNING to Slack with a *security*-flavored
   context (`buildSecurityContext`: adds `referer`, `origin`, `attemptedUser`,
   `securityEvent: "ACCESS_DENIED"`), and returns a **hand-built** `ErrorMessage` with just
   `status` and a hardcoded `"Access denied"` message — it does not go through `new
   ErrorMessage(ex)`, so the original exception's message is discarded by design.

All four Slack sends are wrapped in their own `try/catch (Exception slackEx)` that just logs —
`SlackNotificationFacade` failing (e.g. the `com.exoreaction:slack-notification-library:1.0.17`
dependency, see `pom.xml`) never changes the HTTP response.

`buildExceptionContext()` (used by handlers 1 and 3) pulls `AppException`-specific fields
(`errorCode`, `httpStatus`, `developerMessage`) via an `instanceof` check *before*
`ExceptionConfig.handleSecurity` runs — so the raw developer message and stack trace **do** reach
Slack even at the strictest `ErrorLevel`, regardless of what the HTTP client sees. That's
intentional (Slack is internal), but it means "redacted from the client" is not the same guarantee
as "never logged/sent anywhere."

## `ExceptionConfig.handleSecurity` — the three `ErrorLevel`s

```java
public static ErrorLevel level = ErrorLevel.SHOW_NO_DEVELOPER_MESSAGE_AND_EXCEPTION_STACKTRACE;
```

- `SHOW_ALL` (0) — no stripping, `developerMessage` passes through untouched.
- `SHOW_ALL_BUT_NO_STACKTRACE` (1) — strips `developerMessage` **only when `code == 9999`**
  (i.e. only for the generic-`Throwable` fallback, which is where the stack trace gets dumped
  into that field). A real `AppException`'s `developerMessage` (e.g. `"validateUserTokenXML
  failed"`) is left alone at this level.
- `SHOW_NO_DEVELOPER_MESSAGE_AND_EXCEPTION_STACKTRACE` (2) — strips `developerMessage`
  unconditionally, for every error. **This is the hardcoded default**, and verified by grep,
  nothing in `src/main` or `src/test` ever reassigns `ExceptionConfig.level`. There's no
  property, env var, or Spring `@Value` wiring it — despite looking configurable (`public static`
  field, three-level enum), it is effectively hardcoded to level 2 in every environment. If a
  future task is "let dev show developer messages but prod hide them," the mechanism already
  exists (`ExceptionConfig.level = ErrorLevel.SHOW_ALL` at startup, e.g. from `ServerRunner`) —
  it's just never been connected to anything.
- Because `level` is a mutable `public static` field (not `final`), anything on the classpath can
  flip it process-wide at runtime; it is not request-scoped or thread-local.

## `ErrorMessage` — the `BeanUtils.copyProperties` type trap

```java
public ErrorMessage(AppException ex){
    BeanUtils.copyProperties(ex, this);
    this.status = ex.status.value();
}
```

`AppException.status` is an `HttpStatus`; `ErrorMessage.status` is an `int`. Spring's
`BeanUtils.copyProperties` matches properties by name AND assignable type, so it silently
**skips** `status` (type mismatch) while copying `code`/`message`/`link`/`developerMessage`
normally (matching `int`/`String` types) — which is why the very next line manually does
`ex.status.value()`. If you add a new field to `AppException` whose type doesn't line up with
the matching field on `ErrorMessage`, `copyProperties` will drop it with no error, no log line,
nothing — you have to copy it by hand like `status` is here.

`ErrorMessage.toString()` serializes itself to JSON via a fresh `ObjectMapper()` (not a shared/
injected one) — this is the actual string written into the HTTP response body by every handler
in `SpringMVCGlocalExceptionHandler`.
