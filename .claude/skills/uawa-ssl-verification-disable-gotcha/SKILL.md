---
name: uawa-ssl-verification-disable-gotcha
description: Explains how the `sslverification=disabled` property in UserAdminWebApp's `useradminwebapp.*.properties` files reaches `SSLTool.disableCertificateValidation()` in `ServerRunner.main()`, which installs a trust-all `X509TrustManager` and an all-accepting `HostnameVerifier` as the JVM's *default* SSL socket factory/hostname verifier — disabling TLS certificate validation for the whole process, every outbound HTTPS connection, not just one. Use this when touching `ServerRunner.java`, `SSLTool.java`, any `useradminwebapp.*.properties` file, the `sslverification` property, or `IAM_CONFIG`/`IAM_MODE` config wiring, or when reviewing/asking whether a DEV-only setting could leak into a PROD deploy.
---

# `sslverification=disabled` → process-wide TLS bypass

## The wiring, end to end

1. `ServerRunner.main()` (`src/main/java/net/whydah/identity/ServerRunner.java`, lines 40-46) runs this **before** the server even starts:
   ```java
   Properties properties = AppConfig.readProperties();
   if ("disabled".equalsIgnoreCase(properties.getProperty("sslverification"))) {
       SSLTool.disableCertificateValidation();
   }
   ```
2. `AppConfig.readProperties()` (`src/main/java/net/whydah/identity/admin/config/AppConfig.java`, lines 24-32) picks the properties file by `IAM_MODE` env var / system property (`useradminwebapp.<MODE>.properties`, loaded from the classpath by `loadFromClasspath`, lines 61-74), then optionally layers a file named by the `IAM_CONFIG` system property on top (`loadFromFile`, lines 82-93) — so an external config file can also set or override `sslverification`.
3. `SSLTool.disableCertificateValidation()` (`src/main/java/net/whydah/identity/admin/config/SSLTool.java`, lines 20-52) does this, unconditionally, with no scoping:
   ```java
   HttpsURLConnection.setDefaultSSLSocketFactory(sc.getSocketFactory());
   HttpsURLConnection.setDefaultHostnameVerifier(hv);
   ```
   These are **static, process-global defaults** on `javax.net.ssl.HttpsURLConnection`. Once called, every `HttpsURLConnection` created anywhere in the JVM afterward — any outbound call this app makes to STS, UserAdminService, the reporter/statistics service, CRM service, Slack notifications, anything — skips certificate chain validation and hostname matching. It is not "disable SSL verification for this one client/connection"; it is "disable SSL verification for this JVM."
   - The trust manager's `checkServerTrusted`/`checkClientTrusted` are no-ops (lines 30-34): any certificate, expired, self-signed, wrong CN, wrong issuer, is accepted.
   - The hostname verifier (lines 38-42) always returns `true`: a cert for `evil.example.com` is accepted on a connection to `sso.whydah.net`.
   - The `catch (Exception e) {}` at line 50 is silent — if installing the trust-all context ever failed, you'd get the normal validating behavior back with zero log signal either way.

## Why this is a live footgun, not a hypothetical

This isn't a "what if someone sets it wrong" scenario — check the shipped property files in `src/main/resources/`:

| File | `sslverification` |
|---|---|
| `useradminwebapp.DEV.properties` | `disabled` |
| `useradminwebapp.TEST.properties` | `disabled` |
| `useradminwebapp.TEST_LOCALHOST.properties` | `disabled` |
| `useradminwebapp.PROD.properties` | **`disabled`** |

`useradminwebapp.PROD.properties` (line 10) ships with `sslverification=disabled` sitting next to `myuri=https://sso.whydah.net/useradmin/` and real production URLs. The comment above the check in `ServerRunner.main()` — `// Property-overwrite of SSL verification to support weak ssl certificates` — tells you why it was added (some upstream Whydah service had a weak/self-signed cert at some point), but as committed, **the PROD config itself carries the DEV-era workaround**, not just a risk of it leaking there from another file.

## What to check / do

- Before treating any environment as having real TLS protection, grep the effective properties (classpath file for that `IAM_MODE`, plus whatever file `IAM_CONFIG` points at — `IAM_CONFIG` wins, via `loadFromFile`) for `sslverification`. `AppConfig.logProperties()` (lines 76-81) logs every property including this one at startup, including its value — check the boot log, not just the file on disk, since `IAM_CONFIG` can change it without a file diff anyone notices.
- If asked to "fix the weak cert issue" without disabling validation JVM-wide: don't reach for `SSLTool.disableCertificateValidation()` again anywhere. Scope any trust relaxation to the specific `HttpsURLConnection`/`HttpClient`/`SSLContext` instance that talks to that one weak-cert endpoint — never `HttpsURLConnection.setDefault*`.
- If you see `sslverification=disabled` in a PROD-pathed properties file during review, that is the bug to flag, not a false positive — it's already there, committed, in this repo's `PROD.properties`.
- `src/test/java/net/whydah/identity/admin/usertoken/UserStressTest.java` also calls a `SSLTool.disableCertificateValidation()` — but note it imports a *different* class, `net.whydah.sso.util.SSLTool` (from the SDK dependency, not this repo's `net.whydah.identity.admin.config.SSLTool`). Same pattern, different class — don't conflate the two when tracing a bug or a fix.
