# AGENTS.md

Standalone DeepSeek Harness plugin repository (`dsh-personal-directive`), a maintained fork of `liucaimao2026/dsh-personal-directive` (upstream attribution preserved in README and THIRD_PARTY_NOTICES).

## Layout

`index.js` is the host entry and `lib/client.js` the browser half; `scripts/` carries the client-contract and Typert-codec gates, `test/` the suites, `prompts/` the neutral placeholder prompt; docs and the five-language READMEs describe usage.

## Commands

`pnpm test` runs the `node --test` suite; `pnpm run check` is the aggregate syntax + client-contract + Typert-codec gate; `pnpm run harness:check` adds `node --check` over the shipped and test modules; `pnpm run coverage` prints node's built-in coverage.

## Gate

CI (`.github/workflows/ci.yml`) runs `pnpm run harness:check` and `pnpm test`; a red run blocks merge and release.

## Repo-local decisions

- Framework-only edition: the shipped `prompts/personal-directive.md` is a neutral placeholder; the upstream prompt content is never distributed (see README 归属和许可证说明).
- License stays MIT for the framework code; it does not re-license the upstream project.
- Behavior changes update README (English source) and README.zh.md in the same commit.
- Publishing: `publish.yml` runs on `v*` tags and skips versions already on the registry; npm package ownership is a maintainer decision (the upstream package name belongs to the upstream author).
- Tests run with `pnpm test`; install smoke uses a throwaway profile under `%TEMP%` (never the real `~/.dsh`).

## Release

Tag `v<x.y.z>`; `.github/workflows/release.yml` gates and publishes to npm with provenance, skipping versions already on the registry; `CHANGELOG.md` tracks versions.
