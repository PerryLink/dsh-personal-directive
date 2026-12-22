# dsh-personal-directive

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE) [![DSH plugin](https://img.shields.io/badge/dsh--plugin-✅-green)](https://github.com/topics/dsh-plugin)

English | [简体中文](README.md)

**Repository prompt plugin framework for DeepSeek Harness with a live top-bar enable/disable switch and a neutral placeholder directive you replace with your own.**

> ⚠️ **Withdrawn Notice (`2026-09-13`)**: This project has been withdrawn from the DSH ecosystem and no longer participates in any catalog listing. It is an independent framework-edition derivative of [`Minglink/dsh-infinite-gen-1`](https://github.com/Minglink/dsh-infinite-gen-1) that ships no original upstream prompt text.

![dsh-personal-directive live toggle in the DeepSeek Harness Web UI title bar](docs/assets/dsh-personal-directive-hero-real.png)

<!-- automd:compat -->
DSH `>=0.3.0-rc.4 <0.4.0-0` · Node `>=24.9.0 <25` · Apache-2.0 · Web title-bar toggle
<!-- /automd:compat -->

<!-- automd:npm-downloads -->
> npm total downloads: **3,489** (2026-09-03 to 2026-12-21, [official API](https://api.npmjs.org/downloads/point/2026-09-03:2026-12-21/dsh-personal-directive); raw npm count incl. CI/mirrors/bots)
<!-- /automd:npm-downloads -->

## Overview

`dsh-personal-directive` provides the plugin structure for system-prompt directive injection, the `personal_directive_profile` tool, and a live Web UI title-bar toggle, while replacing upstream prompt text with a neutral placeholder (`prompts/personal-directive.md`) that you customize locally.

Flipping the title-bar button toggles injection in real time over the runtime API without uninstalling the plugin or modifying profile configuration.

## Quick Start

Install from GitHub into your `web` profile:

```powershell
dsh plugin --profile web add github:PerryLink/dsh-personal-directive
```

Restart `dsh web` completely and open `http://127.0.0.1:3080`. The toggle appears in the session header bar; customize `prompts/personal-directive.md` in your local checkout to inject your own directive.

## Core Capabilities

- **Live Web title-bar toggle**: Mounts in `conversation.session.header.actions` (order `1010`) to flip directive injection on or off at runtime.
- **Non-destructive disable**: Toggling off keeps the plugin installed and leaves profile manifests untouched while emitting an empty prompt section for subsequent turns.
- **Neutral placeholder framework**: Ships a neutral `prompts/personal-directive.md` without upstream prompt content.
- **Profile inspection tool**: Registers `personal_directive_profile` (framework-edition counterpart to `infinite_gen1_profile`).
- **Host contract & Typert gates**: Ships `pnpm run harness:check` to verify host UI symbol exports and Typert codec compliance.

## How It Works

![dsh-personal-directive workflow diagram](docs/assets/dsh-personal-directive-flow.svg)

1. **Server & Client Registration**: `index.js` manages prompt-section assembly and in-memory `enabled` state; `lib/client.js` mounts the header-bar toggle button.
2. **Runtime State Toggle**: Clicking the button flips in-memory state via the runtime endpoint so subsequent model turns include or omit `prompts/personal-directive.md`.
3. **Contract Checks**: `scripts/check-client-contract.mjs` and `scripts/check-typert-codec.mjs` validate compatibility with the target DSH host version.

## Commands, Tools & UI

| Surface | Name | Purpose |
| --- | --- | --- |
| Web UI button | Title-bar directive toggle | Mounted at `conversation.session.header.actions` (order `1010`) to toggle prompt injection |
| Agent tool | `personal_directive_profile` | Exposes active directive profile metadata |
| Verification CLI | `pnpm run harness:check` | Runs syntax, host client-contract, and Typert codec gates |

See [docs/configuration.md](docs/configuration.md) for full details.

## Configuration

No Schemastery config keys are required. Edit `prompts/personal-directive.md`, repack or link locally, and restart `dsh web` to apply changes. See [docs/configuration.md](docs/configuration.md).

## Security Boundaries, Permissions & Known Limitations

- **Local-only, zero network**: Reads `prompts/personal-directive.md` from the local install directory with zero outbound network requests.
- **Non-persistent toggle**: `enabled` lives in plugin process memory and resets to `true` when `dsh web` restarts.
- **Respects host policies**: Does not alter model weights or bypass DSH host or provider safety and tool permissions.
- **Withdrawn from catalogs**: No longer participates in official or community plugin directories as of `2026-09-13`.

## Compatibility

- **DeepSeek Harness**: `>=0.3.0-rc.4 <0.4.0-0` (`web` profile)
- **Node.js**: `>=24.9.0 <25`
- **Peer dependencies**: React `^18.0.0 || ^19.0.0` and DSH Web Client packages

## Extensions & Advanced Usage

- **Custom local packaging**: Edit `prompts/personal-directive.md`, run `npm pack`, and install with `dsh plugin --profile web add ./dsh-personal-directive-<version>.tgz`.
- **Manual verification**: Confirm `personal-directive` appears in `dsh --profile web --dump-config` and search for `# Personal Directive` in the session system prompt trace.

## FAQ

**Does turning the toggle off uninstall the plugin or edit `package.json`?**
No. It only flips in-memory `enabled` to `false` so subsequent requests omit the directive section.

**Why does the toggle reset to On after restarting `dsh web`?**
Toggle state is intentionally kept in process memory and is not written to disk.

**Does this repository ship the original `dsh-infinite-gen-1` prompt text?**
No. `prompts/personal-directive.md` is a neutral placeholder that you replace with your own instructions.

## Ecosystem & Interoperability

`dsh-personal-directive` was created within the PerryLink DeepSeek Harness plugin suite and has since been withdrawn from catalog listings. See [docs/family.md](docs/family.md) for the PerryLink plugin family catalog.

## Development & License

```bash
pnpm run harness:check
pnpm test
```

Licensed under the [Apache-2.0](LICENSE) License.

<!-- automd:footer -->
