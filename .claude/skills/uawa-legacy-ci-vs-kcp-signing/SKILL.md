---
name: uawa-legacy-ci-vs-kcp-signing
description: Explains why this repo has both a dead `.travis.yml` (Java 8 / zulu-8, last touched 2019-05-01, predates the repo's Java 21 migration) and a live `.github/workflows/sign-kcp.yml` (added 2026-07-14, auto-signs `knowledge.yaml` on push to master/main) sitting side by side in the repo root, and that the README's actual build badge points at an external Jenkins job, not either of them. Use this when asked to fix, modernize, remove, or explain CI config in UserAdminWebApp, when `.travis.yml` shows up in a cleanup/lint pass, or when editing `knowledge.yaml` and wondering what re-signs it.
---

# Legacy Travis config vs. the live KCP-signing workflow

This repo's root has two CI-looking files that are easy to confuse. They are unrelated and only
one of them does anything today.

## `.travis.yml` is dead weight

- `git log --follow -- .travis.yml` shows the last real change was **2019-05-01** ("patching
  dependencies"). Nothing has touched it since.
- It targets `dist: trusty`, installs **zulu-8** (Java 8) from the Azul apt repo
  (`repos.azulsystems.com`), sets `JAVA_HOME=/usr/lib/jvm/zulu-8-amd64`, and runs
  `mvn clean test -Dcheckstyle.skip=true`.
- `pom.xml` now pins `maven.compiler.source`/`target`/`release` to **21** (lines ~22-24). A Java 8
  toolchain cannot compile this codebase as it stands today — this file is not just unused, it is
  no longer even capable of building the project if something did trigger it.
- `README.md`'s only build badge is
  `![Build Status](https://jenkins.cantara.no/buildStatus/icon?job=Whydah-UserAdminWebApp)` — an
  **external Jenkins job**, not Travis. There is no Travis badge anywhere in the repo, and no
  Travis webhook config to find here (webhooks live on travis-ci.com's side, not in-repo), so
  there's no in-repo evidence anything still calls into Travis for this project.
- **Conclusion: `.travis.yml` is vestigial and safe to delete.** Deleting it cannot break the real
  build gate, because the real build gate (Jenkins) isn't driven by it and never was in any
  config visible in this repo — Jenkins job definitions live on the Jenkins server, not here.

## `.github/workflows/sign-kcp.yml` is live, but it's not a build/test gate

```yaml
on:
  push:
    branches: [main, master]
    paths: [knowledge.yaml]
  workflow_dispatch:

jobs:
  sign:
    uses: Cantara/.github/.github/workflows/sign-kcp.yml@main
    secrets: inherit
```

- Added 2026-07-14 (commit `55f4cad`, "chore(ci): add org sign-kcp caller workflow"). It's a thin
  caller into the org-wide reusable workflow at `Cantara/.github/.github/workflows/sign-kcp.yml`.
- It only fires when `knowledge.yaml` changes on a push to `main` or `master` (or via manual
  `workflow_dispatch`). It does **not** run on PRs, does **not** run `mvn`, and does **not** test
  anything — its only job is to re-sign the KCP manifest.
- `knowledge.yaml` declares `signing: {scheme: ed25519, scope: this-manifest, public_key: ...}`
  and points `signature:` at `knowledge.yaml.sig` in this same repo, published at
  `raw.githubusercontent.com/.../master/knowledge.yaml.sig`. That `.sig` file is the output this
  workflow (re)generates — **don't hand-edit `knowledge.yaml.sig`**; if you edit `knowledge.yaml`
  and push to master, this workflow overwrites the signature for you. If you need a new signature
  without waiting for a push (e.g. checking locally), use `workflow_dispatch`, not a manual sign.

## The upshot: there is no GitHub Actions test/build workflow in this repo at all

Neither of the two root-level CI files runs `mvn test` as a real gate today — `.travis.yml` is
disconnected and targets the wrong JDK, and `sign-kcp.yml` only touches the KCP manifest. If
you're asked "what runs CI for UserAdminWebApp," the honest answer is: an external Jenkins job
(`jenkins.cantara.no`, job `Whydah-UserAdminWebApp`) whose definition isn't checked into this
repo at all, plus the narrow KCP-signing Action above. Don't assume adding/changing
`.github/workflows/*.yml` here changes what tests gate a merge — it won't, unless you also talk to
whoever owns that Jenkins job.
