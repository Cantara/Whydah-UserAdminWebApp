---
name: uawa-application-update-logo-side-effect
description: Explains the hidden logo-refresh call that updateApplicationSpecification (UASProxyController.java:712) fires at SSOLoginWebApp's /updatelogo/{apptokenid}/{applicationId} after a successful application update, why its result can never reach the HTTP caller or fail the request, and why a down/slow SSOLoginWebApp means a stale application logo with zero visible error. Use when touching UASProxyController's application PUT endpoint, debugging "logo didn't update after I changed the application" reports, or writing/reviewing any similar post-update side-effect call in this controller.
---

# Application update's silent logo-refresh side effect

## Where it is

`UASProxyController.updateApplicationSpecification` (`src/main/java/net/whydah/identity/admin/UASProxyController.java:712-754`), the `PUT /application/{applicationId}/` endpoint.

```java
String cmd_result = cmd.execute();                      // CommandUpdateApplication
String res = handleResponse(response, model, cmd_result, cmd.getResponseBodyAsByteArray(), cmd.getStatusCode());
if (cmd_result != null) {
    String update_logo_result = new BaseHttpGetHystrixCommand<String>(
            URI.create(SessionUserAdminDao.instance.SSO_SERVICE), null, apptokenid, "sso", 30000) {
        @Override
        protected String getTargetPath() {
            return "/updatelogo/" + apptokenid + "/" + applicationId;
        }
    }.execute();

    log.debug("update logos from SSO - result: " + update_logo_result);
}
return res;
```

`res` is computed from the UAS `CommandUpdateApplication` result alone, **before** the logo call even starts. The logo call's outcome is assigned to a local (`update_logo_result`), fed only to `log.debug(...)`, and then discarded. There is no `model.addAttribute`, no response header, no field on `res`, nothing — the caller (the UAWA frontend / whoever issued the PUT) has no way to know this second call happened, let alone whether it worked.

## Where the target URL comes from

`SessionUserAdminDao.instance.SSO_SERVICE` is set once at startup from the `logonservice` config property (`SessionUserAdminDao.java:57`, `properties.getProperty("logonservice")`). That same property backs `LOGIN_SERVICE`/`LOGOUT_SERVICE` too — it's **SSOLoginWebApp's base URL**, not UAS. So this one endpoint reaches out to a third service (SSOLoginWebApp) that the rest of `updateApplicationSpecification` never talks to.

## Why "fire-and-forget" is literally guaranteed here, not just a logging oversight

`BaseHttpGetHystrixCommand` (`net.whydah.sso.commands.baseclasses.BaseHttpGetHystrixCommand`, in the Whydah-Java-SDK dependency — see `getFallback()`/`doGetCommand()` in that class) is a `HystrixCommand<R>`:

- On a non-200 response, `dealWithFailedResponse(...)` returns `null` (the base implementation; not overridden by this anonymous subclass).
- On a thrown exception, timeout, or open circuit breaker, Hystrix calls `getFallback()`, which also just logs a warning and returns `null`.
- Either way, `.execute()` **never throws out to `updateApplicationSpecification`** — a down, slow (>30s, the hard-coded `hystrixExecutionTimeOut`), or erroring SSOLoginWebApp degrades to `update_logo_result == null` and a `log.debug` line, nothing else.

So this isn't a case where better exception handling would surface the failure — the SDK base class is specifically built to swallow it. The only ways to see a failure today are the WARN-level `onFailed`/`getFallback` logs inside the SDK itself, or `log.debug("update logos from SSO - result: " + update_logo_result)` printing `null` in this controller. Neither reaches the user or any monitoring that isn't tailing debug logs.

## The ordering that makes this a true side effect, not a gate

`if (cmd_result != null)` looks like a guard, but it's effectively redundant: `handleResponse` (`UASProxyController.java:300-329`) already `throw`s an `AppException` when `result` (i.e. `cmd_result`) is `null`, so execution never reaches the logo-update block on a failed UAS update anyway. In other words: the logo refresh always *attempts* to run whenever the application update itself succeeded, and its own success/failure is then invisible.

## Practical consequences / what to check when debugging

- **"I updated the application's logo but the UI still shows the old one"** — check whether `SessionUserAdminDao.instance.SSO_SERVICE` (the `logonservice` property for that environment) was reachable at the time, and grep UAWA's debug logs for `"update logos from SSO - result:"` around the timestamp of the update. A `null` result there means SSOLoginWebApp's `/updatelogo/{apptokenid}/{applicationId}` failed or timed out (30s) silently — the application-update API call itself will have returned 200 regardless.
- **Do not assume the PUT's 200/success response says anything about the logo.** It only reflects `CommandUpdateApplication`'s result against UAS.
- **If you need the caller to know the logo refresh failed**, you have to change this method: capture `update_logo_result == null` and fold it into `res`/`model` yourself — nothing upstream does this for you, and the Hystrix fallback design means you can't rely on an exception to tell you either.
- **Don't confuse this with the general UAS proxying behavior.** Every other method in this controller (`createApplicationSpecification`, `deleteApplicationSpecification`, `getApplications`, etc.) is a straight one-hop proxy to UAS via a `Command*` class and `handleResponse`. This is the only endpoint that fans out to a second backend (SSOLoginWebApp) as a side effect of a UAS write, and the only place in the file where a call's result is deliberately dropped on the floor rather than passed to `handleResponse`.
