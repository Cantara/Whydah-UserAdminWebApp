---
name: uawa-config-properties-and-iam-mode
description: Explains how UserAdminWebApp's AppConfig loads useradminwebapp.<IAM_MODE>.properties from the classpath, how the IAM_CONFIG file overrides it, the full list of properties the app actually reads, and why the "~5% reload" caching hack in AppConfig's constructor never actually runs. Use this when debugging a missing/wrong config value, adding a new config property, setting up a new IAM_MODE environment, or investigating why config changes do or don't take effect without a restart.
---

# UAWA config loading: AppConfig, IAM_MODE, IAM_CONFIG

Everything here is `net.whydah.identity.admin.config.AppConfig`
(`src/main/java/net/whydah/identity/admin/config/AppConfig.java`), ~95 lines, worth reading directly when in doubt.

## Load order

1. `ApplicationMode.getApplicationMode()` — **note:** `AppConfig` imports
   `net.whydah.sso.config.ApplicationMode` (the external whydah-sso lib class), *not* the
   local `net.whydah.identity.admin.config.ApplicationMode` that also lives in this repo.
   The local one has the identical `IAM_MODE_KEY`/`PROD`/`TEST`/`TEST_LOCALHOST`/`DEV`
   constants and the same env-var-then-sysprop lookup logic, but nothing in the repo
   imports or calls it — it's dead duplicate code. Don't "fix" config behavior by editing
   it; edit the whydah-sso lib's class instead.
2. The real lookup: env var `IAM_MODE` first, then system property `IAM_MODE`. Must be one
   of `PROD`, `TEST`, `TEST_LOCALHOST`, `DEV` or the process calls `System.exit(4)` (unset)
   or `System.exit(5)` (unknown value) — no exception, no stack trace, just an exit code.
3. `AppConfig.loadFromClasspath(appMode)` loads classpath resource
   `useradminwebapp.<IAM_MODE>.properties` (literally `"useradminwebapp.%s.properties".formatted(appMode)`).
   Missing from the classpath → `System.exit(3)`. The four that ship in
   `src/main/resources/` are `useradminwebapp.{DEV,TEST,TEST_LOCALHOST,PROD}.properties`.
   There's also a `useradminwebapp.TEST.properties` at the **repo root** with different
   values (`applicationname=UserAdminWebApp`, `applicationid=19`, no `cookiedomain`) — it's
   not under `src/main/resources`, so it is not on the classpath and not what TEST mode
   actually loads at runtime. Don't edit the root copy expecting it to take effect.
4. If system property `IAM_CONFIG` is set, `loadFromFile()` opens that path and
   `Properties.load()`s it **into the same `Properties` object** already populated from the
   classpath file — it's a merge/override, not a replacement. An override file only needs
   to contain the keys you want to change. Missing file at that path → `System.exit(3)`.
   Wired up in `scripts/start-service.sh` / `README.md`: `-DIAM_MODE=$IAM_MODE -DIAM_CONFIG=$IAM_CONFIG`.
   (The `exec-maven-plugin`/`appassembler` block in `pom.xml` also sets
   `-DIAM_CONFIG=config_override/useradministration.PROD.properties` for the generated
   daemon — note the filename there says `useradministration`, not `useradminwebapp`;
   that path/file doesn't exist in this checkout, so treat it as an unverified example to
   check against the actual deploy environment rather than a guaranteed-working default.)

## Properties the app actually reads

Grepping every `.getProperty(...)` call site (`SessionUserAdminDao`, `UASProxyController`,
`UAWAController`, `HealthController`, `CookieManager`, `ServerRunner`) gives the real
required set — everything else in the shipped `.properties` files is unused by this app's
own code:

- `applicationid` — required; `SessionUserAdminDao` throws `RuntimeException("Missing configuration property: applicationid")` if blank after `.trim()`.
- `securitytokenservice`, `logonservice`, `myuri`, `myapp`, `useradminservice`, `standalone`, `sslverification` — read unconditionally.
- `applicationname` — `HealthController`.
- `cookiedomain` — `CookieManager`'s static initializer; if blank, it derives a domain from `myuri`'s host instead (see the `if(cookiedomain==null || cookiedomain.isEmpty())` branch there).
- `statisticsservice`, `crmservice` — read with null/empty fallbacks (`UASProxyController`, `UAWAController` fall back to `baseUrl` if unset).
- `userstateservice`, `userstateservice.accesstoken` — `UASProxyController`, no required-ness check.

`applicationsecret` and `DEFCON` are present in every shipped properties file but are
**never** read via `getProperty(...)` anywhere in this repo — they're consumed (if at all)
by the whydah-sso client library internally, not by UAWA's own code. Don't assume adding a
new consumer of `applicationsecret` here is safe without checking the lib.

## The "~5% chance reload" hack is dead code

```java
public AppConfig() {
    if (rand.nextInt(100)>95 || properties==null) {  // reload properties on 5% of the calls or if not loaded
        ...
    }
}
```

This lives in `AppConfig`'s no-arg constructor (and is duplicated, equally pointlessly, in
the static initializer). **Nothing in the repo ever calls `new AppConfig()`** — grep confirms
it. Every real call site uses the *static* method `AppConfig.readProperties()` directly,
which has **no caching at all**: it always re-does the classpath load and, if `IAM_CONFIG` is
set, re-reads and re-parses that override file from disk, on every single invocation.

Practical effect:
- `SessionUserAdminDao` (an enum singleton) calls `AppConfig.readProperties()` exactly once,
  in its private constructor, and keeps the result in an instance field — so that one path
  is effectively cached, but only because of the enum-singleton pattern, not because of
  AppConfig's own caching logic.
- `UASProxyController`, `UAWAController`, `HealthController`, `CookieManager`'s static init,
  `ServerRunner`, and `WhydahUAWAServiceClient`'s constructor all call
  `AppConfig.readProperties()` fresh, per call — so on a live PROD instance, routine admin
  UI requests (stats lookups, CRM lookups) reread and reparse the classpath properties file
  (plus the `IAM_CONFIG` override file, if configured) from disk on every request.

If you're debugging "config change didn't take effect" vs. "config change took effect
immediately without a restart," this is why: it depends entirely on which call path you're
looking at, not on any deliberate hot-reload feature. If you're adding a new config
consumer, decide explicitly whether you want fresh-every-call (`AppConfig.readProperties()`)
or load-once (cache it yourself, the way `SessionUserAdminDao` does) — the instance
`getProperty()`/5%-reload path is not a real third option, since it's never invoked.
