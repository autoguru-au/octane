# gdu

## 14.0.0

### Major Changes

- f736446: build(AG-21664): require Node.js 22.12 or later

    Node.js 20 stopped receiving security fixes in April 2026, so it is no
    longer supported. Use Node.js 24 where you can.

## 13.24.0

### Minor Changes

- 0a808be: fix(AG-21664): require Next.js 16.4.6

    GDU depended on Next.js 14, which has critical security advisories and no
    patched release. GDU already ran `next build --webpack`, a flag Next.js 14
    doesn't have, so apps needed their own newer copy to build.

- 0223124: fix(AG-21664): serve the Vite dev server on localhost only and
  require Vite 8.4.5

    Fixes CVE-2026-140097, which lets anyone who can reach the dev server over
    the network run code on the developer's machine. The dev server can no
    longer be opened from another device.

- 64d498d: fix(AG-22695): disable Next.js image optimisation in the shared Next
  config

    `images.unoptimized` is now `true` in GDU's shared Next config. Next no
    longer mounts the `/_next/image` route, so every Next MFE built with GDU
    stops serving that endpoint.

    The optimiser was attack surface with no consumers. No app renders
    `next/image` — every image already resolves through the AutoGuru image
    server via `useAgImageServerUrl` — while the endpoint itself is public and
    unauthenticated, takes a caller-supplied URL and makes the Lambda fetch it
    from inside the private network. It carried CVE-2026-94483 (SSRF in Image
    Optimization, High 8.3, only exploitable when `images.remotePatterns` is
    configured, which GDU does) and a second advisory covering unauthenticated
    RCE via crafted SVG, which configuration rather than version was holding
    shut: `dangerouslyAllowSVG` merely happens to be unset.

    Upgrading Next patches those two advisories; switching the route off removes
    the whole class, independent of version, and drops the dependency on DNS
    hygiene across the three wildcard `remotePatterns` zones.

    **Breaking for any app that wants `next/image`.** Set `unoptimized: false`
    in that app's own `next.config` to re-enable the optimiser — and note that
    doing so re-opens the SSRF surface above.

## 13.23.0

### Minor Changes

- f989ed5: fix(AG-20532): namespace the injected env per app so co-mounted MFEs
  stop clobbering each other

    `mfeEnvTokens` and `multiEnvConfigEmitter` wrote every app's config into a
    single flat `globalThis.__MFE_ENV__` object, keyed only by config name. That
    object is shared across every MFE co-mounted on a page, so two apps that
    read the same key — `mfeBasePath` is the load-bearing one — overwrote one
    another: the last config script to load won, and every reader saw its value.
    On a deep-linked supplier-portal child page the scripts load
    `[shell-config, child-config, shell-main, child-main]`, so the shell
    captured the child's relative `mfeBasePath` instead of its own absolute URL
    and built compounding aside-nav hrefs (`/nz/pricing/nz/pricing/...`); child
    routers then stopped matching and rendered blank. The whole `sp-*` family
    was affected and the mechanism is generic to every portal that co-mounts a
    shell with a child.

    The reads and writes are now namespaced under the building app's own name
    (`getProjectName()`):
    - `mfeEnvTokens` rewrites `process.env.X` to
      `globalThis.__MFE_ENV__["<app>"]["X"]`, and its single-env baked init
      block seeds `globalThis.__MFE_ENV__["<app>"]` via a non-destructive merge
      that leaves a co-mounted app's namespace intact.
    - `multiEnvConfigEmitter` writes each combo's values under
      `globalThis.__MFE_ENV__["<app>"]` with the same merge.

    Every bundle now reads only its own namespace, so the outcome no longer
    depends on script order. The read-rewrite and both write sites derive the
    namespace from the same `getProjectName()` in one build, so they always
    agree. The `#{TOKEN}`+`sed` deploy contract is unchanged — the placeholders
    still sit inside the namespaced object. Webpack builds constant-fold config
    into each bundle and never touch `__MFE_ENV__`, so they are unaffected;
    SSR/serverless keep their `#{TOKEN}`+`sed` path.

    Because the layout of the shared object changes, every app co-mounted on a
    page must be rebuilt on this release together — the release train rebuilds
    each portal family as a unit, so this holds by construction.

## 13.22.1

### Patch Changes

- 078adc4: fix(AG-20214): merge multi-env config seeds instead of clobbering
  co-mounted apps

    `multiEnvConfigEmitter` emitted each per-env/tenant config script as a bare
    `globalThis.__MFE_ENV__={...}` whole-object assignment. On a page that
    injects more than one app's config script — the app-shell Lambda generator,
    the legacy portals, the shadow loader — the second script replaced the first
    app's `globalThis.__MFE_ENV__` outright, so the earlier app lost every one
    of its config keys and fell over on the first read. The divergence is real:
    `mergeConfigSources` layers the global `env-configs/{env}_{tenant}.json`
    under each app's `app-configs/<app>/{env}_{tenant}.json` and then filters to
    that app's `allowKeys`, so two co-mounted apps genuinely carry different key
    sets.

    The emitted seed now merges into any existing global rather than replacing
    it:

              globalThis.__MFE_ENV__=Object.assign(globalThis.__MFE_ENV__||{},{...});

    - The first seed on a page is unchanged. The global starts undefined, `||{}`
      seeds a fresh object, and the resulting `__MFE_ENV__` is identical to
      before.
    - A later seed from a second co-mounted app adds its keys instead of wiping
      the first app's.
    - Overlapping keys stay last-wins. Global-config keys shared across apps
      carry equal values by construction, so a genuine same-key/different-value
      clash between two apps' app-configs is a data-layout concern, not
      something the emitter can resolve.
    - Transition caveat: an old bare-assign artefact built before this release,
      seeded after a new merge artefact, still clobbers. New artefacts are safe
      after old ones; the residual case clears as every app rebuilds on this gdu
      release.

    The sibling single-env init block in `mfeEnvTokens.ts` is deliberately left
    untouched — it is byte-locked to the old host + 6-pipeline contract by test,
    and its bare assign is the accepted transition case that ages out as apps
    rebuild.

## 13.22.0

### Minor Changes

- 4d3ab29: feat(AG-20165): compat mode — old single-env config contract as safe
  default

    Restore the single-env config contract as the default build behaviour, with
    multi-env emission now gated behind the `GDU_MULTI_ENV_CONFIG` env var.

    Since 13.21.0 the SPA build unconditionally dropped the baked
    `globalThis.__MFE_ENV__={...#{TOKEN}...}` init block (PR #439) and always
    emitted per-combo config scripts plus a manifest `env` map (PR #441). An app
    rebuilt under 13.21.0 therefore stopped producing the artefact the old host
    and the 6 old pipelines expect — the `mfe-configs` chunk read
    `globalThis.__MFE_ENV__` without anything ever assigning it, crashing on the
    first config read.

    The default (`GDU_MULTI_ENV_CONFIG` unset) now restores that contract
    byte-for- byte at the chunk level: `mfeEnvTokens` again prepends the init
    block to the `mfe-configs` chunk via a `bakeInitBlock` option,
    `multiEnvConfigEmitter` is omitted from the plugin list, and the manifest
    carries no `env` key. Setting `GDU_MULTI_ENV_CONFIG=1` opts into the 13.21.0
    behaviour unchanged. The `process.env.X` → `globalThis.__MFE_ENV__["X"]` key
    rewrite runs in both modes.

    The env var is read once at the `config/vite/index.ts` seam and threaded
    through `baseViteOptions`/`makeViteConfig` as a plain boolean, so both modes
    are unit-testable without env mutation. This is transitional — once every
    SPA is migrated the gate and the restored bake can be dropped.

## 13.21.0

### Minor Changes

- e41c842: feat(AG-20098): upgrade GDU to Vite 8 stable and drop the
  single-config bake

    The SPA build now runs on Vite 8 stable (`^8.1.3`), replacing the
    `^8.0.0-beta.0` pin. Rolldown + OXC were already the active
    bundler/transform path, so this is a version bump plus verification across
    the pilot SPA dev server and production artefact build.

    `mfeEnvTokens` no longer bakes a `globalThis.__MFE_ENV__={...}` init block
    into the `mfe-configs` chunk. It keeps only its `process.env.X` →
    `globalThis.__MFE_ENV__["X"]` key rewrite; initialising `__MFE_ENV__` moves
    to the per-env/tenant config chunks emitted by `multiEnvConfigEmitter`
    (04-gdu-vite8.md §2.3), landing separately. Until that emitter lands, the
    production SPA artefact carries the config-key rewrites without an init
    block — harmless while no consumer bumps its `gdu` dependency. The dev
    server is unaffected (the plugin is build-only).

- 3f959c2: feat(AG-20099): emit per-env/tenant config scripts and multi-env
  build manifest

    Adds `multiEnvConfigEmitter`, which emits one init-only
    `mfe-configs-<env>_<tenant>-<hash>.js` script per env×tenant combo an SPA
    targets (read from `.mfe-data/mfe-list.json`), each a standalone
    `globalThis.__MFE_ENV__={...}` assignment carrying that combo's real,
    resolved config values (merged from `.mfe-data/env-configs` +
    `.mfe-data/app-configs`, restricted to the keys the app actually reads). The
    host injects the matching script ahead of the app bundle so config is
    initialised without a `sed` step.

    `guruBuildManifest` now records these scripts in an `env` map
    (`env[<env>_<tenant>].config`) per the 00-overview §4c schema. The
    `mfe-configs` app chunk is left intact and env-agnostic — its bytes (and
    hash) no longer depend on which env's values are in play, so the app bundle
    is identical across combos while only the tiny config scripts differ. A
    shared `mfeDataReader` resolves combos and merges config sources.

## 13.20.1

### Patch Changes

- dd87c19: Vite dev server now serves shared-package (`pkg-*`) locales.

    The Vite `TranslationHashingPlugin` only runs at build time
    (`apply: 'build'`), so the dev server never made package translation
    namespaces available — they rendered as raw i18n keys (e.g.
    `tips.selectFleet.title`) for every Vite MFE, even though the keys exist and
    resolve in production. A new dev plugin mirrors the webpack path: it copies
    each discovered package's declared `i18n.namespaces` locales into the
    consuming app's `public/locales/<lang>/` at dev-server start. Production
    builds are unaffected.

## 13.20.0

### Minor Changes

- ba8b20b: feat(AG-18111): emit self-hosted esm CDN URLs for runtime externals

    `getExternals()` now emits
    `https://esm.autoguru.com/<pkg>@<version>[/<subpath>]` for the 8 React +
    DataDog externals, replacing `esm.sh`. The URL shape is a drop-in for
    `esm.sh` (same path structure, single global hostname, no env or tenant
    variation), so the same origin is used by both production builds and the
    local dev server. Standalone MFEs are unaffected.

    The signature changes from `getExternals(standalone?: boolean)` to
    `getExternals({ standalone?: boolean })` for readability.

## 13.19.4

### Patch Changes

- 41e5259: Fix chunks importing from wrapper entry by rewriting references to
  inner file

    Chunks that import exports from the entry file (e.g. lazy-loaded page
    components) would get `SyntaxError: does not provide an export named 't'`
    because the wrapper entry has no exports. After creating the wrapper, the
    plugin now scans all non-entry chunks and rewrites references from the
    original entry filename to the inner filename.

## 13.19.3

### Patch Changes

- 129b660: Fix rolldownExternalShim ESM import hoisting crash

    The plugin previously used `renderChunk` to prepend a `require()` shim to
    the entry chunk. However, ES module static `import` declarations are always
    hoisted and evaluated before the module body runs, so chunks calling
    `require()` for externals (react, react-dom, etc.) would crash before the
    shim was set up.

    Switched to `writeBundle`: the original entry code is moved to an inner
    file, and the entry becomes a thin wrapper with no static imports that sets
    up `globalThis.require` first, then dynamically imports the real entry via
    `await import()`.

## 13.19.2

### Patch Changes

- a9f0755: Improve Vite dev server startup by configuring optimizeDeps entries
  and holdUntilCrawlEnd to eliminate reload waterfalls caused by runtime
  dependency discovery

## 13.19.1

### Patch Changes

- 5f7a121: Replace remaining yarn references with bun equivalents in build
  commands, dev server output, and documentation
- 5f7a121: Replace remaining yarn references with bun equivalents in build
  commands, dev server output, and documentation

## 13.19.0

### Minor Changes

- 31133ad: Migrate monorepo tooling from Yarn to Bun
    - Replace `find-yarn-workspace-root` with a built-in workspace root resolver
      in gdu
    - Update Yarn CLI references to Bun across documentation and build scripts
    - Add `.macro` extension to ESLint import resolution config
    - Update browserslist browser version snapshot

### Patch Changes

- Updated dependencies [31133ad]
    - browserslist-config-autoguru@2.5.3

## 13.18.1

### Patch Changes

- d80cd6b: Normalise backslashes in relay plugin artifact directory path to fix
  Windows compatibility

## 13.18.0

### Minor Changes

- 6031c15: Add bundle analyser support for Vite builds via `gdu build -a` flag

## 13.17.2

### Patch Changes

- 3dcb7db: Collect CSS from statically imported chunks in build manifest

    The `collectEntryCssFiles` function now traverses the entry chunk's static
    import tree (via `chunk.imports`) to gather CSS from all
    transitively-imported chunks. Previously, only CSS from the entry chunk
    itself was included in `assets.css`, causing missing styles for MFEs that
    render statically-imported Overdrive components before any lazy route loads.

## 13.17.1

### Patch Changes

- e39f3bf: fix(gdu): namespace runtime public path per MFE to prevent collisions

    When multiple Vite-built MFEs load on the same page, they each set
    `globalThis.__GDU_PUBLIC_PATH__` from their entry chunk. The last MFE to
    load overwrites the global, causing earlier MFEs to resolve lazy-loaded CSS
    chunks from the wrong CDN path (e.g. fmo-app-shell CSS fetched from
    fmo-booking/, returning 403).

    Replaced the single global with a per-MFE map
    `globalThis.__GDU_PUBLIC_PATHS__[projectName]` so each MFE reads only its
    own slot and concurrent MFEs no longer clobber each other's chunk
    resolution.

## 13.17.0

### Minor Changes

- 817122b: feat(gdu): add Overdrive barrel-splitting Vite plugin

    Adds a Vite transform plugin that rewrites barrel imports from
    `@autoguru/overdrive` into deep component imports using a static 136-entry
    export manifest. This enables granular tree-shaking and prevents Vanilla
    Extract CSS side-effect leakage from unused components.

    Also fixes dev mode env token replacement for Vite 8/OXC — custom
    `process.env.X` dotted member expressions are now correctly inlined via a
    `devEnvReplace` pre-transform plugin, resolving broken routing in dev mode.

## 13.16.2

### Patch Changes

- 01fbd46: fix(gdu): centralise Octopus deploy tokens in mfe-configs chunk for
  Vite builds

    Rolldown constant-folds string literals from Vite's `define` across consumer
    chunks, scattering `#{...}` Octopus tokens into dozens of files. The
    deployment pipeline's `tokenReplacement.sh` only processes `mfe-configs`, so
    scattered tokens were left un-replaced at runtime.

    Added `mfeEnvTokens` plugin (`enforce: 'pre'`) that rewrites
    `process.env.XXX` to `globalThis.__MFE_ENV__["XXX"]` before `define` runs.
    Dynamic property access cannot be constant-folded, keeping all tokens inside
    the `mfe-configs` chunk. The chunk is also routed to the dist root (not
    `chunks/`) so Octopus TokenReplacement can find it.

- 01fbd46: fix(gdu): remove publicPath from Vite build manifest

    The deployment pipeline does not substitute `#{PUBLIC_PATH_BASE}` tokens in
    `build-manifest.json` served from the CDN. This caused the app shell Lambda
    to produce double-prefixed URLs where the literal `#` acted as a URL
    fragment identifier, breaking all asset loading for Vite-built MFEs.

    The manifest now keeps bare filenames (matching the webpack convention) so
    the Lambda can add the CDN prefix as before. The `runtimePublicPath` plugin
    independently handles chunk URL resolution at runtime.

## 13.16.1

### Patch Changes

- d313b1c: fix(gdu): remove publicPath from Vite build manifest

    The deployment pipeline does not substitute `#{PUBLIC_PATH_BASE}` tokens in
    `build-manifest.json` served from the CDN. This caused the app shell Lambda
    to produce double-prefixed URLs where the literal `#` acted as a URL
    fragment identifier, breaking all asset loading for Vite-built MFEs.

    The manifest now keeps bare filenames (matching the webpack convention) so
    the Lambda can add the CDN prefix as before. The `runtimePublicPath` plugin
    independently handles chunk URL resolution at runtime.

## 13.16.0

### Minor Changes

- dd59183: feat(gdu): add runtime public path resolution for Vite builds

    Vite builds could not use Octopus Deploy `#{PUBLIC_PATH_BASE}` tokens
    because the `base` config gets baked into minified JS where token
    substitution fails. This caused CSS and JS chunks to load from incorrect
    paths (`/chunks/...` instead of the CDN URL), resulting in `text/html` MIME
    type errors in deployed environments.

    Added `runtimePublicPath` plugin that derives the CDN base URL at runtime
    from `import.meta.url` of the entry chunk — mirroring how webpack's
    `__webpack_require__.p` mechanism works via `set-public-path.js`.

    Also passes `publicPath` to `guruBuildManifest` in production Vite builds so
    `build-manifest.json` contains correctly prefixed asset paths for the app
    shell Lambda to inject.

## 13.15.0

### Minor Changes

- dcb50b3: feat(gdu): add manualChunks to Vite config for mfe-configs chunk
  naming

    Routes all `packages/global-configs` modules into a `mfe-configs` named
    chunk, mirroring webpack's `splitChunks.cacheGroups.mfeConfigs` convention.
    This ensures CI token replacement (`tokenReplacement.sh`) can find and
    replace `#{...}` config tokens in Vite/Rolldown builds, fixing WebSocket
    subscription failures caused by unreplaced tokens in arbitrarily-named
    chunks.

## 13.14.1

### Patch Changes

- a6194f9: Harden rolldownExternalShim plugin for production resilience
    - Use `chunk.isEntry` instead of filename pattern matching for entry chunk
      detection — decoupled from `chunkFileNames` config
    - Remove fragile `code.includes()` content heuristic — shim is harmless if
      `require()` is never called at runtime
    - Switch `Promise.all()` to `Promise.allSettled()` with per-import
      `.catch()` — single CDN failure no longer blanks the page
    - Chain to existing `globalThis.require` when present — multiple Vite MFEs
      on the same page no longer overwrite each other's module caches
    - Widen `renderChunk` chunk type to include `isEntry` property

## 13.14.0

### Minor Changes

- 8f084ef: Upgrade from Vite 7 to Vite 8 (Rolldown + OXC)
    - Bump `vite` dependency from `^7.0.0` to `^8.0.0-beta.0` — replaces
      Rollup + esbuild with Rolldown + OXC for 10-30x faster bundling
    - Rename `rollupOptions` to `rolldownOptions` and `esbuild` config to `oxc`
      across all Vite configuration
    - Change `minify: 'esbuild'` to `minify: true` (OXC minifier is the new
      default)
    - Import `esmExternalRequirePlugin` from `'vite'` instead of
      `'rolldown/plugins'` (now a first-class Vite 8 re-export)
    - Fix bug where `external: undefined` was set when esmExternalRequirePlugin
      loaded, which would have caused all externals to be bundled
    - Add `peerDependencyMeta` override for `@vanilla-extract/vite-plugin` to
      suppress Vite 8 peer dep warning

## 13.13.0

### Minor Changes

- b626509: Add Vite build support with translation hashing, centralised types,
  and upgraded build configuration
    - Integrate Vite support for SPA and SSR builds with shared externals
      configuration
    - Add `TranslationHashingPlugin` for content-hashed i18n translation files
      with auto-discovery of workspace package translations and manifest
      generation
    - Consolidate inline Vite/Rollup type definitions into a shared `types.ts`
      module
    - Upgrade build targets from `es2020` to `es2022` and use hidden sourcemaps
      in production
    - Bump Vite from `^6.2.0` to `^7.0.0` and Node.js engine minimum to
      `>=20.19.0`
    - Improve dev server with warmup for `src/client.tsx` and additional Datadog
      packages in `optimizeDeps`
    - Add `rollup-plugin-visualizer` for bundle analysis
    - Add console warning when `tap()` hooks are used with the Vite bundler

## 13.12.2

### Patch Changes

- 8b893e5: Pass baseUrl explicitly to TsconfigPathsPlugin for tsgo compatibility

## 13.12.1

### Patch Changes

- 70243d9: Remove temporary @autoguru/utilities exclusion and add sourceType
  'unambiguous' to babel-loader config

## 13.12.0

### Minor Changes

- 550ee8f: feat(gdu): add @datadog/browser-logs to webpack externals

    Add `@datadog/browser-logs` SDK to the webpack externals configuration,
    matching the pattern used for `@datadog/browser-rum` and
    `@datadog/browser-rum-react`.

    This enables MFEs to import `@datadog/browser-logs` without bundling the
    SDK, instead referencing `window.DD_LOGS` which is loaded from CDN by the
    app-shell HTML generator.

    **Related:** AG-17670

## 13.11.0

### Minor Changes

- bf6b0e4: Add `gdu codegen` command for generating TypeScript from
  `.gdu_app_config` files
    - New `codegen` property in `guru.config.js` for configuring code generators
    - `stage-map` generator: creates domain → stage mapping from env files
    - Skips Octopus deploy placeholders (`#{...}`) and `.env.tokens` files
    - Generates TypeScript with optional helper functions

    Usage:

    ```bash
    gdu codegen        # Run all configured generators
    gdu codegen --list # List available generators
    ```

    Configuration in `guru.config.js`:

    ```javascript
    module.exports = {
    	codegen: {
    		generators: [
    			{
    				type: 'stage-map',
    				outputPath: './src/generated/stage-map.ts',
    				options: {
    					keyField: 'appDomain',
    					defaultValue: 'dev',
    					helperName: 'extractStageFromHost',
    				},
    			},
    		],
    	},
    };
    ```

## 13.10.1

### Patch Changes

- 0bea8c7: Externalize DataDog SDK in webpack configuration to reduce MFE bundle
  sizes

## 13.10.0

### Minor Changes

- 83c0962: Enforce Webpack usage for Next.js 16 via --webpack flag
    - Added `--webpack` flag to Next.js dev server command in
      `config/ssr/server.ts`
    - Added `--webpack` flag to Next.js build command in
      `commands/build/buildSSR.ts`
    - Added Vanilla Extract refresh stub loader for SSR compatibility
    - Enforces Webpack over Turbopack (Next.js 16 default) for Vanilla Extract
      compatibility

## 13.9.3

### Patch Changes

- 03df691: gud enabled Ngrok in webpack server

## 13.9.2

### Patch Changes

- 9ecaa29: fix: add Node types reference to generated tokens.ts

    Fixes TypeScript errors when GDU generates tokens.ts that uses
    process.env.\* but lacks proper type declarations. The generated file now
    includes `/// <reference types="node" />` directive, ensuring TypeScript can
    resolve the process global without manual fixes or post-processing scripts.

## 13.9.1

### Patch Changes

- 6af5710: Fix React Compiler production and development builds with
  externalized React

    **React Compiler Fix:**
    - Remove duplicate React Compiler processing that caused `useMemoCache`
      errors in both production and development
    - Create custom webpack loader using official babel-plugin-react-compiler
      v1.0.0
    - Remove dependency on third-party react-compiler-webpack package
    - Include critical jsescOption fix for webpack compatibility (React #29120)
    - Reduce bundle size by eliminating duplicate compilation passes

    **Relay Upgrade:**
    - Upgrade babel-plugin-relay to v20.1.1 (from v18.2.0)
    - Update for compatibility with React 19.2.0
    - Includes improvements to ESM module generation
    - Improved type safety for conditional fragments

    This fixes build failures where the React Compiler was running twice
    (webpack loader + Babel plugin), causing issues with externalized React from
    esm.sh.

## 13.9.0

### Minor Changes

- 6d19dfe: Fix React Compiler production builds and upgrade Relay to v20.1.1

    **React Compiler Fix:**
    - Remove duplicate React Compiler processing that caused `useMemoCache`
      errors
    - Create custom webpack loader using official babel-plugin-react-compiler
      v1.0.0
    - Remove dependency on third-party react-compiler-webpack package
    - Include critical jsescOption fix for webpack compatibility (React #29120)
    - Reduce bundle size by eliminating duplicate compilation passes

    **Relay Upgrade:**
    - Upgrade babel-plugin-relay to v20.1.1 (from v18.2.0)
    - Update for compatibility with React 19.2.0
    - Includes improvements to ESM module generation
    - Improved type safety for conditional fragments

    This fixes production build failures introduced when upgrading to React
    Compiler 1.0.0, where the compiler was running twice (webpack loader + Babel
    plugin), causing issues with externalized React from esm.sh.

## 13.8.0

### Minor Changes

- c233d8b: Reverts react compiler upgrade

## 13.7.0

### Minor Changes

- 471fae6: Upgrade React Compiler to 1.0.0

## 13.6.1

### Patch Changes

- a81773c: Fixes translations not hot reloading when changed in shared packages

## 13.6.0

### Minor Changes

- e6a102e: Enable TranslationHashingPlugin in development mode for i18n support
    - Fix TranslationHashingPlugin to work correctly in development environment
    - Ensures translation manifests are generated in dev mode for proper i18n
      functionality
    - Add Claude Code GitHub Actions workflow for automated AI-powered code
      reviews on pull requests

### Patch Changes

- e6a102e: Updates browserlist
- Updated dependencies [e6a102e]
    - browserslist-config-autoguru@2.5.2

## 13.5.0

### Minor Changes

- 3bfd29a: Allows for empty i18n manfiest files to be created

## 13.4.0

### Minor Changes

- 969dd6f: Adds support for hashing i18n translation files

### Patch Changes

- 969dd6f: Fixes incorrect translation manifest urls
- 969dd6f: Fixes generated manifest for translations

## 13.3.0

### Minor Changes

- dd661d3: Adds support for hashing i18n translation files

### Patch Changes

- dd661d3: Fixes generated manifest for translations

## 13.2.0

### Minor Changes

- 4996981: Adds support for hashing i18n translation files

## 13.1.1

### Patch Changes

- e9af457: Fixes GDU token generation

## 13.1.0

### Minor Changes

- 17e836a: Added a new "frameless" flag to MFE guru configs

## 13.0.0

### Major Changes

- 95427d7: GDU: No longer exposes a buildSupportedBrowsers function

### Patch Changes

- Updated dependencies [95427d7]
    - browserslist-config-autoguru@2.5.0

## 12.6.6

### Patch Changes

- 049ff1b: Fixed broken file caching for webpack builds

## 12.6.5

### Patch Changes

- 1c7be1a: Addes changeset for gdu patch release

## 12.6.4

### Patch Changes

- f0db7aa: Improves MFE build logs

## 12.6.3

### Patch Changes

- ec6b7d1: Fixed issue with queryShadowRoot function in MFE mount point
  detection

## 12.6.2

### Patch Changes

- 0478dc5: Fixed issue with queryShadowRoot function in MFE mount point
  detection

## 12.6.1

### Patch Changes

- 8604415: Disabled ES modules output and use UMD format for development to
  enable HMR

## 12.6.0

### Minor Changes

- b86ff25: GDU: remove unused dependencies and streamline webpack configuration

## 12.5.4

### Patch Changes

- 34b3043: gdu: add net and tls browserify support in webpack configuration
- 34b3043: gdu: add stream-http and url browserify support in webpack
  configuration

## 12.5.3

### Patch Changes

- d1f93cc: gdu: add stream-http and url browserify support in webpack
  configuration

## 12.5.2

### Patch Changes

- 14727b2: gdu: add crypto-browserify support in webpack configuration

## 12.5.1

### Patch Changes

- 8e4ea8e: GDU: Adds legacy polyfills to support the legacy
  `subscriptions-transport-ws` package

## 12.5.0

### Minor Changes

- aa0ab7c: GDU: Development and production webpac config pathways are now
  independent of each other

### Patch Changes

- Updated dependencies [aa0ab7c]
    - @autoguru/babel-preset@3.2.0

## 12.4.0

### Minor Changes

- 58e4948: Externalises relay in prod builds

### Patch Changes

- 58e4948: Updated browserlist
- Updated dependencies [58e4948]
    - browserslist-config-autoguru@2.4.3
    - @autoguru/babel-preset@3.1.3
    - @autoguru/utilities@1.3.2

## 12.3.3

### Patch Changes

- 0bc6f62: GDU developmeny start command fixed
- Updated dependencies [0bc6f62]
    - browserslist-config-autoguru@2.4.2
    - @autoguru/babel-preset@3.1.2
    - @autoguru/utilities@1.3.1
    - @autoguru/tsconfig@1.3.1

## 12.3.2

### Patch Changes

- 72a4956: Fixes number of es bundling issues

    ```

    ```

- Updated dependencies [72a4956]
    - @autoguru/babel-preset@3.1.1

## 12.3.1

### Patch Changes

- 2ce7d74: Updates dependencies for html-webpack-plugin, webpack-dev-server, and
  others

## 12.3.0

### Minor Changes

- 73a57a3: GDU bundles MFE as ES Modules

## 12.2.0

### Minor Changes

- 28011c4: Update Babel presets and configurations for React 19 support

### Patch Changes

- Updated dependencies [28011c4]
    - @autoguru/babel-preset@3.1.0
    - @autoguru/tsconfig@1.3.0
    - @autoguru/utilities@1.3.0

## 12.1.1

### Patch Changes

- f8a9186: borwoerslist-config-autoguru update gdu update @autoguru/tsconfig
  update
- Updated dependencies [f8a9186]
    - browserslist-config-autoguru@2.4.1
    - @autoguru/tsconfig@1.2.1

## 12.1.0

### Minor Changes

- d1e0bb7: GDU: Filters none existing tenant/env combinations out before
  generating config json files

## 12.0.0

### Major Changes

- b10adcc: GDU: AU Legacy tenant is removed

## 11.7.0

### Minor Changes

- bb27c0b: Updates MFE lb priority offset

## 11.6.1

### Patch Changes

- 4c477d2: GDU: Fixed global prod config tokens

## 11.6.0

### Minor Changes

- be49ee0: Adds loadbalancing rule priority grouping

## 11.5.0

### Minor Changes

- a44f1e5: Adds new tenant, environment and mfe types

## 11.4.0

### Minor Changes

- 6efbdca: Generated mfe list file script

## 11.3.0

### Minor Changes

- 4ba495b: GDU: Opens up CSP rules for autoguru.com domains
- 918d9e2: Script to generate tokens files

## 11.2.0

### Minor Changes

- cd42933: Add scripts for tokens mfe

## 11.1.0

### Minor Changes

- 2eeafc9: Adds nextjs assetPrefix support

### Patch Changes

- Updated dependencies [2eeafc9]
    - @autoguru/utilities@1.2.1

## 11.0.1

### Patch Changes

- b73e4f5: fixes ssr apps getting process.**browser** as true

## 11.0.0

### Major Changes

- 7c7dadd: Removes tenant from tenanted asset routes

## 10.0.2

### Patch Changes

- 51cbd2b: Add standalone flag in build file
- 51cbd2b: Add default standalone value

## 10.0.1

### Patch Changes

- e3c7fa2: Add default standalone value

## 10.0.0

### Major Changes

- 51b8d2e: Standalone flag, React global, enable sourcemaps in prod

### Patch Changes

- Updated dependencies [51b8d2e]
    - @autoguru/babel-preset@3.0.0

## 9.1.0

### Minor Changes

- enable sourcemaps in prod

## 9.0.0

### Major Changes

- 51a33af: Implement react-remove-prop-types
- 51a33af: avoid type-props in prod
- 51a33af: add standalone flag
- 51a33af: react external
- 51a33af: remove webpack config prop-types
- 51a33af: Add plugin prop-types in babel
- 51a33af: Add react global and standalone flag

### Patch Changes

- 51a33af: Force release
- Updated dependencies [51a33af]
- Updated dependencies [51a33af]
    - @autoguru/babel-preset@2.0.0

## 9.0.0-beta.6

### Major Changes

- Add plugin prop-types in babel

### Patch Changes

- Updated dependencies [undefined]
    - @autoguru/babel-preset@2.0.0-beta.0

## 9.0.0-beta.5

### Major Changes

- remove webpack config prop-types

## 9.0.0-beta.4

### Major Changes

- Implement react-remove-prop-types

## 9.0.0-beta.3

### Major Changes

- add standalone flag

## 9.0.0-beta.2

### Major Changes

- 2e01490: avoid type-props in prod

## 9.0.0-beta.1

### Patch Changes

- Force release

## 9.0.0-beta.0

### Major Changes

- 70ecedc: react external

## 8.1.2

### Patch Changes

- 9c7ae76: Fix WebPackDevServer changing the order of props

## 8.1.1

### Patch Changes

- 0df14b4: Screaming frog crawl flagging security issues

## 8.1.0

### Minor Changes

- cf41862: Removes nextjs asset prefix

## 8.0.1

### Patch Changes

- bbcfb1b: GDU: Upgrades webpack dev server

## 8.0.0

### Minor Changes

- 8297630: Dependency upgrades

### Patch Changes

- 8297630: Dependency upgrades
- 8297630: gdu: Updates nextjs webpack configs
- Updated dependencies [8297630]
- Updated dependencies [8297630]
    - @autoguru/babel-preset@1.5.0
    - @autoguru/tsconfig@1.2.0
    - @autoguru/utilities@1.2.0
    - browserslist-config-autoguru@2.4.0

## 7.3.1

### Patch Changes

- e65c942: gdu: Updates nextjs webpack configs

## 7.3.0

### Minor Changes

- dd3816a: Change variable chache in next.config to adapt to NextJs 14

## 7.2.2

### Patch Changes

- c111073: GDU: Null checks shadow root

## 7.2.1

### Patch Changes

- 8c7bca2: Reverts css-loader to default export type

## 7.2.0

### Minor Changes

- 84b502d: GDU: Includes chunk assets in build manifest

## 7.1.3

### Patch Changes

- c9cdb49: GDU: shadowed mounting fix

## 7.1.2

### Patch Changes

- b29d206: gdu: Fixes mfe mounting

## 7.1.1

### Patch Changes

- 6adf595: GDU: Imprved shadowed mfe mounting

## 7.1.0

### Minor Changes

- 0cc8dd8: GDU: Get ability to mount MFEs inside shadow doms

## 7.0.3

### Patch Changes

- 0659085: GDU: Added support for building for a tenant
- Updated dependencies [0659085]
    - @autoguru/utilities@1.1.2

## 7.0.2

### Patch Changes

- fda5f51: Fix: Fixes mount class name

## 7.0.1

### Patch Changes

- 07b5a1b: Fixes mount call in build manifest

## 7.0.0

### Major Changes

- 6611a33: gdu: Add mount dom class to build manifest

## 6.4.2

### Patch Changes

- d2f88e8:
- Updated dependencies [d2f88e8]
    - @autoguru/babel-preset@1.4.2
    - browserslist-config-autoguru@2.3.2
    - @autoguru/utilities@1.2.1

## 6.4.1

### Patch Changes

- 5e380c0: Fixes release

## 6.4.0

### Minor Changes

- 9fe797b: Enables single mfe being mounted multiple times on hte same page

### Patch Changes

- 9fe797b:
- Updated dependencies [9fe797b]
- Updated dependencies [9fe797b]
    - browserslist-config-autoguru@2.3.4

## 6.3.0

### Minor Changes

- abdae76: Enables single mfe being mounted multiple times on hte same page

### Patch Changes

- Updated dependencies [abdae76]
    - browserslist-config-autoguru@2.3.3

## 6.2.1

### Patch Changes

- cd04aab: GDU: Exports manifest type

## 6.2.0

### Minor Changes

- a20dd54: GDU: Adds mountDOMId to build manifest files

## 6.1.9

### Patch Changes

- c92fca4: Adds all AG domain to allowed frame-src csp

## 6.1.8

### Patch Changes

- 27409b5: Allows images from googleapi

## 6.1.7

### Patch Changes

- 629efab: Adds google api to scp allowed list

## 6.1.6

### Patch Changes

- 68d7946: Updates default ignore files

## 6.1.5

### Patch Changes

- 8de86a6: Null checks mfe mount point

## 6.1.4

### Patch Changes

- 5cb2482: Changes formatting log

## 6.1.3

### Patch Changes

- 4b1e738: Removes optimisations not helpful in http2 context

## 6.1.2

### Patch Changes

- dda70ca: Creates a chunk with predictable name for MFE app configs
- Updated dependencies [dda70ca]
    - browserslist-config-autoguru@2.3.1

## 6.1.1

### Patch Changes

- 1abd8ff: Null checks mount point before attaching data

## 6.1.0

### Minor Changes

- c91fc69: GDU: Adds a utility to expose mfe app names on the page

## 6.0.1

### Patch Changes

- cfe4e91: Set defined babel preset dependencies
- Updated dependencies [cfe4e91]
    - @autoguru/babel-preset@1.4.1

## 6.0.0

### Minor Changes

- 05747b1: Added nx workspaces

### Patch Changes

- Updated dependencies [05747b1]
    - @autoguru/babel-preset@1.4.0
    - browserslist-config-autoguru@2.3.0
    - @autoguru/tsconfig@1.1.0
    - @autoguru/utilities@1.2.0

## 5.7.1

### Patch Changes

- ac8171b: Dependency updates

## 5.7.0

### Minor Changes

- 52a0140: Removes next transpile module lib in favour of nextjs builtin
  solution

## 5.6.1

### Patch Changes

- f98f7d7: Shortend mfe start debug command

## 5.6.0

### Minor Changes

- 52b168b: Adds debug-tool flag to mfe start command

### Patch Changes

- Updated dependencies [52b168b]
    - @autoguru/babel-preset@1.3.0

## 5.5.3

### Patch Changes

- 76620a9: Adds new prettier ignores

## 5.5.2

### Patch Changes

- 034e185: GDU: Enables dockerprod env for ssr apps

## 5.5.1

### Patch Changes

- 1129ac6: Fixes mfe linting

## 5.5.0

### Minor Changes

- 2cfe854: Adds linting and formatting

## 5.4.7

### Patch Changes

- 5ac91a1: GDU: Fixes file paths on windows

## 5.4.6

### Patch Changes

- 856d5e3: GDU: Fixed SSR builds on windows

## 5.4.5

### Patch Changes

- b518d21: GDU: Upgrades nextjs

## 5.4.4

### Patch Changes

- 84b14c8: GDU: Defaults dev as start command APP_ENV

    browserslist-config-autoguru: Updates browserlist db

- Updated dependencies [84b14c8]
    - browserslist-config-autoguru@2.2.7

## 5.4.3

### Patch Changes

- 360dcc1: GDU: Fixed ssr development mode starts

## 5.4.2

### Patch Changes

- 09a0e30: Added distributionId to GuruConfig type

## 5.4.1

### Patch Changes

- 73c96cc: Fixes ssr dev builds

## 5.4.0

### Minor Changes

- 9c7db18: Adds basePath support for nextJS apps

### Patch Changes

- Updated dependencies [9c7db18]
    - browserslist-config-autoguru@2.2.6

## 5.3.7

### Patch Changes

- 47cab02: GDU: Fixed SPA builds

## 5.3.6

### Patch Changes

- 4d15b5d: GDU fixes nextjs builds

## 5.3.5

### Patch Changes

- 6c53e9f: GDU: Upgrades nextjs version

## 5.3.4

### Patch Changes

- ca0623c: GDU: Adds storybook support for web components

## 5.3.3

### Patch Changes

- 3cd0aa9: gdu: Allows shadow shadow dom web components

## 5.3.2

### Patch Changes

- 9ca42f1: Fixes web-components start command

## 5.3.1

### Patch Changes

- 3d7be0e: Fixed prod web components build

## 5.3.0

### Minor Changes

- 059b16e: Adds web components support

## 5.2.6

### Patch Changes

- 07a5384: NextJS Upgrade

## 5.2.5

### Patch Changes

- dbed6ae: gdu: Upgrades nextJS

## 5.2.4

### Patch Changes

- eec2b71: GDU: generates better dev tools source mapping
- Updated dependencies [eec2b71]
    - @autoguru/tsconfig@1.0.80

## 5.2.3

### Patch Changes

- 190b389: Adds i18n to next configs
- Updated dependencies [658158a]
    - browserslist-config-autoguru@2.2.3

## 5.2.2

### Patch Changes

- 63fda53: gdu: Adds autoguru aws package to next configs

## 5.2.1

### Patch Changes

- 2bc381f: NextJS Configs: Removes INTL

## 5.2.0

### Minor Changes

- 2f2ca0f: GDU: Generates docs from feature graph schema

### Patch Changes

- 2f2ca0f: Automatically serves schema diff

## 5.1.0

### Minor Changes

- 91aa4e3: Adds schema diff generation command

## 5.0.5

### Patch Changes

- ebee6d4: GDU: Adds CSP rules @autoguru/eslint-plugin: Adds nextjs defaults
- 8390261: GDU: Upgrades to webpak 5.7.x
- Updated dependencies [8390261]
    - @autoguru/utilities@1.1.1

## 5.0.4

### Patch Changes

- 3546a42: gdu: Reverts webpack version

## 5.0.3

### Patch Changes

- 9bb25bf: Webpack config: Fixes next 12.2.x caused webpack errors

## 5.0.2

### Patch Changes

- 5cc1453: NextJS config: Adds new csp rule

## 5.0.1

### Patch Changes

- 494e9f5: GDU: Gets browserslist-useragent-regexp as a dependency,

## 5.0.0

### Minor Changes

- 2553ae9: gdu: Generates supported browsers UA regex
  browserslist-config-autoguru: Upgrades browserlist version

### Patch Changes

- Updated dependencies [2553ae9]
    - browserslist-config-autoguru@2.2.0

## 4.2.2

### Patch Changes

- 463ae35: GDU: Updates CSPs

## 4.2.1

### Patch Changes

- 44db1eb: GDU: Updates csp rules

## 4.2.0

### Minor Changes

- c19b309: SSR CSP rules: Are made modifiable by users

## 4.1.7

### Patch Changes

- e914b89: GDU: Supports NextJS v 12.1.x

## 4.1.6

### Patch Changes

- 763283d: update relay babel version

## 4.1.5

### Patch Changes

- ead0754: gdu: fix graph artifact paths for win32 for relay babel
- 3a831fa: GDU: Defaults dev ans APP_ENV value

## 4.1.4

### Patch Changes

- 4051e30: GDU: Updates CSP rules

## 4.1.3

### Patch Changes

- 82c5a03: GDU Updates nextjs configs

## 4.1.2

### Patch Changes

- 7346bab: Separately exports nextjs security header

## 4.1.1

### Patch Changes

- 0ed2f24: GDU: Updates nextjs image settings

## 4.1.0

### Minor Changes

- 300f5ee: Bumped up to 4.1.0

## 4.0.1

### Patch Changes

- 2ccb884: GDU: Updates nextjs default configs browserslist-config-autoguru:
  Updates browserlist db
- Updated dependencies [2ccb884]
    - browserslist-config-autoguru@2.1.2

## 4.0.0

### Major Changes

- Upgrades browserlist
- a08a3f9: GDU: Upgrades babel
- 2486c59: GDU: Applies caching to babel
- 2486c59: GDU fixed build commads

### Patch Changes

- cdd95c9: Fixes ssr builds
- 7c65b2c: GDU: Uses dotenv for env variables
- 7b7fecc: Upgrades webpack dependencies
- c0130be: GDU: Puts prod artifacts in folder when building for multiple envs
- 2adfc80: Adds AG cdn to next image domains
- 0185749: GDU: Improves build maniset plugin
- 7f3b1ac: Add multi env build support for nextJS apps
- 3acac86: GDU: Fixes build manifest plugin
- f7d42ea: Adds fleet
- 4288672: GDU: Exposes naked nextjs configs
- 3acac86: GDU Assumed prod env fro build commands
- 1f93d6c: GDU: Support vanilla extract
- 33c60da: GDU: Moves build cache to project root level
- 2750501: GDU: Allows app level configs
- 33c60da: GDU uses APP_ENV instead of NODE_ENV for environment configs
- 94bb85b: Fixes for ssr apps
- 6c1f212: GDU: Fixed config file paths
- 9a144dc: GDU: Uses next cli dev command to start dev server
- 2486c59: GDU Updated GuruBuildManifest plugin
- 7c65b2c: Dev server: Removed invalid options
- 61f1da4: GDU upgrades webpack dependency to v5
- Updated dependencies [undefined]
    - browserslist-config-autoguru@2.0.1

## 4.0.0-next.20

### Patch Changes

- Add multi env build support for nextJS apps

## 4.0.0-next.19

### Patch Changes

- Fixes ssr builds

## 4.0.0-next.18

### Patch Changes

- GDU: Puts prod artifacts in folder when building for multiple envs

## 4.0.0-next.17

### Patch Changes

- GDU: Improves build maniset plugin

## 4.0.0-next.16

### Patch Changes

- GDU: Fixes build manifest plugin

## 4.0.0-next.15

### Patch Changes

- GDU Assumed prod env fro build commands

## 4.0.0-next.14

### Patch Changes

- GDU: Exposes naked nextjs configs

## 4.0.0-next.13

### Patch Changes

- Adds fleet

## 4.0.0-next.12

### Patch Changes

- 2adfc80: Adds AG cdn to next image domains

## 4.0.0-next.11

### Patch Changes

- Fixes for ssr apps

## 4.0.0-next.10

### Patch Changes

- GDU: Uses next cli dev command to start dev server

## 4.0.0-next.9

### Patch Changes

- GDU: Support vanilla extract

## 4.0.0-next.8

### Major Changes

- GDU: Applies caching to babel
- GDU fixed build commads

## 4.0.0-next.7

### Patch Changes

- GDU Updated GuruBuildManifest plugin

## 4.0.0-next.6

### Patch Changes

- GDU: Moves build cache to project root level
- GDU uses APP_ENV instead of NODE_ENV for environment configs

## 4.0.0-next.5

### Patch Changes

- GDU: Allows app level configs

## 4.0.0-next.4

### Patch Changes

- GDU: Fixed config file paths

## 4.0.0-next.3

### Patch Changes

- GDU: Uses dotenv for env variables
- Dev server: Removed invalid options

## 4.0.0-next.2

### Patch Changes

- GDU upgrades webpack dependency to v5

## 4.0.0-next.1

### Patch Changes

- Upgrades webpack dependencies

## 4.0.0-next.0

### Major Changes

- GDU: Upgrades babel

## 3.3.0

### Minor Changes

- 55153b1: GDU: Upgrades treat to latest version

### Patch Changes

- Updated dependencies [14e78dc]
    - browserslist-config-autoguru@2.0.0

## 3.2.1

### Patch Changes

- e625578: GDU: No longer follows "unicorn/prefer-node-protocol" rule

## 3.2.0

### Minor Changes

- d80a10b: Unicorn eslint rules: Upgraded to v33

    Prettier: Upgrades to v2.3

### Patch Changes

- Updated dependencies [d80a10b]
    - @autoguru/babel-preset@1.2.0
    - browserslist-config-autoguru@1.1.0
    - @autoguru/utilities@1.1.0

## 3.1.0

### Minor Changes

- 7917b5d: graphql config endpoint gets support for optional schema normalisers
  patterns
- 4f954f8: graphql config endpoint normaliser pattern gets optional flag

## 3.0.1

### Patch Changes

- cdace6e: graphql-schema command expects endpointConfig url to be the complete
  url to the schema
- cdace6e: graphql-schema command respects endpointConfig's http method

## 3.0.0

### Major Changes

- 41b6042: Uses named webpack chunks

## 2.2.2

### Patch Changes

- 3078dbf: Correctly split the chunks such that gdu is included with main

## 2.2.1

### Patch Changes

- 5990714: Process all node_modules through babel as well
- ea885c9: Upgrades treat to latest

## 2.2.0

### Minor Changes

- 941261e: Supports latest nextjs as well new babel integration
- 68ae99c: Adds support for React Native to use our config strategy.

    Usage:

    ```js
    // index.js (the entrypoint)
    import 'gdu/react-native/config';
    ```

    ```js
    // consumer
    import * as config from 'gdu/config';
    import { api } from 'gdu/config';
    import { auth, url as url2 } from 'gdu/config';
    ```

    ```js
    // babel.config.js

    module.exports = {
    	plugins: [
    		require.resolve('babel-plugin-macros'),
    		require.resolve('gdu/babel/config-plugin'),
    	],
    };
    ```

    > Make sure you have `babel-plugin-macros` added to your project.

    > _**Note**_ Please only use this for react-native projects, config is
    > managed via webpack for our browser apps.

- 00da6cc: Removes sass support, we are now treat through-and-through.

### Patch Changes

- 919e4a0: Upgraded all dev and prod deps
- Updated dependencies [941261e]
- Updated dependencies [919e4a0]
    - @autoguru/babel-preset@1.1.0
    - browserslist-config-autoguru@1.0.89
    - @autoguru/tsconfig@1.0.79
    - @autoguru/utilities@1.0.98

## 2.1.3

### Patch Changes

- d016ff6: Adds in an intersection observer polyfill

## 2.1.2

### Patch Changes

- 4260eb3: Bumps deps and publishes new peerDeeps ranges
- Updated dependencies [4260eb3]
    - @autoguru/babel-preset@1.0.98

## 2.1.1

### Patch Changes

- 6886f49: GDU will now render a stack trace for errors
- 3deb6b9: Fix issue where the next-babel-loader is at index 0, not 1

## 2.1.0

### Minor Changes

- b5c0b8f: Performs schema fetching using HC's `/schema` endpoint
- 69a313d: gdu.d.ts file is now removed in favour of npm maintained file,
  allowing for more defined properties and can be _more_ global.

### Patch Changes

- dc79f71: Drops custom sass from NextJs apps

## 2.0.46

### Patch Changes

- b0d77f1: Performance metrics added and better global app debug info
- Updated dependencies [b0d77f1]
    - @autoguru/babel-preset@1.0.97
    - browserslist-config-autoguru@1.0.88
    - @autoguru/tsconfig@1.0.78
    - @autoguru/utilities@1.0.97

## 2.0.39

### Patch Changes

- 724083c: GDU html-webpack-plugin requires template to be a string, and never
  undefined.

    **BUG FIXES**

    When no consumer template.html the property should be set to `auto`
