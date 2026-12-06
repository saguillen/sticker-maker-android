# Export pack to WhatsApp

Export pack to WhatsApp gates export until a pack meets WhatsApp's rules (3 to 30 valid 512x512 WebP stickers <= 100 KB, valid 96x96 PNG tray <= 50 KB, 1 to 3 emojis each), launches `com.whatsapp.intent.action.ENABLE_STICKER_PACK`, serves pack metadata and assets through `StickerContentProvider`, and reflects WhatsApp's acceptance or error in the UI.

## Sub-features

- `export-disabled-incomplete` disables `Add to WhatsApp` when the pack has fewer than 3 stickers or missing tray icon.
- `export-launch-intent` fires `ENABLE_STICKER_PACK` with `sticker_pack_id`, `sticker_pack_authority`, and `sticker_pack_name` extras.
- `export-provider-contract` serves `metadata`, `metadata/*`, `stickers/*`, and `stickers_asset/*/*` under `com.whatsapp.sticker.READ`.
- `export-result-feedback` displays `Sticker pack added to WhatsApp`, `WhatsApp rejected pack: ...`, `WhatsApp is not installed on this device`, or `Cancelled adding pack to WhatsApp`, and updates the `Added to WhatsApp` whitelist badge.

## How to get to it (user POV)

- Open a ready pack (`3..30` stickers) on `PackEditorScreen` and tap `Add to WhatsApp` in the bottom action bar.

## Driving it with verify-stickers

Preconditions:

- `verify-stickers launch --fresh-stop --seed-images` succeeded and `verify-stickers doctor` reports `HEALTHY` with `whatsapp_installed: PASS`.
- A pack (`Verify Pack`) has at least 3 imported stickers and `verify-pack --name "Verify Pack" --require-ready` exits `0`.

- **Confirm ContentProvider and assets before export.** Run `.agents/skills/verify-stickers/scripts/verify-stickers verify-pack --name "Verify Pack" --require-ready --out artifacts/verify-stickers/$RUN_ID/export-preflight.json`. Exit code is `0` and `whatsapp_ready` is `true`.
- **Launch WhatsApp export.** Tap `Add to WhatsApp`. Run `.agents/skills/verify-stickers/scripts/verify-stickers tap --text "Add to WhatsApp"`. WhatsApp opens its confirmation dialog (`Would you like to add Verify Pack to WhatsApp?`) with `Cancel` and `Add` (or an app chooser if both WhatsApp and WhatsApp Business are installed).
- **Capture WhatsApp dialog proof.** Run `.agents/skills/verify-stickers/scripts/verify-stickers screenshot --out artifacts/verify-stickers/$RUN_ID/whatsapp-dialog.png`. Visually inspect the PNG to confirm WhatsApp read the pack name, tray icon, and stickers without reporting a validation error.
- **Test cancel path (non-destructive) or add path.** To verify without mutating the user's personal WhatsApp sticker tray, tap `Cancel` in WhatsApp's dialog (`tap --text "Cancel"`). Sticker Maker returns to the foreground and displays `Cancelled adding pack to WhatsApp`. To verify full addition on a test account, tap `Add` in WhatsApp; Sticker Maker returns with `Sticker pack added to WhatsApp` and `Added to WhatsApp` in the status card.
- **Capture logcat proof.** Run `.agents/skills/verify-stickers/scripts/verify-stickers logcat --out artifacts/verify-stickers/$RUN_ID/export.logcat.txt`. Confirm zero `AndroidRuntime` crashes or `StickerContentProvider` exceptions.

## Gotchas

- Adding a pack into a real personal WhatsApp account mutates the user's WhatsApp sticker tray; prefer tapping `Cancel` on WhatsApp's confirmation dialog during automated verification unless the user explicitly asks to add the test pack. WhatsApp only displays that confirmation dialog AFTER querying `StickerContentProvider` and validating the pack metadata, tray icon, and WebP stickers.
- Running `./gradlew connectedDebugAndroidTest` proves full in-process `ContentResolver` cursor/FD reads and `PackageManager` resolution of `ENABLE_STICKER_PACK`, but AGP uninstalls `com.stickermaker.whatsapp` afterward; always run `verify-stickers launch --build` after instrumentation tests.
- If `doctor` reports `whatsapp_installed: FAIL`, tapping `Add to WhatsApp` surfaces `WhatsApp is not installed on this device`; record the live WhatsApp dialog path as skipped due to missing WhatsApp rather than claiming full export passed.
