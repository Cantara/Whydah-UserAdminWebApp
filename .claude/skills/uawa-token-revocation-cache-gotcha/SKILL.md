---
name: uawa-token-revocation-cache-gotcha
description: Explains the local, 5-minute, never-invalidated `tokenCaches` ExpiringMap in UASProxyController.checkLogin() that lets a usertokenid skip the admin-role re-check once it has passed once — so a revoked admin keeps full proxy access for up to 5 minutes after revocation. Use this when touching checkLogin(), tokenCaches, admin-role checks in UASProxyController, or investigating/fixing "revoked admin can still call proxy endpoints" / stale-authorization bug reports in UserAdminWebApp.
---

# UASProxyController token-revocation cache gotcha

## Where

`src/main/java/net/whydah/identity/admin/UASProxyController.java`

- Field (line 105): `Map<String, String> tokenCaches = ExpiringMap.builder().expiration(300, TimeUnit.SECONDS).build();`
- Short-circuit (lines 187-189), first thing `checkLogin()` does:
  ```java
  if(tokenCaches.containsKey(usertokenid)) {
      return null;
  }
  ```
- Only other use (line 202), inside the success branch after the UAWA admin-role check passes:
  ```java
  if (hasUserAdminRight(userTokenXml, SessionUserAdminDao.instance.UAWA_APPLICATION_ID)) {
      tokenCaches.put(usertokenid, userTokenXml);
      ...
  ```

`tokenCaches` is written and read only at these three lines in the whole repo — nothing ever calls `.remove()` on it.

## The bug class

`checkLogin(usertokenid, ...)` is called at the top of every proxied admin endpoint in this controller (`findUsers`, `getUserIdentity`, `createUserIdentity`, `updateUserIdentity`, `deleteUser`, `getUserRoles`, `postUserRole`, `deleteUserRole`, `putUserRole`, `getApplication(s)`, `exportInnsyn`, `getUserCRM`, etc.). The *entire point* of `checkLogin` is `hasUserAdminRight(userTokenXml, UAWA_APPLICATION_ID)` — the real-time admin-role check against the fresh token from `SessionUserAdminDao.instance.getServiceClient().getUserTokenByUserTokenID(usertokenid)`.

But that real check only runs the *first* time a given `usertokenid` is seen. Every subsequent call within 5 minutes returns `null` (= "login OK, proceed") purely because the id is a key in `tokenCaches`, without re-fetching the token or re-checking the role at all.

Consequence: if an admin's UAWA admin role is revoked (or their token/session is otherwise invalidated) while their `usertokenid` is already cached, they can keep calling every proxy endpoint above — read/write user identities, roles, applications, GDPR innsyn export, CRM lookups — for up to 5 minutes after revocation, with zero re-validation.

## Why it's easy to miss

- `UASProxyController` is a Spring `@Controller`, which is **singleton-scoped by default** — one `tokenCaches` instance is shared across *all* users and *all* HTTP sessions on that JVM, not per-session, per-cookie, or per-request. A cache hit for `usertokenid` X from admin A's request also short-circuits admin A's next request even from a different browser/session.
- `ExpiringMap.builder().expiration(300, TimeUnit.SECONDS).build()` is built with no `.variableExpiration()` / `.expirationPolicy()` call, so it uses the library's default `CREATED` policy: the 5-minute clock starts at the `put()` (first successful login) and is **not reset on access**. Don't assume hitting the endpoint repeatedly keeps extending the window — it doesn't, but it also doesn't need to: the cached entry grants access for the full 5 minutes regardless of whether the real token would still be valid or the role would still be present.
- There is no eviction hook tied to logout, role change, or token revocation anywhere else in the codebase — `tokenCaches` only ever shrinks via ExpiringMap's own timer.
- Don't confuse this with the cookie set in `CookieManager.updateUserTokenCookie(...)` (called right after the `tokenCaches.put(...)` on line 205) — that's the browser-side session cookie and a different mechanism/skill's concern. This cache is a server-side, in-process map that bypasses the role check independently of whatever the browser is doing.

## If you're asked to fix or assess this

- The minimal fix is to stop treating cache presence as sufficient for authorization — either drop the short-circuit entirely, or re-validate `hasUserAdminRight` on every call and use the cache only to avoid the network round-trip to fetch `userTokenXml`, not to skip the role check.
- Any fix needs a way to actively evict a revoked `usertokenid` from `tokenCaches` at revocation time, not just rely on the 300s timer — otherwise even a "re-check on every call" fix still has a window if the re-check itself reads from a cache.
- When reporting or fixing this, be precise that the exposure window is **up to 5 minutes from first successful login**, not from revocation — a revocation right after login leaves nearly the full 5 minutes exposed; a revocation just before the 5-minute mark leaves almost none.
