# Changelog

## [Unreleased]

## [0.2.26] - 2026-12-24

### Changed

- fix(compat): probe Cordis 0.4.0 colon service key before legacy dot key

## [0.2.25] - 2026-12-23

- Maintenance release: sync the latest repository state, metadata and documentation.

## [0.2.24] - 2026-12-21

- Maintenance release: sync the latest repository state, metadata and documentation.

## [0.2.23] - 2026-12-18

- **修复 package-lock 不同步**：同步 `package-lock.json` 至 DSH `0.3.0-rc.4` / cordis `4.2.1` 依赖（`npm ci --dry-run` 通过）；运行时/行为无变化。

## [0.2.22] - 2026-12-18

- Compatibility: verify against DeepSeek Harness 0.3.0-rc.4 and refresh the README verification stamps; devDependencies/toolchain pins are aligned to 0.3.0-rc.4 (engines.dsh/peers only append >=0.3.0-0 <0.4.0-0 where the previous range did not already admit it).

## [0.2.21] - 2026-12-13

### Changed

- **The README hero is now a real DSH Web UI screenshot.** `docs/assets/dsh-personal-directive-hero-real.png` is a 1440×900 capture on `dsh-v0.3.0-rc.1` (2026-12-13) of a real session title bar with the plugin's `Directive: On` toggle rendered through the `conversation.session.header.actions` slot; `docs/assets/dsh-personal-directive-toggle-off-real.png` records the other runtime state after a real click (`Directive: Off`, then restored to On). All five READMEs reference the real hero and label it as a screenshot; the old synthetic hero PNG and the illustrative demo GIF stay in `docs/assets/`, but the PNG is no longer referenced. `capture.json`/`screenshots.json` now record `real: true`, the capture commands, the Playwright selector, the rendered assertions, and the fact that the implementation has no panel surface (the whole UI is the two-state toggle). The isolated capture profile has no model credential, so the session turn in the frame ends with MISSING_CREDENTIAL. No code/API change.

## [0.2.20] - 2026-12-13

### Fixed

- Docs: add the "current version" line to all five READMEs and replace the hard-coded `dsh-personal-directive-0.2.0.tgz` tarball example with `dsh-personal-directive-<version>.tgz`.

### Changed

- Docs structure: added a "What it does not do" boundary section and a "Capability table" (question / what it checks / what it does not judge) in all five languages, placed before the compatibility section; the release stamp now matches the package version. No code/API change.

## [0.2.19] - 2026-12-13

### Changed

- Image assets are now labelled as **Illustrative mockup** (frames rendered from real command output, not screenshots): README captions/alt text were corrected, and `capture.json`/`screenshots.json` record the illustrative flag. No code/API change.

## [0.2.18] - 2026-12-13

### Changed

- README language filenames switched from `README.<lang>.md` to `README-<lang>.md` so the npm package page selects `README.md` (npm takes the alphabetically last `README*` file). Five-language switch links, `package.json#files`, and packaging checks were updated accordingly. No code/API change.

## [0.2.17] - 2026-12-12

- Compatibility: verify against DeepSeek Harness 0.3.0-rc.1 and refresh the five-language README verification stamps; declared ranges are aligned to 0.3.0-rc.1 (engines.dsh/peers only gain >=0.3.0-0 <0.4.0-0 where the previous range did not already admit it).

## [0.2.16] - 2026-12-12

- Compatibility: verify against DeepSeek Harness 0.3.0-alpha.1 and refresh the five-language README verification stamps; declared ranges are aligned to 0.3.0-alpha.1 (engines.dsh/peers only gain >=0.3.0-0 <0.4.0-0 where the previous range did not already admit it).

## [0.2.15] - 2026-12-05

- Compatibility: declare DeepSeek Harness 0.2.3-alpha.4 support (>=0.2.3-0 <0.3.0-0 in engines.dsh and every @deepseek-ai/dsh-* peer range) and refresh README verification stamps.

## [0.2.14] - 2026-11-22

- Compatibility: declare DeepSeek Harness 0.2.3-alpha.1 support (>=0.2.3-0 <0.3.0-0 in engines.dsh and every @deepseek-ai/dsh-* peer range) and refresh README verification stamps.

## [0.2.12] - 2026-11-05

### Changed

- **Host 0.2.2 line support.** The two `@deepseek-ai/dsh-*` dev dependencies move from `0.2.1-rc.2` to `0.2.2-rc.1` (`@deepseek-ai/dsh-typert-protocol`, `@deepseek-ai/dsh-typert-registry`), and `@deepseek-ai/cordis` moves from `^4.0.5-alpha.1` to `^4.1.0`, the version the 0.2.2 host vendors. `engines.dsh` appends `>=0.2.2-0 <0.3.0` (append-only) and `engines.node` becomes `^22.19.0 || >=24.9.0`; the peer timelines (the four optional host peers and `dsh-typert-protocol`) append the same `>=0.2.2-0 <0.3.0` clause. Nothing was narrowed — every earlier clause stays in place and in order.

### Fixed

- **No Typert artifact regeneration is needed at 0.2.2.** Both codec faces (`index.js`'s `TYPERT`, `lib/client.js`'s `CONTRIBUTION`) already declare the single `create()` factory and carry no `schema` member; the 0.1.5-line pad was removed in 0.2.5. Re-measured against the installed `@deepseek-ai/dsh-typert-registry@0.2.2-rc.1`, `probe:typert-codec` accepts the `create()` face on both the host and the client contribution and still refuses `{ mode, typeSymbol, schema }` — 4/4 as the local gate assumes. The manifest also satisfies the 0.2.2 loader's `validateTypertManifest` rules (empty `schemas`/`model`, direct invocations, strict `create()` codecs), so no generated artifact was introduced.

## [0.2.11] - 2026-10-19

### Changed

- License normalized to Apache-2.0 (LICENSE + package metadata).

## [0.2.10] - 2026-10-18

### Fixed

- Add `engines.dsh` and move React / typert-protocol from runtime dependencies to peer+dev so the host supplies the single client copy. This is a template package; the same rule now applies to every fork.

All notable changes to `dsh-personal-directive` are documented here.

## [0.2.9] - 2026-10-04


### Changed

- Host pins move to `0.2.1-alpha.1`; re-verified against that host line. Every `@deepseek-ai/dsh-*` dev/test dependency now pins `0.2.1-alpha.1`, the `dshWorkshop.compatibility.dshVersions` timeline appends `0.2.1-alpha.1`, and the compatibility baseline in every README records the `dsh-v0.2.1-alpha.1` host. The declared host ranges (`engines.dsh` and the `peerDependencies` union) gain the `|| >=0.2.0-0 <0.3.0 || >=0.2.1-0 <0.3.0` clauses: the previous upper bound was `<0.2.0`, which under semver rejects every 0.2.x host, so the probe host itself was not installable. Nothing was narrowed — the `0.1.x` clauses are unchanged, in place and in order.

## [0.2.8] - 2026-09-25

### Changed

- Host pins move to `0.1.7-rc.2`; re-verified against that host line. Every `@deepseek-ai/dsh-*` dev/test dependency now pins `0.1.7-rc.2`, the `dshWorkshop.compatibility.dshVersions` timeline appends `0.1.7-rc.2`, and the compatibility baseline in every README records the `dsh-v0.1.7-rc.2` host. The declared host ranges (`engines.dsh` and the `peerDependencies` union) are deliberately **unchanged** — they already admit `0.1.7-rc.2`, and a range is what the manifest accepts, not what has been tested.

## [0.2.7] - 2026-09-24

### Fixed

- The `client-contract` gate no longer fails a build that has no DeepSeek Harness checkout. It resolves the host through `--host`, then `DSH_HOST_ROOT`, then a sibling/ancestor/known-checkout search — and until now the search's "not found" outcome was an uncaught `HostSurfaceError`, so every CI run failed with six failures in the test suite even though the shipped bundle was fine. The checkout is a local development artifact (CI runners and tarball installs have none), so the gate now **degrades explicitly**: it prints what it could not check and why, and exits 0 without claiming anything was verified. An explicit `--host`/`DSH_HOST_ROOT` that does not resolve, and every genuine contract violation, still fail loudly. This follows the rule `dsh-draw`'s `verify:host-contract` already states for the same situation.

## [0.2.5] - 2026-09-24

### Fixed

- **The plugin row could not activate at all on a `0.1.7-rc.1` host.** `index.js` declared its two invocation codecs as `{ mode: "strict", typeSymbol, schema }` — the 0.1.5-line two-faced form. The 0.1.7 `@deepseek-ai/dsh-typert-registry` requires the single `create()` factory face (`packages/typert/protocol/src/types.ts`: `readonly create: () => TypertSchema`; there is no `schema` member), so `validateCodec` refused the manifest at mount and the whole entry failed:

  ```text
  dsh: warning: 1 entry did not activate
  personal-directive (dsh-personal-directive): Error: typert: dsh-personal-directive#personalDirective/getState result strict codec has no create() factory
  ```

  The codec helper is now `{ mode: "strict", typeSymbol, create: () => schema }`, isomorphic with the rest of the plugin family (`dsh-ticktick/src/wire.ts`, `dsh-budget`, `dsh-draw`, `dsh-observe`, `dsh-reach`, `dsh-talk`, `dsh-autotier`). The obsolete `schema` field is **removed** rather than kept alongside: it is not a member of the host contract, nothing in the host reads it, and carrying it would have hidden the defect instead of fixing it. This repository was the only one of the nine strict-codec plugins still on the old form — measured by the maintainer across all 45 plugin repositories.
- `lib/client.js` carried the same defect one line below its own version of the helper (`{ mode: "strict", typeSymbol, schema: { parse: identity } }`). It is reached through `ctx.remote.$mount()`, which lands in the same `DescriptorStore.validate()` as the host face (`packages/api/gateway/src/client/index.ts` → `RemoteStore.register` → `descriptors.validate`), so it would have failed the same way the moment the switch mounted. Fixed identically: `create: () => ({ parse: identity })`. The returned parser stays shape-defensive on purpose — the authoritative strict validation of a result is the host's zod schema, which the Remote call runs before it replies.
- The `TYPERT` manifest is now also **exported** under the name the Typert Loader itself reads (`validateTypertManifest`, `TYPERT_HOST_EXPORT`), so the object handed to `ctx.typert.register()` is one artifact rather than a second copy that can drift from what the loader would validate.

### Added

- **A Typert codec gate, `scripts/check-typert-codec.mjs` on the `harness:check` / `check` path, plus `test/typert-mount.test.mjs` and `test/typert-codec-gate.test.mjs`.** The defect above was invisible to every gate this repository had: `node --check` only proves `index.js` parses, and the host-face spec hands `apply()` a stub Context that accepts any object. The gate is the local mirror of the host rule (`validateCodec` + the loader's `requireStrictCodec`): it constructs both faces' real artifacts — `index.js`'s exported `TYPERT` manifest, and the contribution `lib/client.js` hands to `ctx.remote.$mount` — walks every descriptor, and asserts each codec carries a `create()` **function** and no `schema` member, naming the offending invocation id on failure. `test/typert-mount.test.mjs` is the stronger half: it mounts a real `@deepseek-ai/dsh-typert-registry` (new exact `devDependency`, `0.1.7-rc.1`) on a real Cordis `Context`, registers both faces and asserts the registration does not throw, then rebuilds the rejected 0.1.5-line codec in memory (via a `module.registerHooks()` load hook, so no obsolete literal has to live in the tree) and asserts the registry refuses it — the only form that provably goes red on this defect. The detector matches `schema` as an object property, both `schema:` and the `{ …, schema }` shorthand the old literal actually used. Zero new runtime dependencies.
- `scripts/probe-typert-codec-contract.mjs` (new npm script `probe:typert-codec`) answers the other half of the question against the *installed* host rather than this repository's reading of it: it registers a `{ mode, typeSymbol, schema }` codec and a `create()` codec on both faces with the real registry and asserts the first is refused and the second accepted. Run it after a host-line bump to re-measure the assumption the gate encodes.
- The gate is driven by the real host profile as well: reproduced and then cleared with a throwaway `DSH_HOME` profile on `@deepseek-ai/dsh-base@0.1.7-rc.1` + `dsh-headless@0.1.7-rc.1`, which is the only check that could see the original failure. Both faces were measured: `ctx.typert.register()` for the host face and `ctx.typert.remotes.register()` for the client contribution, which is the path `ctx.remote.$mount()` takes.

## [0.2.4] - 2026-09-24

### Fixed

- **The top-bar switch could not mount at all on any 0.1.7 host.** `lib/client.js` destructured `IconCheckOutline16` / `IconCloseOutline16` / `IconLoadingOutline16` and rendered them as `h(IconLoadingOutline16, { size: 14 })` and friends. The host's client visual unification (host commit `4937343a5e`, shipped in `0.1.7-alpha.1`) removed every "size in the name" icon export and re-exported them by stroke weight instead, so all three names resolved to `undefined`, `React.createElement(undefined, …)` threw `Element type is invalid`, and the button never mounted. Renamed to the current exports, one-for-one: `IconCheckOutlineRegular`, `IconCloseOutlineRegular`, `IconLoadingOutlineRegular` (the `Regular` weight, matching the 1px stroke the 16-suffixed glyphs drew). The `size` prop is still accepted under the new API, so `{ size: 14 }` is unchanged.
- The switch's off state passed `variant: "secondary"`, which is not in the host's `ButtonVariant` union (`'primary' | 'ghost' | 'outline' | 'toolbar'`), so `css[variant]` resolved to `undefined` and the off state silently lost its variant class. It is now `'outline'`: `outline` is the host's one secondary-weight *filled-pair* variant (transparent fill plus a `--dsw-alias-border-l3` hairline border, the pairing the host's own dialog Cancel button uses), which is what a two-state on/off control needs next to the `primary` on state. `ghost` was the other candidate but it is borderless and is merely the component default, so it would render the off state as unstyled next to a filled on state.

### Added

- **A host contract check, `scripts/check-client-contract.mjs`, on the `harness:check` / `check` path.** `node --check` only proves `lib/client.js` parses, which is exactly why the defect above shipped: a symbol the host dropped is syntactically valid and fails only when React renders it, in a browser. The new check reads the require list out of `lib/client.js`, resolves the host's `@deepseek-ai/dsh-client-ui-primitives` from its `exports` map, and verifies every required symbol against the host's own type surface (`lib/types/**/*.d.ts`, following `export *` transitively) **and** its runtime exports (`lib/index.js`), so a name that is declared but never exported at runtime also fails. It additionally pins the `variant` values passed to `Button` against the host's `ButtonVariant` union. Failures name every offending symbol and exit non-zero; the check refuses to report success vacuously (no requires, no resolvable host, or an unreadable declaration all fail loudly). Zero new dependencies; the host checkout is auto-located, overridable with `--host <path>` or `DSH_HOST_ROOT`. The unit tests cover both directions, including that the three pre-0.1.7 icon names are rejected by name.

### Changed

- Runtime dependency `@deepseek-ai/dsh-typert-protocol` raised from `0.1.7-alpha.2` to the published `0.1.7-rc.1`. The four `@deepseek-ai/dsh-*` peer ranges are unchanged: `>=0.1.7-0 <0.2.0` already admits `0.1.7-rc.1`, and widening or narrowing them is a separate concern from this fix.
- The shipped `files[]` now includes `scripts/`, so the contract check travels with the package.

## [0.2.3] - 2026-09-12

### Fixed

- Derive the status snapshot `version` from `package.json` instead of the stale literal `"0.2.1"` (the package had already moved to 0.2.2), and point the monthly Compat workflow at the `0.1.5-rc.2` host line instead of `0.1.1-rc.2` — the old pin was *below* this package's own peer floor, so the gate could not validate any supported host.

## [0.2.2] - 2026-09-10

### Changed

- **The four `@deepseek-ai/dsh-*` peer ranges are re-pinned to the canonical OR form** (`>=0.1.2-rc.1 <0.2.0 || >=0.1.5-alpha.1 <0.2.0`) and this release is what finally ships that fix to the registry. Why it matters: the range published with 0.2.1, `>=0.1.1-rc.2 <0.2.0`, does **not** admit the current host line under node-semver's prerelease rule — a prerelease version only satisfies a comparator set when some comparator in that set carries a prerelease with the same `[major, minor, patch]` tuple, and the only prerelease in the old range is `0.1.1-rc.2`. Measured: `semver 0.1.5-rc.1 -r ">=0.1.1-rc.2 <0.2.0"` prints nothing (rejected, which is exactly what `npm view dsh-personal-directive@0.2.1 peerDependencies` shows on the registry), while the same command against the OR form prints `0.1.5-rc.1` (accepted). Anyone running the current host therefore could not install this package without `--legacy-peer-deps`. The fix itself has been on GitHub since `0294671`; it had never reached npm, because `publish.yml` only runs on `v*` tags. No runtime code changed.
- Rename the translated README to `README-zh.md`. npm picks the package-page readme as the first markdown file matching its `{README,README.*}` glob, and that glob resolves to `README-zh.md` before `README.md` (measured locally with `glob@10`), so the package page had been serving the Simplified-Chinese file even though `README.md` is the source of truth. The new name sits outside the glob, so `README.md` is the only candidate from this release on. File content is unchanged; the only other edits are the two in-repo references to the old name (`AGENTS.md`, `.github/PULL_REQUEST_TEMPLATE.md`). Side effect: the renamed file no longer matches npm-packlist's force-include pattern for `README*`, so it leaves the tarball (8 files → 7, and `README-zh.md` at 8,315 B was the largest entry). An already-published version cannot gain a corrected readme retroactively, so 0.2.2 is the first version whose npm page serves the English source.

## [0.2.1] - 2026-09-03

### Changed

- Maintained fork at `PerryLink/dsh-personal-directive` (upstream: `liucaimao2026/dsh-personal-directive`, attribution preserved).
- Install commands point at the fork.
- Added community-engineering files (SECURITY.md, issue/PR templates, publish workflow) and a Chinese README.
- Runtime dependency `@deepseek-ai/dsh-typert-protocol` raised to the published `0.1.2-alpha.5` line; the removed `@deepseek-ai/dsh-client-runtime` client inject entry and peer dropped; `@deepseek-ai/cordis` dev pin raised to `^4.0.2`.

## [0.2.0]

### Changed

- Framework-only edition: neutral placeholder directive replaces the upstream prompt content (upstream attribution preserved).
- License field added; install docs switched to the git channel.
- Client peers declared and marked optional where the web composition provides them.
- Host-face unit tests and package hygiene (scripts, devDeps, keywords).
- CI and compat workflows.
