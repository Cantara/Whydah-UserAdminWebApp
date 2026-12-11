---
name: uawa-user-search-query-encoding-gotcha
description: Explains the exact three-step query-mangling chain in UASProxyController's findUsers/queryUsers (ISO-8859-1→UTF-8 re-decode, implicit "*" wildcard prefix, "@"→space replace) and why it is duplicated almost-but-not-quite between two user-search handlers while a sibling application-search handler deliberately omits two of the three steps. Use when touching `/users/find/{query}` or `/users/query/{page}/{query}`, when "cleaning up" or consolidating the ISO-8859-1/URLEncoder dance in UASProxyController, when a user search silently returns nothing for queries containing `@` or other special characters, or when `getUserByUserName` / email-shaped username lookups stop matching.
---

# UAWA user-search query encoding gotcha

## Where

`src/main/java/net/whydah/identity/admin/UASProxyController.java`, two near-identical copies:

- `findUsers` (`GET /users/find/{query}`, lines 139-182) — feeds `CommandListUsers`
- `queryUsers` (`GET /users/query/{page}/{query}`, lines 1788-1841) — feeds `CommandListUsersWithPagination`

Both run the same three-step transform on the raw `@PathVariable("query") String query` before
handing it to the SDK command (`net.whydah.sso.commands.adminapi.user.*`, from the
`Whydah-Admin-SDK` dependency — its internals aren't in this repo, so treat it as a black box that
receives whatever string comes out of this chain):

```java
String utf8query = query;
try {
    utf8query = new String(query.getBytes("ISO-8859-1"), "UTF-8");
} catch (UnsupportedEncodingException uee) {
    // swallowed — see "empty catch" below
}
if (!utf8query.equalsIgnoreCase("*")) {
    utf8query = "*" + utf8query;
    utf8query = utf8query.replace("@", " ");
}
// ... later:
utf8query = URLEncoder.encode(utf8query, "UTF-8");
```

## The three steps, and why each exists

1. **ISO-8859-1 → UTF-8 re-decode.** The `{query}` path segment arrives already decoded once by
   the servlet container using an 8-bit charset, so multi-byte UTF-8 characters (accented names,
   non-Latin scripts) show up mojibake'd. Re-encoding the mangled `String` back to raw bytes as
   ISO-8859-1 and re-decoding those bytes as UTF-8 recovers the original text. This step is
   charset-recovery only — it does not change the query's meaning.

2. **Implicit `*` prefix.** Unless the (recovered) query is exactly `"*"`, it gets `"*"`
   prepended — `"foo"` becomes `"*foo"`. This is what makes the search box behave like a
   substring/suffix search instead of a literal prefix match against the backend index. Any code
   path that skips this (or that someone "simplifies" away) turns a substring search into a
   literal-prefix search with no error, no exception — just fewer/zero results.

3. **`@` → space.** Literal `@` characters in the query are replaced with a single space.
   This runs *after* the `*` prefix, so it also affects the prefix itself (e.g. query `"a@b"` →
   `"*a@b"` → `"*a b"`, not `"*a@b"`).

## Two real callers, and how step 3 bites one of them

`src/main/resources/js/UserService.js`:

- `getUserByUserName` (line 407-411) builds `query = "username=" + username` and hits
  `users/find/` directly. If `username` is email-shaped (contains `@`, which is common for
  Whydah user identifiers), step 3 turns `username=alice@example.com` into
  `*username=alice example.com` server-side — the `@` is gone and replaced with a space inside
  what was meant to be an exact-match lookup. Whether that still matches depends entirely on how
  the backend search parses `field=value` strings with an embedded space; nothing in this repo
  guarantees it does. **If an exact username/email lookup starts silently returning nothing (or
  the wrong user), check whether the username contains `@` before assuming the bug is elsewhere.**
- The live free-text search box (`UserCtrl.js` `searchUsers`/`onSearchBoxChange` →
  `Users.pagingQuery()`) does **not** call `users/find/` — it calls `users/query/{page}/{query}`
  (`queryUsers`), which runs the *exact same* three-step chain independently (lines 1806-1818). An
  older, fully commented-out `UserService.js` block (lines ~49-70) shows an earlier attempt to wire
  free-text search through `users/find/` instead; it was abandoned in favor of the paginated
  endpoint, but `findUsers` itself was never simplified back down since it's still used by
  `getUserByUserName`.

## The chain is copy-pasted, not shared — and one sibling deliberately differs

`findUsers` and `queryUsers` each have their own independent copy of all three steps. There is no
shared helper. If you fix, harden, or "clean up" the encoding logic in one, **you must find and
fix the other by hand** — grep for `ISO-8859-1` in this file, don't assume one method is the only
caller.

Critically, `findApplications` (`GET /applications/find/{query}`, lines 1228-1268) runs **only
step 1 and the final `URLEncoder.encode`** — it has no `*`-prefix and no `@`→space step at all
(lines 1239-1250 vs. 150-160 / 1806-1815). This isn't an oversight to "fix for consistency": it's
evidence that the `*`/`@` steps are specific to how the *user* search backend parses queries, not
a generic encoding fix. A refactor that extracts "the" query-encoding helper and applies it
uniformly to `findUsers`, `queryUsers`, *and* `findApplications` would silently add wildcard/`@`
behavior to application search that was never there before.

## Other sharp edges

- **Empty catch blocks.** Both `catch (UnsupportedEncodingException uee) {}` blocks (step 1) are
  silently empty — if the re-decode ever throws, `utf8query` just keeps whatever it was set to
  before the `try`, and nothing is logged. `UnsupportedEncodingException` for `"UTF-8"`/`"ISO-8859-1"`
  essentially never fires on a real JVM, but if you're asked to "handle this properly," don't
  assume today's silent-swallow behavior is intentional defensive design — there's no log line
  telling you it happened.
- **Encode-before-SDK-call risk.** `utf8query` is passed to `CommandListUsers` /
  `CommandListUsersWithPagination` *after* `URLEncoder.encode(utf8query, "UTF-8")` has already run
  (step 3.5, right before constructing the command). Those SDK classes build the outbound HTTP
  request from `URI.create(userAdminServiceUrl)` plus this already-encoded string. This repo has
  no visibility into whether the SDK encodes the path segment again internally — if it does, a
  query containing `%`-producing characters (space, `@`, non-ASCII) would be double-encoded on the
  wire. No test in this repo exercises this end-to-end, so this has to be checked against the
  actual `Whydah-Admin-SDK` request-building code (or a live call) if you're debugging a search
  that silently returns wrong results for punctuation-heavy queries.
- **No test coverage.** `src/test` has no test touching `findUsers`, `queryUsers`, or this
  encoding chain at all. A regression here (e.g. someone "simplifying" the three steps, or
  reordering the `*`-prefix and `@`-replace) has no safety net and will only surface as "search
  broke for some queries" in production or manual QA.

## If you're asked to change this

- Keep the two user-search copies (`findUsers`, `queryUsers`) in lockstep with each other, and keep
  them distinct from `findApplications` — do not unify all three into one shared encoder without
  explicitly deciding, for each, whether the `*` prefix and `@`→space behavior should apply.
- Preserve step ordering: ISO-8859-1→UTF-8 recovery first, then `*`-prefix, then `@`→space, then
  `URLEncoder.encode`. The `@`→space step currently runs on the already-`*`-prefixed string, so
  reordering changes behavior for queries that start with `@`.
- If you add a regression test, cover at minimum: a plain ASCII query, a query equal to `"*"`
  (the one case that skips both the prefix and the replace), a query containing `@` (e.g.
  `username=someone@example.com`), and a non-ASCII query — against both `findUsers` and
  `queryUsers`.
