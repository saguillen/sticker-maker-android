---
name: verify-stickers
description: Drive and verify the Sticker Maker Android app (Kotlin + Jetpack Compose) on a connected Android device or emulator via Android CLI (`android layout`, `android screen`) and `adb`, proving UI flows, 512x512 WebP <= 100 KB conversion, 96x96 PNG <= 50 KB tray generation, and the official WhatsApp `StickerContentProvider`. Use whenever verifying a UI change, image conversion fix, or WhatsApp export flow in this repo.
---

# Verify Sticker Maker Android

This skill drives the real `com.stickermaker.whatsapp` APK on a connected Android device or emulator through `.agents/skills/verify-stickers/scripts/verify-stickers`. Read [`features/README.md`](features/README.md) before driving a journey and follow the matching feature recipe.

All commands assume the repository root (`/home/saguillen/Documents/sticker-maker-android`) as the working directory. Pass `--device <serial>` (or set `ANDROID_SERIAL`) whenever more than one Android device or emulator is connected.

## Launch

Start the app on an unlocked device or emulator:

```bash
.agents/skills/verify-stickers/scripts/verify-stickers launch --fresh-stop
```

Add `--build` to run `./gradlew installDebug` before launching. Add `--seed-images` to push 3 deterministic multi-aspect test PNGs (landscape `640x400`, portrait `400x640`, square `600x600` with transparent corners) into `/sdcard/Pictures/VerifyStickers/` and trigger MediaStore indexing so the Android Photo Picker shows them immediately:

```bash
.agents/skills/verify-stickers/scripts/verify-stickers launch --build --fresh-stop --seed-images
```

**Ready signal:** `launch` waits until `com.stickermaker.whatsapp` holds window focus (`dumpsys window`) and `android layout` returns at least one `APPLICATION` UI tree. It records pre-existing pack IDs and any seeded image folder in `/tmp/verify-stickers-state-<device>.json` so `cleanup` deletes only what this run created.

**Isolation:** An Android device or emulator supports only one foreground UI session at a time. Never run two `verify-stickers` sessions concurrently against the same device serial. Never wipe pre-existing user packs; rely on `launch`'s baseline snapshot for teardown.

## Doctor

Run this read-only health check before driving or whenever an action fails unexpectedly:

```bash
.agents/skills/verify-stickers/scripts/verify-stickers doctor
```

Pass `--json` for machine-readable output. `doctor` verifies:

- `android` CLI and `adb` exist on `PATH` (`~/.local/bin` and `~/Android/Sdk/platform-tools` are searched automatically).
- Exactly one authorized device is selected (`--device` / `ANDROID_SERIAL` / single attached device).
- The screen is awake and unlocked (`dumpsys power` and `dumpsys window`).
- `com.stickermaker.whatsapp` is installed, debuggable (`run-as` works), and registers `com.stickermaker.whatsapp.stickercontentprovider`.
- WhatsApp (`com.whatsapp` or `com.whatsapp.w4b`) installation status, existing pack count, and `/data` free storage (`>= 550 MB` required for APK installs).

If `doctor` reports `screen_unlocked: FAIL`, ask the user to unlock the device before continuing. If `app_installed: FAIL` (for example after running `./gradlew connectedDebugAndroidTest`, which uninstalls both APKs when finished), run `launch --build`.

## Drive

Prefer stable UI handles (`--text` and `--desc` resolved through `android layout`) over raw coordinates:

```bash
# Tap by visible text or content-desc
.agents/skills/verify-stickers/scripts/verify-stickers tap --desc "Create pack"
.agents/skills/verify-stickers/scripts/verify-stickers tap --text "Pack name" --type "QA Pack"
.agents/skills/verify-stickers/scripts/verify-stickers tap --text "Publisher" --type "Verify"
.agents/skills/verify-stickers/scripts/verify-stickers tap --text "Create"

# Inspect UI tree
.agents/skills/verify-stickers/scripts/verify-stickers layout --pretty --out artifacts/verify-stickers/<run-id>/editor.layout.json
```

When driving system surfaces whose items lack unique text (such as thumbnails inside the Android Photo Picker), capture an annotated screenshot, visually inspect the PNG, and tap by label via `android screen resolve`:

```bash
.agents/skills/verify-stickers/scripts/verify-stickers screenshot --annotate --out artifacts/verify-stickers/<run-id>/picker-annotated.png
.agents/skills/verify-stickers/scripts/verify-stickers tap --screenshot artifacts/verify-stickers/<run-id>/picker-annotated.png --label "#12"
```

Verify real on-device side effects after any pack or image mutation:

```bash
.agents/skills/verify-stickers/scripts/verify-stickers verify-pack --name "QA Pack" --require-ready --out artifacts/verify-stickers/<run-id>/verify-pack.json
```

`verify-pack` performs two independent checks:

1. Runs `adb shell content query` against `content://com.stickermaker.whatsapp.stickercontentprovider/metadata` and `/stickers/<packId>`. Because `StickerContentProvider` declares `android:readPermission="com.whatsapp.sticker.READ"`, `uid=2000` (`adb shell`) receives `SecurityException: Permission Denial ... requires com.whatsapp.sticker.READ`, proving the provider is live and enforcing WhatsApp's security boundary (if a caller has read permission, `verify-pack` checks returned rows).
2. Streams `pack.json`, `tray.png`, and every `<sticker>.webp` via `adb exec-out run-as com.stickermaker.whatsapp cat ...` and validates binary headers directly: PNG IHDR `96x96` `<= 51,200` bytes, WebP RIFF (`VP8 `/`VP8L`/`VP8X`) `512x512` `<= 102,400` bytes, `1..3` emojis per sticker, and `3..30` stickers for `--require-ready`.

For full in-process `ContentResolver` cursor and `openAssetFileDescriptor` verification on the device, run `./gradlew connectedDebugAndroidTest` (`DeviceWhatsAppIntegrationTest`), then re-run `launch --build` because `connectedDebugAndroidTest` uninstalls the APK upon completion.

## Evidence

Store every run's proof under `artifacts/verify-stickers/<run-id>/` (ignored by `.gitignore`, preserved by `cleanup`).

Minimum proof bundle for a verified journey:

- Before/action and final screenshots (`screenshot --out ...`) visually inspected to confirm app identity and visible state.
- UI hierarchy dump (`layout --pretty --out ...`) for the final screen.
- Side-effect verification JSON (`verify-pack --out ...`) proving `StickerContentProvider` status plus binary dimensions and byte limits.
- App logs (`logcat --out ...`) showing zero fatal exceptions (`AndroidRuntime`).

Never report a feature as verified from a single toast/snackbar alone or without checking persisted side effects. Never weaken a journey precondition to make it pass; report the unmet precondition and add it to the feature's `Gotchas`.

## Cleanup

Tear down only scratch state created during the run:

```bash
.agents/skills/verify-stickers/scripts/verify-stickers cleanup
```

`cleanup` deletes only pack directories added after `launch`'s baseline snapshot (or explicit `--pack-id` flags), removes `/sdcard/Pictures/VerifyStickers/` if seeded, force-stops `com.stickermaker.whatsapp` (unless `--keep-running`), and deletes `/tmp/verify-stickers-state-<device>.json`. It never deletes pre-existing user packs and never touches `artifacts/`. Always run `cleanup` even after a failed iteration, then confirm proof files under `artifacts/verify-stickers/<run-id>/` still exist.

## Helpers

All operations run through `.agents/skills/verify-stickers/scripts/verify-stickers` (Python 3 standard library only, executable, supports `--help` on root and every subcommand):

| Subcommand | Purpose |
| --- | --- |
| `doctor [--json]` | Read-only check of tools, device, screen lock, APK, `StickerContentProvider`, and WhatsApp. |
| `launch [--build] [--fresh-stop] [--seed-images]` | Launch `MainActivity`, wait for focus + layout, snapshot baseline packs, optionally seed 3 PNGs. |
| `layout [--flat] [--diff] [--pretty] [--out FILE]` | Dump UI tree JSON via `android layout`. |
| `screenshot --out FILE [--annotate]` | Capture screen PNG via `android screen capture` (with `#N` labels when `--annotate`). |
| `tap (--text \| --desc \| --screenshot --label \| --xy) [--type TEXT]` | Tap UI element via layout handle, `android screen resolve`, or coordinates, with optional text entry. |
| `logcat [--clear] [--lines N] [--out FILE]` | Clear or capture app-scoped `adb logcat` output. |
| `verify-pack [--pack-id ID \| --name NAME] [--require-ready] [--out FILE] [--json]` | Check `StickerContentProvider` via `adb shell content query` and validate WebP 512x512 <= 100 KB + tray PNG 96x96 <= 50 KB. |
| `cleanup [--pack-id ID] [--remove-seeded] [--keep-running]` | Remove run-created packs and seeded images, stop app, preserve `artifacts/`. |

## Feature map

See [`features/README.md`](features/README.md) for the index of mapped MVP journeys:

- [`features/create-delete-pack.md`](features/create-delete-pack.md)
- [`features/import-stickers.md`](features/import-stickers.md)
- [`features/edit-sticker-emojis.md`](features/edit-sticker-emojis.md)
- [`features/customize-tray-icon.md`](features/customize-tray-icon.md)
- [`features/export-to-whatsapp.md`](features/export-to-whatsapp.md)
