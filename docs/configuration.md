# Configuration & Reference (`dsh-personal-directive`)

> ⚠️ This project was withdrawn from the DSH ecosystem on `2026-09-13` and no longer participates in catalog listings.

## Directive File

Replace the neutral placeholder directive in `prompts/personal-directive.md` inside your local package checkout before packing or linking into a DSH profile.

## Runtime Toggle & UI Slot

- **UI slot**: `conversation.session.header.actions` (order `1010`, placed after the completion prompt button).
- **State lifecycle**: `enabled` lives in plugin process memory only (defaults to `true` on `dsh web` startup). Toggling off emits an empty system-prompt section for subsequent model turns without uninstalling the plugin or altering profile configuration.

## Tool Surface

| Tool | Purpose |
| --- | --- |
| `personal_directive_profile` | Exposes the active directive profile metadata (framework-edition counterpart to `infinite_gen1_profile`) |

## Verification Scripts

| Script | Purpose |
| --- | --- |
| `pnpm run harness:check` | Syntax check, host client-contract verification, and Typert codec gate (`create()` only, no `schema`) |
| `pnpm test` | Run unit, client-contract, Typert mount, and codec gate test suites |
