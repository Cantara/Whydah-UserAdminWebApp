---
name: uawa-innsyn-gdpr-access-request-report
description: Deep-dive on the GDPR Article 15 subject-access-request ("innsyn") report built by InnsynReport.java and served from UASProxyController's exportInnsyn endpoint — its three backend sources (CRM, StatisticsService queried twice, UserStateService), the "a failed lookup must never render as empty history" invariant, the Norwegian function-code label map, and the 31-day default date window. Use when touching the innsyn/GDPR export endpoint, InnsynReport.java, its test file, or anything about what the access-request report shows, hides, or mislabels.
---

# Innsyn (GDPR Art. 15) access-request report

## Where it lives

- Endpoint: `GET /{apptokenid}/{usertokenid}/export/innsyn/{uid}` — `exportInnsyn()` in
  `src/main/java/net/whydah/identity/admin/UASProxyController.java:1087`.
- Rendering: `src/main/java/net/whydah/identity/admin/innsyn/InnsynReport.java` — pure, no I/O.
  Takes already-fetched `Source` objects and produces a self-printable HTML string (a
  `window.print()` button, no external CSS/JS).
- Triggered from the UI: `usersearch.html`'s "Innsyn" button
  (`ng-click="openInnsynReport(user.uid)"`, line 142-144) → `UserCtrl.js:126-128` opens
  `export/innsyn/{uid}` in a new tab.
- Tests: `src/test/java/net/whydah/identity/admin/innsyn/InnsynReportTest.java` — all 8 tests
  exercise `InnsynReport` directly with hand-built `Source`/JSON fixtures, no running services
  needed. Cheap to use as a spec while changing rendering logic.

## The three sources, and how each gets fetched

1. **CRM customer** — `CommandGetCRMCustomer`, only if `user.personRef` is non-blank
   (`UASProxyController.java:1128-1137`). A CRM-service 404 is **not** a failure — it means "no
   customer profile" and `crm` stays `null`, rendered as "Det er ikke registrert en kundeprofil
   for denne brukeren." Any *other* non-200 status becomes `Source.failed(...)`.
2. **Session history** — `CommandGetUserSessionStats` against
   `properties.getProperty("statisticsservice")`, queried **twice**: once by `uid`, once by
   `username` (only if `username` is non-blank and differs from `uid`). The comment at line 1122
   explains why: "STS reports most session events by uid, but 'userCreated' by username." Both
   `Source` results go into the same `sessions` list; `InnsynReport.parseSessions()` merges and
   dedups across them.
3. **Login status** — `userStateSource()` (`UASProxyController.java:1163`), a raw
   `java.net.http.HttpClient` call (not an SDK `Command`) to
   `{userstateservice}/api/{userstateservice.accesstoken}/user/{uid}`. Three outcomes: missing
   URL/token config → `Source.failed("innloggingstjenesten er ikke konfigurert")`; HTTP 404 →
   returns `null` (user never seen — the one true "no data" case, shown as "Ikke registrert i
   innloggingstjenesten"); any other non-200 or an exception → `Source.failed(...)`.

Also fetched: `CommandListApplications`, to resolve `applicationNames` for display. If that call
throws, the exception is swallowed and logged (`UASProxyController.java:1139-1149`) — the report
still renders, just with raw application IDs instead of names.

## The core invariant: failure ≠ empty

This is the thing to protect in any change: a `Source` is one of three states — `null`
(legitimately no data), `Source.ok(json)` (data present), or `Source.failed(error)` (couldn't
ask). The report must never let the third case render the same as the first — a GDPR report that
silently shows "no sessions" when the lookup actually timed out is a compliance bug, not a UI nit.

Concretely, in `renderSessions()` (`InnsynReport.java:227`): it tracks `anyFailed` across
`sessionSources` and gates both "nothing happened" messages ("Ingen innlogginger eller
kontohendelser er registrert i perioden." and "Ingen bruk av innlogget sesjon er registrert i
perioden.") on `!anyFailed`. The same pattern exists for CRM in `renderCrm()`. Test
`aFailedLookupIsReportedAndNotShownAsNoData` locks this down for both paths at once.

If you add a fourth source, give it the same three-state `Source` contract and the same
"don't print the empty-state message when failed" gate — don't just show the error text and then
fall through into the normal empty-state branch.

## Function-code labels (Norwegian, `FUNCTION_LABELS`, `InnsynReport.java:29-36`)

Raw STS `usersessionfunction` codes are mapped to Norwegian for the person reading the report:

| Code | Label |
|---|---|
| `userSessionCreatedByPin` | Innlogging med engangskode (SMS) |
| `userSessionCreatedByPassword` | Innlogging med passord |
| `userSessionRenewal` | Fornyelse av innlogget sesjon |
| `userSessionRemoved` | Utlogging / sesjon avsluttet |
| `userCreated` | Brukerkonto opprettet |
| `userSessionAccess` | Bruk av innlogget sesjon |
| `userSessionVerification` | Kontroll av innlogget sesjon |

Unknown codes fall back to the raw string via `getOrDefault` — a new STS function code shows up
unlabelled (English/camelCase) rather than breaking the report.

## Routine vs. event split

`ROUTINE = {userSessionAccess, userSessionVerification}` (line 27) — these fire on every
background session-validity check, so listing them individually would bury the real events.
`renderSessions()` splits accordingly into three sections, in this order:

1. **"Innlogginger og kontohendelser"** — everything *not* in `ROUTINE`, individually, newest first.
2. **"Bruk av innlogget sesjon per dag"** — `ROUTINE` events only, grouped into a count keyed by
   `"yyyy-MM-dd|<appname>"` in a `TreeMap<String,Integer>` with reverse-chronological ordering.
3. **"Vedlegg: alle registrerte sesjonshendelser"** — every session event individually, routine
   included — so nothing is actually dropped from the underlying data, only hidden from the
   summary table.

Dedup happens *before* this split, inside `parseSessions()` (line 85): events from different STS
nodes reporting the same `(startTime, function, applicationId)` triple collapse to one row via a
`LinkedHashMap` keyed on that triple. Confirmed by
`duplicateEventsFromSeveralStsNodesAreShownOnce`.

## Date window

Default: `from = today.minusDays(31)`, `to = today.plusDays(1)`
(`UASProxyController.java:1106-1108`), both computed in `Europe/Oslo`. The `+1` on `to` is
deliberate — it pushes the exclusive `atStartOfDay()` upper bound into tomorrow so today's own
events are included.

Override via `?from=&to=` (ISO `yyyy-MM-dd`). **Gotcha:** an override does *not* get the same
`+1` treatment — `fromInstant`/`toInstant` become `from.atStartOfDay(Oslo)` /
`to.atStartOfDay(Oslo)` directly (lines 1117-1118), so a caller-supplied `to` excludes that entire
day's events (asymmetric with the default). Unparseable `from`/`to` params are swallowed
(`log.warn`, line 1115) and silently fall back to the 31-day default — there's no error surfaced
to the admin if a date is mistyped.

## CRM flattening (`InnsynReport.flatten`, line 115)

Recursively walks the CRM customer JSON into label/value rows so every stored field shows
regardless of schema, without the report needing to know the CRM shape up front:

- Nested objects → dot path, e.g. `emailaddresses.privat.emailaddress`.
- Arrays → **1-indexed** bracket suffix, e.g. `deliveryaddresses[1].addressLine1`.
- `null`, missing, or empty-string leaf values are dropped entirely, not shown as blank rows —
  confirmed by `everyCrmFieldIsShownAndHtmlIsEscaped`, which asserts a `null` `middlename` never
  appears in the output.

Every rendered value goes through `esc()` (line 294) — a hand-rolled escaper for `< > & " '`, not
a library call — applied to CRM data as well as everything else.

## UserStateService time handling (`ussTime`, line 176)

UserStateService stores timestamps as UTC `LocalDateTime` strings with no offset (e.g.
`"2026-03-01T11:00:00"`). `ussTime()` parses with `LocalDateTime.parse` then explicitly
`.atZone(ZoneOffset.UTC)` before converting to the report's Oslo display format. If a displayed
time looks off by an hour or two against the raw USS record, check whether the stored value
already carries an offset (it shouldn't) before assuming the conversion logic is wrong. `null`,
blank, and the literal string `"null"` are all treated as "unknown" (returns `null`, rendered as
"Ukjent").

## If you touch this

- `InnsynReportTest.java` needs no running services — run it directly while changing rendering
  logic.
- Adding a new STS function code: add it to `FUNCTION_LABELS`, and to `ROUTINE` too if it's a
  high-frequency background check rather than a real event — easy to forget one of the two.
- This is the one endpoint in `UASProxyController` that writes raw HTML via
  `response.getWriter()` and returns `null` instead of following the rest of the controller's
  `JSON_DATA_KEY` / `handleResponse()` convention (see `uawa-uas-proxy-controller-map` for that
  convention) — don't try to route its errors through `handleResponse`.
