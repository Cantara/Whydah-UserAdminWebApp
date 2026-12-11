---
name: uawa-windows-service-packaging
description: Explains how the pom.xml-driven appassembler-maven-plugin + maven-assembly-plugin combo builds the Windows-service distribution zip (jsw daemon, etc/wrapper.conf, config_examples), why the baked-in -DIAM_CONFIG override file and the whole config_override/ directory never actually ship, and the second, disconnected src/main/service/ (winservice.xml) packaging path with its stale wrapper.conf. Use this when touching the appassembler-maven-plugin block, src/main/assembly/*.xml, src/main/service/, or debugging why a built/unzipped distribution won't start or install as a Windows service.
---

# UAWA Windows service packaging (jsw / appassembler / assembly zip)

Verified by actually running the build in this checkout (`mvn org.codehaus.mojo:appassembler-maven-plugin:2.1.0:generate-daemons` and then a full `mvn package -DskipTests`) and inspecting `target/` and the resulting zip — not just read off the pom.

## Two independent, unrelated packaging mechanisms live in this repo

Don't conflate them — they use different directory names and nothing wires them together:

1. **`pom.xml`'s `appassembler-maven-plugin` (generator) + `maven-assembly-plugin`
   (zipper)** — this is the live, build-bound path. `mvn package` actually produces
   `target/<finalName>.zip` from it.
2. **`src/main/service/`** (`update.bat`, `bin/wrapper.exe`, `bin/wget.exe`,
   `conf/wrapper.conf`, `lib/wrapper.dll`) plus **`src/main/assembly/winservice.xml`**
   — a hand-maintained, Tanuki-JSW-native-binaries packaging. `winservice.xml` is
   **not referenced by any `<execution>` in `pom.xml`** (grep confirms — only
   `assembly.xml` is bound, to the `assemble-zip` execution). Nothing in CI, scripts,
   or README invokes it either. It's dead unless someone runs
   `mvn assembly:single -Dassembly.descriptor=src/main/assembly/winservice.xml` by hand.
   Its `conf/wrapper.conf` is also stale: `wrapper.app.parameter.1=net.whydah.iam.service.ServerRunner`
   and `wrapper.java.classpath.2=../UserAdministration-1.0-SNAPSHOT.jar` — that package
   and jar name predate the current `net.whydah.identity.ServerRunner` / `UserAdminWebApp`
   artifact. Don't "fix" a Windows-service problem by editing this file; it isn't in the
   path that actually builds.

## What `appassembler-maven-plugin` actually generates (`pom.xml` ~292-367)

`daemon.id = ${project.name}` = `UserAdminWebApp` (the `<name>` in `pom.xml`), one
platform (`jsw`), one included JSW distro (`windows-x86-64`). Running the
`generate-daemons` goal produces `target/jsw/UserAdminWebApp/`:

```
target/jsw/UserAdminWebApp/
├── bin/
│   ├── UserAdminWebApp          # Unix JSW shell launcher — generated unconditionally
│   ├── UserAdminWebApp.bat      # Windows launcher (looks for wrapper.conf under ../etc/)
│   └── wrapper-windows-x86-64.exe
├── etc/
│   └── wrapper.conf             # NOT "conf/" — see gotcha below
└── lib/                         # 118 flat dependency jars + the shaded app jar
```

**Gotcha 1 — the config dir is `etc/`, not `conf/`.** The `<configuration>` block only
sets `configuration.directory.in.classpath.first=config_override`,
`set.default.REPO_DIR=lib`, and the three `wrapper.ntservice.*`/`wrapper.console.title`
properties — it never sets `wrapper.conf.default` or the layout dir, so the jsw generator
uses its own default, `etc/`. `src/main/service/conf/wrapper.conf` (mechanism 2 above)
uses `conf/` — a different convention from a different tool invocation. If you're told
"edit the wrapper.conf" without a path, ask which one; they're not interchangeable and one
of them isn't even wired into the build.

**Gotcha 2 — `bin/UserAdminWebApp` (the extensionless Unix script) is generated even
though only `windows-x86-64` is in `<includes>`.** It's part of every jsw daemon
regardless of platform list. It looks for `wrapper-$DIST_OS-$DIST_ARCH-64` (e.g.
`wrapper-linux-x86-64`) next to it — which is never bundled, since only the Windows exe is
included. Running it on Linux/macOS fails with "Unable to find the wrapper binary"; it's
not a cross-platform launcher, just dead weight that ships in every zip alongside the
`.bat`.

**Gotcha 3 — the Windows service's displayed description is garbage, not a bug you
introduced.** The `<generatorConfiguration>` sets `wrapper.ntservice.name`,
`wrapper.ntservice.displayname`, and `wrapper.console.title` to `${service.name}`
(`Whydah-UserAdminWebapp`), but never sets `wrapper.ntservice.description`. The jsw
generator defaults that to `${project.description}`. `UserAdminWebApp`'s own `pom.xml`
has no `<description>`, so Maven falls back to the **parent POM's** description
(`no.cantara.emi:parent:8`) — which is a paragraph about parent-POM philosophy
("The responsibility of the parent pom is to avoid duplication of configuration...").
Confirmed by generating the daemon and reading the resulting `etc/wrapper.conf`: that
exact parent-pom text is what ends up in `wrapper.ntservice.description`, i.e. what
`services.msc`/`sc qc` would show for this service on a real Windows box. Fix by adding a
real `<description>` to `UserAdminWebApp`'s own `pom.xml` (inherited description is used
as-is, no override exists for it in the generator config).

## `-DIAM_MODE` / `-DIAM_CONFIG` baking (`jvmSettings.extraArguments`, pom.xml ~343-353)

```xml
<extraArgument>-DIAM_MODE=PROD</extraArgument>
<extraArgument>-DIAM_CONFIG=config_override/useradministration.PROD.properties</extraArgument>
```

These land verbatim as `wrapper.java.additional.3`/`.4` in the generated `etc/wrapper.conf`
— there's no templating or path resolution, the string is just copied in. Two compounding
problems, confirmed by building the real zip:

- **The directory never ships.** `src/main/assembly/assembly.xml` has a `fileSet` mapping
  `src/main/assembly/config_override` → `/config_override`, but that source directory is
  **empty in this checkout** (no files, not even a placeholder). `maven-assembly-plugin`
  silently drops empty-source filesets — it does not even create the directory entry.
  Unzipping the real, built `UserAdminWebApp-<version>.zip` and listing it confirms there
  is **no `config_override/` anywhere in the archive** — only `bin/`, `etc/`,
  `config_examples/`, and `lib/`.
- **The filename is wrong anyway.** Even if you create `config_override/` by hand after
  unzipping, the baked-in arg looks for `useradministration.PROD.properties`, but every
  shipped properties file (and everything under `config_examples/`, sourced from
  `src/main/resources/*.properties`) is named `useradminwebapp.*.properties` — see
  `uawa-config-properties-and-iam-mode` for how `AppConfig.loadFromFile()` treats a missing
  `IAM_CONFIG` path (`System.exit(3)`, no stack trace).

Net effect: starting the Windows service from the zip exactly as built will hit that
`System.exit(3)` immediately, because the `-DIAM_CONFIG` path it was launched with cannot
exist until someone manually creates `config_override/` next to `etc/`/`bin/`/`lib/` and
drops in a correctly-named properties file. This isn't a theoretical config question (that's
the sibling skill's territory) — it's that the **packaging step itself** produces a zip
that references a directory the packaging step never populates.

`config_examples/` (for comparison) *does* ship, but only with the four
`useradminwebapp.{DEV,TEST,TEST_LOCALHOST,PROD}.properties` pulled from
`src/main/resources/*.properties`; the `dist/config` and
`config_override/logback.xml` filesets in `assembly.xml` are no-ops for the same
empty/missing-source-directory reason.

## Zip naming and size, for anyone scripting a deploy

- `maven-assembly-plugin`'s execution sets `appendAssemblyId=false`, so the output is
  **not** `UserAdminWebApp-zip.zip` — but it's also not plain `UserAdminWebApp.zip`. With
  no `<finalName>` override, Maven uses `${project.build.finalName}`, which defaults to
  `${artifactId}-${version}`, so the real artifact is
  `target/UserAdminWebApp-<version>.zip` (e.g. `UserAdminWebApp-2.31.23-SNAPSHOT.zip`).
  If a deploy script hardcodes `UserAdminWebApp.zip`, it will miss the real file.
- The zip is large (~75MB+ in a real build): `maven-shade-plugin` already produces a fat
  `lib/UserAdminWebApp-<version>.jar` with every dependency merged in, but
  `appassembler-maven-plugin`'s `repositoryLayout=flat` + `set.default.REPO_DIR=lib` *also*
  copies all ~118 individual dependency jars into the same `lib/` directory and lists them
  all, one per line, as `wrapper.java.classpath.N` entries in `etc/wrapper.conf` ahead of
  the shaded jar. Both the fat jar and its unpacked dependencies ship side by side — if
  you're trying to shrink the distribution, that duplication is where the bulk is, not the
  JSW binaries.
