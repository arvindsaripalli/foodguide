# AGENTS.md

## Cursor Cloud specific instructions

`foodguide` is a legacy **Ionic 3 / Angular 4** mobile app (circa 2017) that scans a
product barcode and looks up nutrition info from the USDA NutritionDB API. It is built
with the old `@ionic/app-scripts@2.1.4` toolchain (webpack 3, TypeScript 2.3.4,
`node-sass@4.5.3`). There is a single app/service; commands are defined in `package.json`.

### Node version (critical, non-obvious)
- This toolchain requires **Node 6** (`v6.17.1`, installed via nvm by the update script).
  `node-sass@4.5.3` only ships prebuilt Linux binaries up to Node 7; on newer Node it tries a
  source compile that fails (needs Python 2). Newer Node versions (10, 22) break the sass build.
- The VM's default `node` is an `/exec-daemon/node` shim (Node 22) that takes precedence on
  `PATH`. You MUST prepend the Node 6 bin dir before running any npm/build command:
  `export PATH="$HOME/.nvm/versions/node/v6.17.1/bin:$PATH"`
  A plain `nvm use 6` is NOT enough because the exec-daemon shim still wins.

### Commands (run all with the Node 6 PATH prefix above, from repo root)
- Lint: `npm run lint`  (a pre-existing `Duplicate variable: 'i'` tslint notice in
  `src/pages/product/product.ts` is expected and not an environment problem).
- Build (dev bundle into `www/`): `npm run build`.
- Dev server: `npm run ionic:serve` (or `./node_modules/.bin/ionic-app-scripts serve --nobrowser`).
  Serves at `http://localhost:8100/` with livereload; keep it running in a tmux terminal.

### Runtime constraints when testing in a browser (non-obvious)
- The barcode scanner (`phonegap-plugin-barcodescanner` / `@ionic-native/barcode-scanner`) is a
  **native Cordova plugin**. In a plain browser there is no Cordova, so tapping the scan FAB
  rejects and the app shows a `Scan failed. Please try again.` toast. This is expected in the
  dev server; real scanning only works in a Cordova/device build.
- The USDA endpoint the app calls (`api.nal.usda.gov/ndb/...`) is both **not in the egress
  allowlist** and a **retired API** (USDA replaced NDB with FoodData Central). The live nutrition
  lookup therefore cannot complete in this environment.
