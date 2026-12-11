---
name: uawa-cookie-session-management
description: Explains the UserAdminWebApp cookie lifecycle in CookieManager.java (create/update/clear of the whydahusertoken_useradminwebapp cookie), the ticket-vs-cookie precedence logic in SessionUserAdminDao.findUserTokenXMLFromSession that a code comment flags as unresolved, and why cookie.setPath("; HttpOnly;") does not set a real HttpOnly flag. Use when touching CookieManager, SessionUserAdminDao, login/logout flows in UAWAController or UASProxyController, or debugging session/cookie bugs (user logged out unexpectedly, wrong user token after SSO redirect, cookie missing Secure/HttpOnly in browser devtools) in this repo.
---

# UAWA cookie & session mechanics

Covers the actual cookie plumbing in `net.whydah.identity.admin.CookieManager` and
`net.whydah.identity.admin.dao.SessionUserAdminDao` (`SessionUserAdminDao.instance.findUserTokenXMLFromSession`).
Other skills in this repo (`cantara-whydah`, `whydah-sts-development`, etc.) describe auth at
the level of "redirects to SSOLoginWebApp" — this is the layer below that: the one cookie this
app sets, how it's read back, and two real defects visible by reading the code as of this
checkout.

## The one cookie this app manages

`CookieManager` (`src/main/java/net/whydah/identity/admin/CookieManager.java`) owns a single
cookie, name `whydahusertoken_useradminwebapp` (constant `USER_TOKEN_REFERENCE_NAME`), whose
value is the `userTokenId`. Three entry points, all static:

- `createAndSetUserTokenCookie(userTokenId, tokenRemainingLifetimeSeconds, response)` — always
  builds a brand-new `Cookie`.
- `updateUserTokenCookie(userTokenId, tokenRemainingLifetimeSeconds, request, response)` —
  looks up the existing cookie via `getUserTokenCookie(request)` and reuses it if present,
  otherwise falls back to a new one.
- `clearUserTokenCookie(request, response)` — no-ops if there's no existing cookie; otherwise
  sets `value=""`, `maxAge=0`, and re-adds it (clearing a cookie in javax.servlet works by
  re-sending it with `maxAge=0`, not by removing it).

All three funnel into the private `updateCookie(cookie, cookieValue, tokenRemainingLifetimeSeconds, response)`,
which is the only place that actually sets attributes. Default lifetime when
`tokenRemainingLifetimeSeconds` is `null`: `DEFAULT_COOKIE_MAX_AGE = 365 * 24 * 60 * 60` (one year).

**Domain/secure config is read once, in a static initializer, not per-request.** `cookiedomain`
and `MY_APP_URI` come from `AppConfig.readProperties()` in `CookieManager`'s static block.
`IS_MY_URI_SECURED` is derived once from `MY_APP_URI.indexOf("https") >= 0`. If `cookiedomain`
is blank, it's derived from the host in `myuri` (stripping a leading `www.`). Changing these
properties requires an app restart — there is no reload path.

## `cookie.setPath("; HttpOnly;")` does not set HttpOnly

Both `updateCookie` (line ~85) and `clearUserTokenCookie` (line ~101) call:

```java
cookie.setPath("; HttpOnly;");
```

This is a string literal being set as the cookie's **Path** attribute, not a flag. It's the
classic pre-Servlet-3.0 hack of trying to smuggle `HttpOnly` into the `Set-Cookie` header by
concatenating it where another attribute goes — and it doesn't work with the standard
`javax.servlet.http.Cookie` → `HttpServletResponse.addCookie()` pipeline used here: the
container serializes `Path` as its own attribute value, so the browser sees a (broken/ignored)
path of `; HttpOnly;` and **no real `HttpOnly` attribute on the Set-Cookie header at all**.

The frustrating part: it doesn't need to be a hack. The project already depends on
`javax.servlet-api:3.1.0` (see `pom.xml`), which has had a real `Cookie.setHttpOnly(boolean)`
since Servlet 3.0. Grepping the whole repo for `HttpOnly` turns up exactly these two
`setPath("; HttpOnly;")` calls and nothing else — `setHttpOnly` is never called anywhere. The
user-token cookie is set without `Secure` logic being affected (that part works —
`cookie.setSecure(IS_MY_URI_SECURED)` is a real, separate call) but effectively without
`HttpOnly`, so it's readable by page JavaScript. If you're fixing this, the correct minimal
change is to delete the `setPath(...)` line (or replace it with a real path if one is actually
needed) and add `cookie.setHttpOnly(true);` in both `updateCookie` and `clearUserTokenCookie`.

## The ticket-vs-cookie precedence bug

`SessionUserAdminDao.findUserTokenXMLFromSession(request, response, model)` is where a
request's identity gets resolved. There's a long inline comment at the top of the method
(attributed to "totto") that spells out the *intended* rule and flags it as unresolved:

> "I think ticket should win over cookie (if ticket exist and is valid... but if invalid
> ticket, we should ignore the ticket and use the usertokenid from the cookie... if the ticket
> is ok, we should update the cookie with the new usertokenid..."

Reading the actual logic below that comment, the implementation doesn't do what the comment
says:

```java
String userTicket = getFromRequest_UserTicket(request);
String userTokenId = CookieManager.getUserTokenIdFromCookie(request);   // old cookie value, captured up front
...
if (userTicket != null && userTicket.length() > 3) {
    userTokenXml = getServiceClient().getUserTokenByUserTicket(userTicket);
    if (userTokenXml != null) {
        if (hasUserAdminRight(userTokenXml, ...)) {
            Integer tokenRemainingLifetimeSeconds = WhydahUAWAServiceClient.calculateTokenRemainingLifetimeInSeconds(userTokenXml);
            CookieManager.updateUserTokenCookie(userTokenId, tokenRemainingLifetimeSeconds, request, response); // <-- userTokenId is still the OLD cookie value
            ...
            return userTokenXml;
        }
    }
}
```

When the ticket path succeeds, the cookie is updated using `userTokenId` — the value read from
the *pre-existing* cookie at the top of the method — not an ID derived from the just-fetched
`userTokenXml` (contrast with `UAWAController.myapp()`, which *does* call
`UserTokenXpathHelper.getUserTokenId(userTokenXml)` before setting the cookie). Concretely: on
a first-time SSO redirect with a valid ticket and **no existing cookie**, `userTokenId` is
`null` here. `CookieManager.updateUserTokenCookie(null, ...)` → no existing cookie found → it
constructs `new Cookie(USER_TOKEN_REFERENCE_NAME, null)` and then `updateCookie` skips
`cookie.setValue(...)` entirely because of the `if (cookieValue != null)` guard — so the cookie
written to the browser carries no real token id, even though a valid ticket and token XML were
just resolved. The method still returns the correct `userTokenXml` for *this* request (so the
current page render is fine), but the cookie written for *subsequent* requests is broken. This
only self-heals once some other path (e.g. `UAWAController.myapp()`) re-sets the cookie with
the properly-extracted token id.

There's also a dead variable in the same block: `isValidTicket` is declared, set to `false`
right after the ticket lookup, and never read again — none of the later branching actually
checks it, despite the surrounding comment implying ticket-validity should gate the fallback
to the cookie.

If you're asked to "fix the ticket/cookie precedence," the fix belongs in
`findUserTokenXMLFromSession`: extract the id from the ticket-derived `userTokenXml` (same
helper `UserTokenXpathHelper.getUserTokenId(userTokenXml)` used elsewhere) before calling
`CookieManager.updateUserTokenCookie`, instead of reusing the stale `userTokenId` local.

## Who calls what (call graph for this cookie)

- `UAWAController` (`/`, `/myapptokenid`, `/logout`): calls
  `SessionUserAdminDao.instance.findUserTokenXMLFromSession(...)`, then on success
  `CookieManager.createAndSetUserTokenCookie(...)` (note: *create*, not *update*, in the `/`
  handler — it always builds a fresh `Cookie` rather than reusing the one
  `findUserTokenXMLFromSession` may have just updated). On missing/invalid rights or on
  `/logout`, calls `CookieManager.clearUserTokenCookie(...)`.
- `UASProxyController`: reads `CookieManager.getUserTokenIdFromCookie(request)` directly
  (lines ~192 and ~1803) to attach the current user's token id to proxied requests, and calls
  `updateUserTokenCookie` / `clearUserTokenCookie` around line ~205/208 on its own
  success/failure paths — a second, independent place that mutates the same cookie outside the
  `SessionUserAdminDao` flow.

## Quick gotchas checklist

- Changing `cookiedomain` / `myuri` in properties needs an app restart — `CookieManager`'s
  static initializer only runs once.
- `getUserTokenIdFromCookie` has a slightly odd length check (`> 7`) that doesn't actually
  change behavior (both branches return `cookie.getValue()`) — don't assume it's filtering
  short/invalid ids.
- `clearUserTokenCookie` is a no-op if there's no cookie on the request — don't rely on it to
  guarantee "no cookie present" on the response if the client never sent one.
- Two independent controllers (`UAWAController` and `UASProxyController`) read/write this same
  cookie through `CookieManager`'s static methods; changing cookie semantics means checking both.
