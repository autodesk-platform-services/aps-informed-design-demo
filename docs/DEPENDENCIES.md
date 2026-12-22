# Dependencies and `npm audit`

Where this repo stands on `npm audit`, and which findings are real for *you*
rather than for the build machine. Run the audits yourself:

```bash
npm audit                    # root — Electron packaging tooling
cd frontend && npm audit     # the React app
cd backend  && npm audit     # the Express API
```

## Node version

**Node 20.19 or newer** (22 LTS is a good choice). This is enforced by `engines`
in the root `package.json`.

`electron-builder` 26 is the first release that pulls a patched `tar`, and it
`require()`s an ESM-only module. On Node older than 20.19 that throws
`require of blake2.js ... not supported`, and `npm run build:electron` dies
before it starts.

## Lockfiles are not published

There are no `package-lock.json` files in this repo. They were generated against
a private npm mirror and their `resolved` URLs pointed at it, so publishing them
would have been useless to you and mildly disclosive for us.

The practical consequence: **a fresh `npm install` resolves transitive
dependencies itself.** Most of the transitive advisories you might read about are
already fixed by whatever npm picks today, and the versions that matter are the
ones *declared* in the three `package.json` files. If you want reproducible
installs, generate your own lockfiles against `registry.npmjs.org` and commit
them in your fork.

## Root — packaging tooling: clean

`electron` and `electron-builder` are the only root dependencies, and both are
`devDependencies` — they build and run the desktop shell and ship nothing into
the web app.

They were on `electron@^28` / `electron-builder@^24`, which between them reported
9 advisories (8 high, 1 critical) — three Electron issues, and the `node-tar`
cluster by way of `app-builder-lib`. Now on `electron@^43` /
`electron-builder@^26`: **0 vulnerabilities.**

## Backend: clean

`adm-zip` moved to `^0.6.0` for GHSA-xcpc-8h2w-3j85 (a crafted ZIP triggering a
4 GB allocation). 0.6.0 is nominally a breaking change, but it hardens path
handling during *extraction to disk*, and this repo only ever reads entries in
memory (`getEntries()` / `getData()` in `backend/routes/outputRoutes.js`), so
nothing here changes behaviour.

The `express` advisories (`body-parser`, `path-to-regexp`, `qs`) are transitive
and already satisfied by the current `express@^4` resolution.

## The react-scripts patch

`frontend/patches/react-scripts+5.0.1.patch` is applied automatically by
`patch-package` on `npm install` (via the frontend's `postinstall`).

It changes one thing. `react-scripts` 5.0.1 still drives webpack-dev-server
through the deprecated `onBeforeSetupMiddleware` / `onAfterSetupMiddleware`
options, so every `npm start` opened with two warnings:

```
[DEP_WEBPACK_DEV_SERVER_ON_BEFORE_SETUP_MIDDLEWARE] DeprecationWarning: ...
[DEP_WEBPACK_DEV_SERVER_ON_AFTER_SETUP_MIDDLEWARE]  DeprecationWarning: ...
```

They looked like a transient error rather than permanent noise, because
react-scripts clears the terminal once the compile succeeds and takes them with
it. The patch replaces both hooks with the supported `setupMiddlewares`,
preserving order exactly — what ran in the "before" hook is `unshift`ed so it
still precedes the built-in middlewares, what ran in the "after" hook is
`push`ed so it still follows them (including the proxy).

Verified by running the dev server on the original and patched code and
comparing: `/`, `/ws`, `/service-worker.js` and a proxied `/api/*` request behave
identically. The only difference is two fewer warnings.

There is no upstream fix to wait for — Create React App is unmaintained. If you
migrate off CRA, delete the patch and the `postinstall` with it. If the patch
ever fails to apply, `patch-package` warns but does **not** fail the install on
purpose: you get the deprecation warnings back, nothing worse.

## One warning that is not ours

The packaged desktop app prints this once from its backend process:

```
[Backend stderr] (node:NNNNN) [DEP0180] DeprecationWarning: fs.Stats constructor is deprecated.
```

It comes from Electron's own asar `fs` patch, not from this repo — nothing here
constructs `fs.Stats`, and the warning does not appear when the same backend runs
outside the `.app`. It also needs Node 22, which is what Electron 43 embeds. There
is nothing to fix on this side; it will go when Electron updates that patch.

## Frontend: Create React App build tooling remains

What `npm audit` still reports for the frontend is Create React App tooling, and
it is not something we can fix for you:

`postcss`, `serialize-javascript`, `webpack-dev-server`, `sockjs`,
`resolve-url-loader`, `css-minimizer-webpack-plugin`, `uuid`. npm reports the fix
as `react-scripts@0.0.0`, which is npm's way of saying **no fixed version
exists** — Create React App is unmaintained.

These are all **build-time and dev-server** packages. None of them is in the
production bundle that `npm run build` emits, so none reaches anyone using the
app. Clearing them for real means migrating off CRA (Vite is the usual
destination), which is a bigger change than a sample app needs — but it is the
right move if you are starting from this as a base.

## `xlsx` is installed from the SheetJS CDN

SheetJS stopped publishing to the npm registry at 0.18.5, which carries a
prototype-pollution (fixed in 0.19.3) and a ReDoS (fixed in 0.20.2) advisory. No
registry version fixes either, so `frontend/package.json` points at the vendor's
own distribution instead:

```json
"xlsx": "https://cdn.sheetjs.com/xlsx-0.20.3/xlsx-0.20.3.tgz"
```

Three consequences:

- **npm 12 and later block URL dependencies by default.** `frontend/.npmrc` sets
  `allow-remote=root`, which allows only URLs declared directly in
  `frontend/package.json`. Transitive URL dependencies stay blocked.
- **Installs need access to `cdn.sheetjs.com`.** Behind a corporate npm mirror or
  an air-gapped registry, download the tarball, commit it to your fork, and point
  the dependency at it with a `file:` path.
- **Updates are manual.** The URL pins an exact version, and `npm update` will not
  move it. Check https://cdn.sheetjs.com/ for new releases.
