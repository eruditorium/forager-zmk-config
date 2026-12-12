# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

ZMK firmware user config for the **Forager**, a 34-key split keyboard (Seeed XIAO BLE controllers). There is no local toolchain or test suite: firmware is built by GitHub Actions.

## Building

- Every push / PR runs `.github/workflows/build.yml`:
  - `build` calls ZMK's reusable `build-user-config.yml@main` and outputs artifact `forager-firmware` (`.uf2` files).
  - `draw` renders the keymap with `keymap-drawer` (pinned via pipx) as `forager_layout.html` (inline SVG) and `forager_layout.png` (`rsvg-convert`), artifact `forager-layout`. It uses an explicit split ortho layout (3×5 + 2 thumbs) because `config/info.json` has 3 thumb keys per side and doesn't match the keymap.
  - `package` merges `forager-*` into one artifact `YYYY-MM-DD_forager` (date in Europe/Berlin), which downloads as `YYYY-MM-DD_forager.zip`.
- Reproduce the drawing locally: `uvx --from keymap-drawer==0.23.0 keymap parse -c 10 -z config/forager.keymap > forager.yaml`, then `keymap draw --ortho-layout '{split: true, rows: 3, columns: 5, thumbs: 2}' forager.yaml > forager.svg`. On Windows, set `PYTHONUTF8=1`.
- `build.yaml` defines the build matrix:
  - `forager_left rgbled_adapter` with the `studio-rpc-usb-uart` snippet (ZMK Studio over USB; left half is the central)
  - `forager_right rgbled_adapter`
  - `settings_reset`
- `config/west.yml` pulls the dependencies, all tracking `main`: ZMK itself, `carrefinho/forager-zmk-module` (board/shield definitions), and `caksoylar/zmk-rgbled-widget` (status LED). Shield/board details live in those modules, not in this repo.
- To check a change, push it and read the Actions build log. Devicetree errors only show up there.

## Files

- `config/forager.keymap`: the whole keymap: custom behaviors, layers, macros, combos.
- `config/info.json`: physical layout (34 keys, row/col/x/y) for layout tools. It is not a keymap.

## Keymap architecture (`config/forager.keymap`)

- **Layers:** `BASE 0`, `NAV 1`, `SYM 2`, `ADJ 3`, `UML 4`, `FUN 5`. `ADJ` and `FUN` are reached only through conditional layers (`NAV`+`SYM` → `ADJ`, `SYM`+`UML` → `FUN`), so they have no direct layer keys.
- **Host OS assumption: US-International on Windows/Linux.** This drives a lot of the design:
  - `` ` ~ ' " ^ `` are dead keys on the host. They must be followed by `SPACE` to come out as literals. That's why the `dks` macro (dead key + space), the `asdk` and `asdkh` auto-shift variants, and the `qusp`/`sqsp` quote macros exist, and why macros that type `"` or `` ` `` add `&kp SPACE` after them.
  - German umlauts and ß on `UML` use `RA(...)` (AltGr). So right Alt must not be used as a home-row mod: `K` uses `LALT`.
  - Word-delete and word selection use `Ctrl`, not `Alt`.
- **Home-row mods:** `lhm` and `rhm` are `balanced` hold-taps with `hold-trigger-key-positions` set to the opposite hand plus the thumbs, and with `hold-trigger-on-release`. If you move keys, update these position lists. Key positions are numbered 0–33; the ASCII map is above the combos section.
- **Auto-shift:** the `AS(key)` macro wraps the `as` hold-tap (tap = key, hold = shifted key). `AS_DK` and `asdkh` are the dead-key versions.
- **Combos:** defined with the `COMBO(name, binding, positions)` macro. All combos are limited to `BASE` and need 150 ms of prior idle.
- Comments in the keymap are in German and use the `FIX` / `NEU` markers to mark changes from the previous version. Keep that convention when you edit there.
- `&studio_unlock` (on `ADJ`) only works when ZMK Studio is enabled, which the left-half snippet in `build.yaml` provides.
