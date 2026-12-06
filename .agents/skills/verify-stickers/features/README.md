# Sticker Maker verification map

This directory is the maintained source for verifying the user-facing behavior of Sticker Maker Android (`com.stickermaker.whatsapp`). Read this index before driving the app, then follow the matching feature recipe.

## Baseline preconditions

- Connect one authorized Android device or emulator (API 26+) with its screen awake and unlocked.
- Use `.agents/skills/verify-stickers/scripts/verify-stickers` from the repository root.
- Run `verify-stickers launch --fresh-stop` (add `--build` if code changed or APK is absent; add `--seed-images` for image import or tray journeys).
- Run `verify-stickers doctor` and require `HEALTHY` (or explicitly record `whatsapp_installed: FAIL` if testing on a device without WhatsApp).
- Set a unique `RUN_ID` (for example `$(date +%Y%m%d-%H%M%S)`) and store all proof under `artifacts/verify-stickers/$RUN_ID/`.
- Never drive two sessions concurrently on the same device serial.

## Driving conventions

- Start every recipe from `PackListScreen` unless its preconditions state otherwise.
- Prefer `verify-stickers tap --text` and `--desc` over raw coordinates.
- Use `verify-stickers screenshot --annotate` plus `verify-stickers tap --screenshot <png> --label "#N"` when interacting with Android Photo Picker tiles or views without unique text.
- Always visually inspect every captured PNG before relying on it as evidence or picking an `#N` label.
- Run `verify-stickers cleanup` after every run (including failed runs) to remove temporary packs and seeded images without deleting `artifacts/verify-stickers/$RUN_ID/`.

## Proof and skip reporting

- Capture both the action state and the resulting end state, not only the final screen.
- UI proof includes a screenshot and a `layout --pretty` JSON snapshot showing app identity and updated state.
- Persistence and contract proof includes `verify-pack --out ...` showing `StickerContentProvider` verification, `pack.json` metadata (`imageDataVersion`, emojis), `tray.png` (`96x96 <= 50 KB`), and every `.webp` (`512x512 <= 100 KB`).
- Stability proof includes `logcat --out ...` showing no `AndroidRuntime` crash for `com.stickermaker.whatsapp`.
- Report any unreachable path (for example WhatsApp not installed or screen locked) with the exact command and unmet precondition. Never mark a skipped path as verified.

## Feature entry contract

Each feature file starts with an H1 title and one paragraph describing the user-visible behavior. It then uses exactly four H2 sections in this order:

1. `Sub-features` lists short IDs with one line for each behavior.
2. `How to get to it (user POV)` lists every user entry point.
3. `Driving it with verify-stickers` starts with `Preconditions:` and uses labeled bullets pairing each user action with an exact command and observable result.
4. `Gotchas` lists traps that can invalidate or waste a verification run.

## Features

- [Create and delete a sticker pack](./create-delete-pack.md) covers empty-state and FAB creation, validation, persistence across navigation, and deletion.
- [Import stickers to 512x512 WebP](./import-stickers.md) covers Photo Picker import, WebP 512x512 <= 100 KB conversion, auto tray generation, readiness transition, and sticker removal.
- [Edit sticker emojis](./edit-sticker-emojis.md) covers per-sticker emoji editing (1 to 3 emojis), quick-pick chips, inline validation, and `imageDataVersion` bump.
- [Customize tray icon](./customize-tray-icon.md) covers replacing `tray.png` from the Photo Picker or promoting an existing sticker to tray icon.
- [Export pack to WhatsApp](./export-to-whatsapp.md) covers readiness gating, launching `ENABLE_STICKER_PACK`, `StickerContentProvider` contract checks, and handling WhatsApp's return result.
