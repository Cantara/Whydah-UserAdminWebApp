---
name: uawa-hybrid-jersey-spring-dispatch
description: Explains why UASProxyController, UAWAController, and HealthController annotate handler methods with both JAX-RS (@GET/@Produces) and Spring MVC (@Controller/@RequestMapping) at once — the JAX-RS annotations are inert for routing since Spring MVC's DispatcherServlet does all the dispatch, but the javax.ws.rs runtime is still live because SessionUserAdminDao's enum-singleton constructor calls UriBuilder.fromUri(...), which is why ServerRunner pins RuntimeDelegate.setInstance(...) explicitly. Use before removing, "cleaning up", or explaining the javax.ws.rs annotations/imports in these controllers or the RuntimeDelegate wiring in ServerRunner, and before adding a JAX-RS-style endpoint expecting Jersey (not Spring) to route it.
---

# Hybrid JAX-RS/Spring MVC annotations in UAWA's controllers

## What's actually on these methods

`UASProxyController` (`src/main/java/net/whydah/identity/admin/UASProxyController.java`) is
`@Controller` with a class-level Spring `@RequestMapping("/{apptokenid}/{usertokenid}")` (line 82-84).
Nearly every handler then carries **both** a JAX-RS method annotation and a Spring one, e.g.
`findUsers` (line 137-139):

```java
@GET
@Produces(MediaType.APPLICATION_JSON + ";charset=utf-8")
@RequestMapping(value = "/users/find/{query}", method = RequestMethod.GET)
public String findUsers(...)
```

Same shape for `createUserIdentity` (`@POST` + `method = RequestMethod.POST`),
`updateUserIdentity` (`@PUT` + `RequestMethod.PUT`), `deleteUser` (`@DELETE` +
`RequestMethod.DELETE`), etc. `UAWAController` and `HealthController` only add the JAX-RS
`@Produces` (no `@GET`), e.g. `UAWAController.myapp()` (line 31-33):

```java
@Produces(MediaType.TEXT_HTML + ";charset=utf-8")
@RequestMapping("/")
public String myapp(...)
```

## Why it works: Spring MVC is the only thing actually dispatching

`src/main/resources/webapp/web/mvc-config.xml` wires `<context:component-scan
base-package="net.whydah.identity"/>` and `<mvc:annotation-driven/>` — standard Spring MVC
`RequestMappingHandlerMapping`. `ServerRunner`'s constructor (lines 80-83) registers exactly one
servlet, a `DispatcherServlet` pointed at that config, under `ServletContextHandler` — **no**
JAX-RS `ServletContainer` is ever registered. There is no `@Path` annotation anywhere in this
repo (JAX-RS resources are addressed by `@Path`; without it Jersey has no resource to route to
even if it were wired in). So:

- The JAX-RS `@GET`/`@POST`/`@PUT`/`@DELETE` are always redundant with an explicit Spring
  `method = RequestMethod.*` on the same `@RequestMapping` — Spring never reads the JAX-RS
  annotation to decide HTTP method matching.
- The JAX-RS `@Produces` does nothing either: Spring MVC doesn't consult `javax.ws.rs.Produces`
  for content negotiation. The real content type is set by hand — see
  `UASProxyController.handleResponse()` (line 300-334), which calls
  `response.setContentType(CONTENTTYPE_JSON_UTF8)` before returning the view name `"json"`.
  That view name resolves via the `FreeMarkerViewResolver` bean (`mvc-config.xml`, suffix
  `.ftl`) to a template, not through anything JAX-RS.

So on these three controllers, the `javax.ws.rs` annotations are leftover decoration from what
reads like an earlier Jersey-resource version of this class — safe to ignore when tracing how a
request is actually routed, and safe to delete from a *routing* point of view. **Don't** read
their presence as evidence that Jersey is in the request path here.

## Why the JAX-RS runtime is still wired up anyway

`ServerRunner`'s constructor does this immediately after creating the `DispatcherServlet`
(lines 85-86):

```java
RuntimeDelegate.setInstance(new
        com.sun.jersey.server.impl.provider.RuntimeDelegateImpl());
```

This isn't needed for the dead annotations above — it's needed because `javax.ws.rs.core.UriBuilder`
is genuinely exercised elsewhere, at class-init time, in a place that has nothing to do with
Spring: `SessionUserAdminDao` (`src/main/java/net/whydah/identity/admin/dao/SessionUserAdminDao.java`)
is an enum singleton (`instance`), and its private constructor (line 49) calls:

```java
this.tokenServiceUri = UriBuilder.fromUri(properties.getProperty("securitytokenservice")).build();
```

`UriBuilder.fromUri(...)` is a static factory on an abstract JAX-RS class; under the hood it calls
`RuntimeDelegate.getInstance().createUriBuilder()`. Without an explicit `setInstance(...)`, JAX-RS
falls back to its own lookup (system property, then `META-INF/services/javax.ws.rs.ext.RuntimeDelegate`
on the classpath). `pom.xml` gives that lookup more than one thing to possibly find: it declares
`com.sun.jersey:jersey-bundle`, `jersey-client`, and `jersey-multipart`, all pinned to
`${jersey.version}` = `1.19.4` (the `javax.ws.rs` generation), **alongside** a separate
`org.glassfish.jersey.core:jersey-client:3.1.11` (a different, `jakarta.ws.rs`-generation Jersey,
added for some other client need) — i.e. two different Jersey major generations coexist on this
app's classpath. `ServerRunner` doesn't leave which `RuntimeDelegate` wins to classpath-order luck;
it pins the `com.sun.jersey` 1.19.4 implementation explicitly, before `server.start()` is called in
`main()` and therefore before Spring can construct any bean that might be the first thing to touch
`SessionUserAdminDao.instance`.

## What breaks if this "cleanup" happens

If someone removes the `RuntimeDelegate.setInstance(...)` call from `ServerRunner` on the reasoning
that "this app uses Spring MVC, the JAX-RS annotations on the controllers are unused, so the Jersey
wiring must be unused too" — the controllers' routing keeps working (Spring doesn't need it), but
the **first** reference to `SessionUserAdminDao.instance` anywhere in the app (and essentially every
request touches it — `UAWAController.myapp()` reads `SessionUserAdminDao.instance.STANDALONE` on
line 35) runs the enum's static initializer, which now calls `UriBuilder.fromUri(...)` with no
pinned `RuntimeDelegate` and has to fall back to classpath auto-discovery across the two coexisting
Jersey generations described above. If that fallback resolves the wrong/no provider, the enum
constructor throws, and **a Java enum singleton that fails to initialize stays failed for the life
of the JVM** — every later reference to `SessionUserAdminDao.instance` throws
`NoClassDefFoundError`/`ExceptionInInitializerError`, which takes down every controller, not just
one endpoint, since all of `UASProxyController`, `UAWAController`, and `HealthController` depend on
it. (This failure mode is inferred from how JAX-RS 1.x's `UriBuilder`/`RuntimeDelegate` and Java enum
singleton initialization behave — it has not been reproduced by actually deleting the line and
running the app.)

## Practical guidance

- Don't "fix" the mixed annotations on `UASProxyController`/`UAWAController`/`HealthController` by
  deleting the `javax.ws.rs` imports/annotations as a drive-by cleanup in an unrelated PR — it's
  safe on its own, but review it separately from any change near `ServerRunner` or
  `SessionUserAdminDao`, since the two live in different files and look unrelated at a glance.
- If you do touch `ServerRunner`'s constructor, keep `RuntimeDelegate.setInstance(...)` ahead of
  `server.start()` — that ordering, not just the call's existence, is what guarantees it runs before
  `SessionUserAdminDao.instance` gets touched for the first time.
- Adding a new JAX-RS-style endpoint (`@Path`, relying on `@GET`/`@Produces` for routing) to one of
  these controllers will silently do nothing: there is no `ServletContainer`/Jersey servlet
  registered anywhere in `ServerRunner` to route it. New endpoints need a Spring `@RequestMapping`
  with an explicit `method =`, following the existing pattern.
