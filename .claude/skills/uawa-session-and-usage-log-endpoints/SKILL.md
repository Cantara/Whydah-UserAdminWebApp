---
name: uawa-session-and-usage-log-endpoints
description: Covers the usage-log widgets on the user and application detail screens — GET log/appsession/{applicationId} (getApplicationLog) and GET log/usersession/{userid} (getUserLog) in UASProxyController, their duplicated from/to date-window parsing, and the behavioral asymmetry where getUserLog throws AppException on a failed StatisticsService lookup (triggering a Slack warning) while getApplicationLog swallows the identical failure and returns 200 with "{}". Use when touching either endpoint, their Angular callers (UserCtrl.js/ApplicationCtrl.js, UserService.js/ApplicationService.js), or the "activity log" modals in usersearch.html/applicationsearch.html, and before "fixing" one method to match the other without checking which behavior is actually correct for GDPR purposes.
---

# Session/usage-log endpoints (log/appsession, log/usersession)

Both handlers live in `src/main/java/net/whydah/identity/admin/UASProxyController.java`, under
the class-level `@RequestMapping("/{apptokenid}/{usertokenid}")`:

- `getApplicationLog` (line 859) — `GET log/appsession/{applicationId}`, backs the "Activity log"
  modal on `applicationsearch.html` (table bound to `applications.application.applicationLog`,
  populated by `ApplicationService.js` around line 221-231).
- `getUserLog` (line 917) — `GET log/usersession/{userid}`, backs the "usersession" modal on
  `usersearch.html` (table bound to `users.user.userSessionLog`, populated by `UserService.js`
  around line 168-179).

This is distinct from `exportInnsyn`'s GDPR report (also a `CommandGetUserSessionStats` consumer,
also against `statisticsservice`) — see `uawa-innsyn-gdpr-access-request-report` for that one.
These two are the interactive admin-UI widgets, called straight from the Angular controllers, not
the printable access-request report.

## From/to date-window parsing — identical code, copy-pasted twice

Both methods build an `Instant from`/`Instant to` the same way (lines 873-898 for
`getApplicationLog`, 932-959 for `getUserLog`):

1. **Default window**: `Calendar.getInstance()` minus 1 day → `from`, plus 1 day → `to` — i.e.
   "yesterday-this-instant to tomorrow-this-instant", computed fresh on every request.
2. If `request.getParameter("from")` and `("to")` are **both** non-null, parse them with
   `new SimpleDateFormat("yyyy-MM-dd")` and overwrite `from`/`to` with the parsed `Instant`s.
3. Any exception during that parse is swallowed by an empty `catch (Exception x) {}` — and
   because the reassignment (`from = d1.toInstant(); to = d2.toInstant();`) only happens *after*
   both `d1` and `d2` parse successfully, a bad `to` can't leave `from` half-updated: a malformed
   param pair fails closed to the full default window, not a partial one.

**Gotchas worth knowing before touching this:**

- `SimpleDateFormat("yyyy-MM-dd").parse(...)` parses date-only strings, so `d1`/`d2` land at
  **midnight local time**. Picking `to=2026-12-11` in the date picker gives a window ending at
  `2026-12-11T00:00`, not through the end of that day — to include Dec 11's activity you need
  `to=2026-12-12`. This isn't specific to this endpoint, it's just how a date-only
  `SimpleDateFormat` parse always behaves, but it's easy to misread as an off-by-one bug in the
  stats service instead.
- The Angular side's `dateToString()` (`UserCtrl.js:83`, `ApplicationCtrl.js:30`) builds the
  query string by hand: `date.getFullYear() + '-' + (date.getMonth()+1) + '-' + date.getDate()`
  — **no zero-padding**, so e.g. Jan 5 serializes as `2026-1-5`, not `2026-01-05`. This reaches
  the backend as `?from=2026-1-5&to=...`. `SimpleDateFormat`'s default lenient parsing accepts
  single-digit month/day fields when a literal delimiter (`-`) bounds the field, so this
  currently parses fine — but it means the two sides' date formats only agree by lenient-parsing
  coincidence, not by contract. Don't tighten `SimpleDateFormat` (e.g. to a strict/`DateTimeFormatter`
  pattern) without also fixing `dateToString()` in *both* JS controllers, or the date pickers will
  start silently falling back to the default window on single-digit days.
- Both `UserCtrl.js` (lines 10-11) and `ApplicationCtrl.js` (lines 21-22) initialize
  `$scope.from_date`/`$scope.to_date` to the same "yesterday/tomorrow" default, independently of
  the Java default. That means there are **four** copies of "yesterday to tomorrow" to keep in
  sync (2 Java methods + 2 Angular controllers) if the default window ever changes — and in
  practice the Java default branch is close to dead code for UI-originated requests, since the UI
  always sends `from`/`to` populated from its own copy of the same default. The Java default only
  really fires for a direct API caller that omits both params.

## The inconsistency: identical failure, opposite handling

Both methods call a `Command*SessionStats` against `properties.getProperty("statisticsservice")`
and both wrap the call in a `try`, but what happens on failure is not the same:

**`getApplicationLog` (859-912)** — never captures the command object, so it can't inspect
status/timeout after the fact:

```java
jsonresult = new CommandGetAppSessionStats(URI.create(properties.getProperty("statisticsservice")),
        applicationId, from, to).execute();
...
} catch (Exception e) {
    log.warn("Unable to get statistics for application., returning empty json", e);
}
```

`jsonresult` stays at its pre-try value `"{}"` and the method returns **HTTP 200** with that body.
The Angular table (`applications.application.applicationLog`) renders as an empty activity list —
indistinguishable from "this application genuinely has no sessions in range."

**`getUserLog` (917-985)** — captures the `CommandGetUserSessionStats` instance specifically so it
can tell a timeout from any other failure, and turns it into a thrown `AppException` instead of a
silent empty result (comment at line 964-965 states this explicitly):

```java
CommandGetUserSessionStats cmd = new CommandGetUserSessionStats(...);
jsonresult = cmd.execute();
if (jsonresult == null) {
    boolean timedOut = cmd.isResponseTimedOut();
    throw new AppException(timedOut ? HttpStatus.GATEWAY_TIMEOUT : HttpStatus.BAD_GATEWAY, 9999,
            "Could not read the session log from the statistics service" + (...) +
            ". The session history is unknown, not empty. Please try again later.", "", "");
}
```

Any other exception during that block is also re-thrown as an `AppException` (`HttpStatus.INTERNAL_SERVER_ERROR`,
same 9999 code), never silently absorbed.

**Why this matters downstream:** `AppException` is caught by `SpringMVCGlocalExceptionHandler`
(`@ControllerAdvice`), which returns the real HTTP status *and* fires a Slack WARNING via
`SlackNotificationFacade` (see `uawa-appexception-and-error-responses` and
`uawa-slack-ops-notifications` for that machinery in general — it isn't re-explained here). So a
failed `getUserLog` lookup is visible: non-2xx response, an error toast on the frontend
(`UserService.js`'s `$http` error callback reads `response.data.status`/`.message`), and an ops
Slack ping. A failed `getApplicationLog` lookup is invisible on all three counts — just a
`log.warn` line and a UI that looks identical to "no data."

**Before "fixing" either one:** `getUserLog`'s behavior was deliberately added (see its comment)
specifically because a false "no sessions" reads, in a GDPR access-request context, as "we checked
and there's nothing" rather than "we couldn't check." `getApplicationLog` has no such GDPR angle —
it's an ops/admin convenience view, so silently-empty-on-error may be an acceptable tradeoff there,
or may just never have been revisited. Either way, don't assume symmetry is the goal: decide
per-endpoint whether the caller needs to know "unknown" can't be shown as "empty."

A secondary asymmetry in the same two methods: the final JSON is re-shaped by
`UserActivityHelper.getTimedUserSessionsJsonFromUserActivityJson(...)`, called with **three**
args in `getApplicationLog` (`jsonresult, null, applicationId`, line 903) vs **two** args in
`getUserLog` (`jsonresult, userid`, line 972) — different overloads of the same helper (from the
`Whydah-Admin-SDK` dependency, not in this repo's source, so its internals aren't verified here —
only that the two call sites genuinely use different arities).

## If you want to make `getApplicationLog` fail loudly too

The command object needs to be captured first (it currently isn't — see the chained
`new CommandGetAppSessionStats(...).execute()` above), mirroring how `getUserLog` captures `cmd`
before calling `.execute()`. Check whether `CommandGetAppSessionStats` exposes the same
`isResponseTimedOut()`/status-code accessors `CommandGetUserSessionStats` does before assuming the
same `AppException` shape can be reused as-is.
