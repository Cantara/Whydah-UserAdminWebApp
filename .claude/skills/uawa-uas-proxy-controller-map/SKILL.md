---
name: uawa-uas-proxy-controller-map
description: Reference map of UserAdminWebApp's UASProxyController.java (2201 lines) — its endpoint families, URL-path quirks, and the checkLogin()/handleResponse() boilerplate every handler repeats. Use when adding, fixing, or tracing a UAWA backend endpoint (users, roles, applications, tags, password reset, logs, innsyn/GDPR export, usercrm), when a request to `/{apptokenid}/{usertokenid}/...` 404s or behaves oddly, or when deciding whether new backend logic belongs in this controller or a new Command class.
---

# UASProxyController endpoint map

`src/main/java/net/whydah/identity/admin/UASProxyController.java` is a single `@Controller`
(class-level `@RequestMapping("/{apptokenid}/{usertokenid}")`) that proxies the browser UI to the
UserAdminService (UAS) backend. It's one file, ~2200 lines, no sub-controllers. This is a map of
what's actually in it, not a tutorial on Spring MVC.

## The boilerplate every handler repeats

Almost every method starts with:

```java
String result = checkLogin(usertokenid, request, response, model);
if (result != null) {
    return result;
}
```

**Gotcha:** `checkLogin()` (line 184) never actually returns a non-null value. It returns `null`
either immediately (token already in `tokenCaches`, an `ExpiringMap` with a 300s TTL, line 105) or
after a successful validation. On failure it *throws* — `AppExceptionCode.USER_ACCESS_DENIED_6007`
if the token is valid but lacks `hasUserAdminRight(...)` for `UAWA_APPLICATION_ID`, or
`AppExceptionCode.USER_AUTHENTICATION_FAILED_6000` if the token doesn't resolve at all. So the
`if (result != null) return result;` check is dead code left over from an earlier design — don't
expect it to ever fire, and don't copy the pattern expecting it to short-circuit on bad auth; the
`throw` further down is what actually stops the request.

Most handlers then build one `net.whydah.sso.commands.adminapi.*` `Command*` object, call
`cmd.execute()`, and return:

```java
return handleResponse(response, model, cmd.execute(), cmd.getResponseBodyAsByteArray(), cmd.getStatusCode());
```

`handleResponse()` (line 300): if `result != null`, stuffs it into
`model.addAttribute(JSON_DATA_KEY, ...)` (after two `.replace()` calls that are effectively
no-ops — `replace("\\'", "'")` then `replace("'", "'")`, so don't rely on them for actual escaping)
and returns the view name `"json"` (`JSON_KEY`). If `result == null`, it throws `AppException`
wrapping the backend's status code and raw response body — this is the standard "backend call
failed" path for the whole controller.

## Endpoint families (by path, with line numbers)

All paths below are relative to the class-level `/{apptokenid}/{usertokenid}` prefix.

**Users** — backed by `net.whydah.sso.commands.adminapi.user.*`:
- `GET /users/find/{query}` → `findUsers` (139) — ISO-8859-1→UTF-8 re-decode + `@`→space hack before `CommandListUsers`
- `GET /user/{uid}/` → `getUserIdentity` (223) — `CommandGetUser`
- `POST /user/` → `createUserIdentity` (266) — `CommandAddUser`
- `PUT /user/{uid}/` → `updateUserIdentity` (338) — `CommandUpdateUser`
- `DELETE /user/{uid}/` → `deleteUser` (375) — `CommandDeleteUser`
- `GET /users/query/{page}/{query}` → `queryUsers` (1790) — `CommandListUsersWithPagination`
- `GET /users/export/{page}` → `exportUsers` (1846)
- `POST /importUsers`, `POST /importUsersAfterCheckingDuplicates`, `GET /importUsers/progress/{fileNameMD5}`, `GET /importUsers/preimportprogress/{fileNameMD5}`, `POST /removeUploadedFile` — the bulk-import flow (see below)

**Roles** — `net.whydah.sso.commands.adminapi.user.role.*`:
- `GET /user/{uid}/roles` → `getUserRoles` (401) — **bypasses the Command pattern**, see gotcha below
- `POST /user/{uid}/role/` → `postUserRole` (433) — `CommandAddUserRole`
- `DELETE /user/{uid}/role/{roleId}` → `deleteUserRole` (469) — `CommandDeleteUserRole`
- `PUT /user/{uid}/role/{roleId}` → `putUserRole` (497) — `CommandUpdateUserRole`

**Password reset**:
- `POST /auth/password/reset/username/{username}` → `resetUserPassword` (562) — `CommandResetUserPassword`

**Applications** — `net.whydah.sso.commands.adminapi.application.*` / `net.whydah.sso.commands.application.*`:
- `GET application/{applicationId}` → `getApplication` (593) — note: **no leading slash**
- `GET applicationtags/{applicationId}` → `getApplicationJsonTag` (620) — no leading slash; extracts just the tag list from the application JSON via `ApplicationTagMapper`
- `POST /application/` → `createApplicationSpecification` (675) — `CommandAddApplication`
- `PUT /application/{applicationId}/` → `updateApplicationSpecification` (709) — `CommandUpdateApplication`, then fires a fire-and-forget logo-refresh call to the SSO service's `/updatelogo/{apptokenid}/{applicationId}` via an anonymous `BaseHttpGetHystrixCommand` (line 742)
- `DELETE /application/{applicationId}/` → `deleteApplicationSpecification` (756) — `CommandDeleteApplication`
- `GET /applications` → `getApplications` (781) — `CommandListApplications`
- `GET /applicationtags` → `getApplicationTagss` (806) — note the typo'd method name ("Tagss"); builds a `Map<applicationId, List<Tag>>` across *all* applications
- `GET /applications/find/{query}` → `findApplications` (1228) — `CommandSearchForApplications`
- `POST /importApps`, `GET /importApps/progress/{fileNameMD5}` — bulk app import, mirrors the user-import flow

**Logs / statistics** — `net.whydah.sso.commands.extensions.statistics.*`:
- `GET log/appsession/{applicationId}` → `getApplicationLog` (857) — no leading slash; `CommandGetAppSessionStats` against `properties.getProperty("statisticsservice")`, default window is "yesterday to tomorrow" unless `?from=&to=` (yyyy-MM-dd) are given
- `GET log/usersession/{userid}` → `getUserLog` (914) — no leading slash; `CommandGetUserSessionStats`; unlike most handlers, a failed/timed-out stats lookup is deliberately turned into a thrown `AppException` (lines 963-971) rather than a silent `{}`, specifically so the UI can't mistake "lookup failed" for "user has no sessions" — this matters for GDPR access-request answers
- `GET log/userlogon/{userid}` — **entirely commented out** (987-1082), including a `getUserLogonJsonFromUserActivityJson` helper that calls `JsonPathHelper` and `DeserializationFeature`, neither of which is imported in this file — if you ever uncomment this, it won't compile as-is

**Innsyn (GDPR Article 15 access-request report)**:
- `GET export/innsyn/{uid}` → `exportInnsyn` (1085) — no leading slash. The one endpoint that doesn't follow the JSON convention at all: `@Produces(TEXT_HTML)`, writes HTML straight to `response.getWriter()` and returns `null` (not `JSON_KEY`). It assembles a `net.whydah.identity.admin.innsyn.InnsynReport` from several independent sources, each wrapped so one failing source doesn't kill the report:
  - `CommandGetUser` for identity (username, personRef) — a `null` here *does* throw, since there's nothing to report without it
  - `CommandGetUserSessionStats`, queried once by `uid` and again by `username` if they differ (STS logs session events inconsistently under one or the other)
  - `CommandGetCRMCustomer` (optional, only if `personRef` is set)
  - `userStateSource()` (1163) — a raw `java.net.http.HttpClient` call (not a `Command` class) to `userstateservice`/`userstateservice.accesstoken` for registration/last-login; returns `null` (source omitted) on a 404, a `Source.failed(...)` on anything else going wrong
  - `CommandListApplications` to resolve application names for display
  - date range defaults to the last 31 days, overridable via `?from=&to=` (ISO `yyyy-MM-dd`)

**UserCRM**:
- `GET usercrm/{personRef}` → `getUserCRM` (1200) — no leading slash; `CommandGetCRMCustomer`

## Real gotchas worth knowing before you touch this file

1. **Path-prefix inconsistency.** Most method-level `@RequestMapping` values start with `/`
   (`/user/`, `/applications`, …), but `application/{id}`, `applicationtags/{id}`,
   `applicationtags`, every `log/...` path, `export/innsyn/{uid}`, and `usercrm/{personRef}` do
   not. If you're grepping for "does this endpoint exist" or building a new client against this
   controller, search for the path fragment, not a `/`-prefixed literal — the leading slash is not
   a reliable signal of anything.

2. **Two endpoints bypass the `Command*` SDK pattern and hit the backend with raw `Unirest`
   calls**, with matching commented-out `Command` usages left right above them as evidence of the
   swap: `getUserRoles` (424-430, `CommandGetUserRoles` commented out) and `exportUsers`
   (1863-1880, `CommandExportUsers` commented out below). Both then call
   `handleResponse(response, model, json, ..., response.getStatus())` — passing the **servlet
   response's own status** (unset at that point, so effectively whatever the container defaults
   to) instead of the actual HTTP status the backend returned. A backend-side failure on these two
   endpoints will not surface the real status code the way every `Command`-based endpoint does.

3. **Duplicated error-JSON construction.** `getApplicationJsonTag` (649-660) and
   `getApplicationTagss` (839-850) each hand-build the same
   `{"error":"Failed connection to the backend server - Status code: N"}` string inline instead of
   going through `handleResponse`'s error branch, because they need to post-process the successful
   JSON (extracting tags) before `handleResponse` would normally run. Keep both in sync if you
   change the error format.

4. **The bulk user-import flow is stateful and multi-step**, coordinated through four
   package-private static maps keyed by `usertokenid + md5(filename)` (`preImportUsersProgress`,
   `importUsersProgress`, `importAppsProgress`, `map_importedFileNames`, lines 93-96) with no
   eviction beyond "remove when progress hits 100": `POST /importUsers` → checks for username
   duplicates via `CommandCheckDuplicateUsers`, estimates progress on a background `Thread` in
   `estimatePreImportProgress` (2050) while the UI polls `GET
   /importUsers/preimportprogress/{fileNameMD5}` → if duplicates exist, returns them for the user
   to resolve → `POST /importUsersAfterCheckingDuplicates` (which reloads the saved file from
   `tempUploadDir` via `map_importedFileNames`) → `doImportUsers` (2101) actually writes the users
   one at a time via `CommandAddUserAggregate`/`CommandUpdateUserAggregate`, while the UI polls
   `GET /importUsers/progress/{fileNameMD5}`. There's an equivalent but simpler (no duplicate
   pre-check) flow for `/importApps`. An earlier, fully commented-out version of `importUsers`
   without the `encryptedFileName` parameter sits dead at lines 1344-1465 — don't mistake it for
   the live implementation.

5. **Uploaded files are timestamp-prefixed and never auto-deleted.** `saveUploadedFile` (1771)
   writes to `tempUploadDir` (`<server-dir>/data_import_dir`, created in the constructor) as
   `yyyy.MM.dd.HH.mm.ss.SSS-<original filename>`. After a successful import, `doImportUsers`
   renames it to `imported_<that name>` (2156-2160) but leaves it on disk; `removeUploadedFile`
   only deletes a file whose `encryptedFileName` key is still in `map_importedFileNames` (i.e. a
   cancelled import), not an already-completed one.

## When to add a new endpoint here vs. elsewhere

If it's a thin proxy to UAS/STS/statistics/CRM with a single `Command*` call, it belongs in this
controller next to its family (follow the `checkLogin` → `Command` → `handleResponse` shape). If
the logic needs its own HTML rendering, multi-source aggregation, or stateful multi-request flow —
look at how `exportInnsyn` delegates rendering to `InnsynReport`
(`net.whydah.identity.admin.innsyn`) or how the import flow is split into `doImportUsers` /
`estimatePreImportProgress` helper methods rather than being inlined in the HTTP handler. Don't add
a fourth bulk-import-style stateful flow with its own static `Map` without first considering
whether the existing progress-map pattern can be generalized instead of copy-pasted a third time.
