---
name: uawa-angularjs-frontend-architecture
description: Describes the UserAdminWebApp AngularJS 1.x frontend — its single-module controller/service/directive layout, the service-as-mutable-model pattern, the no-package-manager vendoring of JS/CSS libs (including three bundled Bootstrap versions side by side, only one of which is actually wired up), and dead/orphaned controller files left in the source tree. Use this when making any change inside src/main/resources/js or src/main/resources/template, when adding or upgrading a vendored JS/CSS library under src/main/resources/js/lib or css/, or when deciding whether an existing controller file is actually live.
---

# UserAdminWebApp AngularJS frontend architecture

The UI is a single-page AngularJS 1.x app (`angular.module('UseradminApp', ...)`, defined in
`src/main/resources/js/UseradminApp.js`), rendered into one FreeMarker page,
`src/main/resources/webapp/web/useradmin.ftl`. That `.ftl` is the only place that decides which
`<script>`/`<link>` tags actually load — if a file isn't in its script list, it isn't live, no
matter how real it looks in `src/main/resources/js/`.

## Module layout

- **Routes** (`UseradminApp.js`, `$routeProvider`): `/user/` → `UserCtrl` +
  `template/usersearch.html`, `/application/` → `ApplicationCtrl` +
  `template/applicationsearch.html`, `/about/` → `AboutCtrl` + `template/about.html`,
  everything else redirects to `/user/`. Nav links in `useradmin.ftl` point to `#/user` and
  `#/application` (no trailing slash) even though the routes are declared with a trailing
  slash — this works today only because of `otherwise({redirectTo: '/user/'})`-style fallback
  behavior in ngRoute; don't assume `#/user` and `#/user/` are distinct states elsewhere.
- **Controllers actually wired in `useradmin.ftl`**: `MainCtrl`/`AboutCtrl`/`AddroleCtrl`
  (inline in `UseradminApp.js`), `UserCtrl.js`, `UserdetailCtrl.js`, `ApplicationCtrl.js`,
  `ApplicationdetailCtrl.js`, `RoleCtrl.js`.
- **Services**: `UserService.js` registers `Users`, `ApplicationService.js` registers
  `Applications`, `MessageService.js` registers `Messages`. `models.js` registers an
  `Application` *factory* (a constructor, see below) — don't confuse it with the `Applications`
  *service*.
- **Directives** live in `src/main/resources/js/directives/`: `triStateCheckbox`, `checkList`,
  `editTable`, `uaModal` (`modal.js`), `image` (`imageupload-directives.js`), `demoFileModel`,
  `appEditField`, `myTabs`/`myPane` (`mytabs.js`). `formDrctv.js` defines a `formDrctv` directive
  but is **not** in `useradmin.ftl`'s script list — dead like `ApplicationRoleCtrl.js` below.

## The "service holds the mutable model" pattern

`Users` and `Applications` are not thin `$http` wrappers — they *are* the page's state. Each
service keeps mutable fields like `this.list`, `this.user`, `this.selected`, `this.currentPage`,
`this.exporting`, `this.duplicatelist`, three separate `ngProgressFactory` progress-bar instances
(`uploadprogressbar`/`progressbar`/`exprogressbar`), and `this.theInterval` / `this.theUploadInterval`
handles for in-flight polling. Controllers bind the whole service onto `$scope` directly:

```js
// UserCtrl.js / ApplicationCtrl.js
$scope.users = Users;
$scope.applications = Applications;
```

Templates then read/write `users.list`, `users.selected`, etc. straight through to the
singleton service. There is no separate "view model" — if you need per-controller-instance
state that must reset on route change, it has to live on `$scope`, not on the service, or it
will leak across navigations (the services are singletons for the app's lifetime).

`UserService.js` defines `this.getRolesForCurrentUser` **twice** (once near the top, once under
the `// ROLES` section near the bottom) — the second definition silently wins. They're
currently identical, but if you edit one when fixing a bug, check the other.

## Two incompatible modal patterns coexist

1. **jQuery/Bootstrap modals driven from the controller**, used for the main data-entry forms:
   `UserCtrl.js` calls `$('#userdetail').modal('show')` / `$('#addrole').modal('show')` /
   `$('#userLog').modal('show')` etc. The matching markup — `<div id="userdetail" ...
   ng-controller="UserdetailCtrl">` and `<div id="addrole" ... ng-controller="RoleCtrl">` — is
   inlined directly inside `template/usersearch.html`, not loaded as a separate template. The
   modal's controller is wired via `ng-controller` on that inline `<div>`, so `UserdetailCtrl`
   and `RoleCtrl` are instantiated once per `usersearch.html` load, not per modal-open.
2. **`angular-modal-service` (`ModalService`)**, used only for the logo-edit popup:
   `ApplicationCtrl.js`'s `editLogo()` calls `ModalService.showModal({templateUrl:
   "template/template_logo_edit.html", controller: function($element){...}, controllerAs:
   "modalCtrl"})` with an inline controller defined on the spot — it does not reuse any
   named `*Ctrl` file.

When adding a new modal, match the surrounding pattern (inline jQuery modal + named controller
for a form tied to the search page; `ModalService` for a one-off popup) rather than inventing a
third approach.

## Dead/orphaned controller files — don't trust the filename

- **`ApplicationdetailCtrl.js`** *is* loaded by `useradmin.ftl`, but nothing in the codebase
  references it: no route, no `ng-controller="ApplicationdetailCtrl"`, no `ModalService` call
  names it. It is registered and then never instantiated. It also contains a real bug that would
  throw immediately if it ever ran: its injected params are `($scope, Applications, application,
  items)` (lowercase singular `application`), but the body does
  `$scope.application = applications.application;` — referencing `applications` (lowercase
  plural), which is not injected and not defined anywhere in the file. If you're asked to "fix
  the application detail modal," check whether the real edit form lives somewhere else entirely
  (it's inline in `applicationsearch.html`, following the same inline-modal pattern as
  `usersearch.html`) before touching this file.
- **`ApplicationRoleCtrl.js`** is not even in `useradmin.ftl`'s script list, so it never loads
  in the browser at all. It also registers onto `app.controller(...)` — a global `app` that this
  module never defines (the module variable is `UseradminApp`) — and defines `EditableRowCtrl`
  with hardcoded demo data (`'awesome user1'`, etc.) and a `$scope.removeRole`/`addRole` pair
  that reads/writes `$scope.users` while the rest of the file uses `$scope.roles`. Treat this
  file as inert leftover (probably copied in from an xeditable demo) — don't extend it expecting
  it to run, and don't assume "ApplicationRoleCtrl" is where application-role editing logic
  lives (that's `RoleCtrl.js`, registered on the real module and wired into `usersearch.html`'s
  `#addrole` modal).

## `Array.prototype` monkey-patch on every route entry

`ApplicationCtrl.js` runs, at controller-construction time (so on every navigation to
`/application/`):

```js
Array.prototype.contains = function(element){
    return this.indexOf(element) > -1;
};
```

This mutates the global `Array.prototype` for the whole page, repeatedly, for as long as the
session lives. It's idempotent (same function each time) but it means any other code anywhere
in the app that didn't expect `Array.prototype.contains` to exist can start relying on it
accidentally. Don't copy this pattern into new controllers.

## Globals bridging the FreeMarker page and the Angular app

`useradmin.ftl` emits a plain inline `<script>` before any Angular script tags:

```html
<script>
    var baseUrl = "${baseUrl}";
    var statUrl = "${statUrl}";
    var userName = "${realName}";
</script>
```

`UserService.js` and `ApplicationService.js` read `baseUrl` as a bare global (e.g.
`url: baseUrl+'users/query/'+...`) rather than through Angular's `$window`/constant/value
mechanisms. Other bare globals consumed the same way: `hex_md5` (from `js/lib/md5.js`, used in
`UserService.importUsers`/`getImportProgress` to key progress-polling by filename hash) and
`saveAs` (from `js/lib/FileSaver.js`, used in `UserCtrl.exportUsers`/`exportSelectedUsers`).
`JSZip` is the one exception given slightly more Angular treatment — `UseradminApp.js` exposes
it as `UseradminApp.constant('JSZip', window.JSZip)` and also copies it onto `$rootScope`, but
code still reaches for the bare global `JSZip` in `UserCtrl.exportUsers`. If you need a new
non-Angular vendor lib's output inside a controller, this codebase's convention is "attach it to
`window` in the lib file, read the bare global where needed" — fighting that by trying to inject
it as a service will make you the odd one out.

## No package manager: vendoring and the three Bootstraps

There is no `package.json`/npm/bower for the frontend — every JS/CSS library lives as a checked-in
file under `src/main/resources/js/lib/` or `src/main/resources/css/`, versioned by filename
suffix (e.g. `js/lib/jquery/3.2.1/jquery.min.js`, `js/lib/angular/latest/angular.min.js`).
Upgrading a lib means dropping in a new file at a new path and editing the `<script>`/`<link>`
tags in `useradmin.ftl` by hand — there's no manifest that will warn you about an unused leftover.

Concretely, three Bootstrap bundles sit side by side:

| File | Has JS? | Has CSS? | Referenced in `useradmin.ftl`? |
|---|---|---|---|
| `css/bootstrap-3.1.1.min.css` + `js/lib/bootstrap-3.1.1.min.js` | yes | yes | no |
| `css/bootstrap-3.3.6.min.css` | no matching JS bundle exists | yes | no |
| `css/bootstrap-3.3.7.min.css` + `js/lib/bootstrap-3.3.7.min.js` | yes | yes | **yes — this is the live one** |

Only the 3.3.7 pair is linked from `useradmin.ftl`
(`<link href="css/bootstrap-3.3.7.min.css">` / `<script src="js/lib/bootstrap-3.3.7.min.js">`).
The 3.1.1 and 3.3.6 files are orphaned — not dead code that *runs*, just dead weight that never
loads. Before "upgrading Bootstrap" by adding yet another versioned file, check whether one of
these two orphans already matches what you need, and consider deleting the other two instead of
adding a fourth. `js/lib/ui-bootstrap-tpls-1.2.1.min.js` (Angular UI Bootstrap) is a separate,
also-vendored library layered on top of whichever Bootstrap CSS/JS is active — it's what backs
`ui.bootstrap.tooltip` and `ui.bootstrap` in `UseradminApp.js`'s module dependency list, not the
raw jQuery-Bootstrap plugin used for `.modal('show')`.

## The `Application` model's timeout-field unpacking

`models.js`'s `Application` constructor takes `security.maxSessionTimeoutSeconds` (seconds) and
converts it into a single largest-applicable `timeout_number` + `timeout_unit` pair (e.g. 90 days
→ `{timeout_number: 3, timeout_unit: 'MONTH(S)'}`, not `{90, 'DAY(S)'}`, since months are checked
first). If `maxSessionTimeoutSeconds` is 0 or missing, it defaults to `6 MONTH(S)` rather than
`0 SECOND(S)`. `Application.prototype.display()` strips `timeout_unit`/`timeout_number`/`isNew`/
`app_sso_redirect`/`app_oauth2_redirect` before JSON-stringifying — those are view-only fields
synthesized by the constructor, not server fields, so don't round-trip them back to the API as
if they were persisted state.
