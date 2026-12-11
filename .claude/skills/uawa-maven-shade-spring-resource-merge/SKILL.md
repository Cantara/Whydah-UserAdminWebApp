---
name: uawa-maven-shade-spring-resource-merge
description: Explains why pom.xml's maven-shade-plugin execution carries AppendingTransformer entries for META-INF/spring.schemas, META-INF/spring.handlers and META-INF/spring.tooling alongside ServicesResourceTransformer, and what breaks (Spring XML namespace resolution in mvc-config.xml) if a new Spring module is added without checking them. Use when editing the maven-shade-plugin block in pom.xml, adding a new org.springframework* dependency, seeing "Unable to locate Spring NamespaceHandler" or XSD-resolution failures only in the packaged/shaded jar (works fine running from the IDE/exec-maven-plugin), or auditing why the fat-jar's Spring XML config silently misbehaves.
---

# Shade-plugin Spring resource merging

## Where this lives

`pom.xml`, the `maven-shade-plugin` execution (`phase=package`, `goal=shade`), around
lines 259-290:

```xml
<transformers>
    <transformer implementation="org.apache.maven.plugins.shade.resource.ServicesResourceTransformer" />
    <transformer implementation="org.apache.maven.plugins.shade.resource.ComponentsXmlResourceTransformer" />
    <transformer implementation="org.apache.maven.plugins.shade.resource.AppendingTransformer">
        <resource>META-INF/spring.schemas</resource>
    </transformer>
    <transformer implementation="org.apache.maven.plugins.shade.resource.AppendingTransformer">
        <resource>META-INF/spring.handlers</resource>
    </transformer>
    <transformer implementation="org.apache.maven.plugins.shade.resource.AppendingTransformer">
        <resource>META-INF/spring.tooling</resource>
    </transformer>
</transformers>
```

Other UAWA skills (`uawa-config-properties-and-iam-mode`, etc.) and the broader
`cantara-whydah` / `whydah-*` skills describe this app's behavior and the Spring
dependencies it pulls in. None of them cover the packaging layer — this skill is about
what happens when those Spring jars get merged into one fat jar by `maven-shade-plugin`,
which is a build-system concern, not an app-behavior one.

## Why it's needed: this app is Spring-XML-configured, not just annotation-based

`src/main/java/net/whydah/identity/ServerRunner.java` wires up the web app manually with
embedded Jetty and a plain `DispatcherServlet`:

```java
DispatcherServlet dispatcherServlet = new DispatcherServlet();
dispatcherServlet.setContextConfigLocation("classpath:webapp/web/mvc-config.xml");
```

That file, `src/main/resources/webapp/web/mvc-config.xml`, uses namespace-prefixed
elements from two different Spring namespaces:

```xml
<context:component-scan base-package="net.whydah.identity" />
<mvc:default-servlet-handler .../>
<mvc:resources mapping="/images/**" .../>
<mvc:annotation-driven />
```

To parse `context:` and `mvc:` elements, Spring's XML bean definition reader looks up
the namespace URI (e.g. `http://www.springframework.org/schema/mvc`) in
`META-INF/spring.handlers` on the classpath to find the `NamespaceHandler` class, and
resolves the XSD referenced in `xsi:schemaLocation` via `META-INF/spring.schemas`.
**Each Spring module jar ships its own small properties file at those exact paths** —
`spring-beans` has entries for the `beans` namespace, `spring-context` for `context`,
`spring-webmvc` for `mvc`, `spring-context-support` for its own namespace, etc. None of
them is a superset of another.

## The actual failure mode this guards against

`maven-shade-plugin`'s default behavior when multiple input jars have a resource at the
*same path* is "last one processed wins, the rest are silently dropped" — unless a
transformer says otherwise. `spring.handlers` / `spring.schemas` / `spring.tooling` live
under `META-INF/` but are **not** `META-INF/services/*` entries, so
`ServicesResourceTransformer` (which only merges service-loader files) does not touch
them. Without the three `AppendingTransformer` entries, the shaded jar would end up with
exactly one Spring module's `spring.handlers` (whichever jar shade processed last) and
silently lose the mappings from every other Spring module.

Concretely, if `mvc-config.xml`'s `mvc:` namespace mapping got dropped this way, startup
of the shaded jar (`ServerRunner` constructing the `DispatcherServlet`) fails with
something like `Unable to locate Spring NamespaceHandler for XML schema namespace
[http://www.springframework.org/schema/mvc]` — while running the same code unshaded
(e.g. via the `exec-maven-plugin` `java` goal also configured in this pom, which runs
off the normal multi-jar classpath) works fine, because on a real classpath every jar's
`spring.handlers` is visible side by side; it's only the shaded single-jar merge that can
collapse them. This is why the bug only shows up in the packaged artifact, never in local
dev runs — don't trust "it works when I run it locally" as proof the shade config is fine.

`ComponentsXmlResourceTransformer` (also in the list) is the analogous merge for Spring's
older `META-INF/spring.components` classpath component index — same class of problem,
different filename, kept for the same reason.

## What to add when a new Spring module shows up

If a new `org.springframework*` dependency is added (e.g. `spring-tx`, `spring-aop`,
`spring-security-config`) and `mvc-config.xml` (or any future Spring XML file) starts
using that module's namespace:

- **You usually don't need a new transformer entry.** The three `AppendingTransformer`
  blocks are keyed on the fixed filenames (`META-INF/spring.schemas`,
  `META-INF/spring.handlers`, `META-INF/spring.tooling`), not on a specific jar — they
  already concatenate that path's content from *every* jar on the classpath, so a new
  Spring module's own `spring.handlers` contribution gets appended in automatically.
- **Do check** that the new module actually ships a classic `META-INF/spring.handlers`
  (most `spring-*` artifacts still do) rather than relying purely on
  `META-INF/spring.factories`-style auto-registration or programmatic
  `NamespaceHandlerResolver` setup — if it uses neither pattern, there's nothing for
  `AppendingTransformer` to merge and a different fix would be needed.
- This repo's own `src/main/resources` defines none of these three files itself (there's
  no `META-INF/spring.schemas`/`spring.handlers`/`spring.tooling` under `src/`) — every
  entry in the shaded jar's merged files comes from dependency jars. So if XML namespace
  resolution breaks, the fix is always in the `pom.xml` transformer list, never in
  anything under this repo's own `src/main/resources`.

## Quick verification after touching this config

```bash
mvn package
unzip -p target/UserAdminWebApp-*.jar META-INF/spring.handlers
```

A healthy merge shows multiple `http\://www.springframework.org/schema/...=...` lines —
one block per contributing Spring module (beans, context, mvc, context-support, …). If
it shows entries from only a single module, an `AppendingTransformer` is missing,
misconfigured, or the artifact filtering (`<artifactSet><excludes>`) accidentally dropped
a Spring jar before the transformers ran.
